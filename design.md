# `lcf::gui` 架构设计文档

> **定位**：面向 C++23+ 的分层式、零第三方依赖核心 GUI 架构。  
> **核心理念**：对外提供统一的保留模式 Widget 与动画协议，中间层输出自包含、不可变的只读二进制绘制数据包（`DrawPacket`）；不内置渲染后端、字体库、着色器编译器、定时器和线程，将调度权完全交还给宿主与 `async` 运行时。

---

## 1. 设计目标与边界原则

| 维度 | 核心决策 | 边界说明 |
|---|---|---|
| **编程范式** | 对外统一保留模式（Retained Widget Tree） | 避免维护两套控件/布局/Docking；局部手绘或动态调试通过 `CanvasWidget` 直接向数据包追加原语补充 |
| **驱动模式** | 同步渲染循环 & 异步事件驱动双支持 | GUI 本身非系统服务；同步/异步仅取决于外部 `async` 调度方式，核心代码零改动 |
| **时间模型** | 纯确定性数值计算 | 零内置线程、零定时器、零系统时钟调用；时间完全由外部注入单调时间戳 |
| **渲染解耦** | 只输出二进制数据包协议，不内置渲染后端 | 中间层输出只读内存数据包（`DrawPacket`：定长指令索引表 + 16B 对齐参数池），由 Vulkan / DX12 / Metal / CPU 软光栅各后端自主解析并决定是否走 Instanced / Indirect Draw |
| **字体解耦** | 只提供 `TextLayout` 排版协议，不内置字体库 | 核心无字形光栅化、Atlas 与复杂 Shaping 负担，易于从 `stb_truetype` 平滑升级到 DirectWrite / CoreText / HarfBuzz |
| **动画与 Shader** | 语言无关的 Effect / Pass 协议 | 核心不绑定 Slang；通过协议反转依赖，支持 `gui_slang_lib -> gui -> Animation -> backend` 插件化协作 |

---

## 2. 整体分层与依赖拓扑

### 2.1 四层逻辑架构

```text
Layer 4 : 调度与组装层 (App + async)
          ├── 同步循环：Inline 直连，每帧 feedInput → tick → packet_of(root) → submit
          └── 异步循环：按脏通知 / Timer / VSync 唤醒，Mailbox 投递快照，静止时 0% CPU

Layer 3 : 保留模式接口层 (Widgets + Docking + Animation 描述)
          └── 控件树、Docking 分割与标签容器、声明式动画与 Effect 挂载

Layer 2 : 状态与计算内核 (Core Engine)
          └── Arena 节点池、样式继承、脏标记传播、多 Pass 约束布局、Hit-test & 事件路由、子树数据包缓存

Layer 1 : 纯数据协议层 (Protocol / ABI)
          └── 不可变 DrawPacket / FramePacket（二进制内存布局 ABI）、Effect 协议、TextLayout 协议、Input & PlatformIntents
```

### 2.2 模块编译依赖图（无环 DAG）

核心库 `gui_core` 位于依赖最底端，零外部图形/字体/着色器依赖；着色器资产库与各平台后端均向上/向协议对齐，彼此完全解耦：

