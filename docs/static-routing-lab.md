# VMware 多网段静态路由实验

## 一、实验目的

本实验基于 VMware Workstation 搭建一个多网段虚拟网络环境，通过 Linux 主机作为中间路由节点，实现不同网段之间的通信。

通过本实验，主要掌握以下内容：

* VMware 仅主机网络（Host-only）的使用方法
* 多台虚拟机之间的网络连接关系
* Linux 静态 IP 配置
* Linux 静态路由配置
* Linux 主机开启 IP 转发
* 不同网段主机之间的通信原理
* 网络排障过程中常见错误的分析方法

---

## 二、实验环境

| 项目    | 说明                 |
| ----- | ------------------ |
| 虚拟化软件 | VMware Workstation |
| 操作系统  | Ubuntu Server 24   |
| 虚拟机数量 | 3 台                |
| 虚拟机名称 | node1、node2、jumper |
| 网络模式  | 自定义模式   |
| 路由方式  | 静态路由 + Linux IP 转发 |

---

## 三、实验拓扑

本实验中共使用三个不同网段：

| 网段               | 作用            |
| ---------------- | ------------- |
| `10.1.1.0/24`    | node1 所在网络    |
| `172.16.0.0/24`  | node2 所在网络    |
| `192.168.1.0/24` | jumper 额外连接网络 |

整体拓扑如下：

```text
node1
10.1.1.1/24
   |
   | VMnet：10.1.1.0/24
   |
jumper
10.1.1.254/24
172.16.0.254/24
192.168.1.1/24
   |
   | VMnet：172.16.0.0/24
   |
node2
172.16.0.1/24
```

在该拓扑中，`jumper` 同时连接多个网段，充当 Linux 路由器的角色，用于转发 node1 和 node2 之间的流量。

---

## 四、IP 地址规划

| 主机     | 网卡    | IP 地址             | 说明                       |
| ------ | ----- | ----------------- | ------------------------ |
| node1  | ens33 | `10.1.1.1/24`     | node1 所在网段               |
| node2  | ens33 | `172.16.0.1/24`   | node2 所在网段               |
| jumper | ens33 | `192.168.1.1/24`  | jumper 连接 192.168.1.0 网段 |
| jumper | ens37 | `10.1.1.254/24`   | node1 的网关地址              |
| jumper | ens38 | `172.16.0.254/24` | node2 的网关地址              |

---

## 五、VMware 网络配置

在 VMware 虚拟网络编辑器中创建多个仅主机网络。

示例配置如下：

| VMnet  | 网络模式  | 子网地址             |
| ------ | ----- | ---------------- |
| VMnet2 | 自定义模式 | `192.168.1.0/24` |
| VMnet3 | 自定义模式 | `10.1.1.0/24`    |
| VMnet4 | 自定义模式 | `172.16.0.0/24`  |

#### VMnet2配置：
![jumper network configuration](../images/static-routing/jumper-network-config-subnets.png)

#### VMnet3配置：
![node1-network-config](../images/static-routing/node1-network-config.png)

#### VMnet4配置：
![node2-network-config](../images/static-routing/node2-network-config.png)

#### 电脑网卡中修改交换机IP:
![modify-vmnet-ip](../images/static-routing/modify-vmnet-ip.png)

#### 三个网卡都需要更改
![set-vmnet-subnet-ip](../images/static-routing/set-vmnet-subnet-ip.png)

虚拟机连接关系如下：

| 虚拟机         | 连接的虚拟网络 |
| ----------- | ------- |
| node1       | VMnet3  |
| node2       | VMnet4  |
| jumper 网卡 1 | VMnet2  |
| jumper 网卡 2 | VMnet3  |
| jumper 网卡 3 | VMnet4  |

注意：同一网段的主机必须连接到同一个 VMnet，否则即使 IP 地址配置正确，也无法通信。

#### node1
![connect-node1-to-vmnet](../images/static-routing/connect-node1-to-vmnet.png)

#### node2
![connect-node2-to-vmnet](../images/static-routing/connect-node2-to-vmnet.png)

#### jumper
![connect-jumper-to-vmnet](../images/static-routing/connect-jumper-to-vmnet.png)
![add-jumper-network-adapters](../images/static-routing/add-jumper-network-adapters.png)

