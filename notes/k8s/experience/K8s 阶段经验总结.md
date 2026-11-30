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

### 1.3 初始现状

```text
debian        = 10.244.0.0/24
debian-woker1 = 10.244.1.0/24
debian-woker2 = 10.244.1.0/24   ← 与 woker1 重复
```

> 节点名 `debian-woker1/woker2` 缺 `r` 是历史遗留，暂不修改。

### 1.4 实操过程：真正的问题比"重复"更深

按"删节点重新加入"的思路修复（drain → delete node → `kubeadm reset` → 重新 join），节点成功回到集群，但 **`podCIDR` 变成 `<none>`**，flannel 继续 `CrashLoopBackOff`。由此引出真正的根因链：

```text
kube-controller-manager 日志：Warning: skipping controller="node-ipam-controller"
        ↓
运行中的 CM 进程里没有 --allocate-node-cidrs / --cluster-cidr
（虽然磁盘上的 manifest 文件里明明写着）
        ↓
node-ipam-controller 不启动 → 永远不分配 podCIDR
        ↓
新节点 podCIDR 为空 → flannel "pod cidr not assigned"
```

**一个此前一直被掩盖的事实**：`debian` 和 `woker1` 的 podCIDR 是当初手工 `patch` 上去的，**CM 的自动分配从来没工作过**。所以"节点重建后拿不到网段"不是重建失败，而是把一直存在的隐患暴露了出来。

### 1.5 最终根因：manifest 目录被 `.bak` 污染

排查过程逐一排除了：`staticPodPath` 配置、systemd drop-in 覆盖、文件 YAML 语法、软链、finalizer 卡死、Pod 名冲突。最后锁定：

> **`/etc/kubernetes/manifests/` 里存在 `kube-controller-manager.yaml.bak`（完整的清单副本）。**
> kubelet 的 file source 会解析目录下**所有**文件，把 `.bak` 也当成一个静态 Pod。两个同名清单（一个带 cidr 参数、一个不带）每 20 秒 resync 互相覆盖，导致配置"改了永不生效"。

判定铁证：

| 证据 | 值 |
| -- | -- |
| 清单文件 `mtime` | `11-29 16:07:32` |
| Pod 注解 `config.seen` | `11-29 16:04:14`（**早于 mtime** = 从未读取新内容） |
| `.bak` 文件 `mtime` | `11-29 16:04:14`（**与 config.seen 完全一致**） |
| kubelet 日志 | 反复 `Deleted mirror pod as it didn't match the static Pod`（17 秒一次） |

> 详细诊断与修复见《静态 Pod 清单目录污染排障经验》。

### 1.6 修复与结果

```bash
# 关键一步：把 .bak 移出监控目录（用 mv 留作回滚）
mv /etc/kubernetes/manifests/kube-controller-manager.yaml.bak /root/kcm.yaml.bak
```

**最终验证全部通过**：

| 项 | 结果 |
| -- | -- |
| `config.hash` | `49a7a33b...` → `507df0dd...`（spec 真的换了） |
| `command` | 出现 `--allocate-node-cidrs=true`、`--cluster-cidr=10.244.0.0/16` |
| `node-ipam-controller` | 已启动（`logger="node-ipam-controller"`） |
| 三节点 podCIDR | `10.244.0.0/24`、`10.244.1.0/24`、`10.244.2.0/24`（**互不重复**） |
| CM 稳定性 | `AGE 2m58s`、`RESTARTS 0` |
| flannel | 三节点全 `1/1 Running`，woker2 `RESTARTS 0` |

### 1.7 三条教训

1. **podCIDR 写错没有 patch 这条路**（已设为有效值即锁定），但也**不要急着删节点**——先确认 CM 的 node-ipam 是否在工作，否则重建回来还是空。
2. **"文件改了"不等于"生效了"**。控制面静态 Pod 必须验证参数进了进程：`kubectl get pod <组件> -o jsonpath='{.spec.containers[0].command}'`。
3. **`/etc/kubernetes/manifests/` 里绝不放备份文件**。备份一律放 `/root/` 或 `/etc/kubernetes/backup/`。这条已经违反了旧文档里的示例命令，本阶段已修正。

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
3. **podCIDR 是"一次性写入"字段**：未分配时才能补，写错后不能 patch。但**不要急着删节点**——先确认 CM 的 node-ipam 在工作，否则重建回来还是 `<none>`。
4. **Service 是否生效看 Endpoints**，不看 Service 本身有没有创建出来。
5. **"文件改了"不等于"生效了"**：控制面静态 Pod 必须验证参数进了进程，`kubectl get pod <组件> -o jsonpath='{.spec.containers[0].command}'` 是唯一判据。
6. **`/etc/kubernetes/manifests/` 里绝不能放备份文件**：kubelet 解析目录下所有文件，一个 `.bak` 就能让配置永远不生效（本次故障的真正根因）。
7. **`config.seen` 早于文件 `mtime` = kubelet 没读到新内容**，这是排查静态 Pod 配置不生效最锋利的信号。
8. **不要在生产用 `kubectl edit/apply` 手动改**：走 GitOps（ArgoCD/Flux）+ PR 流水线，一切变更皆在 Git。

---

## 四、网段速查表

| 网段 | 用途 | 分配者 | 是否真实存在 |
| -- | -- | -- | -- |
| `10.244.0.0/16` | Pod 网络（每节点一个 /24） | flannel + kube-controller-manager | 真实，可 ping |
| `10.96.0.0/12` | Service ClusterIP | kube-apiserver 分配、kube-proxy 维护 | 虚拟，不 ping |
| 节点 podCIDR | 单节点 Pod 子网 | kube-controller-manager | 写入 `node.spec.podCIDR` |

**当前实际分配**（已修复，互不重复）：

```text
debian        → 10.244.0.0/24
debian-woker1 → 10.244.1.0/24
debian-woker2 → 10.244.2.0/24
```

---

## 五、遗留问题（未解决，待后续处理）

| 问题 | 现象 | 优先级 |
| -- | -- | -- |
| 控制面疑似内存不足 | `flannel@debian` 重启 **110 次**、`flannel@woker1` 31 次、`scheduler` 9 次、全组件曾集体重启 | 中，需 `free -h` + `journalctl -k \| grep -i oom` 确认 |
| 镜像版本不一致 | manifest 里 `v1.37.3`，节点 `v1.37.2` | 低，不影响运行 |
| `my-nginx` 拉镜像失败 | 两个 Pod `ImagePullBackOff`，与 CNI 无关 | 中，需查 registry 可达性 |
| 节点名拼写 | `debian-woker1/woker2` 缺 `r` | 低，历史遗留 |

> 上述异常在本阶段未处理，后续排查"组件随机重启"时先回查这里。

---

## 六、可选练习（自行决定是否做）

1. 用 `kubectl describe pod <pod名>` 看清 Events，练习从事件定位 Pod 卡在哪一步。
2. 从集群内临时 Pod curl `my-nginx`，验证 Service 跨节点访问（现在 podCIDR 已不重复，可正常验证）。
3. 把 `kubectl create deployment` + `expose` 这套命令，逐个翻译成等价 YAML，为下一阶段做衔接。

---

## 七、相关文档

- 《flannel pod cidr not assigned 排障经验》—— podCIDR **未分配**的根因与修复
- 《静态 Pod 清单目录污染排障经验》—— `.bak` 导致配置永不生效的完整诊断链路
- 本篇 —— podCIDR 重复/不可修改、CLI 部署 Deployment/Service、关键认知
