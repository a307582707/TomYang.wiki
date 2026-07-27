# 可观测性与运维：Metrics/日志/监控

稳定的生产集群离不开可观测性。本仓库提供了监控与日志相关清单，其中部分为**历史归档（禁止直接部署）**：

- Metrics Server（归档反例）：[`k8s/archived/metrics-server/`](https://github.com/a307582707/TomYang/tree/master/k8s/archived/metrics-server) — 见 [ARCHIVED.md](https://github.com/a307582707/TomYang/blob/master/k8s/archived/ARCHIVED.md)
- Prometheus 栈（历史参考）：[`k8s/ExtraAddons/prometheus/`](https://github.com/a307582707/TomYang/tree/master/k8s/ExtraAddons/prometheus)
- EFK（归档反例）：[`k8s/archived/efk/`](https://github.com/a307582707/TomYang/tree/master/k8s/archived/efk)
- 现代示例基线：[`examples/current/observability/`](https://github.com/a307582707/TomYang/tree/master/examples/current/observability)

排查路径实践见 [SRE-04](SRE-04-可观测性落地-慢请求端到端追踪)；GPU / 推理告警见 [AIDC-01](AIDC-01-智算推理交付与运维)。

## 1. 最小可用方案
建议先落地（**使用现网发行版或 `examples/current`，勿 apply 归档目录**）：
1. Metrics Server（CPU/内存基础指标，正式 kubelet 鉴权）
2. Prometheus + Grafana（长期监控 + 面板 + PVC）

## 2. Prometheus 栈要点
历史目录结构（`k8s/ExtraAddons/prometheus/`）：
- `operator/`：Prometheus Operator（**CRD 需另装**）
- `prometheus/`：Prometheus 实例
- `alertmanager/`：Alertmanager（告警组件；目录名已与组件名对齐）
- `node-exporter/` & `kube-state-metrics/`
- `grafana/`
- `servicemonitor/`、`kube-service-discovery/`

建议：
- 先启用 node-exporter + kube-state-metrics
- 按需启用 servicemonitor
- 规划存储与保留策略（建议外接存储）
- 完整限制见仓库 [`docs/audits/observability-completeness.md`](https://github.com/a307582707/TomYang/blob/master/docs/audits/observability-completeness.md)
- 密钥注入示例（虚构）：[`examples/current/security/`](https://github.com/a307582707/TomYang/tree/master/examples/current/security)

## 3. 日志系统（EFK）
旧 EFK 已迁至：
`k8s/archived/efk/`（**禁止部署**）

现网请选用现行日志方案；对照旧目录仅作结构参考。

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
- Dashboard / Weave Scope 等危险清单见 `k8s/archived/`，勿作为安装入口
