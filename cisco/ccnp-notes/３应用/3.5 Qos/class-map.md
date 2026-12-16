`class-map` 和 `route-map` 都是 Cisco IOS 里“先匹配、再执行动作”的工具，但**它们服务的对象和用在的地方完全不同**。你熟悉 `route-map`，可以用它来类比理解 `class-map`。

---

## 一、一句话定位

- **`route-map`**：主要用在**路由策略**里，匹配路由、决定“这条路由怎么处理”（放行、拒绝、改属性、改下一跳等）。
- **`class-map`**：用在 **QoS 策略（MQC）** 里，匹配**数据流量**、决定“这个报文属于哪一类”。

**`route-map` 管路由，`class-map` 管流量。**

---

## 二、class-map 是什么

`class-map` = **类映射**，是 Cisco **MQC（Modular QoS CLI，模块化 QoS 命令行）** 里的“分类”组件。

它的作用只有一个：**定义“哪些流量属于同一类”**。它本身**不执行任何动作**，只是给后面的 `policy-map` 提供“匹配结果”。

你文档里“分类”一节写得很清楚：**分类是 QoS 的入口。设备必须先识别流量，后面才能标记、排队、限速或整形。**

### 基本结构

```
class-map match-any VIDEO
 match access-group name VIDEO-TRAFFIC
```

- `class-map match-any VIDEO`：创建一个类，名字叫 `VIDEO`。
- `match-any`：类里多条 match 条件，**命中任意一条**就算匹配。
- `match-all`:表示**全部命中**才算匹配
- `match access-group name VIDEO-TRAFFIC`：用 ACL 来匹配流量。这条ACL叫VIDEO-TRAFFIC

也可以 `match-all`：**所有条件都命中**才算匹配。

---

## 三、class-map 和 route-map 对比

| 对比项    | `route-map`                                         | `class-map`                                                                  |
| ------ | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| 主要用途   | **路由策略**（路由重分发、BGP/OSPF 属性、PBR 等）                   | **QoS 流量分类**                                                                 |
| 匹配对象   | **路由条目**、下一跳、metric、tag、AS path 等                   | **数据报文**：ACL、DSCP、CoS、协议、VLAN、接口等                                            |
| 常见匹配命令 | `match ip address`、`match metric`、`match community` | `match access-group`、`match dscp`、`match cos`、`match protocol`               |
| 动作在哪   | `route-map` 里直接写 `set`、`permit`/`deny`              | **动作不在 class-map 里**，在 `policy-map` 里写 `set`、`police`、`bandwidth`、`priority` |
| 调用方式   | `redistribute ... route-map`、`route-map ...` 等      | `policy-map` 引用 `class-map`，再由 `service-policy` 应用到接口                        |
| 核心逻辑   | 匹配路由 → 执行路由动作                                       | 匹配流量 → 交给 policy-map 执行 QoS 动作                                               |

---

## 四、class-map 在 QoS 里的完整链条

`class-map` 只是第一步，完整 MQC 是三层：

```
class-map   →   定义“谁属于哪一类”（分类）
policy-map  →   定义“这一类要做什么动作”（标记/限速/排队/整形）
service-policy → 把 policy-map 应用到接口的入方向或出方向（生效）
```

例如：

```
class-map match-any VOICE
 match dscp ef

policy-map WAN-OUT
 class VOICE
  priority percent 20
 class class-default
  fair-queue

interface GigabitEthernet0/1
 service-policy output WAN-OUT
```

- `class-map VOICE`：匹配 DSCP EF 的流量。
- `policy-map WAN-OUT`：对 `VOICE` 类执行 `priority percent 20`（LLQ 优先队列，给 20% 带宽）。
- `service-policy output WAN-OUT`：应用到接口出方向，真正生效。

**注意：`class-map` 自己不执行动作，动作都在 `policy-map` 里。** 这和你用 `route-map` 时直接在 route-map 里写 `set` 不太一样。

---

## 五、class-map 的常见匹配条件

结合你文档里的分类表：

| 匹配条件 | 命令示例 |
|---|---|
| ACL | `match access-group name VIDEO-TRAFFIC` |
| DSCP | `match dscp ef`、`match dscp af41` |
| CoS | `match cos 5` |
| IP Precedence | `match precedence 5` |
| 协议/端口 | `match protocol http`、`match protocol secure-http` |
| NBAR | `match protocol rtp` |
| 接口/VLAN | 按接口或 VLAN 匹配 |

