### PPTP
***
##### [点击可下载安装包](https://github.com/hanjinbiao/lnmp_soft/blob/master/vpn/pptpd-1.4.0-2.el7.x86_64.rpm)
***
##### 服务端设置：
```
rpm -ivh _下载下来的安装包_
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