# 网络与服务发现（CNI & DNS & kube-proxy）

K8s 网络核心由三部分组成：
1. Pod 网络（CNI）
2. Service 转发（kube-proxy）
3. 集群 DNS（CoreDNS）

本仓库已提供 Calico/Flannel、kube-proxy、CoreDNS 的基础清单：
[`k8s/addons/`](https://github.com/a307582707/TomYang/tree/master/k8s/addons)。
节点网络类 NotReady 见 [SRE-08](SRE-08-深度专题-Node-NotReady根因图谱)。

## 1. CNI 选择与部署
目录：
- Calico：[`k8s/addons/calico/v3.1/`](https://github.com/a307582707/TomYang/tree/master/k8s/addons/calico/v3.1)
- Flannel：[`k8s/addons/flannel/`](https://github.com/a307582707/TomYang/tree/master/k8s/addons/flannel)

选型建议：
- **Calico**：策略能力强，适合生产
- **Flannel**：部署简单，适合快速验证

落地要点：
- CNI 二进制路径：`/opt/cni/bin`
- CNI 配置路径：`/etc/cni/net.d`
- Pod CIDR 与节点规划要一致

## 2. kube-proxy 与 Service
kube-proxy 负责 Service 到 Pod 的转发与负载均衡。
相关清单位于：
`k8s/addons/kube-proxy/`

关键点：
- iptables 模式稳定且成熟
- ipvs 模式性能更好，但依赖内核模块
- 需保证 `clusterCIDR` 与 `serviceCIDR` 配置一致

## 3. CoreDNS 服务发现
CoreDNS 清单位于：
`k8s/addons/coredns/`

推荐配置：
- 单独 namespace（如 `kube-system`）
- 对外 DNS 查询可设置上游
- 监控 qps 与缓存命中率

## 4. 常见问题排查
1. Pod 间不通：
   - 检查 CNI Pod 状态
   - 检查 `/etc/cni/net.d` 配置
2. Service 不通：
   - 检查 kube-proxy 是否正常
   - 查看 iptables/ipvs 规则
3. DNS 解析失败：
   - 检查 CoreDNS Pod
   - 查看 `kubectl -n kube-system logs coredns-*`

## 5. 经验建议
- 先稳定 CNI，再引入 NetworkPolicy
- 尽量避免跨网段复杂路由
- 为 DNS 和 kube-proxy 配置资源保障
