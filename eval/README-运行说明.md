# 评测运行说明与验收标准

**适用版本**　`66f7ac7`（2026-12-26）。评测方法见 [methodology v0.5](../docs/methodology.md)，联调契约见 [interface v0.8](../docs/interface.md)。

**自适应采集前提**　`run_all.sh --adaptive` 使用 `config/profiles/l2.yaml`。先将受测业务放入 `system.slice/ace-workload.scope`，核实业务进程归属，再按 [Observer 验收说明](../kernel/observer/L2-v08.md)检查连续窗口的 CPU 数据。脚本不创建该组。仅用 sleep 验证接口不能证明业务已入组。缺失目标组数据时，Agent 跳过该窗口的分类。整轮无决策时，日志校验失败。

当前配置将四类负载映射到 default。保持默认调度可以是有效决策，需结合决策记录和 `scope_missing_windows` 判断。正式矩阵的 45 个样本采自 `f6e5b53`。使用当前配置重新采集时应另建批次。

## 0. 环境边界

| 环境 | 系统 | 用途 | 结果等级 |
| --- | --- | --- | --- |
| L2-bare | openEuler 24.03-SP3 + Linux 6.12.119 裸机 | 默认、固定 Rusty 与自适应三组性能及真机功能验收 | 主数据 |
| L2-vm | openEuler 24.03-SP3 + Linux 6.12.119 OVA | 预演、三类 workload 冒烟 | 趋势参考 |
| L2-stock | openEuler 24.03-SP3 原生 6.6 | 裸机基线 C 对照、虚机不支持策略与降级验证 | 兼容性证据 |
| L3 | Ubuntu 26.04 + Linux 6.12.119 | 单 workload × 1 次跨发行版 smoke | 附录 |
| L1 | Docker | 功能闭环与契约测试 | 趋势参考 |

正式性能数据仅采自 L2-bare 裸机。若环境不满足条件，应停止正式采集并记录原因。

## 1. 执行前确认：数据机指纹

在目标机执行并保存完整输出：

~~~bash
date -Is
cat /etc/os-release
uname -r
lscpu -e=CPU,CORE,SOCKET,MAXMHZ,MINMHZ
lscpu
nproc
free -h
grep -E 'MemAvailable|SwapTotal|SwapFree' /proc/meminfo
swapon --show
taskset -pc "$$"
cpupower frequency-info
cat /sys/devices/system/cpu/intel_pstate/no_turbo 2>/dev/null || true
cat /sys/kernel/sched_ext/state 2>/dev/null || true
test -r /sys/kernel/btf/vmlinux && echo BTF_OK || echo BTF_MISSING
command -v scx_simple || true
command -v scx_rusty || true
~~~

L2-bare 预期：openEuler 24.03-SP3、内核 6.12.119（可带发行版后缀）、BTF 可读、cgroup v2 可用、sched_ext 初始状态 disabled，且具备 scx_simple 与 scx_rusty。将 CPU 型号、逻辑 CPU 数、物理核/线程拓扑、内存、Swap、governor、turbo、scx 版本写入环境记录。

## 2. 绑核与固定变量

**禁止直接套用其他机器的 0-15。** 先用 lscpu 与 thread_siblings_list 确认本机 P-core 对应的逻辑 CPU：

~~~bash
lscpu -e=CPU,CORE,SOCKET,MAXMHZ,MINMHZ
for f in /sys/devices/system/cpu/cpu*/topology/thread_siblings_list; do
  printf '%s: ' "$f"; cat "$f"
done
~~~

按现场拓扑确定 P-core 逻辑 CPU 列表，再设置：

~~~bash
export P_CPUSET='填写本机确认后的 P-core 逻辑 CPU 列表'
echo "P_CPUSET=$P_CPUSET"
taskset -c "$P_CPUSET" true
~~~

同一组对照应保持业务绑核和服务部署一致。Redis 服务端与压测客户端使用互不重叠的 CPU 子集。Agent 配置中的 cpuset 不能代替进程亲和性设置。

~~~bash
sudo cpupower frequency-set -g performance
cpupower frequency-info
cat /sys/devices/system/cpu/intel_pstate/no_turbo 2>/dev/null || true
grep -E 'MemAvailable|SwapTotal|SwapFree' /proc/meminfo
swapon --show
~~~

要求：governor=performance、Turbo 关闭、SwapUsed=0、空闲内存保留 4–6 GiB，并记录散热/温度。若 cpufreq 不存在或无法关闭 Turbo，记录原因并暂停正式采集；不能只凭 runner 的 fixed_vars.applied=true 判定全部固定变量合格。

