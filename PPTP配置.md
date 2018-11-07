### PPTP
***
##### [点击可下载安装包](https://github.com/hanjinbiao/lnmp_soft/blob/master/vpn/pptpd-1.4.0-2.el7.x86_64.rpm)
#### 服务端设置：
##### 1.安装
```
rpm -ivh _下载下来的安装包_
```
##### 2.1. 修改/etc/pptpd.conf
```
  在文件最下边加：
  localip 本机IP地址 (202.1.2.5)
  remoteip 虚拟VPN的地址段 （192.168.3.1-50）
```
##### 2.2 修改/etc/ppp/chap-secrets
```   
      client         server                   secret          IP addresses
      帐号           pptpd.conf中定义的名称     账户密码         允许连接的公网地址
例如： harry         *（表示所有）              123             *（表示所有）
```
##### 2.3 修改/etc/ppp/options.pptpd
```
增加 ms-dns 8.8.8.8 (这边dns可以修改）
```
##### 3.配置内核，开启路由转发
``` 
echo "1" > /proc/sys/net/ipv4/ip_forward 
```
##### 4.设置iptables转发
```
    iptables -t nat -A POSTROUTING -s "remoteip设置的网段" -j SNAT -to-source "localip设置的IP"
例  iptables -t nat -A POSTROUTING -s "192.168.3.0/24" -j SNAT -to-source "202.1.2.5"
```
##### 5.重启服务,并设置自动开启
```
   systemctl restart pptpd.service 
   syetemctl enable  pptpd.service
```
***