---

## 六、配置静态 IP

Ubuntu Server 使用 netplan 配置网络。

查看 netplan 配置文件：

```bash
ls /etc/netplan/
```

编辑配置文件：

```bash
sudo vim /etc/netplan/50-cloud-init.yaml
```

### 1. node1 配置

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 10.1.1.1/24
```

应用配置：

```bash
sudo netplan apply
```

查看 IP：

```bash
ip -br a
```

---

### 2. node2 配置

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 172.16.0.1/24
```

应用配置：

```bash
sudo netplan apply
```

查看 IP：

```bash
ip -br a
```

---

### 3. jumper 配置

jumper 有三块网卡，分别连接三个不同网段。

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.1.1/24
    ens37:
      dhcp4: no
      addresses:
        - 10.1.1.254/24
    ens38:
      dhcp4: no
      addresses:
        - 172.16.0.254/24
```
![configure-jumper-new-nic-ip](../images/static-routing/configure-jumper-new-nic-ip.png)

应用配置：

```bash
sudo netplan apply
```

查看 IP：

```bash
ip -br a
```

预期结果：

```text
ens33    UP    192.168.1.1/24
ens37    UP    10.1.1.254/24
ens38    UP    172.16.0.254/24
```
![enable-network-adapter](../images/static-routing/enable-network-adapter1.png)
---

## 七、开启 jumper 的 IP 转发

由于 jumper 需要在不同网段之间转发数据包，因此需要开启 Linux 的 IP 转发功能。

临时开启：

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

查看是否开启：

```bash
cat /proc/sys/net/ipv4/ip_forward
```

如果输出为 `1`，说明 IP 转发已经开启。

永久开启：

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl --system
```

---

## 八、配置静态路由

### 1. node1 添加路由

node1 要访问 `172.16.0.0/24` 网段，需要将流量交给 jumper 的 `10.1.1.254`。

```bash
sudo ip route replace 172.16.0.0/24 via 10.1.1.254
```

如果需要访问 `192.168.1.0/24` 网段，也可以添加：

```bash
sudo ip route replace 192.168.1.0/24 via 10.1.1.254
```

查看路由表：

```bash
ip route show
```

预期结果：

```text
10.1.1.0/24 dev ens33 proto kernel scope link src 10.1.1.1
172.16.0.0/24 via 10.1.1.254 dev ens33
192.168.1.0/24 via 10.1.1.254 dev ens33
```

---

### 2. node2 添加路由

node2 要访问 `10.1.1.0/24` 网段，需要将流量交给 jumper 的 `172.16.0.254`。

```bash
sudo ip route replace 10.1.1.0/24 via 172.16.0.254
```

如果需要访问 `192.168.1.0/24` 网段，也可以添加：

```bash
sudo ip route replace 192.168.1.0/24 via 172.16.0.254
```

查看路由表：

```bash
ip route show
```

预期结果：

```text
172.16.0.0/24 dev ens33 proto kernel scope link src 172.16.0.1
10.1.1.0/24 via 172.16.0.254 dev ens33
192.168.1.0/24 via 172.16.0.254 dev ens33
```
通过 ip route add 添加的静态路由只在当前系统运行期间生效，重启后会失效。若需要永久生效，需要将 routes 写入 netplan 配置文件。

---

## 九、连通性测试

### 1. 测试 node1 到 jumper

在 node1 上执行：

```bash
ping -c 4 10.1.1.254
```

如果可以收到回复，说明 node1 与 jumper 的 `10.1.1.0/24` 网段通信正常。

---

### 2. 测试 node2 到 jumper

在 node2 上执行：

```bash
ping -c 4 172.16.0.254
```

如果可以收到回复，说明 node2 与 jumper 的 `172.16.0.0/24` 网段通信正常。

---

### 3. 测试 node1 到 node2

在 node1 上执行：

```bash
ping -c 4 172.16.0.1
```

如果可以收到回复，说明 node1 可以通过 jumper 访问 node2。

---

### 4. 测试 node2 到 node1

在 node2 上执行：

```bash
ping -c 4 10.1.1.1
```

如果可以收到回复，说明 node2 可以通过 jumper 访问 node1。

---

