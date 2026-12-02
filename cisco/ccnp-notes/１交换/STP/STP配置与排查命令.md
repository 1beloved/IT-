

# 一、STP 基础查看命令

这部分是日常排障最常用的命令。

| 命令                                         | 含义                  |
| ------------------------------------------ | ------------------- |
| `show spanning-tree`                       | 查看所有 VLAN 的 STP 信息  |
| `show spanning-tree vlan 10`               | 查看 VLAN 10 的生成树信息   |
| `show spanning-tree root`                  | 查看根桥信息              |
| `show spanning-tree summary`               | 查看 STP 汇总信息         |
| `show spanning-tree detail`                | 查看 STP 详细信息         |
| `show spanning-tree interface e0/1`        | 查看指定接口的 STP 信息      |
| `show spanning-tree interface e0/1 detail` | 查看指定接口的 STP 详细信息    |
| `show spanning-tree inconsistentports`     | 查看 STP 不一致端口        |
| `show spanning-tree blockedports`          | 查看被阻塞的端口（部分 IOS 支持） |

### 重点查看什么？

执行：

cisco

```
show spanning-tree vlan 10
```

重点关注：

- Root ID：当前 VLAN 的根桥信息。
    
- Bridge ID：当前交换机自身的桥 ID。
    
- Root Port：到达根桥的最佳路径端口。
    
- Desg：指定端口。
    
- Altn：备用端口。
    
- Cost：路径成本。
    
- Priority：桥优先级或端口优先级。
    
- FWD：Forwarding，转发状态。
    
- BLK：Blocking，阻塞状态。
    

# 二、STP 模式配置命令

用于选择交换机使用哪种生成树协议。

|命令|含义|
|---|---|
|`spanning-tree mode pvst`|启用 Cisco PVST+|
|`spanning-tree mode rapid-pvst`|启用 Rapid PVST+|
|`spanning-tree mode mst`|启用 MST|
|`no spanning-tree vlan 10`|关闭 VLAN 10 的 STP（谨慎使用）|

### 配置示例

cisco

```
configure terminal
spanning-tree mode rapid-pvst
```

含义：

将交换机的生成树模式设置为 Rapid PVST+，即每个 VLAN 独立运行快速生成树实例。

注意：不同交换机型号和 IOS 版本支持的模式可能不同。

# 三、Bridge Priority 桥优先级配置

作用：控制哪台交换机成为 Root Bridge。

核心原则：

Bridge Priority 越小，越容易成为根桥。

### 1. 手动设置桥优先级

cisco

```
spanning-tree vlan 10 priority 24576
```

含义：

将当前交换机 VLAN 10 的 STP 桥优先级设置为 24576。

### 2. 设置主根桥

cisco

```
spanning-tree vlan 10 root primary
```

含义：

让当前交换机优先成为 VLAN 10 的根桥。

### 3. 设置备用根桥

cisco

```
spanning-tree vlan 10 root secondary
```

含义：

将当前交换机配置为 VLAN 10 的备用根桥。

### 常见优先级

|Priority|说明|
|---|---|
|0|最高优先级|
|4096|很高|
|8192|很高|
|16384|较高|
|24576|较高|
|28672|较高|
|32768|默认值|

注意：

- 桥优先级通常以 4096 为步长。
    
- 数值越小越优。
    
- `root primary` 和 `root secondary` 是自动计算优先级的宏命令，不是固定优先级。
    

### EVE-NG 实验示例

SW1：

cisco

```
spanning-tree vlan 10 priority 24576
```

SW2：

cisco

```
spanning-tree vlan 10 priority 28672
```

SW3：

cisco

```
spanning-tree vlan 10 priority 32768
```

预期结果：SW1 成为 VLAN 10 的根桥（假设其他条件正常）。

# 四、Port Cost 端口路径成本配置

作用：控制交换机通过哪条链路到达根桥。

核心原则：

Cost 越小，路径越优。

### 1. 配置接口 Cost

cisco

```
interface ethernet 0/1
 spanning-tree vlan 10 cost 100
```

含义：

将当前接口在 VLAN 10 中的 STP 路径成本设置为 100。

### 2. 恢复默认 Cost

cisco

```
interface ethernet 0/1
 no spanning-tree vlan 10 cost
```

含义：

删除手动设置的 Cost，恢复自动计算的默认值。

### Cost 参考值

|链路速率|常见 Short Cost|
|---|---|
|10 Mbps|100|
|100 Mbps|19|
|1 Gbps|4|
|10 Gbps|2|

