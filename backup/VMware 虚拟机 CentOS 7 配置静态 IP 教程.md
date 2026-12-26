*2026 年 12 月 26 日 · 技术教程 · 阅读时间约 5 分钟*

在使用 VMware 搭建 Linux 开发环境时，虚拟机通常通过 DHCP 自动获取 IP 地址。重启后 IP 地址可能发生变化，导致 SSH 远程连接、数据库连接等需要重新配置。

为了解决这个问题，我们可以为虚拟机配置一个固定的静态 IP 地址。

本文以 Windows 上的 VMware Workstation Pro 和 CentOS 7 为例，使用 NAT 网络模式，介绍三种配置静态 IP 的方式。

> [CentOS Linux 7 已于 2024 年 6 月 30 日停止维护](https://www.centos.org/centos-linux/)；本文仅用于本地学习或维护旧环境，新环境请选择仍受支持的发行版。

## 一、配置 VMware 虚拟网络

首先，打开虚拟机设置，选择 **网络适配器 → NAT 模式**。

然后在 VMware 顶部菜单栏中，依次点击 **编辑 → 虚拟网络编辑器 → 更改设置 → VMnet8**。

查看当前的网络配置，分别点击「NAT 设置」和「DHCP 设置」，获取网关及 DHCP 地址分配范围。

假设当前网络配置如下。

| 配置项 | 参数 |
|---|---|
| 子网 IP | 192.168.100.0 |
| 子网掩码 | 255.255.255.0 |
| NAT 网关 | 192.168.100.2 |
| DHCP 起始地址 | 192.168.100.128 |
| DHCP 结束地址 | 192.168.100.253 |

为了避免 IP 地址冲突，在同一子网内选择一个位于 DHCP 地址池之外且未被占用的 IP 地址。

本文采用以下配置。

| 配置项 | 参数 |
|---|---|
| 静态 IP | 192.168.100.100 |
| 子网掩码 | 255.255.255.0 |
| 默认网关 | 192.168.100.2 |
| DNS 服务器 | 192.168.100.2 |

> 每台电脑的 VMware 默认网段可能不同，请根据自己的实际网络配置进行修改，无须关闭 DHCP 服务。

## 二、查看网卡信息

启动 CentOS 7，以 root 用户登录，执行以下命令。

```bash
ip addr
```

查看网络连接名称。

```bash
nmcli connection show
```

示例输出如下。

```text
NAME   UUID                                  TYPE      DEVICE
ens33  6f328e73-4a21-47c8-b0ab-459b5dbb20c2  ethernet  ens33
```

本文的连接名称（`NAME`）和网卡名称（`DEVICE`）都是 `ens33`。如果两者不同，`nmcli connection` 命令中请使用实际的连接名称。

以下三种配置方式**任选一种即可**，均以 NetworkManager 正常运行并管理该网卡为前提。

建议直接在 VMware 控制台中操作，避免修改 IP 后导致 SSH 连接中断。

## 三、方式一 · 使用 nmcli 命令配置

### 3.1 设置静态 IP

```bash
nmcli connection modify "ens33" \
ipv4.method manual \
ipv4.addresses 192.168.100.100/24 \
ipv4.gateway 192.168.100.2 \
ipv4.dns 192.168.100.2 \
connection.autoconnect yes
```

### 3.2 重新激活网络连接

```bash
nmcli connection up "ens33"
```

配置完成后，重启系统仍然有效。

## 四、方式二 · 使用 nmtui 图形化界面配置

执行以下命令。

```bash
nmtui
```

1. 选择 `Edit a connection`。
2. 选择 `ens33`，点击 `Edit`。
3. 将 `IPv4 CONFIGURATION` 从 `Automatic` 修改为 `Manual`。
4. 选择 `Show` 展开详细配置。

填写以下参数。

| 配置项 | 配置内容 |
|---|---|
| Addresses | 192.168.100.100/24 |
| Gateway | 192.168.100.2 |
| DNS servers | 192.168.100.2 |
| Automatically connect | 勾选 |

配置完成后，点击 `OK` 保存。

返回主界面，选择 `Activate a connection`，选中 `ens33`，先执行 `Deactivate`，再执行 `Activate`，重新激活网络连接即可。

## 五、方式三 · 直接修改 ifcfg-ens33 配置文件

### 5.1 备份原始配置文件

```bash
cd /etc/sysconfig/network-scripts/
ls ifcfg-*
```

确认当前网卡对应的配置文件名。本文使用 `ifcfg-ens33`，请按实际文件名替换。先备份原文件。

```bash
cp -ai ifcfg-ens33 /root/ifcfg-ens33.bak
```

### 5.2 修改配置文件

```bash
vi /etc/sysconfig/network-scripts/ifcfg-ens33
```

按下 `i` 键进入编辑模式。

将原来的两个配置项修改为以下内容。

```ini
BOOTPROTO="none"
ONBOOT="yes"
```

> `BOOTPROTO="static"` 在 CentOS 7 中也很常见。本文采用 [Red Hat Enterprise Linux 7 官方网络配置指南](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/networking_guide/sec-configuring_ip_networking_with_ifcg_files) 示例中的 `BOOTPROTO="none"`，配合 `IPADDR` 等参数指定静态 IPv4 地址。

然后添加以下配置，已有的参数直接修改即可。

```ini
IPADDR="192.168.100.100"
PREFIX="24"
GATEWAY="192.168.100.2"
DNS1="192.168.100.2"
```

修改后的主要配置如下。

```ini
TYPE="Ethernet"
BOOTPROTO="none"
DEFROUTE="yes"
NAME="ens33"
DEVICE="ens33"
ONBOOT="yes"

IPADDR="192.168.100.100"
PREFIX="24"
GATEWAY="192.168.100.2"
DNS1="192.168.100.2"
```

> 保留原始配置文件中的 `UUID`、`NAME`、`DEVICE` 和 IPv6 等配置，不要直接覆盖整个文件。

主要参数说明如下。

| 参数 | 含义 |
|---|---|
| BOOTPROTO | IPv4 地址获取方式，none 表示不通过 DHCP 自动获取地址 |
| ONBOOT | 是否开机自动连接 |
| IPADDR | 静态 IP 地址 |
| PREFIX | 子网前缀长度 |
| GATEWAY | 默认网关 |
| DNS1 | 首选 DNS 服务器 |
| DNS2 | 备用 DNS 服务器（可选） |

其中，`PREFIX=24` 也可以使用 `NETMASK=255.255.255.0` 代替，两者选择一种即可。

修改完成后，按下 `Esc` 键，输入 `:wq` 并按回车保存退出。

### 5.3 使配置生效

```bash
nmcli connection reload
nmcli connection up "ens33"
```

### 5.4 恢复原始配置（可选）

如果配置错误导致网络异常，可以通过之前的备份进行恢复。

```bash
cp -a /root/ifcfg-ens33.bak /etc/sysconfig/network-scripts/ifcfg-ens33

nmcli connection reload
nmcli connection up "ens33"
```

## 六、验证网络配置

### 6.1 查看 IP 地址

```bash
ip a
```

如果出现以下内容，说明静态 IP 已经生效。

```text
inet 192.168.100.100/24 brd 192.168.100.255 scope global ens33
```

### 6.2 测试网络连通性

```bash
# 查看默认网关
ip route

# 测试网关
ping -c 4 192.168.100.2

# 测试外网
ping -c 4 223.5.5.5

# 测试域名解析
getent hosts www.baidu.com
```

### 6.3 测试重启后是否生效

保存好当前工作后，重启虚拟机。

```bash
reboot
```

重启后再次执行 `ip a`，确认 IP 地址仍然为 `192.168.100.100`。

### 6.4 Windows 测试远程连接

在 Windows 中打开 CMD 或 PowerShell。

```powershell
ping 192.168.100.100
```

如果虚拟机已经开启 SSH 服务，可以直接进行远程连接。将 `yourname` 替换为你的 Linux 用户名。

```bash
ssh yourname@192.168.100.100
```

也可以使用 FinalShell、Xshell 等工具进行连接。

## 七、常见问题

### 7.1 可以访问 IP，但是无法访问域名

检查 DNS 配置。

```bash
cat /etc/resolv.conf
```

确认 DNS 服务器地址是否正确。

### 7.2 虚拟机无法访问互联网

重点检查以下内容。

- VMware 是否选择 NAT 模式。
- 静态 IP 是否与 VMnet8 处于同一网段。
- 默认网关是否与 NAT 设置中的网关一致。
- Windows 中的 VMware NAT Service 服务是否正常运行。

### 7.3 如何恢复 DHCP 自动获取 IP

执行以下命令。

```bash
nmcli connection modify "ens33" \
ipv4.method auto \
ipv4.addresses "" \
ipv4.gateway "" \
ipv4.dns "" \
ipv4.ignore-auto-dns no
```

重新激活网络连接。

```bash
nmcli connection up "ens33"
```

## 八、总结

本文介绍了三种配置静态 IP 的方式。

| 配置方式 | 特点 |
|---|---|
| nmcli | 命令简洁，适合快速配置 |
| nmtui | 可视化操作，适合初学者 |
| ifcfg-ens33 | 参数直观，方便修改与维护 |

对于日常开发环境，个人比较推荐直接修改 `ifcfg-ens33` 配置文件，方便后续查看网络参数以及进行备份和维护。