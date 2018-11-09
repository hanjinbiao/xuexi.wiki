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
### 其他
##### 1 rhel7中如何对源码打包
```
yum install rpm-build -y
rpmbuild -ba build.spec (此命令会出错，但是会在当前文件生成rpmbuild目录）
./rpmbuild/SPECS/build.spec  此文件编写编译的过程
./rpmbuild/SOURCES/xxxx.tar.gz 存放需要编译的压缩包
```