注意：不同设备可能使用 Short 或 Long Path Cost，实际值以设备输出为准。

# 五、Port Priority 端口优先级配置

作用：控制在其他选举条件相同的情况下，哪个端口更优。

核心原则：

Port Priority 越小，越优。

### 1. 配置端口优先级

cisco

```
interface ethernet 0/1
 spanning-tree vlan 10 port-priority 64
```

含义：

将当前接口在 VLAN 10 中的端口优先级设置为 64。

### 2. 恢复默认优先级

cisco

```
interface ethernet 0/1
 no spanning-tree vlan 10 port-priority
```

### 常见优先级

|Priority|说明|
|---|---|
|0|更优|
|16|更优|
|32|更优|
|64|更优|
|128|默认值|
|240|较差|

注意：

- 常见取值为 0～240。
    
- 以 16 为步长。
    
- Port Priority 是 Port ID 的组成部分。
    
- 它不是改变 Root Bridge 的工具。
    

# 六、PortFast 端口快速转发

作用：让连接终端设备的接入口快速进入转发状态，避免等待传统 STP 的 Listening 和 Learning。

### 1. 单接口启用 PortFast

cisco

```
interface ethernet 0/1
 spanning-tree portfast
```

### 2. 全局启用 PortFast 默认行为

cisco

```
spanning-tree portfast default
```

含义：

对符合条件的接入层端口启用 PortFast。

### 3. 关闭接口 PortFast

cisco

```
interface ethernet 0/1
 spanning-tree portfast disable
```

### 4. 查看 PortFast 配置

cisco

```
show spanning-tree interface ethernet 0/1 detail
```

注意：

PortFast 适用于连接 PC、服务器等终端的端口，不应该随意配置在交换机之间的二层互联链路上。

# 七、BPDU Guard BPDU 保护

作用：防止接入口意外接入交换机，导致生成树拓扑受到影响。

### 1. 接口启用 BPDU Guard

cisco

```
interface ethernet 0/1
 spanning-tree bpduguard enable
```

含义：

接口收到 BPDU 后，会进入 Err-disabled 状态。

### 2. 全局启用 BPDU Guard 默认行为

cisco

```
spanning-tree portfast bpduguard default
```

含义：

对启用了 PortFast 的端口默认启用 BPDU Guard。

### 3. 查看接口状态

cisco

```
show interfaces status
```

### 4. 恢复接口

cisco

```
interface ethernet 0/1
 shutdown
 no shutdown
```

注意：恢复前应先排除误接交换机等原因，否则可能再次触发保护。

# 八、Root Guard 根桥保护

作用：防止不希望成为根桥的下游交换机，通过发送更优 BPDU 抢占根桥位置。

### 1. 启用 Root Guard

cisco

```
interface ethernet 0/1
 spanning-tree guard root
```

含义：

如果接口收到更优的 BPDU，可能进入 Root Inconsistent 状态，阻止其成为根路径。

### 2. 取消 Root Guard

cisco

```
interface ethernet 0/1
 no spanning-tree guard root
```

### 3. 查看异常端口

cisco

```
show spanning-tree inconsistentports
```

适用场景：

通常用于连接下游交换机的指定端口，保护根桥位置。

# 九、Loop Guard 环路保护

作用：防止由于 BPDU 意外停止接收，导致原本阻塞的端口错误进入转发状态。

### 1. 接口启用 Loop Guard

cisco

```
interface ethernet 0/1
 spanning-tree guard loop
```

### 2. 全局启用 Loop Guard

cisco

```
spanning-tree loopguard default
```

### 3. 取消接口 Loop Guard

cisco

```
interface ethernet 0/1
 no spanning-tree guard loop
```

适用场景：

用于需要接收 BPDU 的交换机互联链路，降低单向链路故障导致二层环路的风险。

注意：Loop Guard 和 Root Guard 解决的问题不同，不要混淆。

# 十、STP Timer 计时器配置

作用：修改生成树的计时参数。

|命令|含义|默认值|
|---|---|---|
|`spanning-tree vlan 10 hello-time 2`|BPDU 发送间隔|2 秒|
|`spanning-tree vlan 10 max-age 20`|BPDU 最大有效时间|20 秒|
|`spanning-tree vlan 10 forward-time 15`|转发延迟时间|15 秒|

### 配置示例

cisco

```
configure terminal
spanning-tree vlan 10 hello-time 2
spanning-tree vlan 10 max-age 20
spanning-tree vlan 10 forward-time 15
```

