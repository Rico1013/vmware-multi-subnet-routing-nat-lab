# NAT Gateway Lab for Host-Only Networks

## 一、实验目的

本实验基于前一个静态路由实验继续扩展，通过为 `jumper` 主机增加一块 NAT 网络适配器，使仅主机网络（Host-only）中的内网主机可以通过 Linux 网关访问外部网络。

本实验主要用于理解以下内容：

* VMware Host-only 网络与 NAT 网络的区别
* Linux 多网卡主机作为网关服务器的基本配置
* 内网主机通过默认网关访问外部网络
* Linux IP forwarding 的作用
* iptables MASQUERADE 的基本原理
* NAT 地址转换在内网访问外网场景中的作用
* Linux 网关服务器的基础排障思路

---

## 二、实验场景说明

在前一个静态路由实验中，`node1` 和 `node2` 已经可以通过 `jumper` 实现跨网段通信。

本实验在此基础上，为 `jumper` 增加一块 NAT 网卡，让 `jumper` 连接外部网络。然后通过开启 IP 转发和配置 NAT，使 `node1`、`node2` 可以通过 `jumper` 访问外网。

整体结构如下：

```text
node1 / node2
     |
Host-only Network
     |
jumper
     |
NAT Interface
     |
External Network
```

可以理解为：

```text
内网主机 → Linux 网关服务器 → NAT 出口 → 外部网络
```

---

## 三、实验环境

| 项目       | 说明                  |
| -------- | ------------------- |
| 虚拟化平台    | VMware Workstation  |
| 操作系统     | Ubuntu Server 24.04 |
| 虚拟机数量    | 3 台                 |
| 虚拟机名称    | node1、node2、jumper  |
| 内网网络模式   | Host-only           |
| 外网网络模式   | NAT / VMnet8        |
| NAT 实现方式 | iptables MASQUERADE |
| 网关主机     | jumper              |

---

## 四、网络拓扑

### 1. 原有内网结构

```text
node1
10.1.1.1/24
   |
   | VMnet3：Host-only
   |
jumper
10.1.1.254/24

node2
172.16.0.1/24
   |
   | VMnet4：Host-only
   |
jumper
172.16.0.254/24
```

### 2. 增加 NAT 出口后的结构

```text
node1
10.1.1.1/24
   |
   | VMnet3：Host-only
   |
jumper
10.1.1.254/24
172.16.0.254/24
NAT 网卡：通过 DHCP 获取 IP
   |
   | VMnet8：NAT
   |
External Network

node2
172.16.0.1/24
   |
   | VMnet4：Host-only
   |
jumper
172.16.0.254/24
```

---

## 五、IP 地址规划

| 主机     | 网卡作用     | IP 地址                        |
| ------ | -------- | ---------------------------- |
| node1  | 内网主机     | `10.1.1.1/24`                |
| node2  | 内网主机     | `172.16.0.1/24`              |
| jumper | node1 网关 | `10.1.1.254/24`              |
| jumper | node2 网关 | `172.16.0.254/24`            |
| jumper | NAT 出口网卡 | DHCP 获取，例如 `192.168.83.x/24` |

说明：

* `node1` 的默认网关为 `10.1.1.254`
* `node2` 的默认网关为 `172.16.0.254`
* `jumper` 的 NAT 网卡通过 VMware NAT 网络访问外部网络

---

## 六、VMware 网络适配器配置

### 1. node1 网络适配器

node1 只需要一块网卡，连接到 `VMnet3`。

```text
node1 网络适配器 → 自定义：VMnet3
```

`VMnet3` 对应网段：

```text
10.1.1.0/24
```

---

### 2. node2 网络适配器

node2 只需要一块网卡，连接到 `VMnet4`。

```text
node2 网络适配器 → 自定义：VMnet4
```

`VMnet4` 对应网段：

```text
172.16.0.0/24
```

---

### 3. jumper 网络适配器

jumper 需要多块网卡：

| jumper 网卡 | VMware 连接方式  | 作用       |
| --------- | ------------ | -------- |
| 网络适配器 1   | VMnet3       | 连接 node1 |
| 网络适配器 2   | VMnet4       | 连接 node2 |
| 网络适配器 3   | NAT / VMnet8 | 连接外部网络   |

NAT 网卡可以选择：

```text
NAT 模式
```

或者：

```text
自定义：VMnet8
```

VMnet8 是 VMware 默认的 NAT 网络。

---

## 七、检查 jumper 网卡状态

启动 jumper 后，查看网卡信息：

```bash
ip -br a
```

示例结果：

```text
ens37    UP    10.1.1.254/24
ens38    UP    172.16.0.254/24
ens39    UP    192.168.83.128/24
```

其中：

