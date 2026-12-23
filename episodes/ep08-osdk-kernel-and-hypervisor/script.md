# 第 08 集：实战上手——用 OSDK 与 100 行纯安全 Rust 写内核与 Hypervisor

## 元信息

| 项目 | 内容 |
|---|---|
| 标题 | 实战上手：用 OSDK 与 100 行纯安全 Rust 写内核与 Hypervisor |
| 预计时长 | 16–18 分钟（纯口播约 4,000 字） |
| 核心源码 | `osdk/src/{main.rs, cli.rs, commands/, base_crate/main.rs.template}`、`osdk/deps/{frame-allocator,heap-allocator}/src/lib.rs`、`ostd/src/vm/{mod.rs, gpm_space.rs, guest_mode.rs}`、`book/src/rfcs/0003-hypervisor-support.md` |
| 核心论文 | USENIX ATC '25 *Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*（Figure 4、Figure 7）；Asterinas RFC 0003 |
| 色彩语义 | **暖红** = OSTD / `unsafe` TCB，**冷青** = Safe Rust 内核服务与 Hypervisor VMM，**灰绿** = 用户态 ELF 进程与 Guest 虚拟机 |

## 本集讲解思路与结构总览

前七集拆解了 OSTD 的内部安全机理。本集转向实战开发视角，演示 Asterinas 如何通过 `cargo-osdk` 把裸机内核开发拉回标准 Cargo 工作流，并先后逐行拆解两个纯安全 Rust 实战案例——**100 行 ELF 加载内核**与 **RFC 0003 100 行虚拟化 Hypervisor**，最后结合 USENIX ATC '25 Figure 7 的 TCB 演进曲线验证框内核架构的长期工程可持续性：

| 阶段 | 时间范围 | 核心议题 | 关键机制 / 数据 |
|---|---|---|---|
| 一、痛点钩子 | `00:00 - 01:45` | 用 100 行零 `unsafe` Rust 同时写出 ELF 内核与硬件虚拟化 Hypervisor | `#![deny(unsafe_code)]` 实跑效果 |
| 二、朴素方案翻车 | `01:45 - 04:45` | 传统裸机 OS 脚手架泥潭与传统 KVM 庞大特权攻击面 | 链接脚本、引导协议、VMCS/EPT 内存风险 |
| 三、核心设计与源码拆解 | `04:45 - 14:15` | `cargo-osdk` 包装机制、100 行 ELF 内核、RFC 0003 三大虚拟化原语 | `base_crate` 弱符号、`VmSpace`/`UserMode`、`GuestPhysMemSpace`/`GuestMode::execute`/`GuestReturnReason` |
| 四、论文实测与下集预告 | `14:15 - 17:30` | ATC '25 全景分层与 TCB 演进曲线实证 | Figure 4、Figure 7（Safe 代码激增而 TCB 几乎水平） |

---

## 正文分镜脚本

### [00:00 - 01:45] 开篇痛点钩子：100 行纯安全 Rust 能干什么？

【画面/动效提示】
全屏深色终端与 IDE 分屏。左侧 IDE 顶部醒目高亮冷青色 `#![deny(unsafe_code)]`，代码统计约 100 行；右侧终端敲下 `cargo osdk run`，屏幕刷过编译日志并拉起 QEMU，依次跑出两个画面：第一个终端打印出用户态 ELF 程序输出的 `Hello, world from ring 3!`，随后切换第二个工程再次运行，QEMU 嵌套虚拟化中拉起一台虚拟机，打印出 `Hello from Guest VM!`。

【口播】
只写一百行纯安全 Rust，一行 `unsafe` 不碰，也不碰任何汇编和链接脚本，就能写出一个加载真实 Linux ELF 可执行文件并在 Ring 3 跑出 `Hello, world` 的操作系统内核；再换一百行纯安全 Rust，还能写出一个基于硬件虚拟化的 Type-1 Hypervisor，把一台虚拟机拉起来运行。

按传统系统开发的经验，这听起来近乎天方夜谭。从零写操作系统，光让 x86-64 机器进长模式、建页表、配串口再打包进 QEMU 跑出第一行字符，就得先啃几百行汇编与链接脚本；至于操控 Intel VMX、维护 EPT 页表和处理 VM-Exit 的 Hypervisor，向来是内存越界与虚拟机逃逸漏洞的重灾区。

