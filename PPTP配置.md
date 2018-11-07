### PPTP
***
##### [点击可下载安装包](https://github.com/hanjinbiao/lnmp_soft/blob/master/vpn/pptpd-1.4.0-2.el7.x86_64.rpm)
##### 服务端设置：
###### 1.安装
```
rpm -ivh _下载下来的安装包_
```
###### 2.配置
1. ######## 修改/etc/pptpd.conf
```
在文件最下边加：
  localip 本机IP地址 (202.1.2.5)
  remoteip 虚拟VPN的地址段 （192.168.3.1-50）

```
###### 给隧道配置IP
```
* ip addr add _本机设置的虚拟ip_  peer _对方设置的虚拟ip_ dev _tun0_
* ip addr show
```
***