## 3. workload 依赖与准备

| 负载 | 依赖 | 前置条件 |
| --- | --- | --- |
| latency | nginx、wrk2 | nginx 在 127.0.0.1:80 监听；wrk2 支持 -R 和 --latency |
| throughput | gcc、make、Python 3 | 固定源码树存在，默认 /usr/src/ace-build-tree |
| mixed | sysbench、redis-server、redis-benchmark | Redis 在 127.0.0.1:6379 监听 |

L2-bare 使用 openEuler 的 dnf/启用软件源安装依赖；不要把 L3 Ubuntu 的 apt 命令直接用于 openEuler。包名以目标机实际启用的软件源为准，安装后确认 nginx、wrk2、sysbench、redis-server、redis-benchmark、gcc、make、python3 均可执行。

L3 Ubuntu 附录环境可使用：

~~~bash
sudo apt update
sudo apt install -y build-essential make gcc git jq bc \
  nginx sysbench redis-server redis-tools sysstat \
  linux-tools-common linux-tools-generic python3-matplotlib fonts-wqy-zenhei
~~~

### 3.1 wrk2

(
cd /tmp
git clone https://github.com/giltene/wrk2.git
cd wrk2
make -j"$(nproc)"
sudo cp wrk /usr/local/bin/wrk2
wrk2 --help 2>&1 | head -n 3
)
~~~

若缺少 OpenSSL/zlib 开发头文件：Ubuntu 安装 libssl-dev、zlib1g-dev；openEuler 按启用仓库安装 openssl-devel、zlib-devel 后重新编译。

### 3.2 throughput 固定源码树

编译树默认位于 `/usr/src/ace-build-tree`，也可通过 `ACE_BUILD_TREE` 指定。按[执行手册](README-执行手册.md)第 4 节生成 600 个源文件。缺少目录或 Makefile 时，执行器返回 `E_SRCTREE`。

源码树、gcc 版本和 jobs 必须在整组实验中保持一致。`throughput` 的 `jobs` 取 `--cpuset` 内的逻辑 CPU 数（绑 16 核即 `-j16`），不取全机核数；正式采集前核对 stdout 中的 `jobs=` 与 cpuset 核数一致。

## 4. 观测与策略切换验收（6.12.119）

### 4.1 A3 observer

按 kernel/observer/README.md 构建、安装并启动：

~~~bash
make -C kernel/observer clean all
sudo make -C kernel/observer install
sudo systemctl daemon-reload
sudo systemctl enable --now ace-observer
sudo systemctl status ace-observer --no-pager
~~~

等待至少 30 秒后检查：

~~~bash
wc -l /var/lib/ace/observations.jsonl
tail -n 3 /var/lib/ace/observations.jsonl
python3 kernel/observer/capture_scope.py scope-out
python3 -m agent.cli validate observations scope-out/observations.jsonl \
  --require-cgroups --cgroup-name ace-workload.scope
~~~

执行前确认目标 scope 存在，输出目录 scope-out 尚未创建。五个新窗口应全部匹配目标组，时间戳递增，校验退出码为 0。具体步骤见 [Observer 验收说明](../kernel/observer/L2-v08.md)。

### 4.2 D7 真实调度器

先确认两个二进制都存在，且 /sys/kernel/sched_ext/state 初始为 disabled。不得在已有其他 scheduler owner 时接管。

~~~bash
command -v scx_simple
command -v scx_rusty
~~~

终端 A 启动真实 policy_service：

~~~bash
SCX_BIN_DIR="$(dirname "$(command -v scx_simple)")"
test -x "$SCX_BIN_DIR/scx_rusty"
sudo ACE_ENABLE_REAL_SCX=1 \
  ACE_EXPECTED_KERNEL=6.12.119 \
  SCX_BIN_DIR="$SCX_BIN_DIR" \
  bash kernel/policy_service/run-scx.sh
~~~

终端 B 执行验收：

~~~bash
SCX_BIN_DIR="$(dirname "$(command -v scx_simple)")"
sudo ACE_ENABLE_REAL_SCX=1 \
  ACE_EXPECTED_KERNEL=6.12.119 \
  SCX_BIN_DIR="$SCX_BIN_DIR" \
  bash kernel/policy_service/verify-d7-real.sh
~~~

脚本检查 /policies、apply(scx_simple)、apply(scx_rusty)、unload，并核对 /status 与 sched_ext sysfs。证据默认写入 /var/log/ace/d7-acceptance/<UTC 时间戳>/。只有脚本最后输出 PASS: D7 real sched_ext P1-0 sequence 才能标记 D7 真机 PASS。

