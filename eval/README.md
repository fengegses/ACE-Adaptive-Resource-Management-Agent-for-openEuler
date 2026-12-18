# eval 评测与数据交付

C 负责裸机环境、真实测试执行、数据采集和结果报告。本目录保留评测脚本与结果处理工具。当前进度是 V6 首次裸机完整联调取得 23/23 PASS，已上传联调报告和整理数据；正式性能采集方案仍待对齐。

## 当前进度与资料

2026-12-18，在 openEuler 24.03 LTS-SP3、Linux 6.12.119、SCX v1.0.10 环境完成 V6 独立工具联调。它覆盖八项前置、一次 Agent 闭环、四组线程诊断、九轮业务试跑及清理，共 23 项。

- Windows 匹配归档复核返回 0，429 份原始文件摘要一致。
- 程序末读显示 sched_ext 为 disabled、无活动 ops，Observer 恢复并产生新记录，原 no_turbo 值恢复，私有 scope 和 socket 已移除。
- 现场照片未记录原 shell 退出码及退出后独立人工读回，保留缺证；离线复核退出码不能替代原运行退出码。
- 九轮业务每格仅一次，数据用于联调和问题定位，不计入正式性能样本。

| 资料 | 内容 |
| --- | --- |
| [可编辑 Word 报告](../docs/experiments/v6/裸机联调结果（报告&分析）.docx) | 完整结果、分析、图表与限制 |
| [rounds.csv](../docs/experiments/v6/data/rounds.csv) | loop、四组诊断和九轮业务的 14 轮指标 |
| [comparison.csv](../docs/experiments/v6/data/comparison.csv) | 九轮业务相对默认模式的指标变化 |
| [agent.csv](../docs/experiments/v6/data/agent.csv) | 八轮 Agent 的分类统计与质量 |
| [actions.csv](../docs/experiments/v6/data/actions.csv) | 14 次实际策略请求 |
| [windows.csv](../docs/experiments/v6/data/windows.csv) | 301 个实际消费的分类窗口 |
| [tools.csv](../docs/experiments/v6/data/tools.csv) | 工具命令、起止时间及退出码 |

候选入口 SHA256 为 `a0bbd4394f7d5086623310f33ccbead0da9f3de5599bb07739b5db888a069011`，载荷 SHA256 为 `daf2265ecb267f0f97ebdc677e8d0a77bc359ac1bb4bf13b6ad45db98d0d5cfa`。这些是文件摘要。V6 锁定团队对象为 `3a1dd8aed032f081d275c22910f5dee1dc2e257a`。报告和六张 CSV 的归档提交为 `e359916`。

实际入口、离线依赖和完整原始日志由 C 保留。本分支当前未纳入 V6 独立控制器，不能通过执行本分支旧脚本复现“23 项 V6”。

## 正式比较的实验线