刚才屏幕里跑出来的两个真实程序，就是基于 Asterinas 的 OSTD 和 OSDK 构建的。这一集我们钻进实战代码，看清 `cargo-osdk` 在幕后完成了哪些工程封装，再逐行拆解这 100 行 ELF 内核和 100 行 Hypervisor。

---

### [01:45 - 04:45] 朴素方案翻车：裸机脚手架泥潭与传统 Hypervisor 的特权风险

【画面/动效提示】
左侧展示传统从零写 Rust OS 的文件树爆炸动画：`boot.S`、`linker.ld`、`x86_64-custom.json`、`grub.cfg`、`Makefile`、手写 `GlobalAlloc`、长达 20 行的 QEMU 启动命令铺满半屏。右侧切到传统宏内核 KVM 架构图，整个虚拟化模块与内核核心全被涂成暖红色，标注“VMCS 读写”“EPT 手动维护”“宿主机内核页误映射风险”。

【口播】
如果没有 OSDK 和框内核抽象，动手写一个最小内核或 Hypervisor 会立刻陷进两重泥潭。

第一重在开发工作流。写普通 Rust 程序只需 `cargo new`、`build`、`run`；一旦进入裸机内核，默认流程立刻失效。你得维护自定义 target JSON 关闭红区与浮点指令，手写链接脚本安排 `.text`、`.cpu_local` 和引导头的内存位置，再自己挑 Multiboot2 或 PVH 引导协议打包成 ISO，最后拼出一长串 QEMU 参数配置 IOMMU、串口和 GDB 端口。哪怕脚手架全搭完，你还得先手写全局页帧分配器和堆分配器，否则连 `Vec` 和 `Box` 都用不了。

第二重在 Hypervisor 的安全边界。Linux 的 KVM 用 C 写在内核特权层，动辄数万行代码，开发者直接操作硬件 VMCS 控制结构、手工维护 EPT 二维页表并把宿主机物理页映射进虚拟机。只要内存管理逻辑里把宿主机正在使用的内核结构体页误映射给 Guest，或者 VM-Exit 回来少恢复了一个控制寄存器，虚拟机里的恶意代码就能直接完成逃逸。

Asterinas 分两步破局：工程上用 `cargo-osdk` 把裸机编译、默认分配器装配、镜像打包与 QEMU 调试收进标准 Cargo 子命令；架构上把硬件虚拟化机制收口进暖红 OSTD，让上层 VMM 同样全量用冷青色安全 Rust 编写。

---

### [04:45 - 07:45] 核心设计一：`cargo-osdk` 工作流与 `base_crate` 自动装配

【画面/动效提示】
中央用 Mermaid 流程图呈现 `cargo osdk` 从用户代码到 QEMU 运行的流水线。镜头放大 `osdk/src/base_crate/main.rs.template`，高亮弱符号默认分配器装配逻辑：未自定义策略时自动连入 `osdk-frame-allocator` 与 `osdk-heap-allocator`，自定义时自动覆盖替换。顶部展示六大子命令图标：`new`、`build`、`run`、`test`、`debug`、`profile`。

【口播】
打开 `osdk/src/cli.rs`，`cargo-osdk` 提供了六个清晰的子命令：`new` 创建内核或内核库工程，`build` 生成可引导内核镜像，`run` 拉起 QEMU 运行，`test` 在虚拟机里跑内核单元测试，`debug` 一键连接 GDB 远程调试，`profile` 负责性能采样与火焰图抓取。

执行 `cargo osdk new --kernel my-os` 后，项目里只有 `Cargo.toml`、`OSDK.toml` 和 `src/lib.rs`。注意用户写的是一个库包 `lib.rs`，最终引导启动的却是一个独立内核镜像，这两者靠 `osdk/src/base_crate/main.rs.template` 衔接起来。

当你运行 `cargo osdk build` 或 `run` 时，OSDK 会在构建目录动态生成一个包装底座工程 `base_crate`，引入用户内核库并生成真正的 `#![no_std] #![no_main]` 启动入口：