### 4.3 Agent D7 70 窗口联调

以下示例验证 l3-d7 配置。复制配置后按本机拓扑核对 cpuset。保持真实策略服务在线，为每次验收使用独立日志目录。

~~~bash
D7_DIR=$(mktemp -d)
cp config/profiles/l3-d7.yaml "$D7_DIR/profile.yaml"
# 核对临时配置中的 cpuset 与本机拓扑后执行
python3 -m agent.cli run --profile "$D7_DIR/profile.yaml" \
  --steps 70 --interval 1 --log "$D7_DIR/decisions.jsonl" \
  --summary-json "$D7_DIR/agent-summary.json" --quiet
python3 -m agent.cli validate decisions "$D7_DIR/decisions.jsonl"
~~~

真实切换验收要求 `applied ≥ 1`、`failed=0`、`degraded=false` 且决策校验通过。核对目标策略、服务状态和内核读回。结束后按 D7 流程卸载，确认内核恢复 disabled、ops 为空。此要求专用于切换验收。

## 5. 功能回归与环境分层

在仓库根目录执行以下检查，分别记录返回值。

~~~bash
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s kernel/policy_service/tests -v
python3 -m unittest tests.contract.test_backend -v
ACE_POLICY_SOCK=/run/ace/policy.sock \
  python3 -m unittest tests.contract.test_backend -v
~~~

- L1 与 L2-vm 用于功能验证，结果单独归档。
- L2-bare 承担正式性能评测。建议先进行单次试运行，验证服务、采集和恢复流程。
- L2-stock 验证原生 6.6 的业务兼容性。Agent 降级由独立的 B5 虚机实验验证，范围见[兼容性说明](../docs/experiments/README.md)。

run_all.sh 一次执行依次执行 latency、throughput、mixed 三类 workload，每类各自 `--reps` 轮并产出独立结果目录；当前不支持只选其中一类。

## 6. 正式性能矩阵（只在 L2-bare）

确认数据机指纹、P-core cpuset、governor、Turbo、Swap、内存余量和散热条件已记录。启动并检查 nginx、Redis；测试期间关闭 IDE、浏览器、VM、Docker build 等其他重负载。

每个实验组分别测量三类业务，每类重复 5 次，结果按业务分目录保存。

~~~bash
# mixed 分核布局（L2-bare 当前确认值：Redis server 0-7 / redis-benchmark 8-15；换机先核对拓扑）
# Redis 服务端所有线程需先绑到 0-7（见 eval/README.md mixed 正式分核布局；taskset 要对 /proc/$RPID/task/* 全部 TID 执行）
# run_all.sh 启动前会校验 Redis 全线程亲和，不匹配退出 4
SPLIT=(--server-cpus 0-7 --client-cpus 8-15)

# A：原生 EEVDF；harness 启动前检查 sched_ext state=disabled 且无 owner，否则退出 3
./eval/run_all.sh --profile l2-bare --baseline a --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"

# B：固定 scx_rusty；harness 自动启动并只停止自己持有的 PID，不接管外部 scheduler
# 需有加载权限（通常 sudo），且 SCX_BIN_DIR 或 PATH 中有 scx_rusty
sudo env SCX_BIN_DIR="${SCX_BIN_DIR:-}" ./eval/run_all.sh \
  --profile l2-bare --baseline b --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"

~~~

基线 B 由脚本管理自有调度器。确认卸载且内核恢复 disabled 后，再启动下一组。

### 自适应组（仅 6.12.119 主实验环境）

确认真实策略服务、工作负载组和 Observer 数据符合本文开头的要求后执行。

~~~bash
ACE_POLICY_SOCK=/run/ace/policy.sock \
  ./eval/run_all.sh --profile l2-bare --baseline b --adaptive \
  --mode real --reps 5 --cpuset "$P_CPUSET" --server-cpus 0-7 --client-cpus 8-15
~~~

run_all.sh --adaptive --mode real 现在按 workload×rep 自动启动/停止 Agent：只传 `--log run-rep-<N>-<workload>/decisions.jsonl`，profile 固定 `config/profiles/l2.yaml`，不传 `--steps`，workload 结束后以 SIGTERM 计划停止。workload 结束时检查 Agent 仍存活，再 `kill -TERM` + `wait`：退出码 0=正常、130=interrupted、其他=failed（保留 `agent.stderr.log`）。每轮执行 `validate decisions` 并由 `eval/adaptive_lifecycle.py` 检查摘要：`data_quality.requested_windows == null`（计划停止）、`observed_windows`/`usable_windows` 为正且相对实际 `windows` 覆盖率不低于 0.80、`reportable == true`、`failed == 0`、`degraded == false`；任一项不满足写 `lifecycle.json` 标记该轮 invalid，不得纳入汇总统计。异常早退（存活检查失败、非零退出码）、validate 失败或观测缺失仍判 invalid。trap 异常退出会向自建 Agent 发 SIGTERM。skeleton 模式只检查 socket、不启动 Agent。

