# 第 09 集：无缝兼容 Linux 生态——240+ 系统调用、SCML 与 NixOS 自举

## 元信息

| 字段 | 内容 |
|---|---|
| 标题 | 无缝兼容 Linux 生态：240+ 系统调用、SCML 与 NixOS 自举 |
| 预计时长 | 17–19 分钟 |
| 核心机制 | 零 `unsafe` 多架构系统调用分发与 `VmReader`/`VmWriter` 可失败拷贝；SCML 系统调用匹配语言与 `sctrace` 缺口扫描；Asterinas NixOS 声明式发行版构建与自举编译；ICSE '26 RusyFuzz MIR 反向切片模糊测试 |
| 核心论文 | USENIX ATC '25 *Asterinas*（Table 7 & Figure 5）；IEEE/ACM ICSE '26 *RusyFuzz: Unhandled Exception Guided Fuzzing for Rust OS Kernel* |

## 本集讲解思路与结构总览

本集聚焦“全新架构的 Rust 框内核如何承载真实 Linux 生态”这一核心工程命题，按四段式推进：
1. **开篇痛点钩子（00:00 - 01:45）**：从新内核跑通 `Hello World` 后直接运行 `nginx`、`podman`、`rustc` 瞬间报错的现实困境切入，引出二进制 ABI 兼容深度、零 `unsafe` 边界守卫与 Panic 拒绝服务防御三重挑战。
2. **朴素方案翻车（01:45 - 04:45）**：拆解三个常见架构误区——在系统调用层混写裸指针导致 TCB 失控、仅靠统计“支持了多少个系统调用号”掩盖标志位组合缺失、以及误以为内存安全就能免疫恶意参数触发的内核 Panic。
3. **核心原理解析（04:45 - 14:15）**：依次剖析多架构统一分发链路与 `VmReader`/`VmWriter` 异常表保护拷贝机制；SCML 匹配语言、`sctrace` 自动化兼容扫描与持续集成校验体系；Asterinas NixOS 声明式发行版构建与自举编译的压力验证逻辑。
4. **顶会论文实证与下集预告（14:15 - 18:00）**：结合 ATC '25 真实基准数据与 ICSE '26 **RusyFuzz**（MIR 断言反向切片引导模糊测试、70 个确认真实缺陷、漏洞数超 Trinity 2×、覆盖率 +14.4%）验证系统调用层的性能与健壮性，顺势引入第 10 集机密计算与云原生战场。

---

## 分段逐字脚本

### [00:00 - 01:45] 开篇痛点钩子：跑通 Hello World 之后，真实世界为什么立刻崩溃？

**【画面/动效提示】**
深色终端画面开场，灰绿色文字滚动输出 `Hello, world from Asterinas!`，随后画面一分为三，依次把 `nginx`、`podman`、`rustc` 三个真实 Linux ELF 二进制图标拖进内核。瞬间三个灰绿色终端窗口同时爆红：`ENOSYS`、`EINVAL`、`kernel panicked at attempt to subtract with overflow`。画面拉远，左侧是暖红色小块 OSTD（约 1 万行），右侧是冷青色庞大内核服务层（`#![deny(unsafe_code)]`），上方压着整个 Linux 用户态生态。

**【口播】**
写一个能打印 `Hello, world` 的操作系统，只需要几个周末。真正让绝大多数新内核项目停在论文原型阶段的，是下一步：把你在 Linux 上编译好的 `nginx`、`podman`，甚至 `rustc` 编译器原封不动地放进去跑。

只要你试过一次，就会立刻撞上三堵硬墙。

第一堵墙是二进制兼容的深度。Linux 经过三十多年演化，暴露了三百多个系统调用，每个系统调用背后还藏着几十种标志位组合、特殊文件语义和隐式边界行为。哪怕差一个标志位，现代程序在启动前十毫秒就会直接报错退出。