```rust
// osdk/src/base_crate/main.rs.template (核心原理精简)
#![no_std]
#![no_main]

extern crate ostd;
extern crate my_os; // 引入用户编写的纯 Safe 内核库

// 通过弱符号默认装配纯安全策略实现
extern crate osdk_frame_allocator;
extern crate osdk_heap_allocator;
```

这一步正好呼应上一集讲的策略注入。OSTD 本身不内置具体分配算法，但新手写个 100 行实验内核也没必要从零手搓 Buddy 和 Slab。于是 OSDK 在 `osdk/deps/` 下内置了两个同样标着 `#![deny(unsafe_code)]` 的默认分配器，在 `base_crate` 中通过链接器弱符号自动装配。入门项目开箱就能用 `Vec` 和 `Box`；等到像 Asterinas 主内核这样需要定制算法时，只需在自己代码里声明 `#[global_frame_allocator]` 或 `#[global_heap_allocator]`，强符号就会自动覆盖默认策略。

```mermaid
flowchart LR
    A["用户纯 Safe 内核库<br/>src/lib.rs + OSDK.toml"] --> B["cargo osdk build / run"]
    B --> C["动态生成 base_crate<br/>装配默认安全分配器"]
    C --> D["链接 OSTD 暖红层<br/>与引导协议头"]
    D --> E["生成可引导内核镜像<br/>(Multiboot2 / Linux / PVH)"]
    E --> F["QEMU 运行 / 单元测试<br/>GDB 调试 / 性能采样"]
```

配合 `OSDK.toml` 声明引导协议、内存大小和磁盘镜像，一条 `cargo osdk run` 就能直接跑进虚拟机。更实用的是 `cargo osdk test`，你只需给内核函数加上 `#[ktest]` 标注，OSDK 就会把测试集打包进镜像、拉起 QEMU 自动执行全部用例，并通过虚拟退出设备把成败状态码精准回传给宿主机终端和持续集成流水线。

---

### [07:45 - 10:45] 核心设计二：100 行纯安全 Rust ELF 内核逐行拆解

【画面/动效提示】
左码右图双栏联动。左侧深色 IDE 逐段高亮 100 行纯安全 ELF 内核代码，顶部醒目保留 `#![deny(unsafe_code)]`。右侧同步亮起地址空间与特权切换动效：内核入口创建 `VmSpace`（冷青）→ 分配 Untyped `USegment` 拷贝 ELF 段并映射（暖红校验边界）→ 构造 `UserContext` 与 `UserMode` → 切入灰绿色 Ring 3 执行用户指令 → 触发 `SYS_write` 返回 Ring 0，`vm_space.reader` 安全读取字节流打印到串口。

【口播】
现在拆解第一个 100 行实战案例：加载并运行静态链接 Linux ELF 程序的极简内核。

打开 `src/lib.rs`，首行写上 `#![deny(unsafe_code)]`，再用 `#[ostd::main]` 标出主入口。OSTD 完成多核引导、内存探测与 IOMMU 初始化后，就会把控制权交给这里。

第一步，创建独立的用户态地址空间 `VmSpace`，解析内嵌的 ELF 可加载段，逐段向 OSTD 申请 Untyped 物理页段 `USegment` 并拷贝代码与数据：

```rust
#![deny(unsafe_code)]
use ostd::mm::{FrameAllocOptions, VmSpace, PageProperty, CachePolicy};
use ostd::user::{UserContext, UserMode, ReturnReason};

#[ostd::main]
fn kernel_main() {
    let vm_space = Arc::new(VmSpace::new());
    let elf_bytes: &[u8] = include_bytes!("../hello_elf");

    for seg in parse_load_segments(elf_bytes) {
        let frames = FrameAllocOptions::new()
            .alloc_segment(seg.page_count())
            .unwrap();
        frames.writer().write_bytes(seg.data()).unwrap();

        let prop = PageProperty::new_user(seg.flags(), CachePolicy::Writeback);
        let mut cursor = vm_space.cursor_mut(&seg.vaddr_range()).unwrap();
        for frame in frames {
            cursor.map(frame.into(), prop);
        }
    }
```

