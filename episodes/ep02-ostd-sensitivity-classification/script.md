# 第 02 集：如何用类型系统管住硬件——OSTD 敏感度分类原则

## 元信息

| 字段 | 内容 |
|---|---|
| **视频标题** | 如何用类型系统管住硬件？拆解 Asterinas OSTD 的敏感度分类原则 |
| **预计时长** | 16 分钟（纯口播约 3,900 字，按 245 字/分钟计算） |
| **核心机制** | 硬件资源敏感度二分原则（`Sensitive` / `Insensitive`）、`IoMem` 幽灵类型与排他分配、`IoPort` 链接段声明式剔除（`.sensitive_io_ports`） |
| **核心论文** | USENIX ATC 2025（*Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*，重点引用 Figure 2、Table 8、KernMiri 章节） |

## 本集讲解思路与结构总览

承接第 01 集留下的核心悬念——“既然所有驱动都写在纯 Safe Rust 中，OSTD 凭什么敢把硬件寄存器交给它们读写，又如何阻止有缺陷的驱动破坏内核内存安全？”本集从底层原理与类型约束出发，完整拆解 **OSTD 面向资源的敏感度分类原则**：

1. **开篇痛点钩子（00:00 - 01:45）**：构造一个反直觉场景——纯 Safe Rust 网卡驱动调用通用安全 MMIO 写入接口，把地址换成 IOMMU 或 APIC 寄存器，就能在零 `unsafe` 下篡改 DMA 映射、破坏内核内存，直接击穿框内核健全性承诺。
2. **朴素方案翻车（01:45 - 04:45）**：厘清 Rust 内核里的三类未定义行为（内存安全 UB、语言不变量 UB、硬件诱发 UB），拆穿三种直觉解法的致命缺陷——全锁进 OSTD（TCB 膨胀）、全放开靠代码审查（健全性失效）、热路径每次查黑名单（高频 I/O 延迟不可接受）。
3. **核心原理与类型机制拆解（04:45 - 13:00）**：
   - 讲解 CPU、内存、I/O 设备三大硬件域的 **Sensitive（暖红）与 Insensitive（冷青）** 二分原则（配 Mermaid 资源分拣流水线图）。
   - 剖析 MMIO 的零成本类型隔离机制：`Sensitive` 的包内私有可见性边界、`IoMem<SecuritySensitivity = Insensitive>` 幽灵类型标记，以及启动期区间保留、获取期排他分配与编译期能力隔离三重防线。
   - 剖析 x86 端口 I/O 的声明式剔除机制：`IoPort<T, A>` 类型封装，以及借助自定义 ELF 链接段 `.sensitive_io_ports` 在启动期自动汇总并永久剔除分散敏感端口的设计思想。
4. **顶会论文数据实证、安全前提与下集预告（13:00 - 16:00）**：结合 USENIX ATC '25 Figure 2 与 Table 8 数据（`IoMem` 与 `Segment` 边界检查开销仅 0.8%–2.4%），交代敏感度分类依赖 IOMMU 硬件隔离与 Typed/Untyped 内存划分的前置条件，引出第 03 集的物理页帧管理与 `MetaSlot` 状态机。

---

## 分段逐字脚本

### [00:00 - 01:45] 开篇痛点钩子：一行纯 Safe Rust 写寄存器，如何击穿整个内核？

**【画面/动效提示】**
- 00:00 深色画布中央出现一个**冷青色** Virtio 网卡驱动大字卡片（标注 `#![deny(unsafe_code)]`），向右发出一道标有 `mmio_write(addr, val)` 的写入光束。
- 00:25 镜头拉向右侧物理地址总线：驱动算错偏移量，光束落进旁边一块**暖红色**危险区块——`IOMMU Root Table Register`。
- 00:50 写入成功瞬间警报爆闪：IOMMU 映射表被篡改，外设发起恶意 DMA 覆写内核只读数据，系统在零 `unsafe` 下发生内存破坏。
- 01:20 画面定格弹出核心追问大字：**允许 Safe Rust 操作硬件时，OSTD 如何在编译期拦住伸向危险寄存器的手？**

