### L2TP & IPSec
##### [L2TP安装包下载](https://github.com/hanjinbiao/lnmp_soft/blob/master/vpn/xl2tpd-1.3.8-2.el7.x86_64.rpm)
##### 服务端设置：
##### 1.安装
```
rpm -ivh _下载下来的安装包_
yum install libreswan -y （IPsec 安装）
```
##### 2.修改IPSec配置
###### 2.1 增加ipsec的配置
` vim /etc/ipsec.d/myipsec.conf`
```
conn IDC-PSK-NAT
    rightsubnet=vhost:%priv
    also=IDC-PSK-noNAT

conn IDC-PSK-noNAT
    authby=secret
        ike=3des-sha1;modp1024
        phase2alg=aes256-sha1;modp2048
    pfs=no
    auto=add
    keyingtries=3
    rekey=no
    ikelifetime=8h
    keylife=3h
    type=transport
    left=201.1.2.10 (主机IP）
    leftprotoport=17/1701
    right=%any
    rightprotoport=17/%any
```
##### 2.2 修改/etc/ppp/chap-secrets
```   
      client         server                   secret          IP addresses
      帐号           pptpd.conf中定义的名称     账户密码         允许连接的公网地址
例如： harry         *（表示所有）              123             *（表示所有）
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