注意看安全不变量的无缝衔接：`frames` 是 Untyped `USegment`，因此允许 `frames.writer()` 按字节写入；`cursor.map` 的参数类型强制要求 `UFrame`，编译期就封死了把内核 Typed 页误映射给用户态的可能。

第二步，分配用户态调用帧空间（user stack）映射到高地址，初始化 `UserContext` 设好入口指令指针与帧指针，激活 `vm_space` 后构造 `UserMode` 进入系统调用分发循环：

```rust
    let mut user_ctx = UserContext::default();
    user_ctx.set_instruction_pointer(entry_point);
    user_ctx.set_stack_pointer(user_stack_top);

    vm_space.activate();
    let mut user_mode = UserMode::new(user_ctx);

    loop {
        match user_mode.execute(|| false) {
            ReturnReason::UserSyscall => {
                let ctx = user_mode.context_mut();
                match ctx.syscall_num() {
                    1 /* SYS_write */ => {
                        let mut buf = vec![0u8; ctx.syscall_arg2()];
                        let mut reader = vm_space.reader(ctx.syscall_arg1(), buf.len()).unwrap();
                        reader.read_fallible(&mut buf.as_mut_slice().into()).unwrap();
                        ostd::early_print!("{}", core::str::from_utf8(&buf).unwrap());
                        ctx.set_syscall_ret(buf.len());
                    }
                    60 /* SYS_exit */ => break,
                    _ => panic!("unsupported syscall"),
                }
            }
            ReturnReason::UserException => panic!("user exception"),
            ReturnReason::KernelEvent => {}
        }
    }
}
```

处理 `SYS_write` 时，我们用 `vm_space.reader` 的 `read_fallible` 安全拷贝用户缓冲区，缺页异常表捕获、Ring 0 与 Ring 3 切换时关中断执行 `swapgs` 与 `sysretq` 全由暖红 OSTD 在底层兜底。敲下 `cargo osdk run`，QEMU 串口立刻打印出 `Hello, world!`，整份内核约百行代码，零 `unsafe`。

---

### [10:45 - 14:15] 核心设计三：RFC 0003——100 行纯安全 Rust Hypervisor

【画面/动效提示】
画面从“Ring 0 / Ring 3 用户态隔离”平滑形变为“VMX Root / VMX Non-Root 硬件虚拟化隔离”对比图。暖红层展示 `ostd/src/vm/`，高亮三个核心类型卡片：`GuestPhysMemSpace`（映射 EPT/NPT）、`GuestMode::execute`（执行 `VMLAUNCH/VMRESUME`）、`GuestReturnReason`（`VmExit` / `KernelEvent`）。左侧切出 100 行 Hypervisor 代码，右侧同步演示虚拟机执行 `OUT` 串口指令触发 `VmExit`、被冷青 VMM 安全捕获并输出字符的全过程。

【口播】
再看更具冲击力的第二个案例：Asterinas 在 **RFC 0003（`book/src/rfcs/0003-hypervisor-support.md`）** 和 `ostd/src/vm/` 中给出的纯安全 Rust Hypervisor 架构。

从硬件抽象视角看，运行用户态进程与运行一台虚拟机 Guest 的安全模型高度对称：都需要一份独立页表隔离内存，都需要一种安全的硬件切换机制在特权级间往返，也都需要把主动退出与宿主机物理中断清晰区分。

于是 OSTD 把 VMCS 控制结构操作、EPT/NPT 二维页表维护与 `VMLAUNCH`/`VMRESUME` 汇编切换全收口进暖红层的 `ostd/src/vm/`，只向上层冷青空间暴露三个纯安全原语：

第一个原语是 **`GuestPhysMemSpace`**（`ostd/src/vm/gpm_space.rs`），它是用户态 `VmSpace` 在虚拟化里的孪生兄弟。映射虚拟机物理内存时同样强制要求传入 Untyped `UFrame` 或 `USegment`，直接复用 OSTD 的物理内存类型防线，彻底杜绝冷青 VMM 把宿主机内核数据页误映射进虚拟机 EPT 页表。