**【口播】**
上一集我们看到，Asterinas 的 Virtio 网卡、块设备和串口驱动全部开启了 `#![deny(unsafe_code)]`。有经验的系统程序员立刻会起疑：驱动程序总要读写硬件寄存器，如果 OSTD 提供一个通用的安全封装，比如按物理地址写入 MMIO 寄存器，或者向 x86 的 I/O 端口输出数据，会发生什么？

设想一个纯 Safe Rust 网卡驱动因为偏移量算错，或者包含恶意逻辑，把写入目标换成了 **IOMMU** 根表寄存器、本地 **APIC** 中断控制寄存器，或者往 x86 的 `0xCF8` PCI 配置端口写入畸形数据。只要 OSTD 放行了这次写入，驱动就能在零 `unsafe` 的前提下关闭 DMA 保护、篡改内存映射，借外设把内核里的 Rust 变量改写得面目全非。

一旦这种事能发生，框内核的健全性承诺就彻底破产了。面对计算机里成百上千种 CPU 指令、物理内存页和外设寄存器，OSTD 究竟凭什么划清界限：哪些硬件可以交给冷青色 Safe Rust 驱动，哪些必须锁死在暖红色 OSTD 内部？这就是本集的主角——**OSTD 敏感度分类原则**。

---

### [01:45 - 04:45] 朴素方案翻车：三类内核 UB 与三种走不通的直觉解法

**【画面/动效提示】**
- 01:45 横向展开三张高对比度红色卡片，以大字关键词呈现 Rust 操作系统的三类未定义行为（UB）：
  1. **内存安全 UB**：释放后使用 / 越界访问 / 别名冲突。
  2. **语言不变量 UB**：非法枚举值 / 违背边界要求 / 破坏 `Send/Sync`。
  3. **硬件诱发 UB**：DMA 绕过编译器覆写 / 篡改页表与控制寄存器。
- 02:45 三个试验槽依次演示三种直觉方案翻车：
  - 槽位一（全锁 OSTD）：海量驱动涌入暖红区，TCB 膨胀至 90%，弹出红叉 `TCB 膨胀`。
  - 槽位二（全放开 + 人工审查）：冷青区直连暖红 IOMMU，驱动一出错立即爆红，弹出红叉 `健全性失效`。
  - 槽位三（热路径动态查表）：高速网卡每次读写查询全局黑名单，吞吐指针跌入红区，弹出红叉 `热路径延迟过高`。

**【口播】**
动手设计之前，先厘清 Rust 操作系统里触发**未定义行为（UB）**的三条路径。

第一类是传统的**内存安全 UB**，包括释放后使用、越界访问、多线程数据竞争和可变引用别名冲突。第二类是 **Rust 语言不变量 UB**，比如构造非法布尔值或枚举判别值、解引用未满足内存边界要求的指针，或把禁止跨线程移动的守卫送到另一个 CPU 核心。

真正让操作系统和普通应用拉开鸿沟的，是第三类——**硬件诱发的 UB**。Rust 编译器只看得见程序文本，看不见主板上插着的网卡和磁盘。如果外设在编译器毫不知情时，通过 DMA 往内核正在使用的 Rust 结构体里写进随机字节，或者某条特权指令悄悄改掉页表基址 `CR3`，代码写得再严谨也会瞬间跌入未定义行为。

面对硬件诱发 UB，三种常见直觉解法全都会翻车。

第一种是**一刀切，把所有硬件访问锁进 OSTD**。只要碰 MMIO 和 I/O 端口就写 `unsafe` 放进特权层。结果现代内核里代码量最大的设备驱动全被塞进 OSTD，暖红色可信计算基膨胀回几百万行，框内核退化成 Linux 式的宏内核。

第二种正好相反：**把所有 MMIO 和端口包成 Safe API 放出去，靠人工审查约束驱动**。这违背了 Rust 的健全性底线：一个公开的安全函数，必须保证无论调用者传入什么参数都绝不触发 UB。把安全寄托在“希望驱动作者别手抖”，等于放弃编译器防线。

