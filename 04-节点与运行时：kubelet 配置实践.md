# 节点与运行时：kubelet 配置实践

kubelet 是节点的总指挥，直接影响 Pod 生命周期、资源隔离与稳定性。
本仓库提供了 master 与 node 的 systemd 单元和配置模板。

worker 接入步骤见 [INFRA-01](INFRA-01-本仓HA控制面与节点接入)；NotReady 现场手册见 [SRE-08](SRE-08-深度专题-Node-NotReady根因图谱)。

## 1. 关键文件位置
- systemd 单元：
  - [`k8s/master/systemd/`](https://github.com/a307582707/TomYang/tree/master/k8s/master/systemd)
  - [`k8s/node/systemd/`](https://github.com/a307582707/TomYang/tree/master/k8s/node/systemd)
- kubelet 配置：
  - [`k8s/master/etc/kubelet/kubelet-conf.yml`](https://github.com/a307582707/TomYang/blob/master/k8s/master/etc/kubelet/kubelet-conf.yml)
  - [`k8s/node/etc/kubelet/kubelet-conf.yml`](https://github.com/a307582707/TomYang/blob/master/k8s/node/etc/kubelet/kubelet-conf.yml)

## 2. 启动参数与职责
典型参数示例（见 `10-kubelet.conf`）：
- `--kubeconfig`：客户端认证
- `--config`：kubelet 配置文件
- `--network-plugin=cni`：启用 CNI
- `--pod-infra-container-image`：pause 镜像

建议：
- kubelet 与容器运行时的 cgroup driver 保持一致
- 配置合理的系统保留与驱逐策略

## 3. 节点加入流程（高层）
1. 生成或下发 bootstrap token
2. kubelet 用 token 申请 CSR
3. 管理员审批 CSR
4. kubelet 获取证书并完成注册

## 4. Node 标签与隔离
通过 `--node-labels` 标记节点角色：
```
--node-labels=node-role.kubernetes.io/master=''
```

配合 taint/toleration 可以限制业务 Pod 调度到控制面。

## 5. 常见问题
- kubelet 启动失败：
  - 检查 systemd unit 与环境变量
  - 检查证书与 kubeconfig 路径
- Pod 创建但一直 Pending：
  - 检查 CNI 与 kube-proxy
  - 检查节点是否 Ready

## 6. 运维建议
- kubelet 日志需要统一采集与告警
- 配置 `evictionHard` 防止磁盘爆满
- 容器运行时升级需与 kubelet 版本兼容