---

## policy-map
## 一、`class-map match-any WEB-NBAR` 里的 `match-any` 是什么意思
```
class-map match-any WEB-NBAR
 match protocol http
 match protocol secure-http
```

### 1. `class-map match-any WEB-NBAR`

- `class-map`：创建一个**类映射**，用来定义“哪些流量属于同一类”。
    
- `match-any`：**匹配方式**，意思是这个类里有多条 `match` 条件时，**只要命中任意一条，就算属于这个类**。
    
- `WEB-NBAR`：这个类的名字，自己起的，后面 `policy-map` 要用这个名字来引用。
    

### 2. 两条 `match protocol`

- `match protocol http`：用 NBAR 匹配 **HTTP** 协议流量。
    
- `match protocol secure-http`：用 NBAR 匹配 **HTTPS（secure-http）** 协议流量。
    

### 3. 合起来的意思

因为用了 `match-any`，所以：

> **HTTP 或 HTTPS，只要命中其中任意一个，这个报文就属于 `WEB-NBAR` 类。**

对比一下：

|写法|含义|
|---|---|
|`match-any`|多条条件，**命中任意一条**就算匹配（OR 逻辑）|
|`match-all`|多条条件，**必须全部命中**才算匹配（AND 逻辑）|

所以这里用 `match-any`，就是“HTTP 或 HTTPS 都算 WEB 类”。

---

## 二、`policy-map` 部分

text

```
policy-map MARK-NBAR
 class WEB-NBAR
  set dscp af21

```
### 4. `policy-map MARK-NBAR`

- `policy-map`：创建一个**策略映射**，用来定义“对某一类流量执行什么动作”。
    
- `MARK-NBAR`：策略名字，自己起的。
    
- 注意：`policy-map` 里**引用 class-map**，动作写在 `policy-map` 里，不写在 `class-map` 里。
    

### 5. `class WEB-NBAR`

- 在 `policy-map` 里调用刚才创建的类 `WEB-NBAR`。
    
- 意思是：**下面这些动作，只对 `WEB-NBAR` 这个类（HTTP/HTTPS）生效。**
    

### 6. `set dscp af21`

- 动作：把匹配到的报文 **DSCP 值设置为 AF21**。
    
- AF21 十进制是 **18**，属于“普通业务数据”类（你文档常见 DSCP 表里：AF21 = 010010 = 18，普通业务数据）。
    
- 所以这段策略的意思是：**把 HTTP/HTTPS 流量标记成 DSCP AF21。**
    

> 注意：`policy-map` 里还可以有 `class class-default` 处理没匹配上的流量，这里没写，表示只对 `WEB-NBAR` 类做标记。

---

## 三、接口部分

text

```
interface GigabitEthernet1
 ip nbar protocol-discovery
 service-policy input MARK-NBAR
```

### 7. `interface GigabitEthernet1`

- 进入接口 `GigabitEthernet1` 的配置模式。
    

### 8. `ip nbar protocol-discovery`

- 在接口上**开启 NBAR 协议发现/统计功能**。
    
- 作用：让 NBAR 在这个接口上识别并统计经过的应用协议（HTTP、HTTPS、RTP、DNS 等）。
    
- **重点：这一条只负责“识别和统计”，不会自动执行 `set dscp`、限速或排队。** 你文档里专门提醒过：只配 `ip nbar protocol-discovery` 只能获得协议统计，不会自动执行标记动作。
    

### 9. `service-policy input MARK-NBAR`

- 把刚才的 `policy-map MARK-NBAR` **应用到接口的入方向（input）**。
    
- `input` 表示对**进入这个接口的流量**生效。
    
- 这一条才是真正让 `set dscp af21` 生效的命令：**进入 Gi1 的 HTTP/HTTPS 流量，会被标记成 DSCP AF21。**
    

> 对比：`ip nbar protocol-discovery` 是“让 NBAR 看流量、做统计”；`service-policy input MARK-NBAR` 是“让策略真正执行标记动作”。两者作用不同，缺了 `service-policy`，标记不会生效。