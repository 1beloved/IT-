
## 配置
### 拓扑假设

- R1 公网口 `203.0.113.1`,内网 `192.168.1.0/24`
- R2 公网口 `198.51.100.1`,内网 `192.168.2.0/24`

### R1 配置

```
! 1. IKE 第一阶段(ISAKMP 策略)
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

! 2. 预共享密钥(指定对端地址)
crypto isakmp key MyStrongKey123 address 198.51.100.1

! 3. 定义感兴趣流量
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255

! 4. IPsec 第二阶段(转换集)
crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
 mode tunnel

! 5. Crypto Map
crypto map CMAP 10 ipsec-isakmp
 set peer 198.51.100.1
 set transform-set TS
 match address VPN-TRAFFIC

! 6. 应用到出接口
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.0
 crypto map CMAP
```

### R2 配置

与 R1 对称,把对端地址和 ACL 源/目的网段互换即可:

```
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
crypto isakmp key MyStrongKey123 address 203.0.113.1

ip access-list extended VPN-TRAFFIC
 permit ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255

crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
crypto map CMAP 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set TS
 match address VPN-TRAFFIC

interface GigabitEthernet0/0
 crypto map CMAP
```

### 常用注意点

- **NAT 豁免**:如果路由器同时做 NAT,必须在 NAT 的 ACL 里先 `deny` 掉 VPN 感兴趣流量,否则流量会先被 NAT 而匹配不上 VPN。
- 两端的 ISAKMP 策略、预共享密钥、转换集必须一致,ACL 必须互为镜像。
- 需要有到对端公网地址的路由。

### 验证与排错命令

```
show crypto isakmp sa          ! 第一阶段状态,应为 QM_IDLE
show crypto ipsec sa           ! 第二阶段,看 #pkts encaps/decaps 是否增长
show crypto map
debug crypto isakmp
debug crypto ipsec
clear crypto sa                ! 重置隧道
```

### 现代推荐:IKEv2 + VTI

实际生产环境更推荐 IKEv2 加虚拟隧道接口(VTI),配置更简洁、支持动态路由:

```
crypto ikev2 proposal PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL
 proposal PROP
crypto ikev2 keyring KR
 peer R2
  address 198.51.100.1
  pre-shared-key MyStrongKey123
crypto ikev2 profile PROF
 match identity remote address 198.51.100.1 255.255.255.255
 authentication local pre-share
 authentication remote pre-share
 keyring local KR

crypto ipsec transform-set TS esp-aes 256 esp-sha256-hmac
crypto ipsec profile IPSEC-PROF
 set transform-set TS
 set ikev2-profile PROF

interface Tunnel0
 ip address 10.0.0.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 198.51.100.1
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC-PROF
```

之后在 Tunnel0 上跑 OSPF/EIGRP 或写静态路由即可。

如果你想在 EVE-NG 里练习,我可以帮你设计一个包含 NAT 豁免的完整实验拓扑和验证步骤,或者讲讲 GRE over IPsec、DMVPN 等进阶场景。