第二堵墙是安全边界的守卫。在 Asterinas 的框内核架构里，整个内核服务层强制开启 `#![deny(unsafe_code)]`。这意味着两百四十多个系统调用处理逻辑、文件系统、网络协议体系，全都不允许写一行 `unsafe` 代码。没有裸指针，内核怎么高效拷贝用户态发来的结构体、路径字符串和缓冲区？

第三堵墙最容易被忽略。很多人觉得，用安全 Rust 写内核，缓冲区溢出和释放后使用都已经消失了，系统调用层应该高枕无忧。实际情况远比想象严峻：恶意用户态程序传进来一个畸形参数，哪怕无法破坏内存，只要触发内核里一次未处理的 `unwrap()` 或者整数溢出，整台机器就会直接 Panic 崩溃。

这一集，我们从底层原理与工程体系出发，剖析 Asterinas 如何用零 `unsafe` 分发体系撑起 240 多个 Linux 系统调用，如何设计一门专门的匹配语言量化兼容缺口，如何在自己身上完成整套 NixOS 的自举编译与嵌套启动，最后再剖析 ICSE 2026 的 RusyFuzz 论文如何专治 Rust 内核的 Panic 顽疾。

---

### [01:45 - 04:45] 朴素方案翻车：三个让兼容层彻底失控的经典误区

**【画面/动效提示】**
屏幕切为三格演进卡片，逐个演示朴素方案的翻车过程：
- 左格：暖红色 `unsafe` 污染从底层沿着 `sys_read`/`sys_ioctl` 一路向上蔓延，染红整个冷青色内核服务区。
- 中格：一张写着“240+ syscalls ✅”的绿勾表格突然被 `strace` 红色瀑布流冲垮，高亮标出 `openat(..., O_TMPFILE)` 与 `clone3(CLONE_INTO_CGROUP)` 报错。
- 右格：灰绿色用户态发送 `len = usize::MAX`，进入冷青色内核后在 `buf.len() + offset` 处炸出 `panic!` 闪电图标，整个虚拟机瞬间停机。

**【口播】**
在剖析 Asterinas 的正式架构之前，我们先看看如果用最直觉的办法去实现 Linux 兼容层，会在哪三个环节连环翻车。

第一个翻车点，出现在用户态参数解析。在传统 Linux 宏内核里，C 语言系统调用处理函数拿到用户态传来的地址，直接强转成结构体指针，再用 `copy_from_user` 拷贝。如果在 Rust 内核里图省事，在每个系统调用模块里都写一个 `unsafe` 块去解引用用户指针，或者手动操作页表，灾难马上就会发生。两百四十多个系统调用动辄上万行逻辑，一旦允许它们引入 `unsafe`，框内核辛辛苦苦缩小的信任基就会瞬间膨胀回宏内核的体量，任何一处指针算术失误都能直接击穿整个内核。

第二个翻车点，出现在兼容性度量方式上。很多操作系统项目宣传自己“支持了 200 个系统调用”，做法是在文档里列一张大表，标注 `openat` 支持、`mmap` 支持、`clone` 支持。等真正拿一个复杂应用来运行，程序一启动就会异常退出。抓取 `strace` 日志一看，足足有五万行。原来 `openat` 确实实现了，但程序传入了 `O_PATH | O_NOFOLLOW`；`mmap` 也实现了，但程序请求了 `MAP_FIXED_NOREPLACE`。靠人工在几万行调用记录里逐条肉眼比对内核实现，效率极低，而且随着新特性不断合入，手工维护的勾选表很快就会和真实行为脱节。

第三个翻车点，藏在 Rust 语言自身的安全机制里。在 C 语言里，数组越界或者整数下溢往往表现为静默内存破坏；在 Rust 里，编译器和标准库把这些越界行为转化成了显式的运行时检查，一旦失败就会立刻触发 `panic!`。在用户态程序里，崩溃退出能防止数据被继续破坏；可在操作系统内核里，只要一个普通用户进程构造出特殊参数，让某条系统调用路径踩中 `unwrap()`、切片越界或者减法下溢，就能瞬间让整台宿主内核停机。这是一种杀伤力极大的本地拒绝服务漏洞。