汇总仍兼容旧布局（结果目录根部、`run-01/`、`run-rep-<N>/`）；若缺失摘要，switch_count、degraded、failed 为 null 且 reportable/agent_reportable=false，不能声称自适应指标已验收；decisions.jsonl 未校验时 reportable 同样为 false（reportable_unverified=true）；仅显式 `--steps` 提前停止（windows < requested）或 lifecycle invalid 的轮次不是完整样本，不得与完整轮次合并统计；汇总会把 invalid 轮对应 rep 记入 `reps_excluded_invalid`，从性能统计与 Agent 聚合中排除。单独 70 窗口 D7 smoke 不等于完整性能矩阵。

### 基线 C（仅原生 6.6）

进入 6.6 环境后重新核实 CPU 拓扑、服务和分核布局。下例使用原评测机的实测编号。结果标记 `appendix=true`，独立归档。

~~~bash
./eval/run_all.sh --profile l2-bare --baseline c --mode real --reps 5 \
  --cpuset 0-15 --server-cpus 0-7 --client-cpus 8-15
~~~

## 7. L3 跨发行版附录（仅 1 workload × 1 次）

以下为 Ubuntu 环境的单次 HTTP 功能检查。目录单列为 L3 附录，不纳入正式矩阵。

~~~bash
SMOKE_DIR="results/l3-appendix-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$SMOKE_DIR/parts"
python3 eval/summarize.py fingerprint \
  --out "$SMOKE_DIR/env-fingerprint.json" \
  --profile l2-bare --baseline a --reps 1 --mode real --cpuset "$P_CPUSET"
bash eval/workloads/latency.sh \
  --out "$SMOKE_DIR/parts/rep-1-latency.json" \
  --rep 1 --profile l2-bare --baseline a --mode real \
  --duration 60 --warmup 10 --cpuset "$P_CPUSET"
~~~

该单 workload smoke 不生成完整 raw/rep-1.json 或正式 summary.json，不得当作完整矩阵结果。

## 8. 结果回传与核对

run_all.sh 输出目录包含 env-fingerprint.json、parts/、raw/、summary.json 和实际生成的 PNG。回传前执行：

~~~bash
D="<替换为 run_all.sh 打印的本次结果目录>"
python3 - "$D" <<'PY'
import json, os, sys
d = sys.argv[1]
fp = json.load(open(os.path.join(d, "env-fingerprint.json"), encoding="utf-8"))
sm = json.load(open(os.path.join(d, "summary.json"), encoding="utf-8"))
print("kernel =", fp.get("kernel"))
print("distro =", fp.get("distro"))
print("cpuset =", fp.get("cpuset"))
print("governor(before runner) =", fp.get("cpu_governor"))
print("turbo(before runner) =", fp.get("cpu_turbo"))
print("fixed_vars =", sm.get("fixed_vars"))
print("measured/status =", sm.get("measured"), sm.get("status"))
print("reps =", sm.get("reps_found"), "/", sm.get("reps_expected"))
print("metrics =", sorted(sm.get("metrics", {})))
PY
~~~

正式五轮须 reps_found=5 且 reps_expected=5；同时手工核对 SwapUsed=0、实际 cpuset、governor、Turbo、CPU 型号和环境类型。fingerprint 在 runner 开始时采集，summary.fixed_vars 是 runner 尝试设置变量后的状态，两者要结合判断。

## 9. 结果判读

| 证据 | 核查要点 |
|---|---|
| 环境指纹 | 核对内核、拓扑、绑核、工具版本、服务配置和固定变量 |
| 正式矩阵 | 3 类业务 × 3 组 × 5 次，共 45 个样本，保留质量告警 |
| 兼容性附录 | 原生 6.6 仅使用默认调度，15 个样本单独统计 |
| 自适应日志 | 核对观测覆盖、决策、状态和生命周期，区分策略保持、切换与回退 |

[实验导航](../docs/experiments/README.md)提供实测批次与证据入口。[评测总览](README.md)第 9 节提供归档复算命令。保留原始输出及摘要，公开分发前核对机器标识、账号及系统日志。
