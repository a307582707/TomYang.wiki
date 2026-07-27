# 智算推理交付与运维

上海海曦技术场景下，一体机 / 智算节点从到货验收、推理服务上线到日常故障处置的实践记录。  
厂商中立：驱动与运行时以「主机可见 GPU → 容器内可见 GPU → 推理探针通过」为验收主线。

## 0. 交付目标

| 阶段 | 完成标准 |
|------|----------|
| 到货验收 | 主机 `nvidia-smi` / 国产卡等效工具可见全部加速卡；PCIe、驱动、固件版本记录在案 |
| 运行时就绪 | 容器内可见同等 GPU；device plugin 或等价注入工作正常 |
| 推理就绪 | 健康检查与首 token / 整句延迟达到合同或内部基线 |
| 交接 | 监控、告警、模型与数据盘路径、回滚方式书面移交 |

## 1. 到货验收 Runbook

### 1.1 硬件与驱动

```bash
# NVIDIA 示例；国产卡替换为厂商工具
lspci | grep -iE 'nvidia|3d|vga'
nvidia-smi -L
nvidia-smi --query-gpu=name,driver_version,memory.total,pcie.link.gen.current --format=csv
```

记录：

- 卡数、型号、显存
- 驱动版本与 CUDA / 运行时库版本是否匹配镜像标签
- 是否存在 ECC / Xid 历史错误（`nvidia-smi -q` 或厂商日志）

### 1.2 容器运行时与设备注入

```bash
# 确认 runtime 已配置 GPU
# containerd / docker 配置因栈而异，以「容器内能看到卡」为准
kubectl get node <gpu-node> -o json | jq '.status.allocatable | with_entries(select(.key|test("gpu|nvidia|amd|iluvatar|cambricon"; "i")))'
kubectl describe node <gpu-node> | sed -n '/Allocatable/,/Capacity/p;/Conditions/,/Addresses/p'
```

失败常见原因：驱动与 toolkit 版本不一致、device plugin 未部署、节点污点未容忍、运行时未指向 nvidia/厂商 hook。

### 1.3 推理探针

最小验收：

1. 拉起单副本推理服务（固定模型与量化档）
2. 调用健康接口与一条短 prompt
3. 记录：首 token 延迟、端到端延迟、显存占用峰值、GPU 利用率

```text
验收不通过条件（示例）：
- 容器内 GPU 数 < 主机可见数
- 连续 3 次健康检查失败
- 空载显存异常打满（泄漏或错误加载多份权重）
```

## 2. 容量与成本口径

推理成本不能只看「卡买了多少」，要看有效吞吐。

| 指标 | 用途 |
|------|------|
| 并发会话数 / 队列深度 | 是否该扩副本或限流 |
| tokens/s（input+output 分开） | 吞吐与计价 |
| 显存占用与碎片 | 能否再塞请求 / 是否该重启回收 |
| GPU SM 利用率 | 空转浪费 vs 算力打满 |
| 单位 token 成本 | 月费用 / 月产出 token |

实践建议：

1. 网关层做队列与超时，避免把过载打到模型进程 OOM
2. 批处理大小与最大并发做成可配置，并与显存水位联动告警
3. 模型缓存盘、日志盘、系统盘分离；缓存盘满会表现为加载失败或节点 DiskPressure（参见 [SRE-08](SRE-08-深度专题-Node-NotReady根因图谱)）

## 3. 典型故障

### 3.1 GPU 节点 NotReady

分流：

| 信号 | 处理方向 |
|------|----------|
| 普通 DiskPressure / MemoryPressure | 按 [SRE-08](SRE-08-深度专题-Node-NotReady根因图谱) |
| kubelet 正常但 GPU allocatable 为 0 | device plugin / 驱动 / toolkit |
| 驱动加载失败、Xid 刷屏 | 硬件或驱动；隔离节点，换卡或降驱动回滚 |
| 仅推理 Pod Pending `Insufficient nvidia.com/gpu` | 配额、碎片、被其它任务占满 |

```bash
kubectl describe node <node> | egrep -i 'gpu|taint|pressure|ready'
journalctl -u kubelet -n 100 --no-pager
# 主机侧
dmesg -T | egrep -i 'xid|nvrm|gpu' | tail
```

### 3.2 驱动与运行时不匹配

现象：主机 `nvidia-smi` 正常，容器内报错 `CUDA driver version is insufficient` 或库找不到。

处置：

1. 对齐主机驱动 ↔ toolkit ↔ 镜像内 CUDA 最低要求
2. 重建节点或滚动更新 device plugin
3. 将「驱动-工具包-镜像」组合写入交付基线表，禁止现场临时混搭

### 3.3 模型缓存盘打满

现象：新模型拉取失败、推理 Pod Evicted、节点 DiskPressure。

```bash
df -h /var/lib/containerd /models /data
du -xh /models 2>/dev/null | sort -h | tail
kubectl describe node <node> | grep -A2 DiskPressure
```

止血：清理旧模型版本与失败半拉缓存；扩容独立数据盘；限制单节点缓存模型数量。  
根治：模型仓库集中化 + 节点本地 LRU；磁盘 75%/85% 告警。

## 4. 发布与回滚（推理）

与通用金丝雀不同，推理变更常绑模型权重：

1. **配置 / 镜像** 与 **权重版本** 分开变更
2. 先暗流量或单卡金丝雀，看首 token 与错误率，再放量
3. 回滚优先切回上一权重目录或上一 Deployment revision，避免「半新半旧」

相关发布原则见 [SRE-05](SRE-05-发布与回滚-金丝雀误判与数据库迁移)。

## 5. 监控与告警（最低集）

| 告警 | 级别 |
|------|------|
| GPU 节点 NotReady > 2min | Sev-1 |
| allocatable GPU = 0 且节点 Ready | Sev-2 |
| 推理网关 5xx / 超时率超基线 | Sev-1 |
| 显存 > 90% 持续 10min | Sev-2 |
| 模型缓存盘 > 85% | Sev-2 |
| 驱动/Xid 错误计数上升 | Sev-2 |

大盘需同时有：节点 GPU、推理 RED、队列深度、token 计量。只有主机 CPU 监控不够。

## 6. 交接清单

- [ ] 硬件与驱动基线表（含序列号）
- [ ] 运行时与 device plugin 版本
- [ ] 模型路径、校验和、可用版本列表
- [ ] 网关地址、鉴权方式、限流参数
- [ ] 监控面板与告警接收人
- [ ] 回滚步骤（镜像 / 权重 / 配置）各一份
- [ ] 已知限制（最大并发、上下文长度、不支持的特性）

## 7. 相关文档

- [AI-05-部署与治理-成本-性能-安全](AI-05-部署与治理-成本-性能-安全)
- [SRE-08-深度专题-Node-NotReady根因图谱](SRE-08-深度专题-Node-NotReady根因图谱)
- [SRE-03-容量与成本-集群费用下降38%](SRE-03-容量与成本-集群费用下降38%)
- [INFRA-01-本仓HA控制面与节点接入](INFRA-01-本仓HA控制面与节点接入)
