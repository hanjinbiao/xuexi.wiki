### VPN相关    
##### 1 列出常见的VPN技术？  
`gre | pptp | xl2tp+IPsec | SSL Vpn`
##### 2 PPTP使用什么进行数据加密？
```
MPPEP支持MPPE(Microsoft Point-to-Point Encryption)加密
在/etc/ppp/options.pptpd文件中的描述：
# Require MPPE 128-bit encryption
# (note that MPPE requires the use of MSCHAP-V2 during authentication)
require-mppe-128
```
### NTP相关
##### 1 简述NTP协议的功能？
```
Network Time Protocol是网络时间协议，它用来同步网络中各个计算机的时间的协议，她采用的是Stratum（分层设计），Stratum层的总数限制在15以内。
```
##### 2 RHEL7系统中使用什么工具提供了NTP服务器与客户端的功能？
`chrony`