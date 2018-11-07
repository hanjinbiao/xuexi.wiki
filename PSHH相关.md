#### PSHH远程套件
##### [PSHH安装包下载](https://github.com/hanjinbiao/lnmp_soft/blob/master/pssh-2.3.1-5.el7.noarch.rpm)
##### 1.装包
```
rpm -ivh 下载的安装包
```
##### 2.PSSH 远程连接及执行命令
```
-A 用户以密码登陆  
-H 后增加需要连接的地址（用“”号引起来）
-h 后可以跟文件，提前定义host.txt文件
-x 后可以跟ssh连接时的执行参数 "-o StrictHostKeyChecking=no"
-i 将后台执行的命令的结果回显
-o 将正确的输出信息输出到文件
-e 将错误的输出信息输出到文件
-t 设置连接的超时时间
-p 设置同时开启的并发数
pssh -i  -A -H  'host1 host2 host3' -x '-o StrictHostKeyChecking=no'   echo hello
```
##### 3.pscp.pssh 将本地的文件拷贝到目标机器
```
-r 递归上传
 pscp.pssh -h host.txt  /etc/hosts  /tmp
 pscp.pssh -r -h host.txt   /etc   /tmp 
```
##### 4.pslurp 将目标机器的文件下载到本地
```
-L 将/etc/passwd的文件下载到/media下，对应ip的pass文件
pslurp -h host.txt -L  /media   /etc/passwd   /pass
```
##### 5.pnuke 杀死远程目标的进程
```
pnuke  -h host.txt  sleep
```