这三个问题合在一起，决定了 Linux 兼容层必须同时做到三件事：分发与跨空间拷贝全程零 `unsafe`、兼容覆盖范围可机器校验、以及把隐藏在深处的运行时 Panic 路径提前挖干净。

---

### [04:45 - 08:15] 核心原理解析（一）：240+ Linux 系统调用的零 `unsafe` 分发与边界守卫

**【画面/动效提示】**
中央展开 Mermaid 数据流架构图：灰绿色 x86 Ring 3 发出 `syscall` 指令 → 暖红色 OSTD `UserMode` 捕获寄存器并打包为 `UserContext` → 跨越安全边界进入冷青色 `handle_syscall`（`#![deny(unsafe_code)]`）→ 多架构映射层 `arch::syscall_dispatch` 路由到 240+ 纯安全处理逻辑 → 调用暖红色 OSTD `VmReader`/`VmWriter` 执行 `read_fallible` / `write_fallible`；当用户态传入非法地址 `0xdeadbeef` 时，暖红色异常表拦截缺页，安全返回 `Err(Errno::EFAULT)`。右上角浮现极简语义卡片：`Ok(ret)` 写回正常返回值、`Err(err)` 统一转为负错误码。

```mermaid
flowchart LR
    U["用户态进程 (灰绿 x86 Ring 3)<br/>syscall 指令 + 寄存器参数"] --> OSTD["OSTD UserMode (暖红)<br/>捕获寄存器 -> UserContext"]
    OSTD --> HS["handle_syscall (冷青)<br/>#![deny(unsafe_code)]"]
    HS --> DISP["arch::syscall_dispatch (冷青)<br/>抹平多架构差异，分发 240+ 逻辑"]
    DISP --> HANDLER["纯安全 sys_* 业务层 (冷青)<br/>参数校验与子系统调度"]
    HANDLER --> VMR["OSTD VmReader/VmWriter (暖红)<br/>read_fallible / write_fallible"]
    VMR -- "合法用户地址" --> OK["返回 SyscallReturn"]
    VMR -- "非法地址触发缺页" --> EXTBL["异常表捕获 -> Err(EFAULT)"]
```

**【口播】**
先看第一重难关：Asterinas 如何在完全禁用 `unsafe` 的前提下，把 240 多个系统调用跑得又稳又快。

在第四集我们剖析过特权级切换原理：用户态进程在 x86 架构的 Ring 3 执行 `syscall` 指令后，CPU 会先落进暖红色 OSTD 的底层入口，把全部现场寄存器安全保存进 `UserContext` 结构体，再由 `UserMode` 把控制权交还给冷青色内核服务层，并明确标出返回原因是 `ReturnReason::UserSyscall`。

从这一刻起，请求进入纯安全系统调用总入口 `handle_syscall`。因为整个内核服务层强制开启 `#![deny(unsafe_code)]`，编译器在静态检查阶段就会拦下任何试图引入裸指针或 `unsafe` 的操作。

总入口按当前处理器架构的 ABI 约定，从 `UserContext` 中提取系统调用号和六个通用寄存器参数，随后送入架构分发层 `arch::syscall_dispatch`。为什么要专门独立出一层架构路由？因为 Linux 在 x86-64、RISC-V 和 LoongArch 三种架构上，系统调用编号体系各不相同，历史遗留接口也存在差异——比如 x86-64 保留了传统的 `open` 和 `fork`，而较新的 RISC-V 架构只提供更通用的 `openat` 和 `clone`。通过分发层把不同架构的编号与参数形态归一之后，两百四十多个系统调用背后的核心业务逻辑就能彻底复用同一套纯安全 Rust 实现。

那进入具体业务后，比如执行 `sys_write` 或 `sys_openat`，用户态传过来的终究是一个裸虚拟地址整数，纯安全 Rust 怎么把它变成内核可安全读取的数据？

