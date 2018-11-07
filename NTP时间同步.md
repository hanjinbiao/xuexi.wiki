#### NTP时间同步（默认最高层级为15层，包括15层）

##### 1.装包
```
yum install chrony -y
```
##### 2.配置
`vim /etc/chrony.conf`
```
=================================================================================================================
做为客户端,只需要修改如下：
server 上级时间同步服务器的IP或者域名 iburst
server ntp1.aliyun.com iburst
server ntp2.aliyun.com iburst
==================================================================================================================
做为服务端,需要修改如下：
以阿里云的时间服务器来同步
server ntp1.aliyun.com iburst
server ntp2.aliyun.com iburst
server ntp3.aliyun.com iburst

allow 允许的下级网段
deny 不允许的下级网段

local stratum 目前的层级（注意一定不能超过15或者自己的上层别超过15）
==============================================================================================================
```
##### 3.重启服务
```
  systemctl restart chronyd.service
  syetemctl enable  chronyd.service
```