第三种看起来聪明些：**每次读写寄存器前做运行时黑名单检查**，查一下目标地址是否落入 IOMMU 或 APIC 区间。问题在于检查放错了时机：高速网卡每秒处理数百万次门铃寄存器写入，每次读写都查全局表，延迟根本无法接受；而且缺乏排他所有权约束时，两个驱动依然可能并发踩踏同一块外设寄存器。

---

### [04:45 - 08:30] 核心原理：三大硬件域的敏感度二分法

**【画面/动效提示】**
- 04:45 展示基于 USENIX ATC 2025 Figure 2 的**硬件资源分拣流水线**（Mermaid 图）：上游输入 CPU、物理内存、I/O 设备，经过核心判定节点，暖红色流向 OSTD 独占区，冷青色流向 Safe Rust 内核服务区。

```mermaid
flowchart LR
    subgraph HW["底层硬件资源三大域"]
        CPU["CPU 寄存器与指令"]
        MEM["物理内存页帧"]
        IO["I/O 设备 (MMIO / PIO)"]
    end

    JUDGE{"直接操作是否可能\n引发内存安全或\n内核执行期 UB？"}

    CPU --> JUDGE
    MEM --> JUDGE
    IO --> JUDGE

    JUDGE -->|"是: Sensitive (暖红)"| SENS["锁死在 OSTD 内部\n仅内部特权层可见"]:::tcb
    JUDGE -->|"否: Insensitive (冷青)"| INSENS["封装为排他所有权对象\nSafe Rust 服务直接操作"]:::safe

    SENS --- S1["CPU: CR3 / MSR / IDT / 开关中断\n内存: 内核页表 / Typed Frame\nI/O: IOMMU / APIC / PIC / PCI 根配置"]:::tcb_light
    INSENS --- I1["CPU: 清洗后的 UserContext\n内存: Untyped UFrame 字节流\nI/O: Virtio / UART / 受 IOMMU 保护的外设"]:::safe_light

    classDef tcb fill:#c0392b,stroke:#922b21,color:#ffffff
    classDef safe fill:#0e7490,stroke:#155e75,color:#ffffff
    classDef tcb_light fill:#fadbd8,stroke:#c0392b,color:#641e16
    classDef safe_light fill:#cffafe,stroke:#0e7490,color:#164e63
```

- 06:30 镜头沿流水线放大三条分支，依次高亮 CPU、内存、I/O 三个域的暖红与冷青清单。

**【口播】**
三种朴素方案都走不通，OSTD 提出了一套清晰的方法论——**面向资源的敏感度分类原则**。

判定标准只有一句话：**直接操作这项硬件资源，有没有可能绕过 Rust 编译器，破坏内核的内存安全或执行不变量？** 回答“是”的划为**敏感资源（Sensitive）**，涂暖红，永久锁死在 OSTD 内部；回答“否”的划为**非敏感资源（Insensitive）**，涂冷青，通过排他所有权直接交给 Safe Rust 服务自由读写。

我们顺着流水线看三大硬件域。

第一个域是 **CPU**。控制寄存器 `CR0/CR3/CR4`、系统调用和每核基址相关的 MSR、中断描述符表 `IDT` 以及开关中断指令，改错任意一项都会摧毁内核，全部属于敏感资源。CPU 里也有非敏感部分：运行在 x86 Ring 3 用户态进程的通用寄存器快照。用户态原本就能任意修改自己的 `RAX`、`RBX`，OSTD 只要把标志寄存器里的特权位清洗干净，就能把整个 `UserContext` 安全交给上层读写。

第二个域是**物理内存**。存放内核页表、内核执行帧和强类型 Rust 结构体的物理页帧叫 **Typed 内存**，属于敏感资源，禁止外设或用户态按原始字节任意改写。只承载原始字节流的用户数据页和 DMA 缓冲区叫 **Untyped 内存**，填入任何比特组合都不会破坏 Rust 类型不变量，属于非敏感资源。这套状态机我们第 03 集专门拆解。