关键依然在暖红 OSTD 暴露的 `VmSpace` 以及带可失败语义的 `VmReader`、`VmWriter` 原语。系统调用逻辑先从当前进程上下文获取用户态地址空间，构造一个带 `Fallible` 标记的读取器，再按场景调用 `read_val` 读取定长 C 结构体，或者调用 `read_cstring` 读取以零字节结尾的路径字符串。哪怕恶意程序故意传入一段没有结束符的超长内存，`read_cstring` 也会在触及 `PATH_MAX` 上限时立刻中止，防止内核陷入无限扫描。

整条链路上最核心的安全兜底在异常恢复机制。如果恶意进程故意传入指向未映射区域的野地址，甚至伪造一个指向内核空间的非法地址，底层 `VmReader` 会先执行用户空间地址范围校验，再运行受异常表条目保护的内存拷贝指令。一旦触发硬件缺页，OSTD 的缺页异常处理路径会检索异常表，直接将控制流切回错误分支，向上层纯安全逻辑返回 `Err(Errno::EFAULT)`。

随后总入口统一把错误码取负写回用户态返回值寄存器，把正常结果原样写回。整条链路走完，两百四十多个系统调用完全无需操心页表锁、汇编异常表或指针算术，在零 `unsafe` 约束下完整守住了 Linux ABI 语义与内存隔离边界。

---

### [08:15 - 11:30] 核心原理解析（二）：SCML 匹配语言与 `sctrace` 自动化兼容度量

**【画面/动效提示】**
屏幕左侧展示 SCML 规则体系覆盖的 10 大子系统卡片（进程、文件、网络、内存、信号、IPC 等），下方浮现极简概念语法示例：
`openat(dirfd, pathname, flags = O_RDONLY | O_WRONLY | O_RDWR | O_CREAT | O_CLOEXEC | O_NONBLOCK, mode?);`
`mmap(addr, length, prot = PROT_NONE | PROT_READ | PROT_WRITE | PROT_EXEC, flags = MAP_SHARED | MAP_PRIVATE | MAP_ANONYMOUS | MAP_FIXED, fd, offset);`
右侧动态连线到 `sctrace` 模式匹配引擎，将真实 `strace` 文本流逐条喂入匹配树，绿色对勾代表完全命中规则，红色标签精准标出缺失的系统调用号或未支持的标志位，底部亮出持续集成自动校验绿灯。

**【口播】**
把两百四十多个系统调用实现出来只是起点。正如刚才翻车演示看到的，现代 Linux 软件对兼容性的要求细到了每一个参数标志位。为了彻底告别“肉眼翻 `strace` 加手工维护文档表格”的原始做法，Asterinas 团队设计了一门轻量级领域特定语言——**SCML**，全称 System Call Matching Language，系统调用匹配语言。

整套 SCML 规则库按操作系统子系统划分为十大类，覆盖进程管理、文件系统、网络、内存映射、信号和进程间通信等核心领域。

SCML 的语法长得和 C 语言系统调用原型十分接近，真正赋予它威力的，是对参数集合与标志位组合的精确约束能力。规则文件能够明确刻画某个参数允许接受哪些按位或组合的标志位、哪些枚举值已经可用、哪些可选参数只在特定标志位存在时才生效。比如对于 `openat`，规则精确写明了当前内核支持哪些 `O_*` 标志；对于 `mmap`，明确界定了支持哪些 `PROT_*` 权限位和 `MAP_*` 映射标志组合。

有了这套机器可读的规范，配套分析工具 **`sctrace`** 就把兼容性评估彻底自动化了。`sctrace` 会先解析全部十大类 SCML 规则文件，在内存中构造成统一的模式匹配树。

实际评估生态兼容性时，假设你想把一款新的 Linux 数据库或容器工具迁到 Asterinas 上，你甚至不需要先启动 Asterinas 内核。只要在普通 Linux 机器上用 `strace` 跑一遍目标程序，把生成的系统调用轨迹日志直接交给 `sctrace`。几秒钟内，`sctrace` 就会逐条扫描所有调用记录，精准筛出全部缺口：哪些系统调用号尚未实现，哪些系统调用虽然已经存在，但目标程序用到了尚未支持的特定标志位。

