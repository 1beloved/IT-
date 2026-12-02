

## 第一章：STP 基础概念

### 1.1 STP 是什么？

STP 全称：

Spanning Tree Protocol（生成树协议）

它是一种二层防环协议，主要作用是在保留物理冗余链路的同时，通过逻辑阻塞部分端口，构建一个没有二层环路的转发拓扑。

STP 的核心目标：

- 防止二层交换网络出现环路。
    
- 保留冗余链路，提高网络可靠性。
    
- 当主链路发生故障时，启用备用链路。
    
- 保证二层网络最终形成无环拓扑。
    

### 1.2 为什么需要 STP？

假设三台交换机组成一个三角形：

[pingmynetwork.com](https://pingmynetwork.com/network/ccna-200-301/labs/spanning-tree-protocol-configuration?utm_source=chatgpt.com)

如果没有 STP，可能出现：

|故障|产生的问题|
|---|---|
|广播帧循环|广播风暴|
|未知单播循环|未知单播风暴|
|组播帧循环|组播异常扩散|
|MAC 地址反复学习|MAC 地址表震荡|
|大量重复帧|网络通信异常|
|大量报文处理|交换机 CPU 占用升高|

原因是：二层以太网帧没有类似 IPv4 TTL 的机制来限制帧在二层环路中无限循环。

### 1.3 STP 和 EtherChannel 的区别

|技术|解决的问题|
|---|---|
|STP|如何防止二层环路|
|EtherChannel|如何把多条物理链路组合成一条逻辑链路|

记忆：

- STP：防环。
    
- EtherChannel：链路聚合。
    

两者可以配合使用。

## 第二章：STP 标准和 Cisco 实现

### 2.1 标准归属

| 协议          | 标准或归属                  | 特点              |
| ----------- | ---------------------- | --------------- |
| STP         | IEEE 802.1D            | 传统生成树           |
| RSTP        | IEEE 802.1w，现并入 802.1Q | 快速生成树           |
| MSTP        | IEEE 802.1s，现并入 802.1Q | 多生成树            |
| PVST+       | Cisco                  | 每个 VLAN 独立生成树   |
| Rapid PVST+ | Cisco                  | 每个 VLAN 独立快速生成树 |

补充：传统 STP 的桥接标准后来经过整合，不能简单理解为当前 IEEE 802.1Q 只定义了传统 STP。

### 2.2 PVST+ 的特点

PVST+ 是 Cisco 的 Per-VLAN Spanning Tree Plus。

它的核心特点是：

每一个 VLAN 都有独立的生成树实例。

例如：

|VLAN|根桥|
|---|---|
|VLAN 10|SW1|
|VLAN 20|SW2|
|VLAN 30|SW3|

优点：

- 不同 VLAN 可以使用不同根桥。
    
- 可以实现二层流量负载分担。
    
- 每个 VLAN 可以独立调整 STP 参数。
    

缺点：

- VLAN 数量增加时，STP 实例也会增加。
    
- 需要维护更多的 BPDU 和生成树状态。
    

## 第三章：BPDU 基础

### 3.1 BPDU 是什么？

BPDU 全称：

Bridge Protocol Data Unit（桥协议数据单元）

交换机通过 BPDU 交换生成树信息。

主要包含：

- Root Bridge ID：当前认为的根桥。
    
- Root Path Cost：到根桥的路径开销。
    
- Bridge ID：发送 BPDU 的交换机身份。
    
- Port ID：发送 BPDU 的端口。
    
- Timer：生成树计时器信息。
    
- Flags：生成树标志位。
    

### 3.2 BPDU 的作用

[slideserve.com](https://www.slideserve.com/marcy/spanning-tree-protocol-stp?utm_source=chatgpt.com)

BPDU 的核心作用是让交换机知道：

1. 谁是根桥？
    
2. 自己到根桥的路径成本是多少？
    
3. 哪个端口是最佳路径？
    
4. 哪些端口需要阻塞？
    

### 3.3 传统 STP 的两种 BPDU

|类型|Type|作用|
|---|---|---|
|Configuration BPDU|0x00|传播根桥和生成树信息|
|TCN BPDU|0x80|通知拓扑变化|

注意：TCN BPDU 是传统 802.1D STP 中的拓扑变化通知机制。RSTP 主要通过 BPDU 中的 TC 标志传播拓扑变化，不再使用传统的独立 TCN BPDU 流程。

### 3.4 BPDU 封装

传统 IEEE STP BPDU 常见的二层封装：

text

```
Destination MAC: 01:80:c2:00:00:00
Source MAC:      发送端口 MAC
LLC DSAP:        0x42
LLC SSAP:        0x42
LLC Control:     0x03
BPDU Payload:    STP 信息
```

其中：

`01:80:c2:00:00:00`

是 IEEE 802.1D 桥接协议使用的保留组播地址。

它不是普通的组播数据流量，普通交换机不会把它像普通组播帧一样无限泛洪。

### 3.5 Configuration BPDU 字段

|字段|长度|作用|
|---|---|---|
|Protocol ID|2 字节|协议标识，通常为 0x0000|
|Version|1 字节|协议版本|
|BPDU Type|1 字节|BPDU 类型|
|Flags|1 字节|TC、TCA 等标志|
|Root ID|8 字节|根桥身份|
|Root Path Cost|4 字节|发送者到根桥的累计路径成本|
|Bridge ID|8 字节|发送者自己的桥 ID|
|Port ID|2 字节|发送端口 ID|
|Message Age|2 字节|BPDU 信息年龄|
|Max Age|2 字节|信息最大有效时间|
|Hello Time|2 字节|BPDU 发送周期|
|Forward Delay|2 字节|Listening、Learning 等待时间|

### 3.6 Flags 标志位

传统 Configuration BPDU 主要使用两个标志：

|标志|全称|作用|
|---|---|---|
|TC|Topology Change|通知拓扑变化|
|TCA|Topology Change Acknowledgment|确认收到 TCN|

特别注意：

RSTP 的 Flags 还包含 Proposal、Agreement、Learning、Forwarding、端口角色等信息。

## 第四章：STP 拓扑变化机制

### 4.1 什么是 TCN BPDU？

TCN = Topology Change Notification。

意思是：

我这里发生了拓扑变化，需要通知根桥。

传统 STP 中，非根交换机检测到影响生成树转发拓扑的变化后，会沿 Root Port 向根桥方向发送 TCN BPDU。

### 4.2 传统 STP 的 TCN 传播过程

[thebitbucket.co.uk](https://thebitbucket.co.uk/ccie/topic-notes/switching/spanning-tree-protocol-topic-notes/?utm_source=chatgpt.com)

过程：

1. 非根交换机检测到拓扑变化。
    
2. 通过 Root Port 向上游发送 TCN BPDU。
    
3. 上游交换机使用带 TCA 标志的 Configuration BPDU 确认。
    
4. 上游交换机继续向根桥发送 TCN。
    
5. 根桥在后续 Configuration BPDU 中设置 TC 标志。
    
6. 下游交换机收到 TC 后，缩短动态 MAC 地址表的老化时间。
    

### 4.3 TC 标志的作用

TC 不是直接清空整个 MAC 地址表。

传统 STP 中，交换机收到 TC 信息后，会临时缩短动态 MAC 地址的老化时间，通常使用 Forward Delay 作为临时老化时间。

默认 Forward Delay：

text

```
15 秒
```

目的是让交换机尽快淘汰过期的 MAC 地址信息，重新学习正确的路径。

## 第五章：STP 端口角色（Port Roles）

这是 STP 最重要的知识点之一。

STP 计算完成后，会为交换机的每个参与端口分配角色。

### 5.1 四种端口角色

|端口角色|Cisco 简写|作用|是否转发|
|---|---|---|---|
|Root Port|Root|非根桥到根桥的最佳路径|是|
|Designated Port|Desg|网段上负责转发的指定端口|是|
|Alternate Port|Altn|到根桥的备用路径|否|
|Backup Port|Back|同一网段上的备用端口|否|

### 5.2 Root Port（根端口）

特点：

- 只出现在非根桥上。
    
- 每台非根桥在每个 STP 实例中只有一个 Root Port。
    
- 是到 Root Bridge 的最佳路径。
    
- 正常情况下处于 Forwarding 状态。
    

### 5.3 Designated Port（指定端口）

特点：

- 每个网段只能有一个 Designated Port。
    
- 负责代表所在网段向其他网段转发流量。
    
- 正常情况下处于 Forwarding 状态。
    
- 根桥的活动端口通常都是 Designated Port。
    

### 5.4 Alternate Port（备用端口）

特点：

- 通过另一台交换机可以到达 Root Bridge。
    
- 作为备用路径。
    
- 正常情况下处于 Discarding（RSTP）或 Blocking（传统 STP）。
    

### 5.5 Backup Port（备份端口）

特点：

- 同一台交换机的另一个端口已经在同一个共享网段上承担 Designated 角色。
    
- 该端口作为备用。
    
- 正常情况下不转发数据。
    

### 5.6 Alternate 和 Backup 的区别

[ciscocentral.blogspot.com](https://ciscocentral.blogspot.com/p/rapid-spanning-tree-protocol-rstp-8021w.html?utm_source=chatgpt.com)

|对比|Alternate|Backup|
|---|---|---|
|备用路径|通过其他交换机|同一交换机的另一个端口|
|常见场景|冗余交换机上联|共享网段、本机多个端口接入同一网段|
|正常转发|否|否|

特别注意：

Blocking 是端口状态，不是端口角色。

## 第六章：STP 端口状态（Port States）

端口角色回答的是：

> 这个端口在生成树中承担什么身份？

端口状态回答的是：

> 这个端口当前能不能学习 MAC、转发数据？

### 6.1 传统 STP 五种状态

|状态|接收 BPDU|学习 MAC|转发数据|
|---|---|---|---|
|Disabled|否|否|否|
|Blocking|是|否|否|
|Listening|是|否|否|
|Learning|是|是|否|
|Forwarding|是|是|是|

### 6.2 状态变化过程

Blocking

不学习 MAC，不转发数据

Forward Delay：15 秒

Listening

参与生成树计算，不学习 MAC

Forward Delay：15 秒

Learning

开始学习 MAC，但不转发数据

Forwarding

正常学习 MAC 和转发数据

传统 STP 从 Listening 到 Forwarding 通常需要 30 秒。

### 6.3 RSTP 的状态区别

RSTP 不再使用传统 STP 的五种状态，而是简化为：

|RSTP 状态|含义|
|---|---|
|Discarding|不转发、不学习 MAC|
|Learning|学习 MAC，不转发|
|Forwarding|学习 MAC，正常转发|

这也是 RSTP 收敛速度更快的原因之一。

## 第七章：Path Cost（路径成本）

### 7.1 Path Cost 是什么？

Path Cost 表示交换机到根桥的路径开销。

核心原则：

路径总 Cost 越小，路径越优。

常见短路径成本：

|链路速率|STP Cost|
|---|---|
|10 Mbps|100|
|100 Mbps|19|
|1 Gbps|4|
|10 Gbps|2|

注意：不同 STP Cost 计算标准和设备配置可能不同，现代设备还可能使用 Long Path Cost。

### 7.2 Root Path Cost 如何计算？

公式：

Total Cost=Received Root Path Cost+Local Port Cost\text{Total Cost} = \text{Received Root Path Cost} + \text{Local Port Cost}

例如：

[learningnetwork.cisco.com](https://learningnetwork.cisco.com/s/question/0D53i00000KswnpCAB/trouble-understanding-stp-cost?utm_source=chatgpt.com)

- Root Bridge 发送 BPDU，Root Path Cost = 0。
    
- SW2 接收 BPDU 的端口 Cost = 4。
    
- SW2 到 Root 的总 Cost = 0 + 4 = 4。
    
- SW2 向下游发送 BPDU 时，携带 Root Path Cost = 4。
    
- SW3 再加上自己的接收端口 Cost = 4。
    

因此：

4+4=84+4=8

SW3 到根桥的路径成本为 8。

### 7.3 修改 Port Cost

例如：

cisco

```
conf t
interface ethernet 0/1
 spanning-tree vlan 10 cost 100
```

作用：

- 增大 Cost：让路径变差。
    
- 减小 Cost：让路径变优。
    

Port Cost 常用于控制 Root Port 的选择。

## 第八章：Bridge ID（桥 ID）

### 8.1 Bridge ID 是什么？

Bridge ID 用于唯一标识一台交换机在 STP 中的身份。

传统理解：

BID=Priority+MACBID=Priority+MAC

Cisco PVST+ 中还要考虑 Extended System ID：

BID=Priority+VLAN ID+MACBID=Priority+VLAN\ ID+MAC

### 8.2 Bridge ID 的组成

|组成|作用|
|---|---|
|Bridge Priority|桥优先级|
|Extended System ID|VLAN ID 等扩展系统标识|
|MAC Address|交换机 MAC 地址|

默认 Bridge Priority：

text

```
32768
```

选举原则：

Bridge ID 越小，越容易成为 Root Bridge。

比较顺序：

1. 先比较优先级。
    
2. 优先级相同，再比较 MAC 地址。
    

例如：

|交换机|Priority|MAC|
|---|---|---|
|SW1|24576|aaaa.aaaa.aaaa|
|SW2|32768|bbbb.bbbb.bbbb|
|SW3|32768|cccc.cccc.cccc|

SW1 的优先级最低，因此 SW1 成为根桥。

### 8.3 修改 Bridge Priority

让 SW1 成为 VLAN 10 的根桥：

cisco

```
spanning-tree vlan 10 priority 24576
```

指定主根桥：

cisco

```
spanning-tree vlan 10 root primary
```

指定备用根桥：

cisco

```
spanning-tree vlan 10 root secondary
```

注意：

- Priority 越小越优。
    
- 常见优先级以 4096 为步长。
    
- 默认通常为 32768。
    
- 实际显示的 Priority 可能包含 VLAN Extended System ID。
    

## 第九章：Port ID（端口 ID）

### 9.1 Port ID 是什么？

Port ID 用来标识交换机的 STP 端口。

由两个部分组成：

Port ID=Port Priority+Port NumberPort\ ID=Port\ Priority+Port\ Number

例如：

text

```
Port Priority = 128
Port Number   = 1
```

### 9.2 Port Priority

默认端口优先级：

text

```
128
```

常见取值：

text

```
0、16、32、48、64、80……
```

原则：

Port ID 越小，越优先。

### 9.3 修改 Port Priority

cisco

```
conf t
interface ethernet 0/1
 spanning-tree vlan 10 port-priority 64
```

作用：

当前面比较项目相同时，影响发送端口 ID 或本地接收端口 ID 的比较结果。

注意：它通常不是改变根桥位置或路径成本的首选工具。

## 第十章：STP 选举规则（重点）

这是 CCNA 考试和实际排障最重要的部分。

### 10.1 BPDU 选举向量

STP 主要按照以下顺序比较：

|顺序|比较项目|优先原则|
|---|---|---|
|1|Root Bridge ID|越小越优|
|2|Root Path Cost|越小越优|
|3|Sender Bridge ID|越小越优|
|4|Sender Port ID|越小越优|
|5|Receiver Port ID|越小越优|

可以记为：

根桥 ID → 根路径 Cost → 发送桥 ID → 发送端口 ID → 接收端口 ID。

### 10.2 什么是更优 BPDU？

交换机收到 BPDU 后，会将它与自己当前保存的生成树信息进行比较。

- 收到更优 BPDU：更新相关生成树信息。
    
- 收到更差 BPDU：通常保留当前更优信息。
    

注意，完整的端口角色选举还要考虑每个网段的比较过程，不能只看单独某个字段。

### 10.3 STP 完整计算步骤

1. 第一步：选举 Root Bridge
    
    所有交换机比较 Bridge ID，最小者成为根桥。
    
2. 第二步：选举 Root Port
    
    每台非根交换机选择到根桥总路径成本最小的端口。
    
3. 第三步：选举 Designated Port
    
    每个网段选择最优 BPDU 对应的端口作为指定端口。
    
4. 第四步：处理剩余端口
    
    其他冗余端口成为 Alternate 或 Backup，阻断环路。
    

最终形成无环的逻辑转发拓扑

## 第十一章：STP 三种常用调整方式

记住三个参数分别解决三个不同的问题。

|调整参数|解决的问题|
|---|---|
|Bridge Priority|谁当根桥|
|Port Cost|从哪条路径到根桥|
|Port Priority|条件相同时哪个端口更优|

### 11.1 修改根桥

cisco

```
spanning-tree vlan 10 priority 4096
```

### 11.2 修改路径成本

cisco

```
interface e0/1
 spanning-tree vlan 10 cost 100
```

### 11.3 修改端口优先级

cisco

```
interface e0/1
 spanning-tree vlan 10 port-priority 64
```

### 11.4 三者不要混淆

例如：

- 想让 SW1 成为 VLAN 10 根桥：改 Bridge Priority。
    
- 想让 SW2 通过另一条链路到达根桥：改 Port Cost。
    
- 两条并行链路 Cost 一样，想指定优先链路：改 Port Priority。
    

## 第十二章：STP 完整案例分析

现在结合你之前在 EVE-NG 中学习的三层交换机环境，做一个三角形拓扑案例。

### 12.1 物理拓扑

[learningnetwork.cisco.com](https://learningnetwork.cisco.com/s/question/0D53i00000U06uqCAB/for-each-switch-that-is-not-the-root-stp-must-elect-one-root-port-any-other-port-of-the-switch-will-be-in-the-blocking-or-forwarding-state-wheather-it-is-the-desgnated-port-of-the-segment-how-is-the-designated-port-of-a-segment-elected-?utm_source=chatgpt.com)

连接关系：

|设备|本地端口|对端设备|对端端口|
|---|---|---|---|
|SW1|e0/0|SW2|e0/0|
|SW1|e0/1|SW3|e0/0|
|SW2|e0/1|SW3|e0/1|
|SW2|e0/2|SW3|e0/2|

假设：

- 所有设备优先级相同。
    
- SW1 的 MAC 地址最小。
    
- 所有链路速率相同。
    
- 两条 SW2-SW3 链路都是独立的物理链路，没有配置 EtherChannel。
    

### 12.2 第一步：选 Root Bridge

由于三台交换机 Priority 相同：

继续比较 MAC 地址。

假设：

|设备|MAC|
|---|---|
|SW1|aabb.cc00.0100|
|SW2|aabb.cc00.0200|
|SW3|aabb.cc00.0300|

SW1 MAC 最小。

因此：

SW1 = Root Bridge

### 12.3 第二步：选 Root Port

SW2：

- e0/0 直接连接 SW1。
    
- e0/1、e0/2 需要经过 SW3 才能到达 SW1。
    

所以 SW2 e0/0 成为 Root Port。

SW3：

- e0/0 直接连接 SW1。
    
- 通过 SW2 到达 SW1 需要经过额外链路。
    

所以 SW3 e0/0 成为 Root Port。

### 12.4 第三步：选 Designated Port

根桥 SW1 的两个活动端口：

- SW1 e0/0：Designated。
    
- SW1 e0/1：Designated。
    

SW2 和 SW3 之间有两条独立链路。

两台交换机到根桥的 Root Path Cost 相同。

继续比较 Bridge ID：

SW2 的 Bridge ID 小于 SW3。

所以 SW2 在两条链路上都成为 Designated。

SW3 对应的两个端口成为 Alternate。

### 12.5 最终端口角色

|设备|接口|角色|状态|
|---|---|---|---|
|SW1|e0/0|Designated|Forwarding|
|SW1|e0/1|Designated|Forwarding|
|SW2|e0/0|Root|Forwarding|
|SW2|e0/1|Designated|Forwarding|
|SW2|e0/2|Designated|Forwarding|
|SW3|e0/0|Root|Forwarding|
|SW3|e0/1|Alternate|Blocking|
|SW3|e0/2|Alternate|Blocking|

注意：这个结果建立在题目给定的优先级、Cost 和 MAC 条件下，实际设备以 BPDU 和 `show spanning-tree` 输出为准。

### 12.6 如果 SW3 直连 SW1 的链路故障？

SW3 需要重新选择 Root Port。

候选路径：

- SW3 e0/1：经过 SW2 e0/1。
    
- SW3 e0/2：经过 SW2 e0/2。
    

如果 Cost 相同，Sender Bridge ID 也相同，就比较 Sender Port ID。

假设 SW2 e0/1 的 Port ID 小于 e0/2：

- SW3 e0/1 成为新的 Root Port。
    
- SW3 e0/2 继续保持 Alternate。
    

这就是 STP 的备用链路接管机制。

## 第十三章：STP Timer（计时器）

传统 STP 的三个核心计时器：

|Timer|默认值|作用|
|---|---|---|
|Hello Time|2 秒|根桥发送 BPDU 的周期|
|Max Age|20 秒|BPDU 信息的最大有效时间|
|Forward Delay|15 秒|Listening、Learning 状态的等待时间|

### 13.1 Hello Time

根桥每隔 2 秒发送一次 Configuration BPDU。

### 13.2 Max Age

如果交换机长时间没有收到有效的 BPDU，超过 Max Age，可能认为原来的路径信息失效。

### 13.3 Forward Delay

传统 STP 中：

- Listening：15 秒。
    
- Learning：15 秒。
    

因此：

15+15=30 秒15+15=30\text{ 秒}

### 13.4 STP 收敛时间

|故障场景|传统 STP 常见时间|
|---|---|
|直接链路故障|约 30 秒|
|间接故障|最坏约 50 秒|

间接故障的计算：

20+15+15=50 秒20+15+15=50\text{ 秒}

即：

Max Age + Forward Delay + Forward Delay。

注意：这是传统 STP 的经典理论时间，不代表所有实际故障都严格等待这些时间。RSTP 使用不同的快速收敛机制。

### 13.5 为什么不建议随意修改 Timer？

因为计时器需要在整个生成树拓扑中保持协调。

实际网络中，建议优先：

- 合理规划 Root Bridge。
    
- 使用 Rapid PVST+ 或 RSTP。
    
- 在终端接入口使用 PortFast。
    
- 使用 BPDU Guard 保护接入口。
    

## 第十四章：PVST+ 和 VLAN 负载分担

PVST+ 的核心是：

每个 VLAN 都有独立的 STP 实例和根桥选举。

例如：

[networklessons.com](https://networklessons.com/spanning-tree/spanning-tree-root-bridge-configuration?utm_source=chatgpt.com)

可以这样规划：

|VLAN|Root Bridge|主要流量方向|
|---|---|---|
|VLAN 10|SW1|SW1|
|VLAN 20|SW2|SW2|
|VLAN 30|SW3|SW3|

这样可以让不同 VLAN 的流量利用不同的交换机和链路。

### 配置示例

SW1：

cisco

```
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
```

SW2：

cisco

```
spanning-tree vlan 20 root primary
spanning-tree vlan 10 root secondary
```

这样可以实现 VLAN 级别的二层负载分担。

## 第十五章：STP 排障命令

这一章建议你在 EVE-NG 中反复练习。

### 15.1 查看指定 VLAN 的生成树

cisco

```
show spanning-tree vlan 10
```

重点观察：

- Root ID
    
- Bridge ID
    
- Root Port
    
- Designated Port
    
- Alternate Port
    
- Port Cost
    
- Port State
    

### 15.2 查看根桥信息

cisco

```
show spanning-tree root
```

### 15.3 查看 STP 摘要

cisco

```
show spanning-tree summary
```

### 15.4 查看接口详细信息

cisco

```
show spanning-tree interface ethernet 0/1 detail
```

### 15.5 查看不一致端口

cisco

```
show spanning-tree inconsistentports
```

### 15.6 配合其他命令排障

cisco

```
show interfaces trunk
show vlan brief
show interfaces status
show mac address-table
show spanning-tree
```

建议养成习惯：发现 VLAN 不通时，不要只检查 IP 地址，还要检查 Trunk 是否允许对应 VLAN，以及 STP 是否阻塞了相关链路。

## 第十六章：STP 常见故障与解决方向

|故障现象|常见原因|排查方向|
|---|---|---|
|根桥不是预期设备|Priority 或 MAC 不符合预期|`show spanning-tree root`|
|某 VLAN 无法通信|Trunk 未允许 VLAN|`show interfaces trunk`|
|某条链路不转发|STP 正常阻塞冗余链路|`show spanning-tree vlan X`|
|MAC 地址震荡|二层环路或错误接线|检查拓扑和 STP|
|STP 收敛慢|使用传统 STP|考虑 Rapid PVST+|
|接入口出现 STP 异常|PortFast、BPDU Guard 配置不当|检查端口保护配置|
|端口 Inconsistent|Root Guard、Loop Guard 等保护机制触发|`show spanning-tree inconsistentports`|

### 生产网络建议

|场景|建议|
|---|---|
|根桥规划|主动配置 Root Primary / Secondary|
|PC 接入口|PortFast + BPDU Guard|
|交换机互联口|正常参与 STP，不要随意配置 PortFast|
|多条冗余链路|考虑 EtherChannel|
|VLAN 数量较多|考虑 MST|

## 第十七章：CCNA 必须掌握的重点总结

这部分建议你收藏，作为考前速记。

### 17.1 核心概念速记

|知识点|必须记住的内容|
|---|---|
|STP|防止二层环路|
|BPDU|交换机交换 STP 信息|
|Root Bridge|Bridge ID 最小的交换机|
|Root Port|非根桥到根桥的最佳路径|
|Designated Port|网段上的指定转发端口|
|Alternate Port|备用路径端口|
|Backup Port|同一网段上的备用端口|
|Blocking|阻塞状态，不是角色|
|Path Cost|路径成本越小越优|
|Bridge Priority|越小越优|
|Port Priority|越小越优|
|PVST+|每个 VLAN 独立运行生成树|

### 17.2 三个最重要的选举参数

Bridge Priority

# 谁当根桥？

修改交换机的桥优先级。

`spanning-tree vlan 10 priority 4096`

Port Cost

# 走哪条路径？

修改端口路径成本。

`spanning-tree vlan 10 cost 100`

Port Priority

# 并行端口选谁？

修改端口优先级。

`spanning-tree vlan 10 port-priority 64`

### 17.3 最重要的三个数字

# 2s

Hello Time

# 20s

Max Age

# 15s

Forward Delay

### 17.4 STP 和 HSRP 的区别

结合你之前学习的 HSRP，这两个协议一定要区分：

|对比|STP|HSRP|
|---|---|---|
|工作层次|二层|三层网关冗余|
|主要目的|防止二层环路|提供网关冗余|
|选举对象|Root Bridge|Active Router|
|优先级|越小越优|越大越优|
|备用角色|Alternate|Standby|
|常用命令|`spanning-tree`|`standby`|

特别推荐你记住一个企业网络设计原则：

HSRP 的 Active 设备，最好与对应 VLAN 的 STP Root Bridge 保持一致。

例如：

- VLAN 10：SW1 是 STP Root，也是 HSRP Active。
    
- VLAN 20：SW2 是 STP Root，也是 HSRP Active。
    

这样可以减少二层流量绕路。

## 第十八章：你的 EVE-NG 实战学习路线

建议你按照下面顺序进行实验，不要只背理论。

## STP 实验路线

1. 实验 1：基础 STP
    
    三台交换机组成三角形，观察 Root Bridge、Root Port 和 Alternate Port。
    
    基础必做
    
2. 实验 2：修改 Bridge Priority
    
    手动指定 SW1 为根桥，再指定 SW2 为备用根桥。
    
3. 实验 3：修改 Port Cost
    
    改变链路 Cost，观察 Root Port 如何变化。
    
4. 实验 4：修改 Port Priority
    
    使用两条并行链路，观察端口 ID 对选举的影响。
    
5. 实验 5：PVST+
    
    VLAN 10 让 SW1 当根桥，VLAN 20 让 SW2 当根桥。
    
6. 实验 6：RSTP / Rapid PVST+
    
    对比传统 STP 和快速生成树的收敛过程。
    
7. 实验 7：STP + HSRP 综合实验
    
    让 STP Root 和 HSRP Active 保持一致，实现二层与三层冗余配合。
    
    综合重点
    

## 最后：这份笔记需要特别注意的几个技术细节

为了避免以后学到更深入的交换技术时出现概念混淆，我特别强调五点：

1. STP 选举不是简单地比较 MAC 地址，而是先比较完整的 Bridge ID。
    
2. Root Path Cost 是 BPDU 中携带的累计成本，接收交换机再加上本地接收端口 Cost。
    
3. Alternate、Backup 是端口角色；Blocking 是传统 STP 端口状态。
    
4. 传统 STP 的 TCN 和 RSTP 的 TC 标志传播机制不同。
    
5. 传统 STP 的 30 秒、50 秒是经典收敛时间计算，不应直接套用到 RSTP。
    

我的学习建议： 你现在已经学习了 VLAN、Trunk、SVI、HSRP，下一步非常适合把 STP 和 HSRP 结合起来做综合实验。这是 CCNA 交换技术中非常重要的一部分。

这份内容可以作为你的 STP 主笔记，后续再在每个实验下面补充 EVE-NG 的实际命令输出和故障现象。