## 十、实验过程中遇到的问题与排查

### 1. netplan 配置文件格式错误

在配置 netplan 时，曾出现以下错误：

```text
Error in network definition: expected sequence
```

原因是 YAML 文件中 IP 地址前面的 `-` 后面缺少空格。

错误写法：

```yaml
-172.16.0.254/24
```

正确写法：

```yaml
- 172.16.0.254/24
```

YAML 对缩进和空格要求严格，配置时需要特别注意格式。

---

### 2. VMnet 连接错误导致 Destination Host Unreachable

在测试 jumper ping node1 时，出现：

```text
Destination Host Unreachable
```

原因是 jumper 的 `10.1.1.254` 网卡和 node1 的 `10.1.1.1` 网卡没有接入同一个 VMnet。

排查方法：

```bash
ip -br a
ip neigh show
```

同时在 VMware 中检查虚拟机网络适配器连接的 VMnet 是否正确。

结论：

即使 IP 地址处于同一网段，如果虚拟机网卡没有连接到同一个虚拟交换机，也无法通信。

---

### 3. 静态路由目标网段写错

曾尝试添加以下路由：

```bash
sudo ip route add 172.16.0.1/24 via 10.1.1.254
```

系统提示：

```text
Error: Invalid prefix for given prefix length.
```

原因是 `172.16.0.1` 是主机地址，不是网络地址。

正确写法：

```bash
sudo ip route add 172.16.0.0/24 via 10.1.1.254
```

结论：

添加网段路由时，目标地址应该写网络地址，而不是某一台主机的 IP。

---

### 4. 下一跳网关写错

在 node2 上配置路由时，曾将网关写成：

```bash
sudo ip route add 192.168.1.0/24 via 172.168.0.254
```

系统提示：

```text
Nexthop has invalid gateway
```

原因是 node2 所在网段是 `172.16.0.0/24`，正确的下一跳应该是 jumper 的 `172.16.0.254`，而不是 `172.168.0.254`。

正确写法：

```bash
sudo ip route add 192.168.1.0/24 via 172.16.0.254
```

结论：

下一跳网关必须是本机直连网段内可以直接访问的 IP 地址。

---

### 5. 忘记开启 IP 转发导致跨网段不通

node1 和 node2 都配置路由后，如果仍然无法互通，需要检查 jumper 是否开启 IP 转发。

检查命令：

```bash
cat /proc/sys/net/ipv4/ip_forward
```

如果输出为 `0`，说明没有开启转发。

开启命令：

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

结论：

Linux 默认不会自动转发不同网段之间的数据包，需要手动开启 `ip_forward`。

---

## 十一、实验总结

通过本实验，完成了基于 VMware 的多网段静态路由环境搭建，并成功实现 node1 和 node2 跨网段通信。

本实验的核心理解如下：

1. 同网段主机通信不需要网关，可以直接通信。
2. 不同网段主机通信必须经过路由器或三层设备。
3. 在本实验中，jumper 充当 Linux 路由器。
4. 静态路由中的下一跳必须是本机可以直接访问的地址。
5. 双向通信需要双方都有正确的路由或回程路径。
6. Linux 主机要转发不同网段流量，需要开启 `ip_forward`。
7. VMware 中 VMnet 连接关系非常重要，IP 配置正确但 VMnet 接错仍然无法通信。

本实验加深了对 IP 地址、子网、网关、静态路由和 Linux 转发机制的理解，也为后续学习 NAT、Linux 网关服务器、防火墙和云网络打下基础。

---

## 十二、后续扩展计划

后续可以在本实验基础上继续扩展：

1. 给 jumper 增加一块 NAT 网卡，使仅主机网络中的 node1、node2 可以通过 jumper 访问外部网络。
2. 在 jumper 上配置 iptables MASQUERADE，实现 NAT 地址转换。
3. 配置永久静态路由，使路由规则重启后仍然生效。
4. 使用 tcpdump 抓包分析 node1、jumper、node2 之间的数据流向。
5. 配置防火墙规则，观察不同规则对跨网段通信的影响。

后续目标：

```text
node1 / node2 → jumper → NAT → 外部网络
```

通过该扩展，可以进一步理解 Linux 网关服务器和 NAT 转发的工作原理。