更关键的是，这套规则库被直接接入了持续集成流水线。每次提交变更或扩充兼容规则，自动化流水线都会立刻校验全部 SCML 规则的语法与结构一致性，杜绝规范文件与工具链脱节。SCML 规则库、`sctrace` 缺口扫描与持续集成守门三者合一，把过去全凭经验猜测的 Linux 兼容性评估，变成了一笔清清楚楚、可量化追踪的工程账。

---

### [11:30 - 14:15] 核心原理解析（三）：Asterinas NixOS 声明式发行版与自举编译

**【画面/动效提示】**
画面切到 NixOS 构建与嵌套启动架构图（Mermaid 渲染）：底部是宿主机 QEMU/KVM，中间运行着 Asterinas 框内核 + NixOS 完整用户态（冷青内核 + 灰绿 `systemd`、`Podman`、桌面环境、`rustc`/`cargo`/`nix`），上方从内部终端直接发起编译任务，产出全新的 Asterinas 内核镜像并再次拉起嵌套实例。

```mermaid
flowchart TB
    subgraph Host["宿主机环境"]
        Q1["QEMU / KVM 实例 1"]
    end
    subgraph Guest1["Asterinas NixOS 完整发行版"]
        K1["Asterinas 框内核 (冷青 + 暖红 OSTD)"]
        U1["systemd / Podman / 桌面环境 (灰绿)"]
        TC["Nix + rustc + cargo 工具链 (灰绿)"]
        K1 --- U1
        K1 --- TC
    end
    subgraph Nested["自举产出与嵌套验证"]
        ELF["新编译出的 Asterinas 内核镜像"]
        Q2["嵌套启动实例 2"]
        ELF --> Q2
    end
    Q1 --> Guest1
    TC -- "在 Asterinas 内部编译构建" --> ELF
```

**【口播】**
当系统调用覆盖度与度量工具都成熟之后，检验一个新操作系统生态兼容性的终极试金石，就是承载一整套完整的现代 Linux 发行版，并且在自己身上完成**自举编译**。

在发行版载体选择上，Asterinas 团队选择了 **NixOS**。背后的架构考量十分务实：传统发行版往往依赖错综复杂的命令式包管理脚本和隐式环境状态，排错成本极高；而 NixOS 的全部用户态软件树、依赖关系和系统配置都由声明式表达式精确定义、高度可复现，可以把 Asterinas 作为内核组件直接替换进发行版镜像里，清晰隔离内核兼容问题与打包环境噪音。

在这套 Asterinas NixOS 发行版上跑起来的，是原汁原味的现代 Linux 用户态体系：由 `systemd` 接管 PID 1 并拉起整棵系统服务树，背后高频驱动着 `epoll`、`signalfd`、`timerfd`、`procfs` 与进程组控制机制；同时能够运行 `Podman` 容器，甚至点亮完整的图形桌面环境。

而整套验证里含金量最高的一关，是**自举编译与嵌套启动**。要在 Asterinas NixOS 内部直接驱动 `cargo`、`rustc` 编译器和链接器重新编译出全新的 Asterinas 内核镜像，对操作系统是一场几乎无死角的综合压力考验：编译器会同时拉起大量并发进程与线程，高频创建和删除成千上万个临时文件，通过 `mmap` 映射巨型目标文件，反复经由管道和套接字传递编译信息流，同时持续触发密集的缺页异常与物理页面回收。

只要这中间任意一个文件锁、信号投递、管道缓冲或者内存映射语义跟 Linux 有一丝偏差，整个编译链路就会中途报错或陷入停滞。Asterinas 不仅在自身之上完整跑通了这套构建流程，产出了新的可执行内核镜像，还能把新生成的内核直接嵌套启动起来。这意味着它的 240 多个系统调用已经构成了一个具备自我繁衍能力的成熟生态底座。

