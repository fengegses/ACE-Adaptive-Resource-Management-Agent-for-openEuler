# 裸机评测执行手册

**适用版本**　`66f7ac7`（2026-12-26）。评测方法见 [methodology v0.5](../docs/methodology.md)，联调契约见 [interface v0.8](../docs/interface.md)。

本手册适用于 openEuler 24.03 LTS SP3 裸机。第 1–6 节说明依赖、负载和环境控制，第 7 节按内核列出采集命令，第 8–11 节说明结果验收与排错。仅复核已归档结果时，请直接使用[正式矩阵复算步骤](README.md#9-正式矩阵跨基线对比汇总)。

`--profile` 用于选择环境标签。裸机使用 `l2-bare`，虚机使用 `l2-vm`，容器使用 `l1`。旧参数 `l3` 会被转换为 `l2-bare` 并产生告警，不能用于标记跨发行版附录。`l2` 因无法区分裸机与虚机而被拒绝。

采集结果写入 `results/`，归档见[实验导航](../docs/experiments/README.md)。验收要求见第 9 节。

---

## 环境适用性（数据层级说明）

本手册面向 **L2-bare 数据机**（openEuler 24.03-SP3 + 6.12.119 裸机）。若在不支持 cpufreq 的虚机上执行，须在结果目录标注以下限制，此类数据**仅作趋势对照，不纳入 L2-bare 主数据**：

| 项目 | 原正式评测机 | 虚机实测（2026-12-10） |
|---|---|---|
| 逻辑核 | 32（P 核 0–15） | 8，只能绑 0–7 |
| 超线程 | 2 线程/核 | 1 线程/核 |
| governor | performance | 接口不存在 |
| no_turbo | 1 | 接口不存在 |
| 内核 | 6.12.119 | 6.12.119（满足） |

该虚机未暴露调频接口，`fixed_vars.applied` 为 `partial`。相关结果仅供功能验证，见[虚机环境指纹](../docs/环境实测-虚机指纹.md)。

---

## 0. 执行前确认

```bash
uname -r                  # 期望 6.12.119
nproc                     # 逻辑核总数（只作记录；绑核不用它，见下一行）
lscpu | grep -E "Model name|^CPU\(s\)"   # 记录 CPU 型号
python3 eval/summarize.py cpuset         # 本机 P 核全集，绑核用的就是它
```

记录内核、CPU 型号、逻辑 CPU 数量及 P 核集合。主实验使用 6.12.119，兼容性对照单独使用原生 6.6。

---

## 1. 依赖清单

| 环节 | 依赖或条件 |
|---|---|
| 评测与统计 | Bash、Python 3、taskset、可写结果目录 |
| Agent 联调 | 按 pyproject.toml 使用 Python ≥ 3.11 和 PyYAML ≥ 6.0，真实策略服务与 Observer |
| HTTP | nginx、支持定速请求的 wrk2 |
| 编译 | make、gcc、600 文件编译树 |
| 混合负载 | Redis 服务、redis-benchmark、sysbench |
| 环境控制 | cpupower 或平台对应的调频接口、读取和设置固定变量的权限 |
| 可选工具 | Matplotlib 和中文字体用于绘图，sysstat 用于辅助采样 |

## 2. 依赖准备

openEuler 使用已配置的 DNF 软件源或与系统版本匹配的离线包。软件包名与可执行文件名可能不同，安装后按第 3 节检查。Ubuntu 附录环境的安装示例见[运行说明](README-运行说明.md)第 3 节。记录实际使用的工具版本和二进制摘要。

### 2.1 wrk2 源码编译

HTTP 测试需要支持 `-R` 和 `--latency` 的 wrk2。以下示例在独立目录中编译。为保持组间一致，请使用相同源码提交并保留编译记录。

```bash
(
  set -eu
  build_dir=$(mktemp -d)
  git clone https://github.com/giltene/wrk2.git "$build_dir/wrk2"
  cd "$build_dir/wrk2"
  git rev-parse HEAD
  make -j"$(nproc)"
  sudo cp wrk /usr/local/bin/wrk2
)
wrk2 --help 2>&1 | head -n 3
```

若缺少 OpenSSL 或 zlib 头文件，先在 openEuler 环境中补齐对应开发包，再重新编译。

---

## 3. 采集前检查

```bash
for c in nginx wrk2 sysbench redis-server redis-benchmark python3 taskset gcc make; do
  printf '%-18s' "$c"
  command -v "$c" >/dev/null 2>&1 && echo OK || echo MISSING
done
# 仅在运行 Agent 时核对
python3 -c 'import sys, yaml; print(sys.version, yaml.__version__)'
```

缺少本轮所需依赖时暂停采集，补齐后再复核。未安装 Matplotlib 时可通过 JSON 和 CSV 查看结果。

---

## 4. 准备编译树（throughput 负载的前提）

`throughput` 负载执行固定源码树的并行编译，用来测 CPU 吞吐。默认路径
`/usr/src/ace-build-tree`，可用环境变量 `ACE_BUILD_TREE` 覆盖。

目录不存在时脚本报 `E_SRCTREE` 并退出，不会静默跳过。

生成标准编译树（**600 个 C 文件，16 核 `-j16` 约 10 秒编译耗时**）：

**原数据机外置脚本（仓库用户参照下方等价逻辑）**：

```bash
sudo bash /mnt/d/ace-make-tree.sh
```
对照组必须使用相同的源文件与 Makefile。历史正式实验使用 600 个 C 文件。调整规模会改变编译耗时及 `build_tree.source_sha256`，不同规模的结果应分组报告。

以下示例从仓库根目录执行。使用新的空目录，以免混入旧源文件或覆盖既有工程。

```bash
(
set -eu
sudo mkdir /usr/src/ace-build-tree
cd /usr/src/ace-build-tree
sudo python3 - <<'EOF'
N = 600
for idx in range(N):
    parts = ['#include <stdio.h>', '#include <math.h>', '']
    for k in range(120):
        parts.append('double g%d_%d(double x) { volatile double s=0; '
                     'for(int i=0;i<200;i++) s += sin(x*i)*cos(x+i); return s; }' % (idx, k))
    parts.append('int main(void) { volatile double t=0;')
    for k in range(120):
        parts.append('  t += g%d_%d(t);' % (idx, k))
    parts.append('  printf("%f\\n", t); return 0; }')
    open('unit_%03d.c' % idx, 'w').write('\n'.join(parts) + '\n')

objs = ' '.join('unit_%03d.o' % i for i in range(N))
makefile = (
    'CC ?= gcc\n'
    'CFLAGS ?= -O0\n'
    'OBJS = ' + objs + '\n\n'
    'all: $(OBJS)\n\n'
    '%.o: %.c\n'
    '\t$(CC) $(CFLAGS) -c $< -o $@\n\n'
    'clean:\n'
    '\trm -f *.o\n'
)
open('Makefile', 'w').write(makefile)
EOF
sudo make -j"$(nproc)"
sudo make clean
)
```

保留样例的 `-O0` 编译选项和 `volatile` 声明，以维持一致的编译工作量。
该 Makefile 只编译对象文件，每个源文件有独立的 main 函数。

检查源文件和目标文件列表，预期数量均为 600。

```bash
ls /usr/src/ace-build-tree/*.c | wc -l                              # 600
grep -o 'unit_[0-9]*\.o' /usr/src/ace-build-tree/Makefile | wc -l   # 600（OBJS 列表长度）
```

若目录已存在，请先核对文件数量和内容摘要。目录内容变化后，应重新确定比较基准。
---

## 5. 三段负载与产出指标

| 负载 | 组成 | 主要指标 | 反映什么 |
|---|---|---|---|
| latency | nginx + wrk2 定速 2500 rps | p50 / p99 / p999 微秒、`error_rate`（HTTP 非 2xx 占比）、`socket_timeout_count`、请求数 | 调度器对短任务响应性的影响 |
| throughput | `make -jN` 并行编译 | 编译总耗时、CPU 利用率（全机口径）、实际占用核数、jobs | 调度器对 CPU 吞吐的影响 |
| mixed | sysbench CPU + redis-benchmark 并发 | redis **GET** 的 p50、GET 每秒请求数、上下文切换数（覆盖全窗口） | 混合负载下的干扰与切换代价（窗口口径见下） |

三类业务分别重复 N 次，独立保存结果，跨轮统计中位数与四分位距（IQR）。

**编译指标**

- `throughput.cpu_util` 按全机 `/proc/stat` 计算。在 32 个逻辑 CPU 上绑定 16 个时，编译任务本身最多约占全机容量的 50%。其他进程也会影响全机利用率。`cpu_busy_cores` 用子进程 CPU 时间除以实际耗时，反映平均并行度。
- `throughput.jobs` 按绑核集合大小设置。例如绑定 16 个逻辑 CPU 时使用 `-j16`，避免额外并发改变对照条件。

**HTTP 指标**

- `latency.error_rate` = **HTTP 非 2xx 响应占比**（`non2xx / requests`）；wrk2 的 `requests`
  已包含非 2xx，不得把 `non2xx` 再加进分母。旧字段 `timeout_rate` 已移除。
- `latency.socket_timeout_count` 解析自 wrk2 的 `Socket errors: connect N, read N, write N, timeout N` 行，
  只取 `timeout` 数；没有该行时为 0。正式验收要求为 0，非 0 该轮作废并排查。
- `latency.p50_us` / `p99_us` / `p999_us` 是**按 `TotalCount` 在相邻采样点间线性插值**得到的
  点估计。目标分位恰好命中采样点时直接取值。分位点间距不等，直接使用上一个更高分位的值会高估延迟，影响不同策略间的比较。

- **wrk2 校准窗口**：wrk2 在前约 10.04 s（`CALIBRATE_DELAY_MS=10000` + 每线程连接错峰
  5 ms）触发 `calibrate()` 并清空延迟直方图；`-d 60` 的 `p50/p99/p999` 来自校准后约 50 s
  的 `Recorded Latency` 样本，`requests` / `error_rate` / `socket_timeout_count` 覆盖约
  60 s 请求。`Total count` 小于 `requests` 是校准清零，不是丢样本；详见 methodology §4.6。

混合负载包含三个不同的时间窗口。
60 s"，这句不成立，已按实现更正）：

| 符号 | 取值 | 由谁决定 |
|---|---|---|
| `T_sb` | `--duration`（默认 60 s） | `sysbench cpu --time` |
| `T_r` | 以 `redis_elapsed_s` 为准 | SET 和 GET 各执行 100 万次，实际耗时随请求速率变化 |
| 重叠段 | `min(T_sb, T_r)` | 两种负载同时运行的时段 |

- Redis 不单独预热。预热阶段仅运行 sysbench。正式统计的 `throughput_eps` 与 `redis_p50_us` 取自 GET，SET 结果可用于交叉检查。
- `ctx_switch_count` 统计整个测量窗口的上下文切换。Redis 与 sysbench 并发的时间随请求速率变化，因此该计数仅作趋势参考。
- 解析器按 SET 和 GET 前缀识别结果。缺少 GET 输出时返回 `E_PARSE`。

---

## 6. 固定变量（每次采集前核对）

methodology 要求：performance governor、关 turbo、绑 P 核。时长按负载类型区分（§5 于 2026-12-14 修订）：

| 负载 | 时长口径 |
|---|---|
| latency | 每轮预热 10 s + 稳态 60 s（wrk2 定速，请求持续 60 s；延迟直方图校准后约 50 s，见 methodology §4.6） |
| mixed | sysbench 预热 10 s（单负载）+ 稳态 60 s；**redis 由 `-n` 决定时长、且无预热**，两者重叠段见 §5 的窗口口径 |
| throughput | 仅首轮预热。每次先执行 make clean，再单独计时并行编译过程。 |

throughput 不补睡凑 60 s；`run_all.sh` 只在第 1 轮给它预热，其余轮次 `--warmup 0`，避免后几轮偏热压低 IQR。

```bash
sudo cpupower frequency-set -g performance

# Intel 机器关 turbo；AMD 无此节点，跳过即可
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
```

`run_all.sh` 会自行尝试设置这两项，并写进 `env-fingerprint.json` 的 `fixed_vars.applied`。
**若最终结果是 `applied=partial`，按第 10 节排查并重新采集。该批结果不纳入正式统计。**

### 绑核

原评测机使用 i9-14900HX，8 个 P 核开启超线程，对应逻辑 CPU 0–15。换机时应重新核对拓扑。不同类型核心的组合会影响耗时、利用率与尾延迟，需在实验前固定并记录。

不指定 `--cpuset` 时脚本按本机拓扑自动探测，判定顺序（前者优先）：

1. `/sys/devices/cpu_core/cpus` —— Intel hybrid PMU 暴露的 P 核列表，优先采用
2. `cpufreq/cpuinfo_max_freq` 分簇 —— 取最高频簇（容差 5%）
3. `lscpu -e` 的 MAXMHZ 分簇 —— cpufreq 不可用时采用
4. 以上均不可用时，绑定**全部核（含 E 核）**，同时在 stderr 明确提示，指纹里记
   `cpuset_source=all_cpus_fallback`、`cpuset_proof.note` 标注"若本机为大小核则不可用"

大小核平台出现该警告时，应核实 P 核编号并显式指定 `--cpuset` 重新采集。该批数据不纳入正式统计。

单独查看本机结论与证据：

```bash
python3 eval/summarize.py cpuset                  # 第一行即 taskset 可用的 cpuset
python3 eval/summarize.py cpuset --json           # 含来源、频率分簇、P/E 列表
python3 eval/summarize.py cpuset --expect 0-15    # 与本机实测不符时退出码 4
```

通过 `env-fingerprint.json` 中的 `cpuset_proof`、`cpuset_source` 和 `cpuset_matches_detected` 核对选择依据。

#### mixed 正式分核布局（2026-12-21 起）

正式 mixed（A / B / adaptive 都适用）采用：**Redis 服务端 0–7、redis-benchmark 8–15、sysbench/预热/nginx 仍 0–15**。两组必须不相交、无共享 SMT 兄弟且都在 P 核 `--cpuset` 内；换机先按现场拓扑确认，不能直接套用。

先让 Redis 服务端实际亲和到 `0-7`（服务重启后要重做；想持久化可给 redis-server 加 systemd drop-in `CPUAffinity=0-7`）：

```bash
sudo systemctl start nginx redis-server
RPID="$(systemctl show -p MainPID --value redis-server)"
for tid in /proc/"$RPID"/task/*; do sudo taskset -pc 0-7 "${tid##*/}"; done
grep -H Cpus_allowed_list /proc/"$RPID"/task/*/status   # 每个线程都应为 0-7
```

`run_all.sh` 会在启动负载前校验分核拓扑；real 模式还会通过 Redis `INFO server` 校验 `redis-server` 所有线程的 `Cpus_allowed_list`，不匹配时以退出码 4 停止。`taskset -pc <PID>` 只改主线程亲和，必须按上面循环覆盖 `/proc/$RPID/task/*` 的所有 TID（或通过 systemd 在启动前设 CPUAffinity）。

需要手动指定 CPU 集合时，使用第 7 节的 `--cpuset` 参数。

---

## 7. 分组采集

**自适应采集前提**　`run_all.sh --adaptive` 使用 `config/profiles/l2.yaml`。先将受测业务放入 `system.slice/ace-workload.scope`，核实业务进程归属，再按 [Observer 验收说明](../kernel/observer/L2-v08.md)检查连续窗口的 CPU 数据。脚本不创建该组。仅用 sleep 验证接口不能证明业务已入组。缺失目标组数据时，Agent 跳过该窗口的分类。整轮无决策时，日志校验失败。

当前配置将四类负载映射到 default。保持默认调度可以是有效决策，需结合决策记录和 `scope_missing_windows` 判断。正式矩阵的 45 个样本采自 `f6e5b53`。使用当前配置重新采集时应另建批次。

### 7.1 运行准备

在仓库根目录使用 Bash。提前核对负载服务、权限与第 6 节的 CPU 亲和性。原机使用下列布局。换机时需要同时调整总集合和两组子集，避免跨组共享物理核心。每次只执行一组，核对输出并确认恢复后再继续。单次试运行可将重复次数改为 1，独立保存。

```bash
P_CPUSET=0-15
SPLIT=(--server-cpus 0-7 --client-cpus 8-15)
```

### 7.2 主实验（6.12.119）

以下三条命令分别运行默认、固定 Rusty 和自适应组。每组运行三类业务，每类重复 5 次。基线 B 需要真实调度器权限和可执行的 scx_rusty。自适应组还需真实策略服务监听 /run/ace/policy.sock。

```bash
./eval/run_all.sh --profile l2-bare --baseline a --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"
```

```bash
sudo env SCX_BIN_DIR="${SCX_BIN_DIR:-}" ./eval/run_all.sh --profile l2-bare --baseline b --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"
```

```bash
./eval/run_all.sh --profile l2-bare --baseline b --adaptive --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"
```

自适应模式下，每轮独立启动 Agent。负载结束时检查其是否存活，随后发送 SIGTERM 并核对退出状态、决策日志和观测覆盖率。详见[运行说明](README-运行说明.md)第 6 节。

### 7.3 基线 C（原生 6.6）

单独启动原生内核，再次检查前置条件并设置第 7.1 节变量。每类业务 5 次，合计 15 个样本，不启动 Agent。结果标记 `appendix=true`，单独统计。

```bash
./eval/run_all.sh --profile l2-bare --baseline c --mode real --reps 5 --cpuset "$P_CPUSET" "${SPLIT[@]}"
```

---

## 8. 产物说明

```
results/<YYYYMMDD-HHMMSS>-<profile>-<workload>-<policy-or-adaptive>/
├── env-fingerprint.json     环境指纹（内核、CPU 型号、绑核、固定变量是否生效）
├── raw/rep-<N>.json         单轮该 workload 的原始数据（5 轮即 5 份）
├── parts/rep-<N>.json       该轮 workload 发射器的原始输出（raw 的上游，保留备查）
├── run-rep-<N>-<workload>/  仅 adaptive real：该轮 Agent 证据（汇总按 `run-*` 扫描，兼容旧 `run-01`/`run-rep-<N>`）
│   ├── decisions.jsonl      该轮决策日志（validate decisions 校验）
│   ├── agent-summary.json   该轮运行摘要（schema 0.2，含 data_quality）
│   ├── lifecycle.json       Agent 存活/退出码/validate/摘要门禁；round_status=ok|invalid
│   ├── agent.stdout.log     Agent 标准输出
│   ├── agent.stderr.log     Agent 标准错误（failed 时保留排查）
│   └── validate.log         validate decisions 输出
├── summary.json             跨轮汇总（中位数 + IQR + agent_rounds 等）
└── *.png                    满足绘图条件时生成的图表
```

**一次 `run_all.sh` 产出 3 个目录**（延迟 / 吞吐 / 混合各一个），不是 1 个。
核对各目录的环境指纹。内核、CPU 布局和控制变量应符合实验设计，策略、负载名及时间等字段按实际运行记录。
adaptive 的 invalid 轮次列入 `agent_invalid_rounds` 并通过 `reps_excluded_invalid` 从统计与 Agent 聚合中排除；`agent_rounds_valid` 只计可并入轮次。

目录名最后一段 `<policy-or-adaptive>` 同时标明基线：

| 基线 | 目录段 | 说明 |
|---|---|---|
| A | `a-eevdf` | sched_ext 不加载（原生 EEVDF） |
| B | `b-<policy>` | 固定单策略，默认 `b-scx_rusty`，可用 `--policy` 改 |
| C | `c-6.6-eevdf-appendix` | openEuler 6.6 默认内核（仅附录，summary/fingerprint 标 `appendix=true`） |
| adaptive | `adaptive` | 加 `--adaptive` 时为该值 |

---

## 9. 回传与验收

### 9.1 回传前自查

```bash
# 按终端记录逐一指定本批次的三个结果目录
read -r -p '本轮结果目录 ' D
test -f "$D/summary.json" && test -f "$D/env-fingerprint.json"

# 1. 环境指纹（在 env-fingerprint.json）
python3 -c "
import json
d = json.load(open('$D/env-fingerprint.json'))
print('kernel       =', d.get('kernel'))
print('distro       =', d.get('distro'))
print('cpuset       =', d.get('cpuset'))
print('cpu_governor =', d.get('cpu_governor'))
print('cpu_turbo    =', d.get('cpu_turbo'))
print('sched_ext    =', d.get('sched_ext_state'))
"

# 2. 固定变量是否真的生效（在 summary.json）
python3 -c "
import json
d = json.load(open('$D/summary.json'))
print('fixed_vars.applied =', d.get('fixed_vars', {}).get('applied'))
print('fixed_vars.notes   =', d.get('fixed_vars', {}).get('notes'))
"

# 3. 数据是否真实测出（在 summary.json）
python3 -c "
import json
d = json.load(open('$D/summary.json'))
print('measured =', d.get('measured'))
print('status   =', d.get('status'))
print('reps     =', d.get('reps_found'), '/', d.get('reps_expected'))
"
```

`env-fingerprint.json` 记录评测环境，`summary.json` 记录执行状态与统计结果。
验收时两个都要看。

### 9.2 环境一致性

除内核和编译器外，还需核对以下配置。

| 字段 | 取值来源 | 变了会让什么失真 |
|---|---|---|
| `kernel_cmdline` | `/proc/cmdline` | `isolcpus=` / `nosmt` / `maxcpus=` 会改变可用 CPU 集合，绑核口径随之失效 |
| `tool_versions` | nginx / wrk2 / redis-server / redis-benchmark / sysbench / make / cpupower 各取版本首行；wrk2 记为 banner + **真实二进制** `sha256:<前12位>`（跳过 PATH 上的诊断包装脚本，可用 `ACE_WRK2_BIN` 指定） | 压测工具换版本，A/B 差值可能来自工具而非调度器 |
| `nginx_config` | 优先对运行中 nginx master 的 `-c` 配置执行 `nginx -T -c`，否则默认 `nginx -T`；取 `worker_processes` + 展开全文 sha256，并记录 `config_path` | `auto` 会按 CPU 数起 worker，直接改变服务端并发与 p99；记录私有配置才能证明实际生效配置 |
| `system_state` | `systemctl is-active irqbalance` / `tuned-adm active` / THP 生效值 | 中断搬移、CPUfreq/EPP 改写、大页策略，都会给延迟尾部加一个说不清的分量 |

```bash
python3 -c "
import json
d = json.load(open('\$D/env-fingerprint.json'))
print('cmdline =', d.get('kernel_cmdline'))
print('tools   =', d.get('tool_versions'))
print('nginx   =', d.get('nginx_config'))
print('state   =', d.get('system_state'))
"
```

`scx_version` 按 `SCX_BIN_DIR/<target_policy>` 或 PATH 解析调度器二进制，不再把已安装的 `scx_rusty` 记成 `not-installed`；同组新增 `scx_binary`（真实路径 + 完整 sha256）。

记录 irqbalance、THP 和 tuned 状态，保持同组测量条件一致。

# 4. 构建可复现证据（在 env-fingerprint.json）

```bash
python3 -c "
import json
d = json.load(open('$D/env-fingerprint.json'))
print('gcc_version =', d.get('gcc_version'))
print('build_tree  =', d.get('build_tree'))
pc = d.get('p_core_proof') or {}
print('lscpu -e    =', (pc.get('lscpu_e') or [])[:4])
print('cpuset_cores=', d.get('cpuset'))
"
```

# 5. 编译耗时分布（在 summary.json）

```bash
python3 -c "
import json
d = json.load(open('$D/summary.json'))
m = d['metrics'].get('throughput.duration_s', {})
print('median =', m.get('median'), ' iqr =', m.get('iqr'))
print('values =', m.get('values'))
"
```

若耗时或波动异常，先复核编译树摘要、并行度、系统负载与原始日志。

### 9.3 主实验验收条件

以下检查适用于 6.12.119 正式矩阵。基线 C 单独核验原生 6.6 版本与附录标记。

| # | 条件 | 核验文件 | 未满足时的影响 |
|---|---|---|---|
| 1 | `env-fingerprint.json` 存在且 `kernel` 非空 | fingerprint | 缺少环境记录，数据无法归因 |
| 2 | `kernel` = `6.12.119` | fingerprint | 内核与主实验环境不一致 |
| 3 | `cpuset` = 本机 P 核全集，且 `cpuset_matches_detected=true` | fingerprint | 绑核范围与目标拓扑不一致，需复核 P 核编号 |
| 3a | 采用分核时 `mixed_placement` 与现场 `server/client/sysbench` 一致 | fingerprint / summary | Redis 服务端未绑到 server 组或跨目录配置漂移，mixed 口径不成立 |
| 4 | `fixed_vars.applied` = `true` | summary | 固定变量未满足，不能直接比较 |
| 5 | `reps_found` = `reps_expected` = 5 | summary | 轮次不全，中位数不可靠 |
| 6 | `measured` = `true` 且 `status` = `measured` | summary | 数据是占位或未测出 |

`applied` 为 `partial` 时，`fixed_vars.notes` 会写明原因（例如 `no cpufreq interface`）。
自适应各轮还需核对生命周期、决策有效性、缺窗计数和质量告警。保留原始记录，并在报告中注明排除原因。

### 9.4 结果归档

仅收录本批次的结果目录，避免合并不同内核、试运行或其他批次。记录命令、版本、CPU 拓扑、环境变化、原始数据和文件摘要。按[评测总览](README.md)第 9 节复算并核对各组样本数。

---

## 10. 报错对照表

| 报错 | 归类 | 原因与处理 |
|---|---|---|
| `E_DEPENDENCY: missing wrk2` | 依赖 | wrk2 没装到 PATH。重做 §2.1，确认 `cp` 到 `/usr/local/bin/wrk2` |
| `E_NGINX: 127.0.0.1:80 not reachable` | 服务 | nginx 没起。`sudo systemctl start nginx` |
| `E_REDIS: 127.0.0.1:6379 not reachable` | 服务 | redis 没起。`sudo systemctl start redis-server` |
| `E_REDIS_AFFINITY: ... affinity mismatch` | 服务 | mixed 分核模式下 redis-server 有线程亲和不是 `--server-cpus`。按 §6 对 `/proc/$RPID/task/*` 全部 TID 用 `taskset -pc` 绑定后重跑 |
| `E_PLACEMENT: ...` | 参数 | 分核参数缺一、重叠、越出 `--cpuset` 或共享 SMT 兄弟。按 §6 核对拓扑后修正 |
| `E_SRCTREE` | 前置 | 编译树不存在。做 §4 |
| `E_PARSE: cannot find latency percentiles` | 解析 | wrk2 版本不符预期。核对 `wrk2` 二进制 `sha256` 与构建记录，必要时按 §2.1 重编 |
| `E_PARSE: cannot parse redis-benchmark output` | 解析 | redis 版本不符预期。`redis-benchmark --version` 记录版本后反馈 |
| `E_POLICY: --adaptive requires policy_service` | 前置 | 确认策略服务已启动且套接字可访问，再执行自适应测试 |
| `invalid --profile` | 参数 | 只接受 `l1` / `l2-bare` / `l2-vm`，裸机数据机用 `l2-bare`。旧值 `l3` 可用但告警；`l2` 不再接受 |
| `E_PROFILE: --profile ... 与本机形态不符` | 参数 | profile 标签与本机 `virtualization` 不一致。裸机应为 `none`；在 VM 内须用 `l2-vm` |
| `applied=partial` | 环境 | 根据 `fixed_vars.notes` 分别排查调频策略和 Turbo 状态，满足第 6 节条件后再采集 |

发生解析错误时，保存原始输出和工具版本，确认差异原因后再决定是否重新采集。

---

## 11. 退出码

| 码 | 含义 |
|---|---|
| 0 | 成功 |
| 2 | 参数错误 |
| 3 | real 模式依赖缺失（profile 与机器形态不符、adaptive 缺 policy socket） |
| 4 | 负载依赖缺失 / 编译源树不存在（`E_DEPENDENCY`、`E_SRCTREE`） |
| 5 | 负载执行失败（warmup / build / clean / wrk2 / redis / sysbench） |
| 6 | 负载输出解析失败（`E_PARSE`，工具版本与预期不符） |

**固定变量设置失败不占用退出码**：`apply_fixed_vars` 只把 `fixed_vars.applied` 降级为
`partial` 并继续（虚机无 cpufreq 就属于这种情况），脚本不会因此中断。

真实负载失败时，脚本报告负载名称、轮次、返回码和已完成的业务数，随后停止。检查原始日志和已生成文件，未完成轮次不得作为有效样本。流程检查模式 `skeleton` 的占位数据标记为 `measured=false`。

---

## 12. 变更记录

### 12.1 评测程序与手册

| 日期 | 主要变化 |
|---|---|
| 2026-12-13 至 12-14 | 确定裸机主数据与附录边界。按业务独立存放结果，统一编译树规模、绑核检查、延迟分位插值与失败处理。 |
| 2026-12-15 至 12-18 | 补充 HTTP 错误率、超时统计、基线状态检查和逐轮 Agent 日志。 |
| 2026-12-20 | 校正调度器与 wrk2 二进制识别，记录运行中 nginx 的实际配置。 |
| 2026-12-21 | 新增 Redis 服务端与压测客户端分核参数，校验线程亲和性和跨组拓扑。 |
| 2026-12-21 | `a820e38` 增加跨基线汇总与 mixed 专项审计。前者复算正式矩阵，后者核对独立诊断包。 |
| 2026-12-21 | `0f27cb1` 增加计划停止检查。负载结束时核验 Agent 存活，结合退出码、决策校验和观测覆盖率判定本轮是否有效。 |

### 12.2 影响复现的配置与证据更新

以下日期按仓库提交记录列出。实验采集时间和实测版本以[各批次归档](../docs/experiments/README.md)为准。

| 日期 | 关联变更与复现影响 |
|---|---|
| 2026-12-22 | `b0ed55f`、`7579db0` 分别归档 6.12 正式矩阵 45 个样本和原生 6.6 兼容对照 15 个样本。两批独立统计。 |
| 2026-12-22 | `349fdaa` 启用工作负载组分类。使用当前 L2 配置时需核对业务实际入组和局部 CPU 观测，见 §7。 |
| 2026-12-23 | `03ef00c` 同步接口契约 v0.8。`2cfa347` 将 L2 四类策略映射到 default。当前配置与正式采集版本 `f6e5b53` 不同。 |
| 2026-12-24 | `946f58e` 归档 Observer 五窗、网络探针及 R2 回收复验。R2 的强制终止记录与后续 R3.1 正常退出记录须分别引用。 |
| 2026-12-26 | `e625b1e`、`6c2781d` 补齐 D7、cgroup、B4 和 Route B 验收材料。两份报告引用同一批 60 次 HTTP 测量。 |
| 2026-12-26 | `c547c91` 补充两池隔离、LAVD 六对对照及 R3.1 回收明细，增加实验导航和归档文件换行保护。 |