注意：

通常不建议随意修改 STP Timer。优先使用 RSTP 或 Rapid PVST+ 改善收敛速度。

# 十一、其他常用保护及辅助命令

|命令|含义|
|---|---|
|`spanning-tree etherchannel guard misconfig`|检测 EtherChannel 与 STP 相关的不一致配置|
|`spanning-tree extend system-id`|使用扩展系统 ID（现代 Cisco 设备通常默认启用）|
|`show spanning-tree vlan 10 detail`|查看指定 VLAN 的 STP 详细信息|
|`show spanning-tree mst`|查看 MST 信息|
|`show spanning-tree summary`|查看 STP 汇总状态|

# 十二、STP 命令总速查表

这张表建议重点收藏。

|学习目标|命令|核心作用|
|---|---|---|
|查看 STP|`show spanning-tree`|查看生成树|
|查看 VLAN|`show spanning-tree vlan 10`|查看指定 VLAN|
|查看根桥|`show spanning-tree root`|查看根桥|
|查看接口|`show spanning-tree interface e0/1`|查看端口角色|
|修改模式|`spanning-tree mode rapid-pvst`|使用快速 PVST|
|修改根桥|`spanning-tree vlan 10 priority 24576`|修改桥优先级|
|主根桥|`spanning-tree vlan 10 root primary`|指定主根桥|
|备用根桥|`spanning-tree vlan 10 root secondary`|指定备用根桥|
|修改 Cost|`spanning-tree vlan 10 cost 100`|修改路径成本|
|修改 Port Priority|`spanning-tree vlan 10 port-priority 64`|修改端口优先级|
|启用 PortFast|`spanning-tree portfast`|终端口快速转发|
|启用 BPDU Guard|`spanning-tree bpduguard enable`|BPDU 保护|
|启用 Root Guard|`spanning-tree guard root`|根桥保护|
|启用 Loop Guard|`spanning-tree guard loop`|环路保护|
|查看异常端口|`show spanning-tree inconsistentports`|检查不一致端口|

# 十三、EVE-NG 综合实验：三台交换机配置 STP

[ithy.com](https://ithy.com/article/cisco-spanning-tree-protocol-overview-rh5x2y8n?utm_source=chatgpt.com)

假设：

- SW1：主根桥。
    
- SW2：备用根桥。
    
- SW3：普通交换机。
    
- VLAN 10：三台交换机都存在。
    
- 三台交换机之间使用 Trunk。
    

### SW1 配置

cisco

```
conf t
spanning-tree mode rapid-pvst

vlan 10

spanning-tree vlan 10 priority 24576

interface e0/0
 switchport mode trunk

interface e0/1
 switchport mode trunk
end
```

### SW2 配置

cisco

```
conf t
spanning-tree mode rapid-pvst

vlan 10

spanning-tree vlan 10 priority 28672

interface e0/0
 switchport mode trunk

interface e0/1
 switchport mode trunk
end
```

### SW3 配置

cisco

```
conf t
spanning-tree mode rapid-pvst

vlan 10

interface e0/0
 switchport mode trunk

interface e0/1
 switchport mode trunk
end
```

### 验证

三台交换机分别执行：

cisco

```
show spanning-tree vlan 10
show spanning-tree root
show interfaces trunk
```

预期：

- SW1 成为 VLAN 10 的根桥。
    
- SW2 的优先级低于 SW3，因此在其他条件合适时更有机会成为备用根桥。
    
- SW3 根据 BPDU 选举结果决定 Root Port、Designated Port 和 Alternate Port。
    

## 十四、最值得记住的五组命令

第一组

控制谁当根桥

cisco

```
spanning-tree vlan 10 priority 24576
spanning-tree vlan 10 root primary
spanning-tree vlan 10 root secondary
```

第二组

控制走哪条路径

cisco

```
interface e0/1
 spanning-tree vlan 10 cost 100
```

第三组

控制并行端口选举

cisco

```
interface e0/1
 spanning-tree vlan 10 port-priority 64
```

第四组

保护接入口

cisco

```
interface e0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
```

第五组

排查 STP

cisco

```
show spanning-tree vlan 10
show spanning-tree root
show spanning-tree inconsistentports
```

学习建议： 你现在不要急着背所有命令。先掌握 Bridge Priority、Port Cost、Port Priority、PortFast、BPDU Guard 这五组，再通过 EVE-NG 实验观察端口角色和状态变化。

这五组基本构成了 CCNA 阶段 STP 配置与排障的核心。