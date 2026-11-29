# flannel "pod cidr not assigned" 排障经验

> 场景：kubeadm 搭建三节点 K8s 集群（v1.37.2），节点全部 Ready，但 flannel 全线 CrashLoopBackOff、CoreDNS 卡 ContainerCreating 两天以上。
> 结论先行：**节点未分配 podCIDR，flannel 的 kube-subnet-mgr 读不到子网，直接退出。**

---

## 一、现象

```text
kubectl get nodes
NAME            STATUS   ROLES           AGE     VERSION
debian          Ready    control-plane   2d18h   v1.37.2
debian-worker1  Ready    <none>          47h     v1.37.2
debian-worker2  Ready    <none>          47h     v1.37.2
```

**节点全部 Ready，但网络其实是瘫的：**

| 组件 | 状态 | 细节 |
| -- | -- | -- |
| flannel（DaemonSet，每节点一个） | Error / CrashLoopBackOff | 重启 18 / 95 / 17 次 |
| CoreDNS | ContainerCreating | 2d18h 从未启动，0 重启 |

flannel 日志关键行：

```text
E1129 ... main.go:384] Error registering network: failed to acquire lease: node "debian" pod cidr not assigned
```

---

## 二、根因：因果链

```text
kubeadm init 没带 --pod-network-cidr=10.244.0.0/16
        ↓
kube-controller-manager 没启用 --allocate-node-cidrs
        ↓
节点加入集群时，node.spec.podCIDR 一直是空的
        ↓
flannel 的 kube-subnet-mgr 读 node 的 podCIDR → 读不到
        ↓
报 "pod cidr not assigned" → flannel 退出
        ↓
CNI 全线失效 → CoreDNS 卡 ContainerCreating
```

flannel 的 kube-subnet-mgr 模式，依赖**每个节点的 `spec.podCIDR`** 已分配；而这个字段要由 kube-controller-manager 在启动 `--allocate-node-cidrs --cluster-cidr` 时才会写入。缺了它，flannel 拿不到子网租约，直接退出。

---

## 三、关键认知（本次最重要的教训）

> **Node Ready ≠ 集群可用。**

`Ready` 只表示 kubelet 能与 apiserver 通信；**Pod 之间能不能通信，完全取决于 CNI**。CNI 挂了，节点再 Ready 也是"有骨架没血管"——任何业务 Pod 都会像 CoreDNS 一样永远卡在 `ContainerCreating`。

**判断集群是否真正可用的标准：看 CNI Pod（flannel）+ CoreDNS 是否 Running**，而不是只看 `kubectl get nodes`。

---

## 四、诊断命令（全部只读）

```bash
# 1. flannel 崩溃日志（最关键，一眼定位）
kubectl -n kube-flannel logs <flannel-pod> --previous --tail=80

# 2. 节点 Pod CIDR 是否已分配（空 = 本问题）
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR

# 3. flannel 配置的网段（确认与 patch 的网段一致）
kubectl -n kube-flannel get cm kube-flannel-cfg -o jsonpath='{.data.net-conf\.json}'

# 4. 内核前置条件（三个节点都要查）
lsmod | grep -E 'br_netfilter|overlay'
sysctl net.bridge.bridge-nf-call-iptables net.ipv4.ip_forward
ls -la /etc/cni/net.d/
```

---

## 五、修复步骤（治本 + 治标）

### ⚠️ 前置：先备份（回滚预案）

```bash
sudo cp /etc/kubernetes/manifests/kube-controller-manager.yaml \
        /etc/kubernetes/manifests/kube-controller-manager.yaml.bak
```

### 第 1 步：治本 —— controller-manager 启用 CIDR 自动分配

编辑 `/etc/kubernetes/manifests/kube-controller-manager.yaml`，在 `spec.containers[0].command` 列表**追加两行**：

```yaml
    - --allocate-node-cidrs=true
    - --cluster-cidr=10.244.0.0/16
```

> 保存后 kubelet 检测到静态 Pod 清单变化，会**自动重启** controller-manager（等约 30 秒），无需手动重启。

### 第 2 步：治标 —— 给三个现有节点手动补 podCIDR

```bash
kubectl patch node debian         -p '{"spec":{"podCIDR":"10.244.0.0/24"}}'
kubectl patch node debian-worker1 -p '{"spec":{"podCIDR":"10.244.1.0/24"}}'
kubectl patch node debian-worker2 -p '{"spec":{"podCIDR":"10.244.2.0/24"}}'
```

> **两个都要做**：改 controller-manager 让「以后加节点自动分配」，patch 是给「已经加入的现有节点补上」，缺一不可。

---

## 六、验证（全部只读）

```bash
# 1. flannel 变 Running（-w 持续观察，Ctrl+C 退出）
kubectl -n kube-flannel get pods -w

# 2. 三个节点都有 podCIDR
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR

# 3. CoreDNS 从 ContainerCreating 恢复为 Running（网络通的标志）
kubectl -n kube-system get pods
```

**预期**：flannel 三个 Running → CoreDNS 两个 Running → 集群真正可用。

---

## 七、回滚预案

```bash
sudo cp /etc/kubernetes/manifests/kube-controller-manager.yaml.bak \
        /etc/kubernetes/manifests/kube-controller-manager.yaml
```

还原后 kubelet 自动重启 controller-manager 回到原样。

---

## 八、速查表

| 现象 | 根因 | 解决 |
| -- | -- | -- |
| flannel 报 `pod cidr not assigned` | kubeadm init 没带 `--pod-network-cidr` | 改 controller-manager + patch 节点 |
| Node Ready 但 CoreDNS 卡 ContainerCreating | CNI 未工作 | 先修 flannel |
| 节点有 podCIDR 但仍不通 | 网段不匹配 / 内核模块未加载 / 防火墙 | 逐项排查 |

---

## 九、总结

1. **搭集群第一步就带 `--pod-network-cidr=10.244.0.0/16`**，这是 flannel 能工作的大前提。
2. **排障先看 CNI Pod 日志**——`failed to acquire lease / pod cidr not assigned` 指向的是"节点没分配网段"，不是 flannel 本身坏了。
3. **`Ready` 会骗人**——判断集群是否真正可用，看 CNI Pod（flannel）和 CoreDNS 是否 Running。
4. 修改静态 Pod 清单前**必先备份**，回滚 = 还原备份文件。
