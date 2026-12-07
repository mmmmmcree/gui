# `lcf::gui` 架构设计文档

> **定位**：面向 C++23+ 的分层式、零第三方依赖核心 GUI 架构。  
> **核心理念**：对外提供统一的保留模式 Widget 与动画协议，中间层输出自包含、不可变的绘制指令流；不内置渲染后端、字体库、着色器编译器、定时器和线程，将调度权完全交还给宿主与 `async` 运行时。

---

## 1. 设计目标与边界原则

| 维度 | 核心决策 | 边界说明 |
|---|---|---|
| **编程范式** | 对外统一保留模式（Retained Widget Tree） | 避免维护两套控件/布局/Docking；局部手绘或动态调试通过 `CanvasWidget` 直接写入原语补充 |
| **驱动模式** | 同步渲染循环 & 异步事件驱动双支持 | GUI 本身非系统服务；同步/异步仅取决于外部 `async` 调度方式，核心代码零改动 |
| **时间模型** | 纯确定性数值计算 | 零内置线程、零定时器、零系统时钟调用；时间完全由外部注入单调时间戳 |
| **渲染解耦** | 只提供接入协议，不内置渲染后端 | 中间层输出高层 2D 绘制原语流（`CommandBuffer`），对 Vulkan / DX12 / Metal / CPU 软光栅均友好 |
| **字体解耦** | 只提供 `TextLayout` 排版协议，不内置字体库 | 核心无字形光栅化、Atlas 与复杂 Shaping 负担，易于从 `stb_truetype` 平滑升级到 DirectWrite / CoreText / HarfBuzz |
| **动画与 Shader** | 语言无关的 Effect / Pass 协议 | 核心不绑定 Slang；通过协议反转依赖，支持 `gui_slang_lib -> gui -> Animation -> backend` 插件化协作 |

---

## 2. 整体分层与依赖拓扑

### 2.1 四层逻辑架构

```text
Layer 4 : 调度与组装层 (App + async)
          ├── 同步循环：Inline 直连，每帧 feedInput → tick → buildCommands → submit
          └── 异步循环：按脏通知 / Timer / VSync 唤醒，Mailbox 投递快照，静止时 0% CPU

Layer 3 : 保留模式接口层 (Widgets + Docking + Animation 描述)
          └── 控件树、Docking 分割与标签容器、声明式动画与 Effect 挂载

Layer 2 : 状态与计算内核 (Core Engine)
          └── Arena 节点池、样式继承、脏标记传播、多 Pass 约束布局、Hit-test & 事件路由、子树命令缓存

Layer 1 : 纯数据协议层 (Protocol / ABI)
          └── 不可变 CommandBuffer / FramePacket、Effect 协议、TextLayout 协议、Input & PlatformIntents
```

### 2.2 模块编译依赖图（无环 DAG）

核心库 `gui_core` 位于依赖最底端，零外部图形/字体/着色器依赖；着色器资产库与各平台后端均向上/向协议对齐，彼此完全解耦：

```text
                        ┌──────────────────────┐
                        │       gui_core       │  纯 C++23 零依赖：
                        │  Widget / 布局 / 交互 │  Animation 状态 / CommandBuffer
                        │   Docking / 全部协议  │  Effect & TextLayout ABI
                        └──────────▲───────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
┌─────────┴─────────┐    ┌─────────┴─────────┐    ┌─────────┴─────────┐
│   gui_slang_lib   │    │   font_adapters   │    │  render_backends  │
│ 标准 Slang 动效/   │    │ stb_truetype /    │    │ Vulkan / DX12 /   │
│ 主题资产与参数封装 │    │ FreeType / DW /CT │    │ Metal / CPU 软渲  │
└─────────▲─────────┘    └─────────▲─────────┘    └─────────▲─────────┘
          │                        │                        │
          └────────────────► [ App + async ] ◄──────────────┘
                             连接 Window(lcf::win) / Timer / VSync
```

---

## 3. 数据流与异步调度模型（Source → Operator → Sink）

在实际应用中，**GUI 并非类似 `FileWatcher` 的常驻系统服务，而是一个有状态的纯转换算子（Stateful Operator）**；真正与 OS 阻塞/唤醒打交道的只有外部事件源，渲染器则是最终的消费者（Sink / Receiver）。