---

### [14:15 - 18:00] 顶会论文实证：ATC '25 基准与 ICSE '26 RusyFuzz 深度剖析

**【画面/动效提示】**
前半段展示 USENIX ATC '25 Table 7 & Figure 5 的柱状图动画（以 Linux 1.00× 为基准线，LMbench 1.08×、Nginx 1.17×、Redis 1.31×）。后半段切入 IEEE/ACM ICSE '26 **RusyFuzz** 技术原理动效与 Mermaid 流程图：展示 Rust 内核代码编译为中端表示 MIR，红色高亮 `assert!` / `unwrap()` / 溢出检查基本块，箭头沿控制流与数据流反向切片追溯至入口系统调用参数约束，驱动轻量日志覆盖率引导模糊测试，右侧计数牌跳动至 **70 个确认真实缺陷**、**漏洞数超 Trinity 2×**、**行覆盖率 +14.4%**。最后切出第 10 集预告画面：Intel TDX 机密虚拟机护盾与不可信宿主机攻击射线。

```mermaid
flowchart LR
    SRC["Rust 内核系统调用路径"] --> MIR["编译器中端表示 MIR<br/>定位 panic / assert / 溢出节点"]
    MIR --> SLICE["反向数据流与控制流切片<br/>反推系统调用参数约束"]
    SLICE --> FUZZ["RusyFuzz 变异引擎<br/>轻量日志覆盖率引导"]
    FUZZ --> RES["实测战果 (Asterinas / Redox / RuxOS)<br/>70 个确认真实缺陷 | 漏洞超 Trinity 2× | 覆盖率 +14.4%"]
```

**【口播】**
讲到这里，还有两个关键问题必须用硬核数据回答：第一，全程零 `unsafe` 分发加上 `VmReader` 安全拷贝，系统性能有没有被安全抽象拖慢？第二，开篇提到的“恶意参数触发内核 Panic”隐患，学术界和工程界怎么系统性清除？

先看性能实证。在 USENIX ATC 2025 的 Asterinas 论文中，团队在相同硬件环境下把这套兼容层与 Linux 做了全面对比。在衡量系统调用和基础原语开销的 LMbench 微基准测试上，Asterinas 相对 Linux 的综合倍率达到 **1.08 倍**；在真实高并发网络负载下，Nginx 吞吐达到 Linux 的 **1.17 倍**，Redis 达到 **1.31 倍**。单地址空间结合编译期静态安全边界的设计，把安全防护的运行时开销牢牢压在了极低水平。

再看第二个更尖锐的问题——系统调用层深处的未处理异常与 Panic 漏洞。IEEE/ACM ICSE 2026 发表了一篇极具代表性的论文，名为 **RusyFuzz**：*Unhandled Exception Guided Fuzzing for Rust OS Kernel*。

这篇论文一针见血地指出了 Rust 操作系统的独特软肋。传统内核模糊测试工具（比如 Linux 生态经典的 Trinity）主要依靠随机变异系统调用序列去撞内存破坏。可放到 Rust 内核里，绝大多数内存破坏已经被编译器在编译期拦截，真正能把内核打瘫痪的，是深埋在多层分支里的 `unwrap()`、`expect()`、切片越界和算术溢出检查。单靠纯随机变异去猜参数，往往在最外层合法性检查就被挡在门外，根本触碰不到深处的 Panic 节点。

RusyFuzz 换了一套直击要害的方法论。它直接切入 Rust 编译器的中端表示 **MIR**，把内核里所有可能引发 Panic 的断言与运行时检查基本块全部识别出来。紧接着，它沿着控制流和数据流做反向切片，一路逆推回系统调用入口，推导出要抵达这个断言节点，对应的系统调用参数必须满足哪些数值范围、标志位组合或者前置状态条件。

