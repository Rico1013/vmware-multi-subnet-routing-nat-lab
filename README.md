# VMware Multi-Subnet Routing and NAT Gateway Lab

## 项目简介

本项目基于 VMware Workstation 搭建本地网络实验环境，模拟小型企业或云环境中的多网段内网通信与 NAT 网关访问外部网络的场景。

实验主要包含两个部分：

1. **Static Routing Lab**：通过 Linux 主机作为 jumper，实现不同私有网段之间的静态路由通信。
2. **NAT Gateway Lab**：在静态路由实验基础上，为 jumper 增加 NAT 出口网卡，使仅主机网络中的内网主机可以通过 Linux NAT 网关访问外部网络。

该项目用于练习和理解以下网络与 Linux 运维基础：

* VMware Host-only 网络
* VMware NAT 网络
* 多网卡 Linux 主机配置
* 静态 IP 配置
* 静态路由配置
* Linux IP forwarding
* iptables MASQUERADE
* Linux 网关服务器
* 内网主机通过 NAT 访问外网
* 网络故障排查思路

---

## 实验场景说明

本实验模拟了一个小型企业或云网络环境：

```text
Private Subnet A        Linux Gateway / Jumper        Private Subnet B
node1                   jumper                        node2
10.1.1.1/24      <-->   10.1.1.254/24
                         172.16.0.254/24      <-->   172.16.0.1/24
                         NAT Interface
                              |
                              |
                         External Network
```

其中：

* `node1` 和 `node2` 位于不同的私有网段。
* `jumper` 同时连接多个网段，充当 Linux 路由器。
* 通过静态路由和 IP 转发，实现 node1 与 node2 跨网段通信。
* 在 NAT 扩展实验中，jumper 通过 NAT 网卡连接外部网络，并使用 iptables MASQUERADE 实现内网主机访问外网。

---

## 实验环境

| 项目     | 说明                               |
| ------ | -------------------------------- |
| 虚拟化平台  | VMware Workstation               |
| 操作系统   | Ubuntu Server 24.04              |
| 虚拟机数量  | 3 台                              |
| 虚拟机名称  | node1、node2、jumper               |
| 网络模式   | Host-only、NAT                    |
| 路由方式   | Static Route、Linux IP Forwarding |
| NAT 实现 | iptables MASQUERADE              |

---


## 实验文档

### 1. Static Routing Lab

文档地址：

[Static Routing Lab](./docs/static-routing-lab.md)

该实验实现了：

* 创建多个 VMware Host-only 网络
* 配置 node1、node2、jumper 静态 IP
* jumper 多网卡连接不同网段
* 开启 Linux IP forwarding
* node1 和 node2 添加静态路由
* 实现不同网段主机互相通信

核心拓扑：

```text
node1: 10.1.1.1/24
   |
   | VMnet3
   |
jumper: 10.1.1.254/24
jumper: 172.16.0.254/24
   |
   | VMnet4
   |
node2: 172.16.0.1/24
```

---

### 2. NAT Gateway Lab

文档地址：

[NAT Gateway Lab](./docs/nat-gateway-lab.md)

该实验在静态路由实验基础上扩展，实现：

* jumper 新增 NAT 网络适配器
* jumper 自身访问外部网络
* node1、node2 将默认网关指向 jumper
* jumper 开启 IP forwarding
* jumper 使用 iptables MASQUERADE 做源地址转换
* node1、node2 通过 jumper 访问外部网络

核心拓扑：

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

---

## 项目总结

本项目通过 VMware 搭建了一个本地多网段网络实验环境，模拟了企业或云环境中常见的私有网络通信与 NAT 网关访问外部网络场景。

通过本实验，可以理解：

1. 同网段主机通信不需要网关。
2. 跨网段通信需要路由器或三层转发设备。
3. Linux 主机可以通过开启 `ip_forward` 充当路由器。
4. 静态路由的下一跳必须位于本机直连网段。
5. 内网主机访问外部网络时，需要 NAT 地址转换。
6. iptables MASQUERADE 可以将内网地址伪装为网关出口地址。
7. VMware VMnet 的连接关系对实验连通性非常关键。
8. 网络排障应按照“IP → 网关 → 路由 → 转发 → NAT → DNS”的顺序逐层检查。

---

## 后续扩展方向

后续可以继续扩展以下内容：

* 使用 tcpdump 抓包分析数据包转发过程
* 将临时路由写入 netplan，实现永久静态路由
* 持久化 iptables NAT 规则
* 配置 UFW 或 iptables 防火墙规则
* 模拟只允许部分内网主机访问外网
* 搭建 DNS 转发服务
* 模拟云环境中的 Public Subnet / Private Subnet / NAT Gateway 架构
