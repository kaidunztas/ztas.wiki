当ZTAS-VENUS程序对基于TCP会话进行零信任保护后，能非常有效抵御TCP SYN FLOOG攻击，抵御过程如下：
1. ZTAS-VENUS内核模块会对所有流入宿主机网卡的TCP Packet进行身份识别和验证
> 如果TCP Packet里包含了符合零信任安全规则的身份信息，则放行Packet，进入内核，由内核建立TCP会话

> 如果TCP Packet里没有包含符合零信任安全规则的身份信息，则丢弃该Packet，内核无需对该Packet进行处理
2. ZTAS-VENUS程序丢弃了不符合零信任安全规则的TCP SYN Packet，避免内核Socket资源的无谓消耗，从而能很好抵御TCP SYN FLOOD攻击
<img width="879" alt="抵御TCP SYN FLOOD攻击" src="https://github.com/kaidunztas/ztas/assets/18245149/995d3bb7-a1d4-46c0-a97f-e45fd7fa3822">
