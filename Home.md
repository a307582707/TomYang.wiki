# TomYang Wiki

上海海曦技术 · 智算基础设施 / 运维与平台工程实践沉淀。

代码仓：[a307582707/TomYang](https://github.com/a307582707/TomYang)（清单与示例）  
本 Wiki：操作结论与复盘正文（单一阅读入口）。

## 推荐阅读顺序

1. **现代基线：** [examples/current](https://github.com/a307582707/TomYang/tree/master/examples/current)（现网骨架）→ 下文「现代 vs 历史」
2. **INFRA：** [INFRA-01](INFRA-01-本仓HA控制面与节点接入) → [01 控制面 HA](01-控制面高可用架构与启动流程) → [02 证书](02-证书、鉴权与审计策略) → [04 kubelet](04-节点与运行时：kubelet 配置实践) → [03 网络](03-网络与服务发现（CNI & DNS & kube-proxy）) → [05 可观测性组件](05-可观测性与运维：Metrics-日志-监控)
3. **SRE：** [SRE-01](SRE-01-生产事故复盘-磁盘压力导致节点NotReady) → [SRE-08](SRE-08-深度专题-Node-NotReady根因图谱) → [SRE-04](SRE-04-可观测性落地-慢请求端到端追踪) → [SRE-05](SRE-05-发布与回滚-金丝雀误判与数据库迁移) → [SRE-03](SRE-03-容量与成本-集群费用下降38%) → [SRE-02](SRE-02-架构决策-为什么不上Istio与全量Helm) → [SRE-06](SRE-06-平台化自服务-从工单到GitOps) → [SRE-07](SRE-07-安全与权限-CI泄漏Token应急)
4. **AIDC / AI：** [AIDC-01](AIDC-01-智算推理交付与运维) → [AI-05](AI-05-部署与治理-成本-性能-安全) →（可选入门）AI-01～04 见附录
5. **历史归档：** [历史文章归档](历史文章归档)

## 现代 vs 历史（边界）

| 区域 | 路径 | 用途 |
|------|------|------|
| **现代基线** | [`examples/current/`](https://github.com/a307582707/TomYang/tree/master/examples/current) | `apps/v1`、Ingress v1、可观测性 skeleton；**推荐 apply 前改占位符** |
| 历史教材 | [`k8s/`](https://github.com/a307582707/TomYang/tree/master/k8s) | 1.11 时代自建流程；EOL API / 镜像 |
| 禁止部署 | [`k8s/archived/`](https://github.com/a307582707/TomYang/tree/master/k8s/archived) | Dashboard 匿名 RBAC、EFK privileged、**旧 metrics-server insecure 抓取** 等反例 |

**操作步骤以 [INFRA-01](INFRA-01-本仓HA控制面与节点接入) 为准**；清单正文在代码仓，Wiki 不复制长文回主仓。

### 现代 skeleton 速查

| 组件 | 主仓路径 |
|------|----------|
| metrics-server | [`metrics-server-skeleton.yml`](https://github.com/a307582707/TomYang/blob/master/examples/current/observability/metrics-server-skeleton.yml) |
| Ingress | [`examples/current/ingress/`](https://github.com/a307582707/TomYang/tree/master/examples/current/ingress) |
| 日志（Fluent Bit） | [`observability/logging/`](https://github.com/a307582707/TomYang/tree/master/examples/current/observability/logging) |
| 监控栈 | [`monitoring-stack-skeleton/`](https://github.com/a307582707/TomYang/tree/master/examples/current/observability/monitoring-stack-skeleton) |

### Runbook（主仓，blob 链接）

| 主题 | 文档 |
|------|------|
| etcd 备份恢复 | [`etcd-backup-restore.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/etcd-backup-restore.md) |
| 证书轮换 | [`certificate-rotation.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/certificate-rotation.md) |
| 控制面双模式 | [`control-plane-deployment-mode.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/control-plane-deployment-mode.md) |

## 运维与平台工程

- [SRE-01-生产事故复盘-磁盘压力导致节点NotReady](SRE-01-生产事故复盘-磁盘压力导致节点NotReady)
- [SRE-02-架构决策-为什么不上Istio与全量Helm](SRE-02-架构决策-为什么不上Istio与全量Helm)
- [SRE-03-容量与成本-集群费用下降38%](SRE-03-容量与成本-集群费用下降38%)
- [SRE-04-可观测性落地-慢请求端到端追踪](SRE-04-可观测性落地-慢请求端到端追踪)
- [SRE-05-发布与回滚-金丝雀误判与数据库迁移](SRE-05-发布与回滚-金丝雀误判与数据库迁移)
- [SRE-06-平台化自服务-从工单到GitOps](SRE-06-平台化自服务-从工单到GitOps)
- [SRE-07-安全与权限-CI泄漏Token应急](SRE-07-安全与权限-CI泄漏Token应急)
- [SRE-08-深度专题-Node-NotReady根因图谱](SRE-08-深度专题-Node-NotReady根因图谱)

## 基础设施与本仓手册

对照仓库清单的搭建、证书与排障步骤（**操作以 INFRA-01 为准**）：

- [INFRA-01-本仓HA控制面与节点接入](INFRA-01-本仓HA控制面与节点接入)
- [01-控制面高可用架构与启动流程](01-控制面高可用架构与启动流程)
- [02-证书、鉴权与审计策略](02-证书、鉴权与审计策略)
- [03-网络与服务发现（CNI & DNS & kube-proxy）](03-网络与服务发现（CNI & DNS & kube-proxy）)
- [04-节点与运行时：kubelet 配置实践](04-节点与运行时：kubelet 配置实践)
- [05-可观测性与运维：Metrics-日志-监控](05-可观测性与运维：Metrics-日志-监控)

## 智算与推理交付

- [AIDC-01-智算推理交付与运维](AIDC-01-智算推理交付与运维)
- [AI-05-部署与治理-成本-性能-安全](AI-05-部署与治理-成本-性能-安全)

## 附录与历史

见 [历史文章归档](历史文章归档)。