第三个域就是今天机制拆解的重点——**I/O 设备的 MMIO 与端口 I/O**。主板外设再多，真正威胁内核全局安全的控制器屈指可数：**IOMMU**、**Local APIC / IOAPIC**、**PIC / PIT**、电源重启端口和底层 PCI 根配置空间。把这一小撮核心基础设施锁进暖红敏感区后，剩下的海量外设——Virtio 网卡、块设备、控制台、串口——在 IOMMU 硬件隔离的保护下，操作它们自身的寄存器已经无法越界污染内核内存，全部归入冷青非敏感区，彻底释放给纯 Safe Rust 驱动！

---

### [08:30 - 13:00] 机制深挖：`IoMem` 幽灵类型与 `.sensitive_io_ports` 链接段

**【画面/动效提示】**
- 08:30 画面中央展示极简概念类型卡片，对比两种零字节标记类型的可见性：
  ```rust
  pub(crate) enum Sensitive {}
  pub enum Insensitive {}
  pub struct IoMem<SecuritySensitivity = Insensitive>
  ```
  右侧暖红铁门挡住冷青驱动访问 `Sensitive`，弹出红色编译拦截印章 `error[E0603]: private`。
- 10:15 动画演示 MMIO 物理地址空间的生命周期切分：
  1. **启动期保留**：`IoMemAllocatorBuilder::reserve` 先挖走暖红 `IOMMU` 与 `APIC` 区间，生成内部独占的 `IoMem<Sensitive>`；
  2. **获取期排他申请**：冷青驱动调用 `IoMem::<Insensitive>::acquire` 申请合法外设区间，碰到红区或已被占用的外设区间立刻拒绝；
  3. **编译期能力隔离**：`VmIo` / `VmIoOnce` 安全读写能力与用户态映射仅对 `IoMem<Insensitive>` 开放。
- 11:30 切换至 x86 端口 I/O 的 ELF 链接段汇聚动画：散落在 PIC、PIT、PCI 配置模块旁的 `reserve_io_port_range!` 声明自动汇入镜像中的 `.sensitive_io_ports` 专属段；启动时 `IO_PORT_ALLOCATOR` 一次性扫描剔除全部敏感端口，此后热路径直接发射单条 `in` / `out` 硬件指令。

**【口播】**
这套分类原则非常干净，接下来的关键问题是：怎么把“敏感与非敏感”的边界真正变成机器强制执行的硬约束，做到编译期拦住越权、启动期划清地盘、热路径几乎零开销？

先看 MMIO 内存映射 I/O。Asterinas 运用了一项零成本的类型编程技巧——**幽灵类型标记**。OSTD 为内存映射设备句柄 `IoMem` 附加了一个代表安全敏感度的类型参数，提供 `Sensitive` 和 `Insensitive` 两个零字节空类型标记。因为它们只通过 `PhantomData` 在编译期起作用，运行时的内存占用严格等于零字节。

真正决定安全边界的，是这两个标记的**可见性设计**。`Insensitive` 对整个内核公开，同时也是 `IoMem` 的默认类型参数；而 `Sensitive` 被严格限制为仅在 OSTD 内部包可见。这意味着，在 OSTD 之外的任何 Safe Rust 驱动与内核服务里，开发者连 `Sensitive` 这个类型名字都写不出来，从语法层面就断绝了伪造敏感设备句柄的可能。

围绕这两个类型标记，OSTD 把 MMIO 的安全校验从高频读写热路径彻底挪走，拆成三道递进防线：

第一道防线在**启动期保留**。系统引导阶段，OSTD 内部的 IOMMU、APIC 等核心基础设施模块会抢先通过内部的 `IoMemAllocatorBuilder::reserve` 机制，把各自控制的敏感物理区间领走，封装成 `IoMem<Sensitive>`，并把这些地址区间从全局可用池里永久抹除。

