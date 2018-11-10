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
### 客户端