```text
                        ┌──────────────────────┐
                        │       gui_core       │  纯 C++23 零依赖：
                        │  Widget / 布局 / 交互 │  Animation 状态 / DrawPacket
                        │   Docking / 全部协议  │  Packet ABI / Effect / TextLayout
                        └──────────▲───────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
┌─────────┴─────────┐    ┌─────────┴─────────┐    ┌─────────┴─────────┐
│   gui_slang_lib   │    │   font_adapters   │    │  render_backends  │
│ 标准 Slang 动效/   │    │ stb_truetype /    │    │ 解析 DrawPacket：  │
│ 主题资产与参数封装 │    │ FreeType / DW /CT │    │ VK/DX12/Metal/CPU │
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
    bool needs_render = false;                      // 本轮是否产生新的 DrawPacket / FramePacket 需要提交 Sink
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
| **同步渲染循环** | 宿主每帧顺序调用 `feedInput` → `tick(now)` → `packet_of(root)` → `submit`；**若未脏且无活跃布局动画，直接 O(1) 返回缓存的只读数据包视图（`PacketView`）** | 游戏引擎、3D 编辑器、实时工具 |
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
- **子树级数据包缓存（局部相对坐标）**：每个 Layer / 容器节点缓存自身的只读二进制数据包（`SubtreePacket`），内部图元采用相对局部坐标，仅由包头记录原点平移 `(origin_x, origin_y)`；滚动或拖拽 Docking 面板时未脏子树**零字节重编码**。整帧提交时可合并重基址为单一 `DrawPacket` 或以 Chunk 视图表透传，同时产出 `dirty_rects` 供 CPU 软光栅跳过未变更像素区域。
- **动态手绘出口**：提供 `CanvasWidget` 允许直接向当前数据包追加原语记录，覆盖实时图表、调试覆盖层等即时绘制需求。

### 4.2 Docking 系统
- **单窗口内 Docking（核心内置）**：
  - 二叉分割树（SplitTree）+ Tab 容器节点 + 拖拽停靠预览层 + 布局树序列化/反序列化。
  - 纯数据与保留节点树无缝融合，跨全平台（Windows / macOS / Linux X11 & Wayland）一致稳定。
- **Multi-Viewports（可选扩展协议）**：
  - 核心仅预留视口生命周期与全局坐标系抽象协议，不强绑定具体平台窗口实现；在 Wayland 等禁止客户端控制绝对坐标的协议下自动降级为单窗口 Docking。

---

## 5. 渲染中间层：二进制绘制数据包协议与后端消费模型

GUI 核心不再将 Widget 的绘制输出抽象为面向对象的“命令列表（Command of Widget）”，而是定性为**纯二进制数据协议的生产者（Packet Producer）**：对外输出一段**自描述、不可变、只读的连续内存（`DrawPacket` / `std::span<const std::byte>`）**，由指令 ID 与对齐参数构成；各后端自行解析并完全自主决定是否组织为 Instanced Draw / Indirect Draw、传统状态合批或 CPU 软光栅。

### 5.1 二进制内存布局（单块内存内双区分离）

为同时兼顾 **CPU 线性直读零拷贝** 与 **现代 GPU 整包 DMA 上传 + Compute Shader 并行解码**，`DrawPacket` 采用**单块连续内存内双区布局**：头部固定目录 + 定长指令索引表（`OpEntry[]`）+ 16 字节对齐的纯 POD 参数池（`PayloadArena`）。

```text
┌───────────────────── 单块只读连续内存 (DrawPacket, 16B 对齐) ─────────────────────┐
│ PacketHeader    (32B) : magic / version / flags / op_count / offsets / origin_xy  │
├───────────────────────────────────────────────────────────────────────────────────┤
│ OpEntry[0..N-1] (16B/条): op_id / flags / payload_offset / payload_size / meta    │
├───────────────────────────────────────────────────────────────────────────────────┤
│ PayloadArena    (16B对齐): 纯 POD 参数块（Rect / Image / Text / Effect / Mesh...）│
└───────────────────────────────────────────────────────────────────────────────────┘
```

```cpp
struct alignas(16) PacketHeader {
    std::uint32_t magic;            // 魔数标识，例如 0x4C434650 ("LCFP")
    std::uint16_t version;          // 协议 ABI 版本号
    std::uint16_t flags;            // 包级标志（如局部坐标模式、包含屏障等）
    std::uint32_t op_count;         // OpEntry 条数 N
    std::uint32_t ops_offset;       // OpEntry[] 起始字节偏移（16B 对齐，默认 32）
    std::uint32_t payload_offset;   // PayloadArena 起始字节偏移（= ops_offset + op_count * 16，天然 16B 对齐）
    std::uint32_t total_byte_size;  // 整个 DrawPacket 总字节数（16B 对齐）
    float         origin_x;         // 局部原点平移 X（子树缓存滚动/拖拽时零重录）
    float         origin_y;         // 局部原点平移 Y
};