第二个原语是 **`GuestMode::execute<H: GuestModeHooks>`**（`ostd/src/vm/guest_mode.rs`），它管理 `GuestContext` vCPU 寄存器状态，负责安全切入 VMX 非根模式，并在退出时完整保存 vCPU 现场、恢复宿主机上下文。泛型参数 `GuestModeHooks` 允许冷青层 VMM 在切入前与退出后挂载轻量级安全钩子，比如统计虚拟时钟周期或按需刷新中断注入状态，全程无需触碰任何底层 VMCS 寄存器编号。

第三个原语是 **`GuestReturnReason`**，清晰区分两个返回分支：`VmExit` 代表虚拟机执行了 I/O 端口读写、CPUID 或触发 EPT 缺页，交给冷青 VMM 模拟处理；`KernelEvent` 代表宿主机收到物理时钟或外设中断，先交回宿主机内核处理。

```mermaid
sequenceDiagram
    participant VMM as "冷青层：纯 Safe Hypervisor VMM"
    participant OSTD as "暖红层：OSTD (ostd/src/vm)"
    participant Guest as "灰绿层：Guest VM (VMX Non-Root)"

    VMM->>OSTD: "GuestPhysMemSpace::map(gpa, UFrame)"
    Note over OSTD: "校验 UFrame 并写入硬件 EPT 页表"
    VMM->>OSTD: "guest_mode.execute(&mut hooks)"
    OSTD->>Guest: "VMLAUNCH / VMRESUME 切入非根模式"
    Guest-->>OSTD: "执行 OUT 串口指令 / HLT 触发 VM-Exit"
    OSTD-->>VMM: "返回 GuestReturnReason::VmExit"
    VMM->>VMM: "纯 Safe 模拟串口输出或终止循环"
```

把这三个原语拼在一起，一个 Type-1 Hypervisor 的核心主循环精炼得惊人：

```rust
#![deny(unsafe_code)]
use ostd::vm::{GuestPhysMemSpace, GuestMode, GuestReturnReason, VmExitInfo};

#[ostd::main]
fn hypervisor_main() {
    let gpm = GuestPhysMemSpace::new().unwrap();
    let guest_mem = FrameAllocOptions::new().alloc_segment(16).unwrap();
    guest_mem.writer().write_bytes(GUEST_CODE).unwrap();
    gpm.map(0x0, guest_mem).unwrap();

    let mut guest_mode = GuestMode::new(gpm, initial_vcpu_state());
    loop {
        match guest_mode.execute(&mut DefaultHooks) {
            GuestReturnReason::VmExit(VmExitInfo::IoOut { port: 0x3f8, data }) => {
                ostd::early_print!("{}", data as char);
            }
            GuestReturnReason::VmExit(VmExitInfo::Hlt) => break,
            GuestReturnReason::KernelEvent => continue,
            other => panic!("unexpected vm exit: {:?}", other),
        }
    }
}
```

没有汇编，没有裸指针，没有手写 VMCS 字段编码。虚拟机内存配置、设备模拟和 vCPU 调度全在冷青安全区运行，硬件隔离底线全由暖红 `ostd/src/vm` 守住。同一套 OSTD 底座，既能撑起通用操作系统内核，也能直接撑起高安全性的 Hypervisor。

---

### [14:15 - 17:30] 顶会论文实证：ATC '25 TCB 演进曲线与下集预告

【画面/动效提示】
画面切出两张可视化图表。左侧呈现 USENIX ATC '25 Figure 4 的 Asterinas / OSTD / OSDK 全景分层图。右侧切换为基于 ATC '25 Figure 7 的双曲线演进图：横轴是工程演进时间线，冷青色曲线（总代码量含 Safe Rust 内核服务）陡峭攀升至 75,285 行，暖红色曲线（OSTD TCB 体积）几乎贴着底部走成一条平缓直线，稳定在 10,571 行（14.0%）。

【口播】
看到这里，你可能会追问一个关键问题：写 100 行小内核或极简 Hypervisor 时，暖红 OSTD 确实很小；可随着系统不断往里加文件系统、网络协议体系、几百个 Linux 系统调用和虚拟化能力，OSTD 的 TCB 会不会跟着失控膨胀？

最有说服力的答案来自工程演进的真实历史数据。USENIX ATC 2025 论文中，Figure 4 展示了 Asterinas、OSTD 与 OSDK 的完整分层架构，而 **Figure 7** 记录了 Asterinas 长期迭代的代码规模曲线：

