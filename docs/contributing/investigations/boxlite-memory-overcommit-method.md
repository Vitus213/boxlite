# BoxLite Linux 内存超配的源码与验证方法

## TL;DR

`create` 保存内存配置，`start` 建立并启动 VM，guest 写页才验证工作集实际占用。用两个 Box 分别观察这三步，再用同一启动身份下的 `exec` 验证存活。

## 三个观测点

```mermaid
flowchart LR
    A[create：保存 BoxOptions 和 Configured 状态] --> B[start：每个 Box 启动自己的 shim]
    B --> C[VMM 映射 guest RAM，注册 KVM 内存槽]
    C --> D[guest 启动，创建并运行容器]
    D --> E[exec：匿名映射逐页写入，保持工作集]
    E --> F[记录宿主与 guest 内存，复查两台 VM 的启动身份]
```

| 观测点 | 源码行为 | 可验证的现象 |
| --- | --- | --- |
| 配置 | `--memory` 写入 `BoxOptions.memory_mib`。本地 `create` 持久化 `Configured` 状态，返回 Box ID。 | `inspect` 显示配置值，`State.Pid` 为 0。两条配置可以先于任何 VM 启动。 [CLI 参数](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/cli.rs#L1396-L1424) · [本地 create](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/runtime/rt_impl.rs#L428-L440) · [inspect 字段](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/commands/inspect.rs#L106-L125) |
| 启动 | 首次启动准备启动资产和 rootfs，拉起 shim，连接 guest 并发起容器初始化。镜像默认命令模式下，`exec` 可触发隐式启动。有显式主命令的 Box 需要主动 `start`。 | 两个不同的 shim PID、两个 guest boot ID 和成功的 guest `exec`。启动时加载内核和运行 guest 已经会触碰部分页。 [启动流水线](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/litebox/init/mod.rs#L196-L220) · [shim 配置](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/litebox/init/tasks/vmm_spawn.rs#L285-L310) · [CLI 生命周期](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/README.md#L622-L630) |
| 触页 | 在 guest 的 `exec` 子进程中，每个匿名页写入非零值，持有一段时间，再逐页读回。 | guest 工作集、宿主驻留内存和 cgroup 用量可分别采样。写入前后以及两进程重叠持有期间的样本最有辨别力。 [Linux mmap](https://man7.org/linux/man-pages/man2/mmap.2.html) · [Linux `/proc` 内存指标](https://docs.kernel.org/filesystems/proc.html) |

## Linux 上的 libkrun 与 Native

- **libkrun** 是本地默认引擎。BoxLite 在 shim 内用 `krun_set_vm_config` 记录 vCPU 和 MiB，进入 `krun_start_enter` 后由 `build_microvm` 创建 guest 内存。核对的公开 libkrun 实现把 MiB 转为字节，按 guest 地址布局调用 `GuestMemoryMmap::from_ranges`，再为非 TEE Linux VM 注册用户态 KVM 内存槽。其 Linux x86_64 路径还可通过 `KRUN_USE_THP=1` 对满足条件的启动 RAM 提出透明大页建议。 [BoxLite 配置](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/vmm/krun/engine.rs#L188-L206) · [libkrun 配置](https://github.com/boxlite-ai/libkrun/blob/27c830831ef4f253342a3b35e9c6f2f739d8cbd8/src/libkrun/src/lib.rs#L567-L593) · [RAM 映射与 THP](https://github.com/boxlite-ai/libkrun/blob/27c830831ef4f253342a3b35e9c6f2f739d8cbd8/src/vmm/src/builder.rs#L1695-L1717) · [KVM 槽](https://github.com/boxlite-ai/libkrun/blob/27c830831ef4f253342a3b35e9c6f2f739d8cbd8/src/vmm/src/linux/vstate.rs#L681-L715)
- **Native** 在 Linux x86_64 使用 BoxLite 自己的 VMM。`InstanceSpec.memory_mib` 成为 `VmConfig.memory_mib`。`GuestRam::new` 为启动 RAM 建立私有匿名映射，随后将这些区域注册给 KVM。Native 的启动预检校验 guest 物理地址布局，随后把启动资产写入 RAM。 [Native 配置](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/vmm/native/engine.rs#L154-L172) · [启动预检和写入](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/vmm/src/boot/mod.rs#L36-L90) · [匿名 RAM](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/vmm/src/memory.rs#L273-L307) · [KVM 注册](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/hypervisor/src/kvm/vm.rs#L296-L325)
- **Linux 的提交与驻留是两个量。** 用户态虚拟映射和 KVM 内存槽覆盖配置的 guest 物理地址。普通匿名内存可按访问分配宿主页，启动代码和 guest 内核会先写入一部分。宿主的 overcommit 策略、进程 `RLIMIT_AS` 与地址布局约束可在建立映射时导致失败。运行后的实际回收、swap 和 OOM 则受宿主及 guest 各自的内存压力影响。 [KVM 用户态 RAM API](https://docs.kernel.org/virt/kvm/api.html#kvm-set-user-memory-region) · [Linux 提交记账](https://docs.kernel.org/mm/overcommit-accounting.html) · [cgroup v2 内存控制器](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory)

## 每个 Box 的三种内存约束

| 约束 | 由什么设置 | 从哪里读取 |
| --- | --- | --- |
| guest 物理 RAM | `BoxOptions.memory_mib`，省略时 BoxLite 默认 1024 MiB。guest Linux 留出内核等开销后，容器看到的 `/proc/meminfo` 中 `MemTotal` 通常较小。 | `inspect` 的 `Memory` 是配置字节数，guest `/proc/meminfo` 提供 guest 内核视角。 [默认值](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/runtime/constants.rs#L65-L72) · [inspect 取值](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/commands/inspect.rs#L106-L125) |
| guest 内容器的 cgroup | `Container.Init` 将 `memory_mib << 20` 传给 guest，youki 写入 OCI 内存限制。默认容器看到自己的只读 cgroup。较旧的 guest 可能忽略该字段。 | 默认容器读 `/sys/fs/cgroup/memory.max`，512 MiB 对应 `536870912`。特权容器按 `/proc/self/cgroup` 定位。guest 内核可能在到达这个字节数之前就进入 OOM。 [宿主传参](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/litebox/init/tasks/guest_init.rs#L325-L344) · [guest OCI](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/guest/src/container/spec.rs#L672-L701) · [两种 cgroup 视图](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/docs/guides/resource-limits.md#L233-L254) |
| 宿主 shim 的 jailer 限制 | 默认安全配置将独立的 `ResourceLimits.max_memory` 留空。显式设置后，它用于 `RLIMIT_AS`，也用于 Linux 每 Box cgroup 的 `memory.max`，并把 `memory.high` 设为其 90%。 | 查看宿主 `/proc/<shim-pid>/limits`、`/proc/<shim-pid>/cgroup` 和对应 cgroup 文件。cgroup 创建或加入有尽力而为路径，同时检查祖先 cgroup 的有效限额。 [默认安全配置](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/runtime/advanced_options.rs#L233-L247) · [Linux rlimit](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/vmm/controller/linux_spawn.rs#L627-L650) · [cgroup 配置](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/jailer/cgroup.rs#L526-L541) · [jailer setup 与 join](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/jailer/sandbox/bwrap.rs#L48-L79) |

资源指南把内存写为 `128–65536 MiB`，并简写 OOM 行为为 Box 被杀。对具体结果，应记录失败发生在映射阶段、guest 工作负载、宿主 Box cgroup，还是宿主全局。CLI 的内存字段是 `u32`，本地 `create_inner` 的校验和后续 VMM 检查各有自己的边界。 [资源指南](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/docs/guides/resource-limits.md#L183-L212) · [本地 create 校验](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/runtime/rt_impl.rs#L481-L535) · [Native 配置检查](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/vmm/src/config.rs#L166-L182) · [libkrun 配置检查](https://github.com/boxlite-ai/libkrun/blob/27c830831ef4f253342a3b35e9c6f2f739d8cbd8/src/vmm/src/resources.rs#L219-L250)

## 最小双 VM 验证方法

最小 CLI 起点是 README 的 `run -d --name mybox … sleep 3600` 加 `exec`。为保留配置阶段，改为对两个唯一 ID 显式 `create`、`inspect`、`start`。SDK 现成起点是资源指南的 Python 并发示例。需要单独记录创建阶段时，可套用低层 Python 示例的 `runtime.create`、`exec` 和 `execution.wait`，并在 `exec` 前为两个 Box 显式调用 `start`。Python 示例标题里的 “Native API” 指 Rust FFI 接口。 [CLI 最小示例](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/README.md#L147-L174) · [Python 并发示例](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/docs/guides/resource-limits.md#L288-L313) · [Python FFI 示例](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/examples/python/07_advanced/use_native_api.py#L1-L45)

以下是 libkrun 的小规模操作稿。预先准备支持 KVM 的 Linux 主机、已安装运行时，以及本地已缓存的 Python Slim **完整 digest 引用** `PROBE_IMAGE`。`PROBE_HOME` 指向含该镜像缓存的绝对路径，其 `embedded` context 应无 REST 登录。新建 Box 使用 tag 时会尝试刷新 registry，完整 digest 的本地命中走缓存。两台各配置 512 MiB，各写 64 MiB，保留 45 秒。 [嵌入式 context](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/credentials.rs#L124-L131) · [本地运行时选择](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/cli.rs#L1188-L1205) · [tag 与 digest 解析](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/src/litebox/init/tasks/container_rootfs.rs#L312-L332)

```bash
set -eu
: "${PROBE_HOME:?set the local BoxLite home with the cached image}"
: "${PROBE_IMAGE:?set the exact cached Python image digest reference}"
box() { env -u BOXLITE_REST_URL boxlite --home "$PROBE_HOME" --context embedded "$@"; }
logs=$(mktemp -d)
printf 'Probe logs: %s\n' "$logs"
ids=()
cleanup() {
    if ((${#ids[@]})); then
        box stop "${ids[@]}" || true
        box rm "${ids[@]}" || true
    fi
}
trap cleanup EXIT

a=$(box create --name "mem-a-$$" --memory 512 --network disabled "$PROBE_IMAGE" sleep 600)
ids+=("$a")
b=$(box create --name "mem-b-$$" --memory 512 --network disabled "$PROBE_IMAGE" sleep 600)
ids+=("$b")
box inspect "$a" "$b" | tee "$logs/configured.json"
box start "$a" "$b"
box inspect "$a" "$b" | tee "$logs/running.json"
boot_a=$(box exec "$a" -- cat /proc/sys/kernel/random/boot_id)
boot_b=$(box exec "$b" -- cat /proc/sys/kernel/random/boot_id)
[[ -n $boot_a && -n $boot_b && $boot_a != "$boot_b" ]]

probe=$(cat <<'PY'
import mmap, os, struct, sys, time

size = 64 << 20
stride = os.sysconf('SC_PAGESIZE')
salt = int(sys.argv[1]) << 32
with mmap.mmap(-1, size, flags=mmap.MAP_PRIVATE | mmap.MAP_ANONYMOUS) as pages:
    for offset in range(0, size, stride):
        struct.pack_into('<Q', pages, offset, salt + offset)
    print(f'TOUCHED bytes={size} page={stride}', flush=True)
    time.sleep(45)
    for offset in range(0, size, stride):
        if struct.unpack_from('<Q', pages, offset)[0] != salt + offset:
            raise RuntimeError(f'memory mismatch at {offset}')
    print('DONE', flush=True)
PY
)
box exec "$a" -- python -c "$probe" 1 >"$logs/a.log" 2>&1 & pa=$!
box exec "$b" -- python -c "$probe" 2 >"$logs/b.log" 2>&1 & pb=$!

# 在两份日志都出现 TOUCHED 后，趁 45 秒持有窗口采集宿主与 guest 数据。
ra=0
rb=0
wait "$pa" || ra=$?
wait "$pb" || rb=$?
printf 'Guest exec exits: A=%s B=%s\n' "$ra" "$rb"
cat "$logs/a.log" "$logs/b.log"
box inspect "$a" "$b" | tee "$logs/after.json"
[[ $(box exec "$a" -- cat /proc/sys/kernel/random/boot_id) == "$boot_a" ]]
[[ $(box exec "$b" -- cat /proc/sys/kernel/random/boot_id) == "$boot_b" ]]
[[ $ra == 0 && $rb == 0 ]]
```

- **用 Native 复用同一个探针。** 用 Rust 的 `first_box_runs_boxlite_guest_as_pid_1_on_the_ext4_root` 作入口。启用 `CustomKernel` 和 `NativeVmm`，给两份 `BoxOptions` 指定同一个已准备好的 ELF guest 内核，各配置 `native_vmm::configure`、512 MiB 和独立 Box ID。用两次显式 `start`、两条并发 `BoxCommand::new("python")` 及 `Execution::wait()`，对应相同的观测点和清理步骤。该公开版本的 Native 是本地 Linux x86_64 RC，通过 Rust 实验 API 选择。 [Native 指南](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/docs/guides/native-vmm.md#L1-L47) · [真实 KVM 测试模板](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/boxlite/tests/native_vmm.rs#L35-L97)
- **记录重叠用量。** 在 guest 读 `/proc/meminfo`、`memory.current` 和 `memory.events`。在宿主用 `State.Pid` 对应进程，读 `smaps_rollup` 的 RSS/PSS，并在权限允许时记录实际 cgroup 的 `memory.current`、`memory.events`、`memory.swap.current`。宿主另记 `vm.overcommit_memory`、`CommitLimit`、`Committed_AS` 和 swap。以启动后、触页前为基线，比较两份 `TOUCHED` 出现且都尚未 `DONE` 时的读数。 [Linux `/proc`](https://docs.kernel.org/filesystems/proc.html) · [提交记账](https://docs.kernel.org/mm/overcommit-accounting.html) · [cgroup 记账](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory)
- **验证存活和判定超配。** 两路 `DONE` 和退出码 0 表示两个工作集分别完成了保持与读回。`after.json` 中原 shim PID、启动时间仍一致，且原 boot ID 下的新 `exec` 成功，证明两台原 VM 仍能服务。若测试目标是配置超配，先写明预算 `B`，例如隔离宿主的物理 RAM 或上层 cgroup 的 RAM 上限，并采用两台配置之和 `G₁ + G₂ > B`、实际触页总量加基线仍留有余量的组合。上述 512/64 MiB 只是低负载示例。 [inspect 状态](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/commands/inspect.rs#L86-L125) · [CLI `exec` 返回值](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/commands/exec.rs#L49-L81)
- **有失败时保留归因证据。** 卡在 `start` 就保留引擎、`mmap` 或 KVM 报错和宿主限制。执行返回 137 表示 SIGKILL 的 shell 状态，需结合两侧 `memory.events` 变化、guest/宿主内核日志和 shim 身份定位。guest 子进程被杀后，原 VM 仍可能通过新的 `exec` 存活。宿主的 Box cgroup 或全局 OOM 则可能直接终止 shim。 [退出码转换](https://github.com/boxlite-ai/boxlite/blob/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/cli/src/util/mod.rs#L1-L23) · [Linux OOM 事件字段](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory)

## 证据范围

本笔记使用本地缓存的公开 BoxLite `origin/main` 快照 `ed98e3311` 与公开 BoxLite libkrun fork 的 `27c830831`。BoxLite 在该快照固定的 libkrun gitlink `a66775ca9` 在本地缺少对象，libkrun 内部映射及 THP 细节以可读取的 fork 快照为证。整个调查只读源码与本地 Git 对象，示例、宿主内存曲线及 OOM 行为均未运行验证。 [BoxLite 的 libkrun gitlink](https://github.com/boxlite-ai/boxlite/tree/ed98e33111a89fe8cb3a994bf1293e33c2787bfc/src/deps/libkrun-sys/vendor) · [libkrun 对照版本](https://github.com/boxlite-ai/libkrun/tree/27c830831ef4f253342a3b35e9c6f2f739d8cbd8)