带着这些来自 MIR 静态分析的定向约束，RusyFuzz 再结合极轻量的日志覆盖率反馈机制，在虚拟机里高速执行并定向变异输入，专门往那些容易触发未处理异常的狭窄路径里钻。

实测结果极具震撼力。研究人员把 RusyFuzz 部署在 Asterinas、Redox 和 RuxOS 三个代表性 Rust 操作系统内核上，一口气挖出了 **70 个经过开发者确认的真实缺陷**。对比传统模糊测试基线 Trinity，RusyFuzz 发现的真实漏洞数量超过对方 **2 倍**，内核代码行覆盖率直接提升了 **14.4%**。

这组实测给所有系统架构师敲响了清醒的警钟：Rust 赋予了操作系统内核内存安全，而内存安全并不自动等同于高可用性。把 `unsafe` 收拢进 OSTD 只是上半场，结合 MIR 静态切片与覆盖率引导模糊测试，把纯安全 Rust 路径里的潜在 Panic 逐条清干净，才是生产级内核必须走完的下半场。

至此，Asterinas 已经能在常规虚拟化环境里无缝承载 Linux 生态，并完成 NixOS 自举编译。可如果把它推上今天公有云最严酷的战场——连宿主机 Hypervisor 和云平台运维都被假定为潜在攻击者的 **Intel TDX 机密虚拟机**里，框内核又会展现出怎样的架构威力？下一集，也是本系列的收官之作，我们直奔云原生与机密计算前线，剖析 Asterinas 如何透明抵御宿主机 Iago 攻击，再配合 FAST 2026 的 MlsDisk、Firecracker 和 Kata 安全容器，补齐最后一块拼图。

---

## 核心机制与论文核验清单

- **核心机制与参考模块核验**
  - 系统调用分发与边界守卫：`handle_syscall`、`arch::syscall_dispatch`（全量 `#![deny(unsafe_code)]`）、`VmSpace` 与 `VmReader`/`VmWriter`（`Fallible`、`read_val`、`read_cstring`、异常表拦截返回 `EFAULT`）
  - 兼容性度量体系：SCML 10 大子系统规则规范、`sctrace` 模式解析与轨迹匹配（`Patterns::from_scml_files`）、持续集成自动校验流水线
  - 完整发行版与自举验证：Asterinas NixOS 声明式构建、`systemd` / `Podman` / 桌面环境运行、`rustc` + `cargo` 自举编译与嵌套启动
- **论文数据核验**
  - USENIX ATC '25 *Asterinas: A Linux ABI-Compatible, Rust-Based Framekernel OS with a Small and Sound TCB*（Table 7 & Figure 5：LMbench 1.08×、Nginx 1.17×、Redis 1.31×）
  - IEEE/ACM ICSE '26 *RusyFuzz: Unhandled Exception Guided Fuzzing for Rust OS Kernel*（DOI: `10.1145/3744916.3773138`；MIR 断言反向切片 + 轻量日志覆盖率引导；Asterinas / Redox / RuxOS 共发现 70 个确认真实缺陷，漏洞数超 Trinity 2×，行覆盖率 +14.4%）

## 审校关注点

1. **技术准确性**：确认零 `unsafe` 多架构系统调用分发、`VmReader`/`VmWriter` 异常表保护机制、SCML 概念语法与 `sctrace` 扫描逻辑表述准确清晰。
2. **数据与引用核对**：核查 ATC '25（1.08× / 1.17× / 1.31×）与 ICSE '26 RusyFuzz（70 个确认真实缺陷、超 Trinity 2×、覆盖率 +14.4%）的口径表述准确无夸大。
3. **视觉色彩与架构严谨性**：检查各段 `【画面/动效提示】` 严格遵守暖红=OSTD/`unsafe` TCB、冷青=Safe Rust 内核服务、灰绿=用户态/外部输入的语义，且涉及 `Ring 3` 处明确标出 `x86` 架构。
4. **口播节奏与用词规范**：核对纯口播表达自然流畅，保持原理讲解风格，术语完整严谨。