```text
[Sources / 系统服务]                    [Stateful Operator]               [Sink / Receiver]
Window (lcf::win) ──┐
App State / IO   ───┼──► async 调度 ──► GUI (纯数值状态机) ──► async 传递 ──► Renderer
Timer / VSync    ───┘       ▲                 │             (直连或Mailbox)     │
                            │                 │                                 ▼
                            ├── next_schedule ┤                              Present
                            └─ platform_cmds ─┘ (光标/IME/剪贴板 → 回流 Window)
```

### 3.1 调度结果契约（区分连续动画与离散定时）

GUI 核心不持有任何定时器，仅在每次推进后纯算术返回下一次调度需求，由 `async` 挂接 Timer 或 VSync：

```cpp
struct FrameSchedule {
    bool needs_render = false;                      // 本轮是否产生新的 CommandBuffer 需要提交 Sink
    bool wants_vsync_frame = false;                 // 是否存在布局/滚动类连续动画（宿主按 VSync 推进）
    std::optional<std::uint64_t> next_deadline_ns;  // 最近一次离散定时点（光标闪烁、Tooltip 延迟、长按）
};
```

- **连续动画不硬编码 `+16ms`**：通过 `wants_vsync_frame` 让宿主对齐真实显示器刷新率（60/120/144Hz）与 VSync 相位，避免微卡顿。
- **离散定时走 `next_deadline_ns`**：如光标 500ms 闪烁、Tooltip 400ms 弹出，直接交给 `async` 定时器或 `Display::waitUntil(deadline)`。
- **确定性单元测试**：外部直接传入 `now_ns = 0, 16ms, 500ms` 即可无 `sleep` 瞬时验证全部交互与动画状态机。

### 3.2 两种驱动模式的统一

| 驱动方式 | 运行机制 | 适用场景 |
|---|---|---|
| **同步渲染循环** | 宿主每帧顺序调用 `feedInput` → `tick(now)` → `draw_command_of(root)` → `submit`；**若未脏且无活跃布局动画，直接 O(1) 返回缓存指令视图** | 游戏引擎、3D 编辑器、实时工具 |
| **异步事件驱动** | 仅当输入改变交互状态、业务修改 Widget 属性或 `deadline` 到达时触发通知并重建脏区；通过 **Mailbox（最新帧覆盖）** 投递给渲染 Sink，防止高频输入造成延迟堆积；静止时休眠 0% CPU | 低功耗桌面软件、跨线程渲染应用 |

### 3.3 平台副作用的纯数据回流

修改鼠标光标形状、更新 IME 候选框屏幕矩形、剪贴板读写请求、关闭/聚焦窗口请求，均不通过 GUI 内部直接调 OS API，而是作为纯数据列表 `PlatformIntents` 随帧输出，由 `async` 统一路由回 `Window` Sink。

---

## 4. 保留模式内核与 Docking 设计

### 4.1 统一内核机制
- **内存与标识**：采用 Arena / SlotMap 句柄管理 Widget 节点，避免散落堆分配与悬空指针。
- **细粒度脏标记**：区分 `eLayoutDirty`、`ePaintDirty`、`eSubtreeDirty`，修改文本或样式只沿最小受影响边界传播。
- **约束布局引擎**：Measure / Arrange 多 Pass 约束布局（类 Flexbox / Box Model），原生支持居中、右对齐、自适应尺寸、虚拟滚动，无传统单 Pass IMGUI 的一帧布局闪烁。
- **事件路由**：基于持久树的 Hit-test、Capture → Target → Bubble 三阶段分发、焦点链、Tab 键盘导航与 IME Preedit 组合态处理。
- **子树级命令缓存**：每个 Layer / 容器节点可缓存自身 `CommandBuffer` 切片；未脏子树跳过录制，在最终合成总命令缓冲时直接拼接，同时产出 `dirty_rects` 供 CPU 软光栅跳过未变更像素区域。
- **动态手绘出口**：提供 `CanvasWidget` 允许直接向中间层追加绘制原语，覆盖实时图表、调试覆盖层等即时绘制需求。

### 4.2 Docking 系统
- **单窗口内 Docking（核心内置）**：
  - 二叉分割树（SplitTree）+ Tab 容器节点 + 拖拽停靠预览层 + 布局树序列化/反序列化。
  - 纯数据与保留节点树无缝融合，跨全平台（Windows / macOS / Linux X11 & Wayland）一致稳定。
