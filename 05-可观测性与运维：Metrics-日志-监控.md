# 可观测性与运维：Metrics/日志/监控

稳定的生产集群离不开可观测性。本仓库提供了常见的监控与日志组件清单：

- Metrics Server：[`k8s/addons/metric-server/`](https://github.com/a307582707/TomYang/tree/master/k8s/addons/metric-server)
- Prometheus 栈：[`k8s/ExtraAddons/prometheus/`](https://github.com/a307582707/TomYang/tree/master/k8s/ExtraAddons/prometheus)
- EFK：[`k8s/ExtraAddons/efk/`](https://github.com/a307582707/TomYang/tree/master/k8s/ExtraAddons/efk)

排查路径实践见 [SRE-04](SRE-04-可观测性落地-慢请求端到端追踪)；GPU / 推理告警见 [AIDC-01](AIDC-01-智算推理交付与运维)。

## 1. 最小可用方案
建议先落地：
1. Metrics Server（CPU/内存基础指标）
2. Prometheus + Grafana（长期监控 + 面板）

## 2. Prometheus 栈要点
目录结构：
- `operator/`：Prometheus Operator
- `prometheus/`：Prometheus 实例
- `alertmanater/`：告警组件
- `node-exporter/` & `kube-state-metrics/`
- `grafana/`

建议：
- 先启用 node-exporter + kube-state-metrics
- 按需启用 servicemonitor
- 规划存储与保留策略（建议外接存储）

## 3. 日志系统（EFK）
EFK 目录：
`k8s/ExtraAddons/efk/`

建议：
- 日志采集选择 fluentd/fluendbit
- ES 与 Kibana 做资源隔离与持久化
- 对高频日志做过滤与降噪

## 4. 告警策略建议
推荐从以下场景起步：
- 节点 NotReady
- etcd 高延迟 / 失败率
- apiserver 5xx
- 磁盘/内存接近阈值

## 5. 运维经验
- 监控先行，告警适度
- 关注控制面与 etcd 的 SLO
- 监控体系需要“分层”：节点、集群、业务