第二道防线在**获取期排他分配**。等上层纯安全驱动启动后，它们只能通过公开且纯安全的 `IoMem::<Insensitive>::acquire` 申请外设寄存器区间。如果某个有缺陷的驱动试图染指 IOMMU 或 APIC 地址，因为区间早已被启动期挖走，分配器当场拒绝；如果两个驱动同时争抢同一块网卡的寄存器区间，排他所有权分配器同样会拦下第二次申请，顺带消除了多驱动并发踩踏同一硬件的风险。

第三道防线在**编译期能力隔离**。拿到句柄之后能做什么操作，完全由类型参数决定。OSTD 只为 `IoMem<Insensitive>` 赋予公开安全的 `VmIo` 和 `VmIoOnce` 读写能力，也只允许把 `IoMem<Insensitive>` 通过 `CursorMut::map_iomem` 映射给用户态；而 `IoMem<Sensitive>` 的所有读写接口全部锁在 OSTD 内部私有区域。哪怕 OSTD 内部开发者一时疏忽，试图把一块 `IoMem<Sensitive>` 错传给用户态映射接口，Rust 编译器都会当场报错拦下。

再来看 x86 架构特有的 **端口 I/O（PIO）**。OSTD 同样用泛型封装出带数据宽度和读写权限约束的 `IoPort<T, A>`，通过纯安全的 `IoPort::acquire` 排他分发给外设驱动。但 x86 历史上遗留的敏感端口非常琐碎，分散在可编程中断控制器 PIC、定时器 PIT、PCI 根配置空间 `0xCF8` 到 `0xCFF` 以及电源管理等几十个底层模块里。如果靠人工在一处集中维护一份全局黑名单，只要新增一个硬件模块忘了登记，就会留下致命漏网之鱼。

Asterinas 用**声明式宏配合 ELF 自定义链接段**，给出了一个极为优雅的工程解法。每个 OSTD 底层硬件模块只需要在自己的驱动逻辑旁边，用 `sensitive_io_port!` 或 `reserve_io_port_range!` 声明自己占用的敏感端口范围。编译链接时，编译器会把分散在各处的端口区间描述符，自动收集并打包进内核镜像一个名叫 `.sensitive_io_ports` 的专属只读链接段。

系统启动初始化端口分配器 `IO_PORT_ALLOCATOR` 时，只需要顺着链接脚本导出的起止地址把 `.sensitive_io_ports` 段从头扫一遍，就能一次性把所有敏感端口永久剔除出可用池。等到上层安全驱动运行时，申请敏感端口直接失败；成功拿到合法的 `IoPort` 句柄后，热路径上调用读写方法会直接编译成一条干净的 `in` 或 `out` 硬件指令，**完全零黑名单查询**！

---

### [13:00 - 16:00] 顶会论文数据实证、安全前提与下集预告

**【画面/动效提示】**
- 13:00 展示 USENIX ATC 2025 Table 8 核心数据大字卡片：`IoMem` 与 `Segment` 边界检查额外开销仅 **0.8%–2.4%**，`IoPort` 热路径零查表。
- 14:00 三块互锁拼图浮现：拼图 1（点亮）**敏感度分类（本集）**、拼图 2（闪烁）**Typed / Untyped 物理内存（第 03 集）**、拼图 3（待点亮）**IOMMU 硬件隔离（第 05 集）**。
- 15:15 展示 `KernMiri` 动态检测徽标，强调对 `mm` 与 `IoMem` 内部 `unsafe` 代码的全覆盖未定义行为校验。
- 15:35 切至第 03 集预告画面：物理页帧在 `UNUSED`、`Typed`、`Untyped` 之间高速原子流转。

**【口播】**
把权限校验前移到“编译期类型检查、启动期区间剔除、获取期排他分配”这三步后，真实性能代价有多大？看 **USENIX ATC 2025** 论文 Table 8 的微基准数据：OSTD 在 `IoMem` 和内存 `Segment` 上保留的边界检查，额外开销仅仅 **0.8% 到 2.4%**；对于固定端口句柄 `IoPort`，获取后的单次读写几乎零开销。热路径上保持裸金属执行效率，同时拥有编译期加启动期双保险。