struct alignas(16) OpEntry {
    std::uint16_t op_id;            // 指令 ID（Rect / Image / Text / Effect / Clip / Triangles / Custom...）
    std::uint16_t flags;            // 快速标记（eOpaque / eHasShadow / eHasAnim / ePassBarrier）
    std::uint32_t payload_offset;   // 相对 PayloadArena 起始地址的字节偏移（16B 对齐）
    std::uint32_t payload_size;     // 参数区字节长度（不认识的扩展 op_id 可安全跳过）
    std::uint32_t meta;             // 扩展元数据（如 z_layer / widget_tag / 预计算 clip_hint）
};
static_assert(sizeof(PacketHeader) == 32 && sizeof(OpEntry) == 16);
```

- **二进制 ABI 硬约束**：所有内置原语与扩展指令的参数结构均强制满足 `std::is_trivially_copyable_v`、`std::is_standard_layout_v`、`alignas(16)` 且无隐式填充字节（与第 7.3 节 Effect Uniform 的 `std140` 规则完全统一）。
- **子树合包零解析重基址**：每个缓存子树 `SubtreePacket` 均采用同构布局；合并多个子树为整帧 `DrawPacket` 时，只需顺序拷贝 `PayloadArena` 字节，并为拷贝的 `OpEntry::payload_offset` 统一加上 `chunk_payload_base` 即可（也可按 `span<PacketView>` 透传 Chunk 列表给后端）。
- **天然支持前向兼容与工具链**：每个 `OpEntry` 显式携带 `payload_size`，未知扩展指令可安全跳过；数据包本身无裸指针，可直接用于跨线程传递、字节级确定性单测、录制回放或跨进程 IPC。

### 5.2 标准指令集与高层 2D 原语参数

`OpEntry::op_id` 对应高层 2D 语义原语（而非预先三角化的碎顶点），每个参数块均落在 `PayloadArena` 中按 16B 对齐存储：

| `op_id` 指令 | `PayloadArena` 核心 POD 参数 | 对多后端的收益 |
|---|---|---|
| `PushClip` / `PopClip` | 裁剪矩形、可选四角圆角半径 | 保持子树数据包上下文无关；GPU 后端压平为 `ClipBuffer` 走软裁剪，CPU 直接裁切像素迭代边界 |
| `PushOffset` / `PopOffset` | 局部坐标平移 `(dx, dy)`（或由 Chunk `PacketHeader::origin_xy` 承载） | 滚动、拖拽面板时子节点数据包 0 字节重写 |
| `DrawRect` | 边界、四角半径、填充色/渐变、边框、投影 | GPU 用单个 Uber SDF Shader 合批；CPU 走矩形/圆角特化 SIMD 快路径 |
| `DrawImage` | `TextureId`、源 UV、目标矩形、圆角、Tint | 统一图片与离屏纹理绘制，GPU 侧映射为 Bindless 索引 |
| `DrawText` | `TextLayoutHandle`、基线位置、颜色 | 排版与字形展开彻底委托外部适配器，数据包体积极小 |
| `DrawEffect` | 固定头（`EffectId`、矩形、时间区间、`uniform_size`）+ 紧随 `uniform_bytes` | 接入标准或自定义 Shader 动效；多 Pass / `iBackdrop` 动效在 `OpEntry::flags` 标记 `ePassBarrier` |
| `DrawCustom` | 用户自定义 Pass 标识与参数字节（标记 `ePassBarrier`） | 嵌入 3D 场景视口等自定义渲染内容 |
| `DrawTriangles` | 内联顶点/索引切片（兜底路径） | 折线图、自定义矢量路径兜底 |

### 5.3 后端自主消费模型（现代 GPU 单次 Draw / Indirect 与多后端适配）

`gui_core` 不暴露也不绑定任何图形 API 结构（如 `VkDrawIndirectCommand`），同一份只读 `DrawPacket` 在不同后端可走出完全不同的最优执行路径：

| 消费后端 | 推荐解析与执行策略 | 关键机制 |
|---|---|---|
| **现代 GPU（Vulkan / DX12 / Metal）— 主路径** | **Mega-Batch Islands**：常规 UI（~85%~95%）压成 **1 次 `DrawInstanced(6, N)`**（或 GPU 剔除后 `drawCount=1` 的 `DrawIndirect`） | ① **Shader 软裁剪**替代硬件 Scissor（顺带获抗锯齿圆角裁剪，VS 阶段做外接框 Clamp 防空像素）；② **Bindless 纹理**统一索引图片与字体 Atlas；③ **统一 Premultiplied Alpha**（`One / OneMinusSrcAlpha`）；④ **Uber Pipeline** 收拢高频原语与内置单 Pass 动效 |
| **现代 GPU — 极致 GPU-Driven 路径** | **整块 `DrawPacket` 1 次 DMA 上传至 SSBO / ByteAddressBuffer**，由 Compute Shader 并行读取定长 `OpEntry[tid]` | CPU 侧接近 **0 解析开销**；GPU 直接完成视口剔除并生成 `DrawInstanced` / `DrawIndexedIndirect` 参数包 |
| **现代 GPU — 变长网格与持久子树分槽** | **`MultiDrawIndirect`**（`vkCmdDrawIndexedIndirect` / `ExecuteIndirect` + 32-bit Root Constant / Metal ICB） | 适用于 `DrawTriangles`（类 ImGui 变长三角切片）或保留式 GPU 子树槽位：隐藏子树仅将 `instanceCount` 置 0，调整 Z-Order 仅重排轻量命令/索引表 |
| **传统 GPU（OpenGL / WebGL / GLES）** | CPU 侧顺序遍历 `OpEntry[]`，按纹理与 Scissor 状态切批 | 无需 Bindless 或 Compute 支持，零协议改动 |
| **CPU 软光栅** | 直接原地指针读取 `OpEntry[] + PayloadArena`，结合 `dirty_rects` 跑 2D Tile + SIMD | 零序列化转码开销，常规图元走手写快路径 |

> **断批边界说明（Mega-Batch Islands）**：仅当 `OpEntry::flags` 命中 `ePassBarrier`（如需要背景抓取 `iBackdrop` 的毛玻璃、多 Pass ShaderToy 反馈缓冲、`DrawCustom` 3D 视口或超重度独立 PSO 特效）时切分 RenderPass / 批次。无此类特效的常规界面严格为 **1 次 Draw**；含 $k$ 个毛玻璃面板时也仅退化为 **$O(k)$ 次 Pass 切分**，与 Widget 总数彻底解耦。

### 5.4 异步快照安全与延迟资源回收

为保证“UI 逻辑线程更新 Widget 的同时，渲染线程异步消费上一帧 `DrawPacket`”零竞态：
1. **`FramePacket` 必须完全自包含且不可变**：`FramePacket` 封装只读 `DrawPacket`（或 Chunk 视图）、`dirty_rects`、`retired_resources` 与 `PlatformIntents`；严禁携带指向 Widget 内部成员的裸指针或 `std::string_view`，所有参数与 Uniform 均打平写入 `PayloadArena`。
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

- **GUI 核心保留的文本职责**：仅负责纯逻辑文本编辑状态机（UTF-8 光标移动、选区管理、剪贴板交互、Undo/Redo 栈），编码数据包时只写入极简的 `DrawText { handle, pos, color }` POD 参数。
- **平滑演进**：初期可用 200~300 行 `stb_truetype` 实现简单适配器跑通全链路；后期替换 DirectWrite / CoreText / FreeType+HarfBuzz 时，GUI 核心代码零修改。
- **保留模式与 GPU 持久池红利**：节点文本与约束宽度未变时，`TextLayoutHandle` 持久复用，零每帧重复排版开销；现代 GPU 后端还可与 `FontAdapter` 协作，在 `createLayout()` 时即将字形 Quad 持久化驻留 GPU 字形池，每帧解析到 `DrawText` 时直接映射为 Instanced / Indirect 区间，免去 CPU 逐字展开。

---

## 7. 动画双通道与语言无关 Shader 协议

### 7.1 动画快慢双通道（借鉴 Compositor / CoreAnimation）

视觉动画与布局动画按是否影响几何/Hit-test 拆为两条通道，均由外部 Clock / VSync 服务驱动：

```text
                       ┌──(布局/滚动等影响 Hit-test 的动画)────► GUI ──► DrawPacket ──┐
