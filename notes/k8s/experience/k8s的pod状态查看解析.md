
---

# Kubernetes 集群状态分析报告

> **适用对象**：K8s 初学者
> **分析依据**：`kubectl get pods -o wide --all-namespaces` 命令输出截图

## 📌 一、 执行的命令解析

```bash
kubectl get pods -o wide --all-namespaces
```
*   `kubectl get pods`：获取集群中的所有 Pod（K8s 中最小的可部署计算单元）。
*   `-o wide`：以“宽”格式输出，额外显示 Pod 的 IP 地址和所在的 Node（节点）。
*   `--all-namespaces`（可简写为 `-A`）：查看所有命名空间下的 Pod。默认情况下，系统组件和业务 Pod 是隔离在不同命名空间中的。

---

## 📊 二、 核心字段说明

| 字段名 | 含义 | 新手关注点 |
| :--- | :--- | :--- |
| **NAMESPACE** | 命名空间 | 逻辑隔离分区。如 `kube-system` 放系统组件，`kube-flannel` 放网络组件。 |
| **NAME** | Pod 名称 | 命名规律通常能看出它的工作负载类型（如带有 `ds` 通常是 DaemonSet）。 |
| **READY** | 就绪状态 | `1/1` 表示 Pod 内有 1 个容器，且已准备就绪提供服务。 |
| **STATUS** | 状态 | `Running` 表示正在运行中。 |
| **RESTARTS** | 重启次数 | **⚠️ 核心指标**，运行时间（AGE）长但重启次数多，说明容器内部有异常在不断崩溃重启。 |
| **AGE** | 存活时间 | Pod 已经创建了多久。 |
| **IP** | Pod IP | 分配给该 Pod 的集群内部虚拟 IP。 |
| **NODE** | 宿主机节点 | Pod 被调度（分配）到了哪台物理/虚拟机上。 |

---

## 🏗️ 三、 集群架构与资源关系

从 `NODE` 列可以看出，当前集群是一个 **单 Master + 双 Worker** 的架构：
*   👑 **`debian`**：主节点（Master / Control Plane）。
*   👷 **`debian-worker1`**：工作节点 1。
*   👷 **`debian-worker2`**：工作节点 2。

### 1. `kube-system` 命名空间（K8s 的大脑与神经）
该空间运行着 K8s 最核心的组件，它们主要分布在主节点 `debian` 上：

*   **控制面静态 Pod（核心组件）**：
    *   `etcd-debian`：K8s 的数据库，保存集群所有状态。
    *   `kube-apiserver-debian`：集群的 API 网关，所有请求的入口。
    *   `kube-controller-manager-debian`：负责集群的控制器逻辑。
    *   `kube-scheduler-debian`：负责决定 Pod 应该分配到哪个 Node 上。
    *   *注：名字后缀是 `-debian`，是因为这是通过 kubeadm 部署的静态 Pod，名字与节点名绑定。*
*   **网络代理（DaemonSet）**：
    *   `kube-proxy-xxx`：你看它们的 NODE 列，**每个节点上都有一个**。它负责实现 K8s 的 Service 网络规则。
*   **DNS 服务（Deployment）**：
    *   `coredns-xxx`：集群内部的 DNS 服务器，让 Pod 之间可以通过名字互相访问。这里有两个副本，都跑在 `debian` 节点上。

### 2. `kube-flannel` 命名空间（集群的血管）
*   **Pod**：`kube-flannel-ds-mgh28`、`kube-flannel-ds-nrqv8`、`kube-flannel-ds-rzmzh`。
*   **资源关系**：这是 Flannel 网络插件。名字中带有 `ds`（DaemonSet），并且 NODE 列显示它在 `debian`、`debian-worker1`、`debian-worker2` 上各有一个。
*   **作用**：**DaemonSet** 的特性就是确保集群里的每一个节点都运行一个该 Pod 的副本。它的作用是打通不同节点上的 Pod 网络，让它们能够互相通信。

---

## ⚠️ 四、 异常诊断与排错建议

虽然图中所有 Pod 的 `STATUS` 都是 `Running`，但**绝对不能忽略 `RESTARTS`（重启次数）这一列！**

### 🚨 严重异常：Flannel 网络组件疯狂重启
*   `kube-flannel-ds-mgh28`：重启了 **30 次**（61分钟前）
*   `kube-flannel-ds-nrqv8`：重启了 **108 次**（62分钟前）
*   `kube-flannel-ds-rzmzh`：重启了 **29 次**（62分钟前）

**分析**：这是非常不健康的状态。Flannel 在反复崩溃和重启。常见原因包括：
1.  防火墙未关闭（如 firewalld, ufw）。
2.  内核模块未加载（如 `br_netfilter`）。
3.  多网卡环境下，Flannel 找不到正确的网卡（需要指定 `--iface`）。

**排查建议命令**：
```bash
# 查看具体报错原因（看 Events 部分）
kubectl describe pod kube-flannel-ds-nrqv8 -n kube-flannel

# 查看容器日志
kubectl logs kube-flannel-ds-nrqv8 -n kube-flannel
```

### 💡 次要注意：控制面组件少量重启
*   `etcd`、`apiserver` 等重启了 2~6 次不等。
*   **分析**：如果是刚初始化集群不久，可能是修改配置导致的正常重启；但需持续观察，如果重启次数随时间不断增加，需警惕主节点资源（CPU/内存）是否不足。

---

## 📝 五、 总结
1.  当前集群拓扑为：**1 Master (`debian`) + 2 Worker (`debian-worker1`, `debian-worker2`)**。
2.  核心控制面组件（etcd, apiserver 等）和 DNS 组件运行在主节点。
3.  `kube-proxy` 和 `flannel` 作为 **DaemonSet**，成功覆盖了所有节点。
4.  **首要待办**：立刻去排查 `kube-flannel` 频繁重启的问题，否则集群内的跨节点网络通信会存在严重隐患。