```mermaid
xychart-beta
    title "Asterinas 代码规模演进趋势（示意 ATC '25 Figure 7）"
    x-axis ["v0.1", "v0.3", "v0.5", "v0.7", "v0.9", "ATC '25"]
    y-axis "代码行数 (kLoC)" 0 --> 80
    line "总代码量 (含冷青 Safe 服务)" [12, 24, 38, 52, 65, 75.3]
    line "暖红 OSTD TCB 体积" [6.5, 8.2, 9.1, 9.8, 10.3, 10.6]
```

随着系统一路演进到支持完整 Virtio 驱动、Ext2 文件系统、TCP/IP 网络和数百个系统调用，总代码量飙升至 **75,285 行**；然而暖红 OSTD 代码量增长极其平缓，最终稳定在 **10,571 行**，仅占 **14.0%**。对比论文 Table 9 中的同类 Rust 操作系统：RedLeaf 的 TCB 占比高达 66.1%，Theseus 为 62.4%，嵌入式微内核 Tock 也有 43.8%。每新增一项服务或驱动，绝大部分代码都沉淀在冷青安全层，暖红层只补齐极小粒度的硬件抽象，这正是框内核在工程演进上的核心优势。

有了 `cargo-osdk` 与几乎不膨胀的 OSTD 底座，从 100 行内核跨向完整兼容 Linux 生态、支持 240 多个系统调用、跑起 systemd 和 Podman 甚至自举编译 Asterinas NixOS，中间还要跨过哪些难关？SCML 系统调用匹配语言与 ICSE 2026 的 RusyFuzz 模糊测试怎么帮内核排雷？下一集，我们继续拆解。

---

## 参考源码与论文核验清单

| 核验项 | 源码路径 / 论文出处 | 核验要点 |
|---|---|---|
| `cargo-osdk` CLI 与子命令 | `osdk/src/{main.rs, cli.rs, commands/}` | `new`、`build`、`run`、`test`、`debug`、`profile` 六大子命令工作流 |
| 底座包与默认安全分配器装配 | `osdk/src/base_crate/main.rs.template`、`osdk/deps/{frame-allocator,heap-allocator}/src/lib.rs` | 动态包装用户内核库，通过弱符号默认装配纯安全页帧与堆分配器 |
| ELF 加载与用户态交互原语 | `ostd/src/mm/vm_space.rs`、`ostd/src/user.rs` | `VmSpace`、`CursorMut::map(UFrame)`、`UserContext`、`UserMode::execute`、`ReturnReason` |
| Hypervisor 三大安全原语 | `ostd/src/vm/{mod.rs, gpm_space.rs, guest_mode.rs}`、`book/src/rfcs/0003-hypervisor-support.md` | `GuestPhysMemSpace`（EPT/NPT 映射 `UFrame`）、`GuestMode::execute<H: GuestModeHooks>`、`GuestReturnReason::{VmExit, KernelEvent}` |
| 全景分层与 TCB 演进数据 | USENIX ATC '25 Figure 4、Figure 7、Table 9 | 总代码 75,285 LoC，TCB 10,571 LoC（14.0%）；对比 RedLeaf 66.1%、Theseus 62.4%、Tock 43.8% |

## PR Review 关注点

1. **`base_crate` 弱符号机制表述**：确认准确说明用户工程为 `lib.rs`，OSDK 在构建期生成 `base_crate` 并默认装配 `osdk-frame-allocator` 与 `osdk-heap-allocator`，同时支持强符号覆盖。
2. **Hypervisor 原语符号核对**：确认 `GuestPhysMemSpace`、`GuestMode::execute<H: GuestModeHooks>`、`GuestReturnReason::{VmExit, KernelEvent}` 与 `ostd/src/vm/` 及 RFC 0003 保持一致。
3. **ATC '25 Figure 7 图表说明**：确认 `xychart-beta` 曲线标注为示意演进趋势，且最终实测数字（75,285 LoC / 10,571 LoC / 14.0%）与论文一致。
4. **视觉与术语规范**：确认全篇遵循暖红/冷青/灰绿三色语义，图解采用 Mermaid，无禁用术语与违禁字符。
