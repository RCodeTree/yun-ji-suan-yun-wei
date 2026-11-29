# K8s 阶段经验总结（podCIDR 续篇 + CLI 部署）

> 背景：kubeadm 三节点集群（v1.37.2，1 control-plane + 2 worker）。基础网络已修好（详见《flannel pod cidr not assigned 排障经验》）。
> 本阶段目标：**先用 CLI 把操作方式摸熟，再过渡到 YAML 声明式编写**。
> 学习节奏：知识点 + 实例 + 可选练习，练习与打卡自行决定。

---

## 一、podCIDR 续篇：重复分配与"不可修改"红线

### 1.1 现象：patch 被 K8s 拒绝

修复 flannel 时手动补的 podCIDR，woker2 被误填成和 woker1 一样。想 patch 纠正时报错：

```text
Error from server (Invalid): node "debian-woker2" is invalid:
spec.podCIDR: Forbidden: must not change podCIDR once set to a valid non-empty value
```

### 1.2 根因：这是保护机制，不是 bug

`spec.podCIDR` 是节点网络的"身份证"。一旦被 kube-controller-manager 分配并写入**有效非空值**，K8s 就**禁止再修改**——运行中改它会导致 CNI 路由和已有 Pod IP 全部失效。

> **教训**：podCIDR 只能在"从未分配"阶段一次性写对；写错后没有 patch 这条路。

### 1.3 当前现状（只读确认）

```bash
cd ~
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

```text
debian        = 10.244.0.0/24
debian-woker1 = 10.244.1.0/24
debian-woker2 = 10.244.1.0/24   ← 与 woker1 重复，正确应为 10.244.2.0/24
```

> 节点名 `debian-woker1/woker2` 缺 `r` 是历史遗留，暂不修改。

### 1.4 潜在影响（为什么可以先不管）

- flannel 通过 etcd 协调 subnet lease，一般不会真的分配出两个相同 Pod IP。
- 但两个节点声明同一网段，跨节点路由存在隐患：跨节点 Service 访问、Pod 互访可能"时通时不通"。
- 学习阶段可先跳过；一旦出现上述症状，回查这里。

### 1.5 两条路径（需自行决策，不替你决定）

**路径 A：跳过，继续学习（适合当前阶段）**

保持现状，直接做 Service 跨节点访问验证。若后续出现"时通时不通"，再回头处理。

**路径 B：彻底修复（删除节点重新加入）**

⚠️ **生产高危操作警告！** 会驱逐节点上全部 Pod、删除节点对象、执行 `kubeadm reset`，不可逆。即使是测试集群，先确认：

- [ ] 集群可随时重建，或已有快照
- [ ] woker2 上没有有状态数据（当前只有 nginx Pod）
- [ ] 已知 join 命令与 token 获取方式

执行前只读确认节点上有什么：

```bash
kubectl get pods -A -o wide | grep debian-woker2
```

确认只有 my-nginx 的 Pod 和 DaemonSet 后，修复流程：

```bash
# 控制面上：驱逐 → 删除节点对象
kubectl drain debian-woker2 --ignore-daemonsets --delete-emptydir-data
kubectl delete node debian-woker2

# 在 woker2 节点上：重置（高危，确认目标节点后再执行）
kubeadm reset -f
sudo rm -rf /etc/cni/net.d /var/lib/cni/

# 控制面上：生成新的 join 命令
kubeadm token create --print-join-command

# 在 woker2 节点上：执行上一步输出的 join 命令
kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

**为什么这样能治本**：controller-manager 已启用 `--allocate-node-cidrs`，节点重新加入时会自动分配到新的 `10.244.2.0/24`，flannel 随之重建。**回滚预案** = 重新执行 join 把节点加回集群。

---

## 二、CLI 部署 Deployment / Service 肌肉记忆

### 2.1 最小闭环（已跑通并验证）

```bash
# 1. 创建 Deployment（1 个 nginx）
kubectl create deployment my-nginx --image=nginx

# 2. 扩缩容到 3 副本
kubectl scale deployment my-nginx --replicas=3

# 3. 观察三层对象关系
kubectl get deploy,rs,pod -o wide

# 4. 暴露 Service（ClusterIP）
kubectl expose deployment my-nginx --port=80 --type=ClusterIP

# 5. 验证 Service 是否真正关联到 Pod（铁证）
kubectl get endpoints my-nginx
```

### 2.2 三层对象关系（必须建立的心智模型）

```text
Deployment（my-nginx）
  └─ ReplicaSet（my-nginx-<pod-template-hash>）   负责副本数
       └─ Pod × 3                                 实际跑容器
```

- 三层通过 **label** 和 **pod-template-hash** 关联。
- `kubectl get deploy,rs,pod -o wide` 一次看全，是日常排查的起手式。
- 实测：3 个 Pod IP 均为 `10.244.x.x`，分散在 worker 节点上（由 flannel 真实分配）。

### 2.3 Service 与 Endpoints

- `kubectl expose` 创建的 Service 拿到 ClusterIP（如 `10.108.28.15`）。
- Service 靠 **label selector** 匹配 Pod；`Endpoints` 列出后端 Pod IP:Port，是 **Service 生效的铁证**。
- 实测输出：`10.244.1.4:80, 10.244.1.5:80, 10.244.1.7:80`。
- `Endpoints v1` 在 K8s v1.33+ 已标记 deprecated，底层实际由 **EndpointSlice** 承载。

---

## 三、关键认知清单（本次最重要的收获）

1. **Node Ready ≠ 集群可用**。`Ready` 只表示 kubelet 能和 apiserver 通信；Pod 间能否通信完全取决于 CNI。判断集群真正可用的标准是 **flannel + CoreDNS 都 Running**。
2. **两个网段要分清**：
   - **Pod IP**（`10.244.x.x`）：flannel 真实分配，落在节点 podCIDR 内。
   - **ClusterIP**（`10.96.0.0/12`）：kube-proxy 维护的虚拟 IP，不对应真实网卡。
3. **podCIDR 是"一次性写入"字段**：未分配时才能补，写错后不能 patch，只能删节点重新加入。
4. **Service 是否生效看 Endpoints**，不看 Service 本身有没有创建出来。
5. **不要在生产用 `kubectl edit/apply` 手动改**：走 GitOps（ArgoCD/Flux）+ PR 流水线，一切变更皆在 Git。

---

## 四、网段速查表

| 网段 | 用途 | 分配者 | 是否真实存在 |
| -- | -- | -- | -- |
| `10.244.0.0/16` | Pod 网络（每节点一个 /24） | flannel + kube-controller-manager | 真实，可 ping |
| `10.96.0.0/12` | Service ClusterIP | kube-apiserver 分配、kube-proxy 维护 | 虚拟，不 ping |
| 节点 podCIDR | 单节点 Pod 子网 | kube-controller-manager | 写入 `node.spec.podCIDR` |

---

## 五、可选练习（自行决定是否做）

1. 用 `kubectl describe pod <pod名>` 看清 Events，练习从事件定位 Pod 卡在哪一步。
2. 从集群内临时 Pod curl `my-nginx`，验证 Service 跨节点访问（做题前先想：podCIDR 重复会不会导致时通时不通？）。
3. 把 `kubectl create deployment` + `expose` 这套命令，逐个翻译成等价 YAML，为下一阶段做衔接。

---

## 六、相关文档

- 《flannel pod cidr not assigned 排障经验》—— podCIDR **未分配**的根因与修复
- 本篇 —— podCIDR **重复/不可修改** + CLI 部署经验
