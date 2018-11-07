### GRE(点对点的连接）
***
##### 服务端及客户端分别设置：
```
* lsmod | grep gre 查看内核是否安装ip_gre 
* modprobe ip_gre  安装gre模块 
* modinfo ip_gre   查看gre模块信息 
```
###### 开启隧道
```
* ip tunnel add _tun0_ mode gre remote _对方ip_  local _本机ip_
* ip link show 查看隧道
* ip link set _tun0_ up  激活_tun0_
```
###### 给隧道配置IP
```
* ip addr add _本机设置的虚拟ip_  peer _对方设置的虚拟ip_ dev _tun0_
* ip addr show
```
***