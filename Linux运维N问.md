### Haproxy
##### 1 HAProxy工作模式有哪些？
```
mode http : 检查客户发来的消息，7层模型
mode tcp ： 在服务器和客户端简历对话，不检查第7层的信息
mode health ： 仅做健康检查使用
```
##### 2 HTTP Keep-alive事务模型的特点是什么？
```
一次连接可以传输多个请求；
客户端需要知道传输内容的长度，以避免无限期的等待传输结束；
降低两个HTTP事务间的延迟；
需要相对较少的服务器资源
```
##### 3 HAProxy配置文件有哪些组成部分？
```
global：全局配置文件
default：为后续的其他部分设置缺省参数，缺省参数可以被后续部分重置；
frontend：描述集群接收客户端请求的信息集合；
backend：描述转发链接的后端服务器集合；
listen：把frontend和backend结合到一起的完整声明。
```
##### 4 使用Keepalived实现LVS功能？
`要求：虚拟服务器IP地址为192.168.1.1，采用的LVS调度算法为RR，LVS的模式为DR，Real Server的IP地址分别为192.168.1.10和192.168.1.11。只需写出虚拟服务器部分的配置文件`
```
vitual_server 192.168.1.1 {
    delay_loop 6
    lb_algo rr
    lb_kind DR
    protocol TCP
    real_server 192.168.1.10 {
        weight 1
        TCP_CHECK{
           connect_timeout 3
           nb_get_retry 3
           delay_before_retry 3
        }
     }
     real_server 192.168.1.11 {
        weight 1
        TCP_CHECK{
           connect_timeout 3
           nb_get_retry 3
           delay_before_retry 3
        }
     }

}

```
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
`Network Time Protocol是网络时间协议，它用来同步网络中各个计算机的时间的协议，她采用的是Stratum（分层设计），Stratum层的总数限制在15以内。`
##### 2 RHEL7系统中使用什么工具提供了NTP服务器与客户端的功能？
`chrony`
### LVS相关
##### 1  集群有哪些类别？  
```
高性能计算集群（HPC）:通过以集群开发的应用程序，解决高性能并发的科学计算
负载均衡（LB）集群：客户端的访问可以在计算机集群中平均的分配
高可用（HA）集群：当集群中的一个系统故障时，集群软件迅速的反应，将任务分配到其他集群执行
```
##### 2 写出至少四种LVS负载平衡的调度算法
```
RR：轮询
WRR：加权轮询
LC：最短连接
WLC：加权最短连接
基于局部性的最少链接（Locality-Based Least Connections）
带复制的基于局部性最少链接（Locality-Based Least Connections with Replication）
目标地址散列（Destination Hashing）
源地址散列（Source Hashing）
最短的期望的延迟（Shortest Expected Delay Scheduling SED）
最少队列调度（Never Queue Scheduling NQ）
```
##### 3 LVS的负载平衡方式有哪些
```
NAT:通过网络地址转换实现，调度器将客户端发送的数据包中的目的地址改为后端主机的IP，
    然后由后端主机处理后，返回给调度器，调度器更改地址后返回给客户端
DR: 直接使用路由技术实现，通过修改报文的MAC地址，由后端服务器直接给到客户端
TUN:通过隧道方式实现虚拟服务器
```
##### 4 LVS集群组成
```
前端：负载均衡层– 由一台或多台负载调度器构成
中间：服务器群组层– 由一组实际运行应用服务的服务器组成
底端：数据共享存储层– 提供共享存储空间的存储区域
```
### SVN相关
##### 1 什么是subversion
`subversion 是一个文件管理系统，可以实现文件的分离读写，多人编辑，多历史版本保存`
##### 2 客户端与SVN服务器通信的方式有哪些
`本地：file://  远程：svn：// WEB访问：`
##### 3 subversion的版本模型是什么
`拷贝-修改-合并模型`
##### 4 如何对Subversion版本库进行备份与还原
```
备份：svnadmin dump /var/svn/project/ > project.bak
还原：svnadmin create /var/svn/project2
     svnadmin load /var/svn/project2 < project.bak
```
### 储存及Udev
##### 1.服务器创建存储技术有哪些？
```
SCSI | DAS | NAS | SAN | ISCSI
```
##### 2 配置iSCSI服务器及客户端的操作流程
#####[详细请点我](https://github.com/hanjinbiao/xuexi/wiki/ISCSI块储存及多路径)
##### 3 简述使用udev管理设备文件的好处及作用？
```
好处：
和devfs比较，
1.动态的，只有连接在主机上，才会创建文件
2.与主、次的设备编号无关
3.为设备提供持久、一致的名字
作用：
从内核收到添加/移除硬件事件时，
udev将会分析：/sys目录下信息/etc/udev/rules.d目录中的规则基于分析结果，
udev会：处理设备命名，决定要创建哪些设备文件或链接，决定如何设置属性，决定触发哪些事件
```
##### 4 Multipath多路径，怎么识别多个I/O路径是同一个设备？
```
比较它们的wwid
/usr/lib/udev/scsi_id --whitelisted --device=设备路径
```
### 其他
##### 1 rhel7中如何对源码打包
```
yum install rpm-build -y
rpmbuild -ba build.spec (此命令会出错，但是会在当前文件生成rpmbuild目录）
./rpmbuild/SPECS/build.spec  此文件编写编译的过程
./rpmbuild/SOURCES/xxxx.tar.gz 存放需要编译的压缩包
```