# 安装k8s --- 清华源
``` bash
# 添加apt-keyring
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# 添加 k8s 源（deb822 格式，文件名必须以 .sources 结尾）
Types: deb
URIs: https://mirrors.tuna.tsinghua.edu.cn/kubernetes/core:/stable:/v1.37/deb/
Suites: ./
Signed-By: /etc/apt/keyrings/kubernetes-apt-keyring.gpg
# 如需 CRI-O 源，把下面这段追加到同一个文件末尾（去掉 #）
# Types: deb
# URIs: https://mirrors.tuna.tsinghua.edu.cn/kubernetes/addons:/cri-o:/stable:/v1.37/deb/
# Suites: ./
# Signed-By: /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```