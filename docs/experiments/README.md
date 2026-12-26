# ACE 实验导航

先看正式矩阵，再看诊断与兼容性。功能通过、异常恢复和业务性能是三个独立结论。

|要回答的问题|证据入口|可以引用的结论|
|---|---|---|
|自适应能否改善业务|[正式矩阵](formal-f6e5b53/README.md) · [分布与告警](formal-f6e5b53/comparison.md)|f6e5b53，6.12.119，45 样本。相对同批默认，HTTP p99 +1.60%，编译耗时 +0.14%，mixed GET −4.17%。该版规则路由未改善主指标。|
|默认内核能否跑负载|[基线 C](baseline-c-20261222/README.md)|6.6 裸机默认调度 15 样本，只作兼容性附录。|
|两池或 LAVD 是否有收益|[配对诊断](l2-bare-supplement-20261226/README.md)|各 6 对。两池 GET、SET 均下降约 2.19%。LAVD p50 −7.04%，p99 +0.86%。|
|卸载、局部观测和网络标记是否有效|[R5、R2](l2-bare-r5-r2-20261224/README.md) · [R3.1](l2-bare-supplement-20261226/reap-r31.csv)|scope 五窗匹配，隔离网络验证 DSCP 52/4。LAVD 由残留子进程到强杀回收，再到六轮正常退出。|
|自研调度器、资源写入与 Agent 联调|[测量与复核 #67](l2-bare-e3-d7-20261226/README.md) · [实现与验收 #68](ace-b4-route-b/README.md)|两个 PR 引用同一批扫描，合计 60 次 HTTP 测量。五档时间片均未降低配对 p99 中位数。两项已合入 c1acfa0。|

## 两条兼容路径

基线 C 未运行 Agent。另有 A 侧 B5 虚机降级冒烟，见 [#65](https://github.com/fengegses/ACE-Adaptive-Resource-Management-Agent-for-openEuler/pull/65) 相关修复。A 侧 ACE-B5-stock66-evidence.zip 的 fixed.log 与 agent.log 对应 c2e562d，原生 6.6 临时 initramfs 环境拒绝不支持的调度策略，回放五窗时有一次预期失败并进入降级，服务正常结束。未验证完整 systemd 安装或实时负载。原包 SHA256 为 `3a12bcfd3f3db4a6e8100cad36eb55e26efe1174a221b302535230b73f31ce7c`，不随本索引分发。

## 复核顺序

1. 对照版本、环境指纹、负载布局和指标方向。正式 A/B 对应默认和固定 Rusty，配对诊断中的字母只在本批有效。
2. 在含 SHA256SUMS 的目录执行 `sha256sum -c SHA256SUMS`。正式矩阵从 samples.csv 分组复算，保留质量警告。诊断按配对计算，避免跨批相除。
3. 引用结果时注明实测提交。后续配置、奖励和调度器变化未在原 45 样本上重跑。不得由功能冒烟推算性能。
