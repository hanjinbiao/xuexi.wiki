### ISCSI
#### 服务端
##### 1.装包
```
yum install targetcli -y
```
##### 2.准备磁盘并分区(eg: /dev/vdb）
```
parted /dev/vdb mklabel
parted /dev/vdb mkpart primery 1 100%
```
##### 3.配置ISCSI
```
此代码可以在脚本中使用,请自行设置变量
targetcli <<EOF
/backstores/block create ${name} ${dev}
/iscsi create ${server_iqn}
/iscsi/${server_iqn}/tpg1/luns create /backstores/block/${name}
/iscsi/${server_iqn}/tpg1/acls create ${client_iqn}
exit
EOF
```
##### 4.启用配置并设置开机自启
```
systemctl restart target
systemctl enable target
```
#### 客户端
##### 1.装包
```
yum install iscsi-initiator-utils -y (iscsi）
yum install device-mapper-multipath -y (配置多路径）
```
##### 2.配置及启动
###### 2.1 iscsi 的配置及启动
```
echo "InitiatorName=${client_iqn} > /etc/iscsi/initiatorname.iscsi 
# ${client_iqn} 为在服务端的设置的acls
iscsiadm -m discovery -t st -p 服务端IP 
systemctl restart iscsi  #在此可能会有一个失败的报错，按照报错的命令敲即可通过
systemctl enable iscsi
systemctl restart iscsid #开始iscsi的守护进程
systemctl enable iscsid
sed -i 's/manual/automatic/' /var/lib/iscsi/nodes/.../default 
### 修改为开机自启，...省略处可tab键
```
###### 2.2 multipath 的配置及启动
```
# 查找multipath的模板，并且复制到/tec下
rpm -ql device-mapper-multipath
cp /usr/share/doc/device-mapper-multipath-0.4.9/multipath.conf  /etc/

#查找iscsi网络磁盘的wwid（eg:/dev/sda)
/usr/lib/udev/scsi_id --whitelisted --device=/dev/sda
#会显示一个wwid（eg: 360014054be9e0539cfd4ac39e6c99b98)
vim /etc/multipath.conf
#修改如下
multipaths {
   multipath{
      wwid  360014054be9e0539cfd4ac39e6c99b98
      alisa  mypatha
   }
}

systemctl restart multipathd
systemctl enable multipathd
```
