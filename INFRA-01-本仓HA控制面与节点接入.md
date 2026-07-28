# 本仓 HA 控制面与节点接入

对照 [TomYang](https://github.com/a307582707/TomYang) 清单搭建 Keepalived + HAProxy + 静态 Pod 控制面，并接入 worker。

> **本文是本仓操作权威手册。** 其他 Wiki 页（含 `01-控制面…`、历史搭建长文）仅作概念或归档参考；端口、路径、文件名以本文与仓库文件为准。
> 架构概念可参见 [01-控制面高可用架构与启动流程](01-控制面高可用架构与启动流程)。

> 清单镜像标签偏旧（apiserver `v1.11.1`、etcd `v3.3.9`）。新集群必须先替换为目标版本再执行。

## 0. 架构与目录对应

```text
kubectl / 客户端
        │
     VIP (Keepalived)
        │  :8443
     HAProxy (tcp)
        │
   kube-apiserver x N  (:5443)
        │
      etcd 集群
```

| 组件 | 仓库路径 |
|------|----------|
| 证书 CSR 模板 | [`k8s/pki/`](https://github.com/a307582707/TomYang/tree/master/k8s/pki) |
| etcd 配置 / 静态 Pod | [`k8s/master/etc/etcd/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/etc/etcd)、[`manifests/etcd.yml`](https://github.com/a307582707/TomYang/blob/master/k8s/master/manifests/etcd.yml) |
| HAProxy / Keepalived | [`k8s/master/etc/haproxy/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/etc/haproxy)、[`k8s/master/etc/keepalived/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/etc/keepalived) |
| apiserver / CM / scheduler | [`k8s/master/manifests/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/manifests) |
| 审计 / Secret 加密 | [`k8s/master/audit/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/audit)、[`k8s/master/encryption/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/encryption) |
| bootstrap / RBAC | [`k8s/master/resources/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/resources)（含 `bootstrap-token-secret.yml`） |
| master systemd | [`k8s/master/systemd/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/systemd)（与静态 Pod **二选一**，勿双跑） |
| worker kubelet | [`k8s/node/`](https://github.com/a307582707/TomYang/tree/master/k8s/node) |
| CNI / DNS | [`k8s/addons/`](https://github.com/a307582707/TomYang/tree/master/k8s/addons)（CoreDNS / Calico / Flannel；`metrics-server`/`kube-dns` 仅为 stub→[`archived`](https://github.com/a307582707/TomYang/tree/master/k8s/archived)） |
| 占位符目录 | [`docs/placeholders/`](https://github.com/a307582707/TomYang/tree/master/docs/placeholders)（`CATALOG.md` / `catalog.json`） |
| 配置渲染 | [`scripts/render/render.sh`](https://github.com/a307582707/TomYang/blob/master/scripts/render/render.sh) |
| 镜像拉取（空气墙） | [`pull.sh`](https://github.com/a307582707/TomYang/blob/master/pull.sh) |

## 1. 规划与占位符

至少 3 台 master + 1 个 VIP。替换清单中的占位符：

| 占位符 | 含义 | 出现位置 |
|--------|------|----------|
| `{{ VIP }}` | 控制面入口地址 | apiserver `--advertise-address`、keepalived、`check_haproxy.sh` |
| `{{ etcd_servers }}` | etcd 客户端 URL 列表 | apiserver |
| `{{ etcd_initial_cluster }}` | etcd 初始成员 | `etc/etcd/config.yml` |
| `{PUBLIC_IP}` / `{HOSTNAME}` | 本机地址与主机名 | etcd 配置 |
| `{TOKEN_ID}` / `{TOKEN_SECRET}` | bootstrap token | `resources/bootstrap-token-secret.yml` |
| `{{ interface }}` | VIP 绑定网卡 | keepalived |
| `{{ HAPROXY_STATS_BIND }}` | HAProxy stats 监听地址（非 `0.0.0.0`） | `etc/haproxy/haproxy.cfg` |
| `{{ HAPROXY_STATS_USER }}` / `{{ HAPROXY_STATS_PASSWORD }}` | HAProxy stats 基本认证 | `etc/haproxy/haproxy.cfg`（见 `docs/placeholders/`） |

建议先写一张表（节点名、IP、角色、VIP、网卡），再用 [`scripts/render/render.sh`](https://github.com/a307582707/TomYang/blob/master/scripts/render/render.sh) 批量渲染（输出默认 `.rendered/`，勿把真实密钥写回 Git）。

## 2. 证书

模板在 `k8s/pki/*.json`，用 cfssl 签发后分发：

```text
/etc/kubernetes/pki/     # ca、apiserver、sa、front-proxy*
/etc/etcd/ssl/           # etcd-ca、etcd 服务端/客户端
```

签发顺序：

1. `ca`、`etcd-ca`、`front-proxy-ca`
2. `apiserver`（SAN 必须含 VIP、各 master IP、`kubernetes` 等 DNS）
3. `etcd`、`front-proxy-client`、`admin`、`controller-manager`（CSR：`controller-manager-csr.json`）、`scheduler`、`kube-proxy`、`kubelet`（如预签）
4. ServiceAccount 密钥对 `sa.pub` / `sa.key`

相关说明见 [02-证书、鉴权与审计策略](02-证书、鉴权与审计策略)。

## 3. 启动顺序

### 3.1 系统层

1. 安装容器运行时与 kubelet（单元见 `k8s/master/systemd/`）
2. 关闭 swap；核对时间同步（证书与 etcd 选举依赖时钟）
3. `kubelet-conf.yml` 中 `staticPodPath: /etc/kubernetes/manifests`

### 3.2 etcd

1. 渲染 `k8s/master/etc/etcd/config.yml` → `/etc/etcd/config.yml`
2. 放置 `manifests/etcd.yml` → `/etc/kubernetes/manifests/etcd.yml`
3. 验收：

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/ssl/etcd-ca.pem \
  --cert=/etc/etcd/ssl/etcd.pem \
  --key=/etc/etcd/ssl/etcd-key.pem \
  endpoint health
```

三节点均 `healthy` 后再继续。

### 3.3 Keepalived + HAProxy

本仓约定：

- HAProxy **frontend** 监听 **`:8443`**（含 `0.0.0.0` 与 `127.0.0.1`）
- **backend `k8s-api`** 转发到各 master 的 kube-apiserver **`:5443`**（清单 `--secure-port=5443`）；模板中 `server` 行需按节点补齐，例如 `server m1 <IP>:5443 check`
- stats 使用 `bind {{ HAPROXY_STATS_BIND }}:8006`（默认示例 `127.0.0.1`），账密使用占位符（禁止弱口令）；限制管理网 / ACL — 见 [`haproxy-stats-hardening.md`](https://github.com/a307582707/TomYang/blob/master/examples/current/security/haproxy-stats-hardening.md)
- Keepalived 通过 `check_haproxy.sh` 探测 `https://VIP:8443/`

步骤：

1. 渲染 `etc/haproxy/haproxy.cfg`，在 `backend k8s-api` 中补齐各 master 的 `server …:5443` 行
2. 渲染 `etc/keepalived/keepalived.conf` 与 `check_haproxy.sh`
3. 放置对应静态 Pod（`manifests/haproxy.yml`、`manifests/keepalived.yml`）或改为宿主机 systemd（二选一，勿双跑；模式说明见仓内 `docs/runbooks/control-plane-deployment-mode.md`）
4. 确认 VIP 只出现在一台 master：

```bash
ip addr show | grep <VIP>
curl -k https://<VIP>:8443/healthz
```

### 3.4 kube-apiserver

放置 `manifests/kube-apiserver.yml`，确认：

- `--advertise-address={{ VIP }}`
- `--etcd-servers=` 指向已健康成员
- 审计与加密文件已落盘：`/etc/kubernetes/audit-policy.yml`、`encryption.yml`

```bash
curl -k https://127.0.0.1:5443/healthz
curl -k https://<VIP>:8443/healthz
```

### 3.5 controller-manager / scheduler

放置：

- `manifests/kube-controller-manager.yml`（含 `--leader-elect=true`、`--cluster-cidr=10.244.0.0/16`）
- `manifests/kube-scheduler.yml`

生成并放置各自 kubeconfig（指向 VIP:8443）。

## 4. 集群引导对象

在能访问 VIP 的管理机上：

```bash
kubectl apply -f k8s/master/resources/kubelet-bootstrap-rbac.yml
kubectl apply -f k8s/master/resources/apiserver-to-kubelet-rbac.yml
# 替换 TOKEN 后
kubectl apply -f k8s/master/resources/bootstrap-token-secret.yml
```

## 5. Worker 接入

对照 [`k8s/node/`](https://github.com/a307582707/TomYang/tree/master/k8s/node)：

1. 安装运行时 + kubelet
2. 下发 CA：`/etc/kubernetes/pki/ca.pem`
3. 编写 `bootstrap-kubelet.kubeconfig`（server=`https://VIP:8443`，token 为 bootstrap）
4. 放置 `kubelet-conf.yml` 与 systemd drop-in `10-kubelet.conf`
5. `systemctl enable --now kubelet`
6. 节点 `Ready` 后安装 CNI（`k8s/addons/calico` 或 `flannel`）与 CoreDNS

```bash
kubectl get csr
kubectl get node -o wide
kubectl -n kube-system get pod -o wide
```

## 6. 验收清单

- [ ] etcd 三节点 healthy，无频繁 leader 切换
- [ ] VIP 可漂移；停主节点后 `curl -k https://VIP:8443/healthz` 仍成功
- [ ] `kubectl get cs` / 控制面 Pod Running
- [ ] 至少 1 个 worker Ready；测试 Pod 能分配 IP、解析 `kubernetes.default`
- [ ] 审计日志有写入；Secret 加密配置已生效（按你们版本验证方式）

## 7. 常见失败

| 现象 | 优先检查 |
|------|----------|
| VIP 起不来 / 双主 | keepalived 网卡名、`unicast_peer`、优先级；是否两台都 MASTER |
| `healthz` 通但 kubectl 认证失败 | admin kubeconfig 的 CA/证书；server URL 是否 VIP:8443 |
| apiserver CrashLoop | etcd 证书路径、`--etcd-servers`、磁盘权限 `/etc/kubernetes/pki` |
| 节点一直 NotReady | CNI 未装；见 [SRE-08 Node NotReady 根因图谱](SRE-08-深度专题-Node-NotReady根因图谱) |
| 节点 DiskPressure | 镜像与日志盘；智算场景还要看模型缓存盘，见 [AIDC-01](AIDC-01-智算推理交付与运维) |
| 国内拉不动镜像 | 使用 [`pull.sh`](https://github.com/a307582707/TomYang/blob/master/pull.sh) 或私有仓库预热 |

## 8. 相关文档

- [01-控制面高可用架构与启动流程](01-控制面高可用架构与启动流程)
- [02-证书、鉴权与审计策略](02-证书、鉴权与审计策略)
- [04-节点与运行时：kubelet 配置实践](04-节点与运行时：kubelet 配置实践)
- [05-可观测性与运维：Metrics-日志-监控](05-可观测性与运维：Metrics-日志-监控)

## 9. 现代清单与 Runbook

控制面搭建完成后，工作负载与可观测性请走 **现代基线**，勿与 `k8s/archived/` 混用：

| 用途 | 主仓入口 |
|------|----------|
| 总览 | [`examples/current/README.md`](https://github.com/a307582707/TomYang/blob/master/examples/current/README.md) |
| metrics-server | [`metrics-server-skeleton.yml`](https://github.com/a307582707/TomYang/blob/master/examples/current/observability/metrics-server-skeleton.yml) |
| Ingress | [`examples/current/ingress/`](https://github.com/a307582707/TomYang/tree/master/examples/current/ingress) |
| 日志 | [`observability/logging/`](https://github.com/a307582707/TomYang/tree/master/examples/current/observability/logging) |
| 监控 | [`monitoring-stack-skeleton/`](https://github.com/a307582707/TomYang/tree/master/examples/current/observability/monitoring-stack-skeleton) |

运维 Runbook（证书、etcd、静态 Pod / systemd 双模式）：

| 主题 | 文档 |
|------|------|
| etcd 备份恢复 | [`docs/runbooks/etcd-backup-restore.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/etcd-backup-restore.md) |
| 证书轮换 | [`docs/runbooks/certificate-rotation.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/certificate-rotation.md) |
| 控制面部署模式 | [`docs/runbooks/control-plane-deployment-mode.md`](https://github.com/a307582707/TomYang/blob/master/docs/runbooks/control-plane-deployment-mode.md) |