VSync / Clock Service ─┤                                                              ├──► Renderer
                       └──(纯视觉/Shader 动画：仅推时间/Uniform，完全绕过 GUI!)────────┘
```

- **快通道（纯视觉 / Shader 动画）**：Hover 颜色过渡、点击水波纹、流光边框、光标呼吸闪烁、加载 Spinner、毛玻璃动效等。GUI 仅在状态切换那一刻写入 `{ EffectId, start_time, end_time, state_params }` 至数据包后即可休眠；后续每一帧由 VSync 直接向 Renderer 推送全局时间（如 8 字节 Push Constant）重放已有 GPU 缓冲与单次 Draw，**UI 树 0 唤醒、0 重排、0 重建数据包、0 大块缓冲重传**；当所有动效的 `end_time` 到期后自动停掉 VSync 订阅。
- **慢通道（布局/交互联动动画）**：惯性滚动（影响虚拟列表实例化）、手风琴展开、Docking 挤开让位等，由 Clock 服务驱动 GUI 推进一帧再输出至 Renderer。

### 7.2 单 Pass 合批路径 vs 多 Pass ShaderToy 路径

为兼顾工业级合批性能与 ShaderToy 级视觉表现力，Effect 协议显式区分两种执行形态：

| 形态 | 典型用途 | 离屏 Buffer | 渲染成本与策略 |
|---|---|---|---|
| **单 Pass 快路径**（仅 `MainImage`） | 常规控件外观（SDF 圆角/边框/投影）、颜色/透明度/进度过渡、水波纹、Spinner、流光 | **无** | 与普通原语一同合入 Mega-Batch 单次 Draw，零额外 RenderTarget、零 Pass 切换（覆盖 ~85% UI 需求） |
| **多 Pass ShaderToy 路径**（`BufferA..N` + `MainImage` + 可选 `iBackdrop`） | 双 Pass 高斯毛玻璃、Bloom 辉光、流体/粒子背景、帧间反馈拖尾、自定义 ShaderToy 控件 | **按需局部 RT** | 在 `OpEntry::flags` 标记 `ePassBarrier` 切分批次；Backend 仅在动效实例存活且可见时分配局部离屏缓冲（支持 Ping-Pong 反馈与背景抓取），`end_time` 到期或滚出视口立即回收；CPU 软渲可自动降分辨率或降级 |

### 7.3 `gui_slang_lib -> gui -> Animation -> backend` 协议硬约定

`gui_core` 本身不含任何 Slang 代码或头文件，仅定义语言无关的 Effect 协议，通过 3 条硬约定确保 `gui_slang_lib` 与任意渲染后端严格二进制对齐：

1. **资源定义流与帧数据包分离**
   - 注册/热重载阶段下发 `EffectProgramDesc`：包含 `format_id`（如 `"slang.ui.v1"`，亦可为 `"wgsl"` / `"builtin_cpp"`）、Pass 拓扑图（声明各 Pass 输入通道依赖、是否需 Ping-Pong、是否需 `iBackdrop`）、Uniform 字节大小与源码/字节码载荷，换取轻量 `EffectId`。
   - 每帧 `DrawPacket` 仅在 `PayloadArena` 中携带 `{ EffectId, start_time, end_time, uniform_bytes }`，零源码拷贝。
2. **统一的标准 Shader 输入槽位（ABI）**
   - 协议约定所有特效共享固定内置上下文 `UiEffectContext`：`uv`、`rect_size_px`、`time`、`anim_progress`、`dpi_scale` 及打断平滑过渡所需状态参数；
   - 固定纹理通道槽位：`ch0 = iBackdrop`（控件背后已绘画面），`ch1..3 = Buffer A..C`（中间或上一帧输出）。
3. **统一的二进制 Uniform 布局规范**
   - 所有自定义参数块与第 5.1 节 `PayloadArena` 共享同一套二进制约定：强制 `alignas(16)` 纯 POD 布局（遵循 `std140` / `ConstantBuffer` 规则，C++ 侧通过 `static_assert` 校验大小与对齐），确保 `gui_slang_lib` 写入的字节流可直接映射到 Vulkan / DX12 / Metal / CPU `-target cpp`，无需后端逐字段反射拆包。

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
| **协议与不可变数据包层** | 2.5k ~ 4.0k | 4.5k ~ 7.0k | `DrawPacket`（双区二进制布局）、`FramePacket`、子树重基址、脏矩形、Epoch 延迟回收、Effect/`TextLayout`/Input 协议 |
| **保留内核、布局与事件** | 7.5k ~ 12.0k | 14.0k ~ 22.0k | Arena 节点池、样式继承、脏传播、多 Pass 约束布局、Hit-test/冒泡、焦点、动画调度 |
| **控件库 + Docking** | 8.5k ~ 14.0k | 18.0k ~ 29.0k | 15~20 核心控件 vs 完备控件（复杂表格/多行编辑/拖拽）+ 单窗口 Docking（Multi-Viewport 协议再 +2k~3.5k） |
| **文本编辑状态机** | 1.5k ~ 2.5k | 3.0k ~ 4.5k | UTF-8 光标、选区、Undo/Redo（依托 `TextLayout`） |
| **合计（`gui_core`）** | **~2.0 万 ~ 3.3 万行** | **~4.0 万 ~ 6.3 万行** | 零平台与图形依赖，全核心可确定性单测 |

### 8.2 推荐分阶段落地路径

1. **Phase 1 — 最小闭环与协议冻结**：定型 `DrawPacket`（双区二进制 ABI）、`FramePacket`、`TextLayout`、`EffectProgramDesc` 协议；实现 Arena 节点树、脏标记、基础流式/盒模型布局与同步拉取循环；用极简 `stb_truetype` + CPU 软渲（或单一 GPU 后端）跑通首帧。
2. **Phase 2 — 布局、核心控件与单窗口 Docking**：完善 Flexbox 约束布局、焦点/事件冒泡、文本编辑状态机、15~20 个核心控件与单窗口 Split/Tab Docking。
3. **Phase 3 — 异步调度与零空转闭环**：接入 `FrameSchedule`（`wants_vsync_frame` + `next_deadline_ns`）、`PlatformIntents` 回流、Mailbox 最新帧覆盖与 `retired_resources` 延迟回收，在独立渲染线程下跑通静态 0% CPU。
4. **Phase 4 — `gui_slang_lib` 与多后端打通**：按协议实现标准 SDF / 动效 Slang 资产库，落地现代 GPU 的 **Mega-Batch / Indirect Draw（含可选 Compute 并行解码 `DrawPacket`）** 与多 Pass `BufferA..N` / `iBackdrop` RenderGraph 路径，打通 Vulkan / DX12 / Metal 与 Slang `-target cpp` 软光栅。