不过，讲系统原理必须交代清楚安全前提。我们敢把 Virtio 网卡的 MMIO 划进冷青非敏感区，依赖一个关键前置条件：**网卡发起的 DMA 传输绝不能越界覆写内核敏感内存**。如果主板没开启 IOMMU，或者 DMA 缓冲区没有严格限制在无类型字节页里，即便锁死了 IOMMU 寄存器，有缺陷的驱动依然可以往“非敏感”网卡寄存器填入内核页表的物理地址，借网卡把内核内存写穿。

因此，敏感度分类必须与另外两道防线紧密咬合：一道是第 05 集要深挖的 **IOMMU DMA 与中断重映射**，从硬件总线层面约束外设的访存范围；另一道则是内存域自身的敏感度划分——把物理内存严格切分为 **Typed** 与 **Untyped** 两类页帧。对于 OSTD 内部实现 `IoMem` 和内存管理的那一小撮 `unsafe` 代码，团队也用 **KernMiri** 做了全覆盖未定义行为检测，确保底层地基不留暗伤。

这就自然引出下一集的重头戏：在多核并发、又同时和用户进程、外设 DMA 共享物理内存的场景下，OSTD 如何在零 `unsafe` 的上层代码面前，彻底杜绝释放后使用和 Rust 可变引用别名冲突？下一集我们拆解 **64 字节 `MetaSlot` 原子状态机、`VmReader`/`VmWriter` 安全读写机制，以及拿下 SOSP 2025 最佳论文的 CortenMM**。下集见！

---

## 核心机制与论文核验清单

### 对应实现模块与核心符号核验
- [x] `ostd/src/io/io_mem/mod.rs`：`pub(crate) enum Sensitive {}`、`pub enum Insensitive {}`、`IoMem<SecuritySensitivity = Insensitive>`、`VmIo` / `VmIoOnce` 能力分离。
- [x] `ostd/src/io/io_mem/allocator.rs`：`IoMemAllocatorBuilder::reserve`（`pub(crate)`，启动期保留 IOMMU/APIC 等敏感区间）与 `IoMem::<Insensitive>::acquire`（纯 Safe 排他分配）。
- [x] `ostd/src/io/io_port/mod.rs`、`ostd/src/io/io_port/allocator.rs`：`IoPort<T, A>`、`IoPort::acquire`（纯 Safe）、`sensitive_io_port!` / `reserve_io_port_range!` 声明宏与 `.sensitive_io_ports` 链接段启动期剔除机制。
- [x] `ostd/src/mm/vm_space.rs`（跨集引用核验）：`CursorMut::map_iomem(io_mem: IoMem<Insensitive>)` 仅接受非敏感 `IoMem`。

### 论文数据核验
- [x] **USENIX ATC 2025（Framekernel）**：Figure 2（面向资源的 OSTD 构造蓝图与敏感度分类）、Table 8（`IoMem` 与 `Segment` 边界检查开销 0.8%–2.4%）、KernMiri 对 `mm` 模块 `unsafe` 块 100% 覆盖检测。

---

## 评审关注点

1. **原理表达与类型约束准确性**：核对 `Sensitive` 包内私有可见性、`IoMem<SecuritySensitivity = Insensitive>` 默认泛型参数及能力隔离机制的表述是否准确传达零成本编译期隔离思想。
2. **链接段剔除机制细节**：确认 `.sensitive_io_ports` 专属链接段与 `IO_PORT_ALLOCATOR` 启动期扫描剔除流程表述清晰无偏差。
3. **安全前提衔接**：确认第四幕明确指出外设 MMIO 非敏感的前提是 IOMMU 硬件隔离与 Untyped 内存共同支撑，顺畅衔接第 03 集与第 05 集。
4. **口播与规范核查**：全篇聚焦原理讲解，口播自然流畅无大段原始代码堆砌，严格规避违禁词与禁用字，所有 `Ring 0` / `Ring 3` 均标明 `x86` 架构。
