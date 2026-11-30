# 静态 Pod 清单目录污染排障经验（.bak 引发的双源冲突）

> 场景：kubeadm 集群（v1.37.x）。已在 `/etc/kubernetes/manifests/kube-controller-manager.yaml` 中补上 `--allocate-node-cidrs=true` 和 `--cluster-cidr=10.244.0.0/16`，**文件内容 100% 正确**，但 controller-manager 运行参数里**永远看不到这两个 flag**，节点始终拿不到 podCIDR。
> 结论先行：**`/etc/kubernetes/manifests/` 目录里放了一个 `.bak` 备份文件，kubelet 把备份也当成静态 Pod 解析了，两个同名 Pod 互相覆盖。**

---

## 一、现象

三个特征同时出现，构成本问题的"指纹"：

| 现象 | 具体表现 |
| -- | -- |
| ① 文件对、进程不对 | `sed` / `python3 yaml.safe_load` 都能读到 cidr 参数；但 `kubectl get pod -o jsonpath='{.spec.containers[0].command}'` 里没有 |
| ② Pod AGE 冻住 | `AGE 18h` 一直不变，只有 `RESTARTS` 在涨（如 3 → 5） |
| ③ 组件反复重建 | kubelet 日志每 17 秒出现一次 `Deleted mirror pod as it didn't match the static Pod` |

连带后果：

```text
controller-manager 无 cluster-cidr
        ↓
日志 Warning: skipping controller="node-ipam-controller"
        ↓
节点不再被分配 podCIDR（新加入的节点 spec.podCIDR 为空）
        ↓
flannel 报 "pod cidr not assigned" → CrashLoopBackOff
```

---

## 二、根因：kubelet 解析的是**目录下的所有文件**，不是 `*.yaml`

这是本问题最反直觉的一点：

> kubelet 的 file source 用 `/etc/kubernetes/manifests/*` 通配，会**逐个尝试把每个文件解析成 Pod 清单**，解析成功的就当静态 Pod 用，解析失败的才忽略。

于是：

| 文件 | 解析结果 | 影响 |
| -- | -- | -- |
| `etcd.yaml` 等正式清单 | 成功 | 正常 |
| `.kubelet-keep`（空文件） | 失败 | 被忽略，无害 |
| **`kube-controller-manager.yaml.bak`（完整清单副本）** | **成功** | **被当成第二个静态 Pod** |

两个文件的 `metadata.name` 都是 `kube-controller-manager-debian`，但**内容不同**（备份是改前版本，没有 cidr 参数）。kubelet 每轮 resync（约 20 秒）在两个源之间反复横跳：

```text
10:49:33  UID 507df0dd...   ← 这一轮读到带 cidr 的版本
10:49:44  Deleted mirror pod as it didn't match the static Pod
10:50:01  Deleted mirror pod as it didn't match the static Pod   ← 17 秒后又切回旧版本
最终 config.hash = 49a7a33b...（旧内容）  ← 所以参数永远"不生效"
```

**谁最后被处理谁赢**，胜负随机 → 表现为"配置偶尔生效、大多不生效"，极难定位。

---

## 三、诊断链路（关键：用 config.hash 和 config.seen 定位）

### 3.1 看目录里有什么（第一眼就该看这个）

```bash
ls -la --time-style=full-iso /etc/kubernetes/manifests/
```

**只要看到除 `.yaml` 之外的任何文件（`.bak` / `.orig` / `.save` / `xx.yaml.bak`），立即怀疑本问题。**

### 3.2 对比 mtime 与 config.seen（最锋利的证据）

```bash
# 文件最后修改时间
ls -la --time-style=full-iso /etc/kubernetes/manifests/kube-controller-manager.yaml

# kubelet 最后一次真正处理该清单的时间
kubectl -n kube-system get pod kube-controller-manager-debian \
  -o jsonpath='{.metadata.annotations}'; echo
```

判断规则：

| `config.seen` vs 文件 `mtime` | 含义 |
| -- | -- |
| seen **早于** mtime | 改完文件后 kubelet **从未读取过新内容** |
| seen **等于** 某个 `.bak` 的创建时刻 | 高度命中本问题（kubelet 处理的是备份文件） |

> 本次实测：文件 mtime `16:07:32`，`config.seen` `16:04:14`，而 `.bak` 的 mtime 正是 `16:04:14` —— 三个时间点一串，直接坐实。

### 3.3 看 config.hash 是否变化

```bash
kubectl -n kube-system get pod kube-controller-manager-debian \
  -o jsonpath='{.metadata.annotations.kubernetes\.io/config\.hash}'; echo
```

- 改完文件后重启 kubelet，如果 hash **一直不变**（如始终 `49a7a33b...`）→ spec 从未更新
- 修复后应变成新值（本次变 `507df0dd...`）

### 3.4 抓"反复重建"的日志

```bash
journalctl -u kubelet -o cat --since '-15 min' | grep -iE 'static pod|mirror|Deleted mirror' | tail -20
```

出现**多次** `Deleted mirror pod as it didn't match the static Pod` = 双源冲突的典型特征（正常只在文件变更时出现一次）。

---