| 网卡    | 作用            |
| ----- | ------------- |
| ens37 | 连接 node1 所在网段 |
| ens38 | 连接 node2 所在网段 |
| ens39 | NAT 出口网卡      |

注意：实际网卡名可能不是 `ens37`、`ens38`、`ens39`，需要以自己系统中 `ip -br a` 的显示结果为准。

---

## 八、配置 jumper NAT 网卡

编辑 netplan 配置文件：

```bash
sudo vim /etc/netplan/50-cloud-init.yaml
```

jumper 示例配置：

```yaml
network:
  version: 2
  ethernets:
    ens37:
      dhcp4: no
      addresses:
        - 10.1.1.254/24
    ens38:
      dhcp4: no
      addresses:
        - 172.16.0.254/24
    ens39:
      dhcp4: yes
```

说明：

* `ens37` 和 `ens38` 是内网网卡，使用静态 IP。
* `ens39` 是 NAT 出口网卡，使用 DHCP 自动获取 IP、默认路由和 DNS。

应用配置：

```bash
sudo netplan apply
```

查看 IP：

```bash
ip -br a
```

查看默认路由：

```bash
ip route show
```

预期看到类似结果：

```text
default via 192.168.83.2 dev ens39
```

这说明 jumper 的外网出口是 `ens39`。

---

## 九、测试 jumper 是否能访问外网

在 jumper 上测试外部 IP：

```bash
ping -c 4 8.8.8.8
```

测试域名：

```bash
ping -c 4 baidu.com
```

如果 `8.8.8.8` 能通，但域名不通，说明是 DNS 问题。

只有 jumper 自己可以访问外网后，才能继续让 node1 和 node2 通过它访问外网。

---

## 十、开启 jumper 的 IP 转发

Linux 默认不会自动转发不同网卡之间的数据包，因此需要开启 IP forwarding。

临时开启：

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

检查是否开启：

```bash
cat /proc/sys/net/ipv4/ip_forward
```

如果输出为：

```text
1
```

说明 IP 转发已开启。

永久开启：

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl --system
```

---

## 十一、配置 iptables NAT 转换

先确认 jumper 的 NAT 出口网卡：

```bash
ip route show default
```

示例结果：

```text
default via 192.168.83.2 dev ens39
```

说明 NAT 出口网卡是 `ens39`。

在 jumper 上添加 MASQUERADE 规则：

```bash
sudo iptables -t nat -A POSTROUTING -o ens39 -j MASQUERADE
```

说明：

* `-t nat`：操作 NAT 表
* `POSTROUTING`：数据包离开主机前进行处理
* `-o ens39`：指定从 NAT 出口网卡发出的流量
* `MASQUERADE`：将内网主机地址伪装成 jumper 出口网卡地址

查看 NAT 规则：

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

预期能看到 `MASQUERADE` 规则。

---

## 十二、配置 node1 默认网关

node1 的 IP 是：

```text
10.1.1.1/24
```

node1 的默认网关应该指向 jumper：

```text
10.1.1.254
```

编辑 node1 的 netplan：

```bash
sudo vim /etc/netplan/50-cloud-init.yaml
```

配置示例：

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 10.1.1.1/24
      routes:
        - to: default
          via: 10.1.1.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
![nat-gateway](../images/nat-gateway/node1-default-gateway-config.png)

应用配置：

```bash
sudo netplan apply
```

查看路由表：

```bash
ip route show
```

预期结果：

```text
default via 10.1.1.254 dev ens33
10.1.1.0/24 dev ens33 proto kernel scope link src 10.1.1.1
```

---

## 十三、配置 node2 默认网关

node2 的 IP 是：

```text
172.16.0.1/24
```

node2 的默认网关应该指向 jumper：

```text
172.16.0.254
```

编辑 node2 的 netplan：

```bash
sudo vim /etc/netplan/50-cloud-init.yaml
```

配置示例：

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 172.16.0.1/24
      routes:
        - to: default
          via: 172.16.0.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
![nat-gateway](../images/nat-gateway/node2-default-gateway-config.png)

应用配置：

```bash
sudo netplan apply
```

查看路由表：

```bash
ip route show
```

预期结果：

```text
default via 172.16.0.254 dev ens33
172.16.0.0/24 dev ens33 proto kernel scope link src 172.16.0.1
```

---

## 十四、连通性测试

### 1. node1 测试

测试 node1 到网关：

```bash
ping -c 4 10.1.1.254
```

测试 node1 到外部 IP：

```bash
ping -c 4 8.8.8.8
```

测试 node1 到域名：

```bash
ping -c 4 baidu.com
```

如果三项都成功，说明 node1 已经可以通过 jumper 访问外网。

---

### 2. node2 测试

测试 node2 到网关：

```bash
ping -c 4 172.16.0.254
```

测试 node2 到外部 IP：

```bash
ping -c 4 8.8.8.8
```

测试 node2 到域名：

```bash
ping -c 4 baidu.com
```

如果三项都成功，说明 node2 已经可以通过 jumper 访问外网。

---

## 十五、实验结果

实验成功后，整体通信路径如下：

```text
node1 / node2
     |