按团队 [main 方法学 v0.5 的固定版本](https://github.com/fengegses/project3328599/blob/902ac83fb404911fee878d076a008795e84f7569/docs/methodology.md)说明目标。该引用用于说明依据，不表示本分支已经合入对应代码或协议。

| 实验线 | 配置 | 用途 |
| --- | --- | --- |
| 基线 A | 同机 openEuler 24.03 SP3、6.12.119，sched_ext 不加载，默认 EEVDF | 主性能基准 |
| 基线 B | 同机同内核，固定 scx_rusty，全程不切换 | 区分固定策略与自适应选择的效果 |
| 自适应 | 同机同内核，Agent 根据真实观测选择策略 | 验证动态选择的效果 |
| 基线 C | openEuler 原生 6.6，L2-stock | 兼容性与降级证据，不进入主性能比较 |

主数据来自 C 的 L2-bare；L2-vm 是预演，Ubuntu L3 是跨发行版附录。不同内核的 EEVDF 不完全可比，主结论以基线 A 为准，6.6 只作兼容性对照。

正式主矩阵为三类业务 × A、B、自适应 × 每格至少五次，共至少 45 个有效样本。预热、失败及提前停止分别保留。6.6 最小兼容冒烟单独安排，无法启动时记录 BLOCKED 并协调 A 承接，不用它阻塞主数据机上的其他工作。旧基线 A 数据先核版本与口径，再决定能否复用。

## 本分支现有工具的实际状态

以下描述来自当前 eval 分支代码，不能视为正式采集已获许可。

| 文件 | 当前能力与边界 |
| --- | --- |
| [run_all.sh](run_all.sh) | 支持 --profile l1、l2、l3，--baseline a、b、c，--adaptive，--reps，--mode skeleton 或 real。默认 skeleton，profile 默认 l3；当前不接受 l2-bare。每个 rep 内顺序执行 latency、throughput、mixed。 |
| [workloads](workloads/) | latency 为 nginx + wrk2，throughput 为编译，mixed 为 sysbench + Redis。指标须以实际 runner 为准。 |
| [summarize.py](summarize.py) | 环境指纹、结果合并与统计汇总。 |
| [plots](plots/) | 从汇总结果生成图表。 |
| [运行说明](README-运行说明.md) | 保留旧操作说明，引用前需对照当前代码和团队协议。 |

当前 --adaptive 路径检查策略服务 socket、寻找外部决策日志并校验，不能据此声称脚本已经负责每轮 Agent 的完整启停。固定 Rusty 的自动启停、基线状态检查和逐 workload、逐 rep 的 Agent 生命周期仍需与维护方核对。参数标签不能代替内核与实际策略读回。

本分支 [docs/methodology.md](../docs/methodology.md) 仍是旧版，与 main v0.5 存在环境及协议差异。正式脚本与方法学应在确认维护分工后统一，本次仅更新说明。

## 数据口径与当前限制

- **HTTP**：V6 为 2500 rps、8 线程、64 连接，10 秒预热后测量 60 秒。三轮延迟直方图均比总请求少 25,088 条，校准口径查清前不引用尾延迟结论。本分支旧 timeout_rate 按非 2xx 比例计算，不能当作 socket 超时率；拟议 error_rate 和 socket_timeout_count 尚需代码与协议同步。
- **编译**：主指标是 clean 后构建完成时间，按自然结束，不补睡到 60 秒。全机 CPU 利用率不能替代分配核心利用率。V6 编译使用 16 个任务，分类为 latency 与当前全机分母及排队规则一致。
- **Redis 混合**：报告 GET 吞吐与 P50，并单列 SET。Redis 按请求数自然结束，V6 并发区间约 18–24 秒；全机上下文切换覆盖约 60 秒，不能当作并发段开销。sysbench 单独预热，Redis 没有单独预热。
- **自适应**：V6 使用规则路由，学习、资源控制与性能回归验证关闭。HTTP、Redis 计时阶段为 idle 并用 Simple，编译为 latency 并用 Rusty。服务内部未记录的短暂异常退出仍无法排除。
- **可比性**：本次每格一次且顺序固定，无统计收益结论。固定 Rusty 与自适应 Redis GET 吞吐单次观测分别比默认低约 20.2% 和 21.3%，需要诊断后再作归因。

windows.csv 的 whole 字段标识完整计时消费窗口，util_pct 为全机百分比，ace_slice_us 来自父组。actions.csv 的 ms 为服务报告耗时。tools.csv 的大整数时间戳建议按文本导入，避免电子表格精度损失。seconds 的窗口在 Redis 行为并发交集，ctx_switch_count 仍覆盖约 60 秒。

## 下一阶段协作与采集条件

| 负责人或协作方 | 待确认内容 |
| --- | --- |
| A | 工件、watchdog、cpu.weight 与旧 skeleton 警告；实际 CPU 拓扑及落核；主动停止与意外退出的可追溯证据；必要时承接 6.6 冒烟。 |
| B | 分类目标、利用率分母、策略映射及数据契约；正式 harness 维护方案和每轮 Agent 生命周期；无 Agent 基线的验收记录方式。具体脚本维护分工待团队确认。 |
| C | 已有基线 A 复用核对；HTTP 样本口径；Redis 时段；正式矩阵、轮换顺序、原始证据与复算。 |
| 共同决定 | 服务端实际绑核，irqbalance、tuned、THP 的目标状态和恢复；是否补固定 Simple 的 Redis 诊断；冻结正式版本和授权范围。 |

数据机 CPU 集合按实测拓扑确定，不照抄其他机器。记录 governor、turbo、温度、降频、内存和 swap，保证对比条件一致。每次执行记录原 shell 退出码、恢复文件和人工关键读回，恢复或导出不明时停止追加并留存现场。

正式结果保留逐轮环境指纹、原始工具输出、失败原因、摘要以及适用的决策日志和 Agent 摘要。基线没有 Agent 时按团队确认的等价记录方式留档。占位 skeleton 不进入报告；单轮联调不替代重复测量。

文档、图表、演示视频与 PPT 使用同一证据口径，明确实机动作、联调观测和正式结论的边界。原始日志、机器信息、镜像及离线依赖不默认纳入仓库，另行归档和按需提供。