- **Multi-Viewports（可选扩展协议）**：
  - 核心仅预留视口生命周期与全局坐标系抽象协议，不强绑定具体平台窗口实现；在 Wayland 等禁止客户端控制绝对坐标的协议下自动降级为单窗口 Docking。

---

## 5. 渲染中间层与资源生命周期协议

### 5.1 高层 2D 绘制原语（替代纯碎三角形）

中间层输出扁平、连续内存的 `CommandBuffer`，使用高层 2D 原语而非预先三角化的碎顶点：

| 原语类型 | 携带的核心数据 | 对多后端的收益 |
|---|---|---|
| `PushClip` / `PopClip` | 裁剪矩形（可选圆角遮罩） | GPU 映射 Scissor/Stencil，CPU 直接裁切像素迭代边界 |
| `DrawRect` | 边界、四角半径、填充色/渐变、边框、投影 | GPU 用单个 Instanced SDF Shader 全屏合批；CPU 走矩形/圆角特化快路径 |
| `DrawImage` | `TextureId`、源 UV、目标矩形、圆角、Tint | 统一图片与离屏纹理绘制 |
| `DrawText` | `TextLayoutHandle`、基线/位置、颜色 | 排版与光栅化彻底委托外部适配器 |
| `DrawEffect` | `EffectId`、作用矩形、时间区间、`uniform_bytes` 偏移 | 接入标准或自定义 Shader 动效 |
| `DrawCustom` | 用户自定义 Pass 标识与参数 | 嵌入 3D 场景视口等自定义渲染内容 |
| `DrawTriangles` | 顶点/索引切片（可选兜底） | 折线图、自定义矢量路径兜底 |

### 5.2 异步快照安全与延迟资源回收

为保证“UI 逻辑线程更新 Widget 的同时，渲染线程异步消费上一帧 `CommandBuffer`”零竞态：
1. **`FramePacket` 必须完全自包含且不可变**：禁止携带指向 Widget 内部成员的指针或 `std::string_view`，所有 Uniform 与字符串均拷贝/打平至帧内线性缓冲区。
2. **基于 Epoch 的延迟资源回收（Deferred Retire）**：当 Widget 销毁或文本变更导致旧的 `TextLayoutHandle` / `EffectId` / `TextureId` 失效时，不立即销毁，而是追加到当前 `FramePacket::retired_resources` 列表中；等渲染 Sink 消费完该快照（或 GPU Fence 完成）后再安全释放。
3. **Mailbox 合并时的回收守恒**：若渲染侧繁忙导致新帧覆盖了尚未渲染的中间帧，Mailbox 覆盖时须将被丢弃中间帧的 `retired_resources` 合并保留至最新帧中，防止资源泄漏。

---

## 6. 字体与文本排版协议（`TextLayout`）

GUI 核心不按单字符 `getGlyph(char32_t)` 设计接口，而是按**“已排版的文本段（TextLayout）”**抽象，彻底隔离字形图集、断行、Kerning、CJK 按需加载、合字、BiDi 与彩色 Emoji 细节：

```cpp
// 核心库仅依赖外部提供的 5 个最小操作（具体形态可为概念/虚接口/函数表）
TextLayoutHandle createLayout(const FontDesc & font, std::string_view utf8, float max_width);
TextMetrics      getLayoutMetrics(TextLayoutHandle handle); // width, height, ascent, line_count
std::size_t      hitTest(TextLayoutHandle handle, float x, float y); // -> UTF-8 byte offset
Rect             getCaretRect(TextLayoutHandle handle, std::size_t utf8_byte_offset);
void             destroyLayout(TextLayoutHandle handle); // 经由延迟回收队列释放
```

- **GUI 核心保留的文本职责**：仅负责纯逻辑文本编辑状态机（UTF-8 光标移动、选区管理、剪贴板交互、Undo/Redo 栈），渲染时只发射 `DrawText { handle, pos, color }`。
- **平滑演进**：初期可用 200~300 行 `stb_truetype` 实现简单适配器跑通全链路；后期替换 DirectWrite / CoreText / FreeType+HarfBuzz 时，GUI 核心代码零修改。
- **保留模式红利**：节点文本与约束宽度未变时，`TextLayoutHandle` 持久复用，零每帧重复排版开销。