## 四、修复：把非清单文件移出目录

⚠️ **修改性操作**。影响：kubelet 停止横跳，稳定采用带参数的版本，CM 重启一次（约 10 秒）。**不影响运行中的业务 Pod。**

**回滚**：把文件搬回原目录即可。

```bash
cd ~

# 1. 用 mv 移出（不要 rm，留作回滚/对比）
mv /etc/kubernetes/manifests/kube-controller-manager.yaml.bak /root/kcm.yaml.bak

# 2. 确认目录已干净：只剩正式清单 + 空标记文件
ls -la /etc/kubernetes/manifests/

# 3. 等 40 秒让 kubelet 完成 resync
sleep 40
```

### 4.1 常见误区（本次踩过的坑）

| 无效动作 | 为什么无效 |
| -- | -- |
| `kubectl delete pod kube-controller-manager-debian` | 删的是**镜像 Pod**，kubelet 立刻按原内容重建，静态 Pod spec 不变 |
| `systemctl restart kubelet` | 重启后用 hash 比对，若认为"没变化"就不重建 Pod |
| `mv` 清单文件出去再搬回（在 file source 已死时） | kubelet 不扫描目录，不会有任何反应 |

**有效动作的组合**：先 `systemctl restart kubelet` 让 file source 重新注册（日志出现 `Trying to delete pod` 说明扫描恢复），再 `mv` 出目录让 kubelet 感知"文件消失 → 文件新增"。

> 判定 file source 是否活着：`ps -o pid,lstart,args -C kubelet` 看进程启动时间是否真的更新了。

---

## 五、验证（5 条）

```bash
# 1. config.hash 应变成新值
kubectl -n kube-system get pod kube-controller-manager-debian \
  -o jsonpath='{.metadata.annotations.kubernetes\.io/config\.hash}'; echo

# 2. 参数必须在 command 里
kubectl -n kube-system get pod kube-controller-manager-debian \
  -o jsonpath='{.spec.containers[0].command}' | tr ',' '\n' | grep -i cidr

# 3. node-ipam-controller 应启动（不再 skipping）
kubectl -n kube-system logs kube-controller-manager-debian --tail=300 | grep -iE 'node-ipam|cluster-cidr'

# 4. 节点自动拿到 podCIDR
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR

# 5. 稳定性：观察 2 分钟，AGE 持续增长、RESTARTS 不再涨
kubectl -n kube-system get pod kube-controller-manager-debian -w
```

**本次实际结果**：

```
config.hash   : 49a7a33b → 507df0dd  ✅
command       : "--allocate-node-cidrs=true"  "--cluster-cidr=10.244.0.0/16"  ✅
node-ipam     : "No Service CIDR provided..." logger="node-ipam-controller"  ✅（控制器已启动）
podCIDR       : debian-woker2 = 10.244.2.0/24  ✅
CM 稳定性     : AGE 2m58s，RESTARTS 0  ✅
flannel       : 三节点全 1/1 Running，woker2 RESTARTS 0  ✅
```

> 第 3 条里的 `No Service CIDR provided` 是**正常提示**，不是错误：它的意思是"没给 Service 网段，跳过把 Service IP 从 Pod 网段里剔除"这一步。关键是有 `logger="node-ipam-controller"` 说明控制器已经跑起来了。

---

## 六、铁律（必须记住）

1. **`/etc/kubernetes/manifests/` 目录里绝不放任何备份文件**。kubelet 解析该目录下**所有**文件，一个 `.bak` 就够毁掉整个控制面配置。
2. **备份一律放到目录外**：`/root/`、`/etc/kubernetes/backup/` 这类位置。
3. **改完控制面静态 Pod 必须验证参数进了进程**，不能以"文件改了"为完成标准：
   ```bash
   kubectl -n kube-system get pod <组件> -o jsonpath='{.spec.containers[0].command}' | tr ',' '\n' | grep <你的参数>
   ```
4. **`config.seen` 早于文件 `mtime` = kubelet 没读到新内容**，这是最快的判断方式。
5. **`skipping controller="node-ipam-controller"` 是"没配 cluster-cidr"的信号**，不是 bug；配上后自动恢复。

---

## 七、速查表

| 现象 | 根因 | 解决 |
| -- | -- | -- |
| 文件改了但运行参数没有 | manifests 目录内有 `.bak` 等重复清单 | `mv` 移出目录 |
| `Deleted mirror pod as it didn't match the static Pod` 反复出现 | 双源冲突 | 同上 |
| `config.hash` 重启后不变 | spec 未更新 | 查目录污染 + 重启 kubelet |
| `skipping controller=node-ipam-controller` | 缺 `cluster-cidr` | 确认 flag 进进程后自动恢复 |
| Pod 新加入后 `podCIDR=<none>` | node-ipam 未工作 | 修 CM，勿直接 patch（死路） |

---

## 八、相关文档

- 《flannel pod cidr not assigned 排障经验》—— podCIDR **未分配**的根因与修复
- 《K8s 阶段经验总结》—— podCIDR 重复、CLI 部署、关键认知
- 本篇 —— 静态 Pod 清单**目录污染**导致配置永不生效
