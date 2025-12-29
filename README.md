# racknerd-trojan-script
个人自用 VPS 一键初始化与 Trojan 搭建脚本

# 🚀 VPS 一键初始化 & Trojan 完美搭建脚本 (个人定制版)

这是一个专为 **RackNerd** 及其他 Ubuntu/Debian 系统 VPS 设计的全自动化部署脚本。
一键完成系统更新、BBR 加速、防火墙设置、SSL 证书申请以及 x-ui 面板的安装。

旨在解决繁琐的命令行操作，让回国翻墙节点的搭建过程缩短至 **1 分钟**。

---

## ✨ 功能特性

- ✅ **系统初始化**：自动更新 `apt` 源，安装 `curl`, `socat`, `git` 等必备工具。
- ✅ **BBR 加速**：自动写入内核参数开启 BBR，显著提升美西线路回国速度。
- ✅ **防火墙持久化**：自动清空干扰规则并安装 `iptables-persistent`，重启不失效。
- ✅ **SSL 证书全自动**：集成 `acme.sh`，自动申请 Let's Encrypt/ZeroSSL 证书并安装到指定目录。
- ✅ **面板集成**：一键安装 3x-ui 面板，可视化管理 Trojan 节点。
- ✅ **交互式体验**：只需输入域名和邮箱，剩下全自动。

---

## 🛠️ 准备工作 (必读！必读！必读！)

在运行脚本之前，请务必确保你已经完成了以下步骤，否则会导致**证书申请失败**：

1.  **购买域名**：拥有一个属于你的域名（如 `example.com`）。
2.  **DNS 解析**：
    - 去域名服务商（推荐 Cloudflare）将域名的 **A 记录** 解析到你 VPS 的 IP 地址。
    - **⚠️ 关键点**：如果使用 Cloudflare，**必须关闭小黄云（Proxy Status 设为 DNS Only / 灰色）**。
3.  **确认系统**：推荐使用 Ubuntu 20.04 / 22.04 / 24.04 或 Debian 10+。
4.  **Root 权限**：必须使用 root 用户登录 SSH。

---

## 💻 一键安装命令

SSH 连接到服务器后，复制并执行以下命令：

```bash
# 请将下面的链接替换为你 Gist 的真实 Raw 链接
bash <(curl -sL https://gist.githubusercontent.com/你的用户名/xxxx/raw/setup.sh)