---

## 7. 动画双通道与语言无关 Shader 协议

### 7.1 动画快慢双通道（借鉴 Compositor / CoreAnimation）

视觉动画与布局动画按是否影响几何/Hit-test 拆为两条通道，均由外部 Clock / VSync 服务驱动：

```text
                       ┌──(布局/滚动等影响 Hit-test 的动画)────► GUI ──► CommandBuffer ──┐
VSync / Clock Service ─┤                                                                 ├──► Renderer
                       └──(纯视觉/Shader 动画：仅推时间/Uniform，完全绕过 GUI!)───────────┘
```

- **快通道（纯视觉 / Shader 动画）**：Hover 颜色过渡、点击水波纹、流光边框、光标呼吸闪烁、加载 Spinner、毛玻璃动效等。GUI 仅在状态切换那一刻写入 `{ EffectId, start_time, end_time, state_params }` 后即可休眠；后续每一帧由 VSync 直接推进时间参数送入 Renderer/Shader，**UI 树 0 唤醒、0 重排、0 重建命令缓冲**；当所有动效的 `end_time` 到期后自动停掉 VSync 订阅。
- **慢通道（布局/交互联动动画）**：惯性滚动（影响虚拟列表实例化）、手风琴展开、Docking 挤开让位等，由 Clock 服务驱动 GUI 推进一帧再输出至 Renderer。

### 7.2 单 Pass 合批路径 vs 多 Pass ShaderToy 路径

为兼顾工业级合批性能与 ShaderToy 级视觉表现力，Effect 协议显式区分两种执行形态：

| 形态 | 典型用途 | 离屏 Buffer | 渲染成本与策略 |
|---|---|---|---|
| **单 Pass 快路径**（仅 `MainImage`） | 常规控件外观（SDF 圆角/边框/投影）、颜色/透明度/进度过渡、水波纹、Spinner、流光 | **无** | 与普通原语一同 Instanced 合批，零额外 RenderTarget、零 Pass 切换（覆盖 ~85% UI 需求） |
| **多 Pass ShaderToy 路径**（`BufferA..N` + `MainImage` + 可选 `iBackdrop`） | 双 Pass 高斯毛玻璃、Bloom 辉光、流体/粒子背景、帧间反馈拖尾、自定义 ShaderToy 控件 | **按需局部 RT** | Backend 仅在动效实例存活且可见时分配局部离屏缓冲（支持 Ping-Pong 反馈与背景抓取），`end_time` 到期或滚出视口立即回收；CPU 软渲可自动降分辨率或降级 |

### 7.3 `gui_slang_lib -> gui -> Animation -> backend` 协议硬约定

`gui_core` 本身不含任何 Slang 代码或头文件，仅定义语言无关的 Effect 协议，通过 3 条硬约定确保 `gui_slang_lib` 与任意渲染后端严格二进制对齐：

1. **资源定义流与帧绘制流分离**
   - 注册/热重载阶段下发 `EffectProgramDesc`：包含 `format_id`（如 `"slang.ui.v1"`，亦可为 `"wgsl"` / `"builtin_cpp"`）、Pass 拓扑图（声明各 Pass 输入通道依赖、是否需 Ping-Pong、是否需 `iBackdrop`）、Uniform 字节大小与源码/字节码载荷，换取轻量 `EffectId`。
   - 每帧 `CommandBuffer` 仅携带 `{ EffectId, start_time, end_time, uniform_bytes }`，零源码拷贝。
2. **统一的标准 Shader 输入槽位（ABI）**
   - 协议约定所有特效共享固定内置上下文 `UiEffectContext`：`uv`、`rect_size_px`、`time`、`anim_progress`、`dpi_scale` 及打断平滑过渡所需状态参数；
   - 固定纹理通道槽位：`ch0 = iBackdrop`（控件背后已绘画面），`ch1..3 = Buffer A..C`（中间或上一帧输出）。
3. **统一的二进制 Uniform 布局规范**
   - 所有自定义参数块强制 `alignas(16)` 的纯 POD 布局（遵循 `std140` / `ConstantBuffer` 规则，C++ 侧通过 `static_assert` 校验大小与对齐），确保 `gui_slang_lib` 写入的字节流可直接映射到 Vulkan / DX12 / Metal / CPU `-target cpp`，无需后端逐字段反射拆包。

