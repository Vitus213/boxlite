# Linux/KVM 内存超量分配、swap 与 OOM

## TL;DR

映射容量、宿主机内存承诺和实际内存占用分别记账。Swap 可以腾出冷页占用的 RAM，也可能因频繁换入换出拖慢虚拟机。 [Linux overcommit](https://docs.kernel.org/mm/overcommit-accounting.html) · [KVM MMU](https://docs.kernel.org/virt/kvm/x86/mmu.html) · [PSI](https://docs.kernel.org/accounting/psi.html)

## 匿名 mmap 与宿主机 commit

本文以 Linux cgroup v2 和普通、可分页的私有可写匿名映射为主。KVM 缺页实现以 x86 为例，源码链接固定到 Linux v6.18。显式 hugetlb、`guest_memfd` 等后备具有各自的规则。 [mmap 源码](https://github.com/torvalds/linux/blob/v6.18/mm/mmap.c#L544-L556) · [KVM guest_memfd 接口](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region2)

常规 `mmap(MAP_PRIVATE | MAP_ANONYMOUS, PROT_READ | PROT_WRITE)` 建立虚拟地址范围，并按长度计入主机 `Committed_AS`。没有预触页时，首次读取可用共享零页，首次写入通常才需要实体匿名页并产生内存计费。只读私有匿名映射的 commit 成本为零，共享匿名映射按长度记账。 [Linux overcommit](https://docs.kernel.org/mm/overcommit-accounting.html#how-it-works) · [映射记账源码](https://github.com/torvalds/linux/blob/v6.18/mm/vma.c#L2277-L2291) · [匿名缺页源码](https://github.com/torvalds/linux/blob/v6.18/mm/memory.c#L5134-L5190)

| `vm.overcommit_memory` | 对应的准入规则 |
| --- | --- |
| `0`，默认启发式 | 拒绝明显过大的单次承诺请求。v6.18 将本次请求与宿主机总 RAM 加总 swap 比较。 |
| `1`，总是允许超量承诺 | commit 检查放行，应记账的映射仍进入 `Committed_AS`。实际分配仍受物理资源和 cgroup 限制。 |
| `2`，严格记账 | 比较系统累计承诺与扣除保留量后的限额。准入失败返回 `ENOMEM`。 |

上表描述 commit 检查。映射建立仍受地址空间和其他资源限制。`CommitLimit` 与 `Committed_AS` 可在 `/proc/meminfo` 查看。只有模式 `2` 将 `CommitLimit` 用作累计承诺上限，实际准入还考虑管理员和进程保留量。 [VM sysctl](https://docs.kernel.org/admin-guide/sysctl/vm.html#overcommit-memory) · [准入源码](https://github.com/torvalds/linux/blob/v6.18/mm/util.c#L930-L974) · [/proc/meminfo](https://docs.kernel.org/filesystems/proc.html#meminfo)

`CommitLimit = SwapTotal + RAM 配额`。RAM 配额取 `vm.overcommit_kbytes`，或取扣除显式 hugetlb 池后的 RAM 乘 `vm.overcommit_ratio / 100`。例如 64 GiB RAM、16 GiB swap、50% 比例和空 hugetlb 池给出 48 GiB `CommitLimit`，再启用 16 GiB swap 后变成 64 GiB。cgroup 禁用换出时，宿主机的这项全局计算照常进行，但该组实际回收匿名页的选项更少。 [CommitLimit 源码](https://github.com/torvalds/linux/blob/v6.18/mm/util.c#L875-L887) · [VM sysctl](https://docs.kernel.org/admin-guide/sysctl/vm.html#overcommit-kbytes) · [cgroup swap 额度源码](https://github.com/torvalds/linux/blob/v6.18/mm/memcontrol.c#L5223-L5234)

在模式 `0` 和 `1` 下，`MAP_NORESERVE` 让普通私有可写匿名映射跳过建立映射时的 commit 检查和记账。模式 `2` 对这种映射忽略该标志。标志生效后，写入仍需要可用的后备页，且照常受 cgroup 计费和宿主机分配约束，因此 `mmap()` 成功只说明地址映射已建立。 [mmap 标志源码](https://github.com/torvalds/linux/blob/v6.18/mm/mmap.c#L544-L556) · [映射记账源码](https://github.com/torvalds/linux/blob/v6.18/mm/vma.c#L2374-L2388) · [匿名缺页源码](https://github.com/torvalds/linux/blob/v6.18/mm/memory.c#L5134-L5187) · [cgroup 计费源码](https://github.com/torvalds/linux/blob/v6.18/mm/memcontrol.c#L2297-L2358)

## KVM memslot 与按需缺页

`KVM_SET_USER_MEMORY_REGION` 把一段客体物理地址关联到 VMM 的用户态地址范围。注册会分配 memslot 等元数据，但无需触及整段 RAM。访问缺少二级映射的客体页时，KVM 查找 memslot，解析宿主虚拟地址对应的页，然后建立二级映射。 [KVM API](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region) · [memslot 注册源码](https://github.com/torvalds/linux/blob/v6.18/virt/kvm/kvm_main.c#L2099-L2124) · [KVM MMU 缺页路径](https://docs.kernel.org/virt/kvm/x86/mmu.html#reaction-to-events)

```mermaid
flowchart LR
    A["VMM 建立宿主匿名 mmap<br/>按策略记入主机 commit"] --> B["KVM 注册 memslot<br/>关联客体物理地址与宿主虚拟地址"]
    B --> C["vCPU 访问尚未建立二级映射的页"]
    C --> D{"宿主已有可用后备页？"}
    D -->|有| G["建立 KVM 二级映射"]
    D -->|首次写入| E["宿主缺页分配匿名页<br/>向内存 cgroup 计费"]
    D -->|页已换出| F["宿主按需换入"]
    E --> G
    F --> G
```

例如，VMM 注册 4 GiB 可写匿名 RAM，客体启动阶段只写入其中 1 GiB。在没有预触页的情况下，4 GiB 是地址范围，也是该映射通常应计的 commit。驻留用量随访问增长，还包含 VMM、页表和其他被计费的内存，实际峰值需观察。部分后备页被回收时，KVM 可使对应二级映射失效，随后访问再缺页。x86 路径可在条件满足时安排异步缺页，否则允许同步等待 I/O。 [KVM 按需取页源码](https://github.com/torvalds/linux/blob/v6.18/virt/kvm/kvm_main.c#L2886-L2927) · [KVM 映射失效源码](https://github.com/torvalds/linux/blob/v6.18/virt/kvm/kvm_main.c#L726-L773) · [x86 异步缺页源码](https://github.com/torvalds/linux/blob/v6.18/arch/x86/kvm/mmu/mmu.c#L4591-L4633)

VMM 主动写零或预填充可提前产生驻留开销。支持时，`KVM_PRE_FAULT_MEMORY` 可提前填二级页表，语义相当于二级读缺页，保留写时复制。客体应用自身的缺页与宿主后备页的缺页属于不同层次。 [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) · [KVM 预缺页 API](https://docs.kernel.org/virt/kvm/api.html#kvm-pre-fault-memory) · [KVM MMU](https://docs.kernel.org/virt/kvm/x86/mmu.html)

## cgroup v2 计费与限额

| 接口 | 读法 |
| --- | --- |
| `memory.current` | 本组及后代当前内存用量，包含匿名页、文件缓存及受计费的内核内存。用 `memory.stat` 拆分，读 `memory.peak` 看峰值。 |
| `memory.high` | 超过后节流，并让分配路径参与回收。用量可越线，越线本身不会触发 OOM killer。 |
| `memory.max` | 内存硬上限。触及后先尝试回收，无法腾出额度时可在该组触发 OOM。某些分配可直接失败，短暂越线也可能发生。 |
| `memory.swap.current` / `memory.swap.max` | 前者报告本组及后代的 swap 用量，后者限制新换出。`0` 禁止新的匿名页换出，调低上限后已有条目可逐步消退。 |
| `memory.swap.high` / `memory.swap.events` | 前者越线后节流后续分配，供用户态处理 OOM 前压力。后者记录 `high`、`max`、`fail`，其中 `fail` 涵盖主机 swap 耗尽或组限额。 |

检查叶组和各级祖先。上限可能在祖先处触发，已计费的页也不会随进程迁组自动迁移。`memory.stat` 的 `swapcached` 同时计入内存和 swap，用两项 `current` 直接相加会重复计算这部分。 [cgroup v2 内存接口](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files) · [页的计费归属](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-ownership) · [祖先 swap 额度源码](https://github.com/torvalds/linux/blob/v6.18/mm/memcontrol.c#L5223-L5234)

## Swap 何时腾出空间，何时带来停顿

- **冷页可以让出 RAM。** 宿主机和该组有可用 swap 时，可换出的冷匿名页能腾出常驻容量，缓冲短时峰值。宿主机开启 swap 还会提高模式 `2` 的 commit 上限，属于独立的准入效果。 [匿名页回收源码](https://github.com/torvalds/linux/blob/v6.18/mm/vmscan.c#L1299-L1339) · [CommitLimit 源码](https://github.com/torvalds/linux/blob/v6.18/mm/util.c#L875-L887)
- **热页反复换入会放大尾延迟。** 活跃工作集持续超过驻留预算时，分配可能频繁触发直接回收，vCPU 再次访问被换出的页又要换入。磁盘路径受设备延迟与争用影响，zswap 以 CPU 和压缩池 RAM 换取更少的设备 I/O，zram 则可用压缩 RAM 作 swap 设备。 [cgroup 回收源码](https://github.com/torvalds/linux/blob/v6.18/mm/memcontrol.c#L2352-L2399) · [换入源码](https://github.com/torvalds/linux/blob/v6.18/mm/memory.c#L4658-L4716) · [zswap](https://docs.kernel.org/admin-guide/mm/zswap.html) · [zram](https://docs.kernel.org/admin-guide/blockdev/zram.html)
- **回收空间也会耗尽。** 宿主机 swap 用尽、祖先 swap 额度不足，或主要占用来自无法换出的页时，额外请求仍可能触发节流、分配失败或 OOM。`vm.swappiness` 表达 swap 和文件页回收的相对 I/O 成本，宿主全局设为 `0` 仍保留极端压力下的换出路径。 [cgroup v2 内存接口](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files) · [回收源码](https://github.com/torvalds/linux/blob/v6.18/mm/vmscan.c#L1299-L1307) · [swappiness 文档](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness)

## PSI 与 OOM 归因

宿主 `/proc/pressure/{memory,io}` 和组内 `{memory,io}.pressure` 提供停顿视角。`some` 是至少有一个任务因相应资源停顿的时间比例，`full` 是所有非空闲任务同时因该资源停顿的时间比例。`avg10/60/300` 给出百分比趋势，`total` 是累计微秒，适合计算观察窗口内的增量。PSI 需要和换页、回收及 I/O 指标对齐才能定位原因。 [PSI 接口](https://docs.kernel.org/accounting/psi.html#pressure-interface) · [cgroup PSI](https://docs.kernel.org/accounting/psi.html#cgroup2-interface)

| 现象 | 归因依据 |
| --- | --- |
| 建立映射时报 `ENOMEM` | 对照系统调用、映射参数、`vm.overcommit_memory`、`Committed_AS` 和 `CommitLimit`。严格 commit 拒绝可在触页前出现，其本身不会调用 OOM killer。 |
| cgroup 内 OOM | 检查叶组及祖先的 `memory.events.local` 中 `max`、`oom` 增量，以及宿主内核日志的 `CONSTRAINT_MEMCG` 和 `oom_memcg=`。即使宿主仍有可用 RAM，组限额也可触发 OOM，受害者限于触发组的子树。 |
| 宿主机 OOM | 查宿主内核日志中的 `global_oom` 与 `constraint`。宿主分配失败可涉及 NUMA/cpuset 或内存策略约束，受害进程可来自其他 cgroup。 |
| 客体内 OOM | 查客体内核日志及客体自己的限制。它由客体内核处理，宿主回收 VMM 后备页时则使用宿主计费和回收路径。 |

`memory.events` 默认聚合后代，`.local` 只报告本层事件。`oom` 记录进入 OOM 分配路径的事件，`oom_kill` 可包含宿主 OOM 杀死本组进程的记录，所以单凭 `oom_kill` 无法归因。`memory.oom.group=1` 请求整组终止，但 `oom_score_adj=-1000` 的进程受保护。 [cgroup v2 内存接口](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files) · [宿主 OOM 源码](https://github.com/torvalds/linux/blob/v6.18/mm/oom_kill.c#L250-L310) · [日志字段源码](https://github.com/torvalds/linux/blob/v6.18/mm/memcontrol.c#L1539-L1551) · [commit 拒绝源码](https://github.com/torvalds/linux/blob/v6.18/mm/util.c#L949-L974) · [KVM MMU 设计](https://docs.kernel.org/virt/kvm/x86/mmu.html)

## 需要用工作负载实测的判断

| 待验证判断 | 对齐采样的指标 |
| --- | --- |
| 能同时启动多少台，实际 RAM 需要多少 | 记录配置容量、启动阶段、主机 `Committed_AS`、组 `memory.current/peak`、`memory.stat` 的 `anon`、`file` 和 `pagetables`，对齐启动延迟与失败位置。 |
| Swap 能否扛过峰值并维持延迟目标 | 对齐主机与组的 swap 用量、`pswpin/pswpout`、匿名页 refault、内存及 I/O PSI、设备延迟、吞吐和 P95/P99。检查峰值过后停顿与换页是否回落。 |
| `memory.high`、`memory.max` 和 swap 额度如何设置 | 针对真实并发与访问模式，对比不同上限、swap 配额及后端。记录 `memory.events.local`、`memory.swap.events`、直接回收扫描与成功回收量，以及宿主和客体 OOM 日志。 |

稳定的 swap 占用配合较少换入和低 PSI，与冷页留在 swap 的情形一致。持续双向换页、匿名页 refault 和 PSI 同时上升，且尾延迟恶化，才有证据进一步归因到工作集抖动。`pgmajfault` 也包含其他类型的 major fault，不能单独当作 swap I/O 计数。 [cgroup v2 计数器](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files) · [PSI](https://docs.kernel.org/accounting/psi.html#pressure-interface) · [宿主 swap 统计源码](https://github.com/torvalds/linux/blob/v6.18/fs/proc/meminfo.c#L85-L98)

本文只核对公开文档和源码。示例为计算和路径演示，未运行现场压力测试。