Host-only Network
     |
jumper
     |
iptables MASQUERADE
     |
NAT Interface
     |
External Network
```

node1 和 node2 本身没有直接连接 NAT 网络，也没有直接暴露到外部网络。

它们访问外网时，流量会先发送到 jumper，再由 jumper 通过 NAT 网卡转发出去。

外部网络看到的源地址不是 node1 或 node2 的私有地址，而是 jumper 的 NAT 出口地址。

---

## 十六、问题排查记录

### 1. node1/node2 无法 ping 通自己的网关

现象：

```text
node1 无法 ping 10.1.1.254
node2 无法 ping 172.16.0.254
```

可能原因：

* VMware 中 VMnet 连接错误
* node1/node2 网卡未连接
* jumper 对应网卡连接到了错误的 VMnet
* VMware DHCP 服务与手动配置的 `.254` 网关地址冲突
* ARP 缓存中记录了错误的 MAC 地址

排查命令：

```bash
ip -br a
ip neigh show
```

如果发现网关 IP 对应的 MAC 地址不是 jumper 的网卡 MAC，需要检查是否存在 IP 冲突，或关闭对应 Host-only 网络的 DHCP 服务。

清空 ARP 缓存：

```bash
sudo ip neigh flush all
```

---

### 2. jumper 能访问外网，但 node1/node2 不能访问外网

现象：

```text
jumper 可以 ping 8.8.8.8
node1/node2 可以 ping 自己的网关
node1/node2 不能 ping 8.8.8.8
```

可能原因：

* node1/node2 没有默认路由指向 jumper
* jumper 未开启 IP forwarding
* jumper 未配置 iptables MASQUERADE
* iptables MASQUERADE 出口网卡写错
* 防火墙阻止转发

排查命令：

```bash
ip route show
cat /proc/sys/net/ipv4/ip_forward
sudo iptables -t nat -L POSTROUTING -n -v
sudo ufw status
```

---

### 3. 能 ping 外部 IP，但不能 ping 域名

现象：

```text
ping 8.8.8.8 成功
ping baidu.com 失败
```

原因：

```text
DNS 配置错误或缺失
```

解决方法：

在 node1/node2 的 netplan 中添加 DNS：

```yaml
nameservers:
  addresses:
    - 8.8.8.8
    - 1.1.1.1
```

然后应用配置：

```bash
sudo netplan apply
```

---

### 4. iptables 规则重启后失效

使用以下命令添加的 NAT 规则是临时规则：

```bash
sudo iptables -t nat -A POSTROUTING -o ens39 -j MASQUERADE
```

重启后会失效。

可以安装 `iptables-persistent` 保存规则：

```bash
sudo apt install iptables-persistent -y
```

安装过程中选择保存 IPv4 规则。

也可以手动保存：

```bash
sudo netfilter-persistent save
```

查看服务状态：

```bash
sudo systemctl status netfilter-persistent
```

---

## 十七、实验总结

本实验通过在 VMware 中搭建 Host-only 网络和 NAT 网络，模拟了企业或云环境中常见的内网主机通过网关服务器访问外部网络的场景。

通过本实验，可以理解：

1. Host-only 网络默认不能直接访问外部网络。
2. NAT 网络可以作为虚拟机访问外部网络的出口。
3. Linux 主机可以通过多网卡连接不同网络。
4. 内网主机访问外网时，需要将默认网关指向 Linux 网关主机。
5. Linux 网关主机必须开启 `ip_forward` 才能转发流量。
6. 内网地址访问外网时需要进行 NAT 地址转换。
7. iptables MASQUERADE 可以将内网主机流量伪装成网关出口地址。
8. 网络排障应按照“网关连通性 → 默认路由 → IP 转发 → NAT 规则 → DNS”的顺序进行。

本实验可以类比真实环境中的：

* Linux NAT Gateway
* Jump Server
* Bastion Host
* 云平台 VPC 中的 NAT Gateway
* 企业内网统一出口服务器

---

## 十八、后续扩展方向

后续可以继续扩展以下内容：

1. 使用 `tcpdump` 抓包分析 node1、jumper、外网之间的数据包流向。
2. 持久化 node1、node2 的默认路由配置。
3. 持久化 iptables MASQUERADE 规则。
4. 使用 UFW 或 iptables 限制部分主机访问外网。
5. 模拟多个内网网段共用一个 NAT 网关。
6. 搭建本地 DNS 转发服务。
7. 对比 VMware NAT 模式和 Linux 自建 NAT 网关的区别。