### 7.4 Slang 多后端与 CPU 软光栅协作规范（归属 `gui_slang_lib` 与 Backend）

在 `gui_slang_lib` 侧编写 `.slang` 资产时遵循以下“可移植子集”，即可一套源码同时产出 SPIR-V（Vulkan）、DXIL（DX12）、MSL（Metal）和 C++（CPU 软光栅，`-target cpp` / `host-callable`）：
- **纯求值函数 + 极薄阶段壳**：核心动效写成纯数学函数 `float4 eval_effect(UiEffectContext ctx, EffectParams p)`；GPU 后端包一层 `[shader("fragment")]` 入口，CPU 后端包一层 Compute / C++ 导出函数，由软光栅按脏矩形 2D Tile 多线程循环调用。
- **规避 CPU 目标受限特性**：不使用 `ddx/ddy`、Wave/Subgroup 操作、`GroupMemoryBarrier`、`float16_t` 及依赖硬件 Mipmap 的复杂采样器；如需纹理采样，统一走自定义采样包装或缓冲读取（在自定义 C++ prelude 中提供软采样）。
- **CPU 端混合快路径**：CPU 软光栅对高频常规图元（纯色/圆角矩形、字形 Blit）采用手写 SIMD 快路径，仅对自定义 ShaderToy 特效区域调用 Slang 编译产物。
- **构建期 AOT / 运行期 JIT 双选**：后端可在构建期通过 `slangc` 预编译消除运行时依赖，也可在开发期接入 Slang API / `host-callable` 实现 Shader 热重载。

---

## 8. 工程规模估算与演进路线

### 8.1 纯核心库（`gui_core`）代码量估算（不含渲染后端、字体适配器、`gui_slang_lib` 与测试）

| 模块 | 精简实用版 | 完整生产版 | 核心内容 |
|---|---:|---:|---|
| **协议与不可变命令层** | 2.5k ~ 4.0k | 4.5k ~ 7.0k | `CommandBuffer`、`FramePacket`、脏矩形、Epoch 延迟回收、Effect/`TextLayout`/Input 协议 |
| **保留内核、布局与事件** | 7.5k ~ 12.0k | 14.0k ~ 22.0k | Arena 节点池、样式继承、脏传播、多 Pass 约束布局、Hit-test/冒泡、焦点、动画调度 |
| **控件库 + Docking** | 8.5k ~ 14.0k | 18.0k ~ 29.0k | 15~20 核心控件 vs 完备控件（复杂表格/多行编辑/拖拽）+ 单窗口 Docking（Multi-Viewport 协议再 +2k~3.5k） |
| **文本编辑状态机** | 1.5k ~ 2.5k | 3.0k ~ 4.5k | UTF-8 光标、选区、Undo/Redo（依托 `TextLayout`） |
| **合计（`gui_core`）** | **~2.0 万 ~ 3.3 万行** | **~4.0 万 ~ 6.3 万行** | 零平台与图形依赖，全核心可确定性单测 |

### 8.2 推荐分阶段落地路径

1. **Phase 1 — 最小闭环与协议冻结**：定型 `CommandBuffer`、`FramePacket`、`TextLayout`、`EffectProgramDesc` 协议；实现 Arena 节点树、脏标记、基础流式/盒模型布局与同步拉取循环；用极简 `stb_truetype` + CPU 软渲（或单一 GPU 后端）跑通首帧。
2. **Phase 2 — 布局、核心控件与单窗口 Docking**：完善 Flexbox 约束布局、焦点/事件冒泡、文本编辑状态机、15~20 个核心控件与单窗口 Split/Tab Docking。
3. **Phase 3 — 异步调度与零空转闭环**：接入 `FrameSchedule`（`wants_vsync_frame` + `next_deadline_ns`）、`PlatformIntents` 回流、Mailbox 最新帧覆盖与 `retired_resources` 延迟回收，在独立渲染线程下跑通静态 0% CPU。
4. **Phase 4 — `gui_slang_lib` 与多后端打通**：按协议实现标准 SDF / 动效 Slang 资产库（先单 Pass 合批路径，再补多 Pass `BufferA..N` / `iBackdrop` RenderGraph 路径），打通 Vulkan / DX12 / Metal 与 Slang `-target cpp` 软光栅。
