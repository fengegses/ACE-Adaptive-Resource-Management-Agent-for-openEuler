# ACE 实验导航

**适用版本**　`66f7ac7`（2026-12-26）。各批次实测版本以原始记录为准。

正式矩阵用于评价业务性能。配对诊断用于比较特定候选，功能验收用于核实控制与恢复行为。各组数据独立统计。仅需复算正式数据时，请参阅[复算命令与判定标准](../../eval/README.md#9-正式矩阵跨基线对比汇总)。

|要回答的问题|证据入口|可以引用的结论|
|---|---|---|
|自适应能否改善业务|[正式矩阵](formal-f6e5b53/README.md) · [分布与告警](formal-f6e5b53/comparison.md)|f6e5b53，6.12.119，45 样本。相对同批默认，HTTP p99 +1.60%，编译耗时 +0.14%，mixed GET −4.17%。该版规则路由未改善上述主指标。|
|原生 6.6 能否运行三类业务|[基线 C](baseline-c-20261222/README.md)|6.6 裸机默认调度 15 样本，只作兼容性附录。|
|两池或 LAVD 是否有收益|[配对诊断](l2-bare-supplement-20261226/README.md)|各 6 对。两池 GET、SET 均下降约 2.19%。LAVD p50 −7.04%，p99 +0.86%。|
|卸载、局部观测和网络标记是否有效|[R5、R2](l2-bare-r5-r2-20261224/README.md) · [R3.1](l2-bare-supplement-20261226/reap-r31.csv)|scope 五窗匹配，隔离网络验证 DSCP 52/4。LAVD 由残留子进程到强制终止回收，再到六轮正常退出。|
|自研调度器、资源写入与 Agent 联调|[测量与复核 #67](l2-bare-e3-d7-20261226/README.md) · [实现与验收 #68](ace-b4-route-b/README.md)|两个 PR 引用同一批扫描，合计 60 次 HTTP 测量。五档时间片均未降低配对 p99 中位数。两项已合入 c1acfa0。|

## 早期联调资料

早期 V6 联调的[六张数据表与报告](https://github.com/fengegses/ACE-Adaptive-Resource-Management-Agent-for-openEuler/tree/7effa4a712726baf42d55cb4c2daad477228c8c6/docs/experiments/v6)保存在历史提交中。该批每个组合测量一次，用于核查联调流程和分类窗口，不纳入正式矩阵。

## 两条兼容路径

原生 6.6 裸机对照使用默认调度，仅采集三类业务。独立的 B5 虚机试验验证不支持的策略请求会被拒绝，五窗回放中发生一次预期失败并进入降级状态。虚机试验未覆盖完整 systemd 安装和实时业务负载。

B5 使用 `c2e562d`，相关修复见 [PR #65](https://github.com/fengegses/ACE-Adaptive-Resource-Management-Agent-for-openEuler/pull/65)。外部证据包 `ACE-B5-stock66-evidence.zip` 的 SHA256 为 `3a12bcfd3f3db4a6e8100cad36eb55e26efe1174a221b302535230b73f31ce7c`。

## 复核顺序

1. 对照版本、环境指纹、负载布局和指标方向。正式 A/B 对应默认和固定 Rusty，配对诊断中的字母只在本批有效。
2. 在含 `SHA256SUMS` 的目录执行 `sha256sum -c SHA256SUMS`。正式矩阵可从归档中的各组摘要复算，再以 `samples.csv` 分组核对。配对诊断先算每对相对变化，再取中位数。
3. 引用结果时标注实测提交，并保留数据质量告警。后续配置与奖励机制未在原 45 个样本上重新测试，功能验收结果不用于估算性能增益。
