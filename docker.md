master
```
#测试环境
manager 192.168.1.15
worker01 192.168.1.16
worker02 192.168.1.17
```
1. 构建manager
```
docker swarm init 
#提示信息
Swarm initialized: current node (cjp0wox3o8rlnu6c5duyq3ppi) is now a manager.


To add a worker to this swarm, run the following command:

    docker swarm join \
    --token SWMTKN-1-376by94ebbb69hlij6ksuu6uhyq78yv9oyrppiiyhjv97rhyz1-d5qe7xjsyc4lxx6q8p3fnwpvx \
    192.168.1.10:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions
```

2. 查看帮助手册
```
[root@localhost ~]# docker swarm init --help

Usage:	docker swarm init [OPTIONS]

Initialize a swarm

Options:
      --advertise-addr string           Advertised address (format: <ip|interface>[:port])
      --cert-expiry duration            Validity period for node certificates (default 2160h0m0s)
      --dispatcher-heartbeat duration   Dispatcher heartbeat period (default 5s)
      --external-ca value               Specifications of one or more certificate signing endpoints
      --force-new-cluster               Force create a new cluster from current state.
      --help                            Print usage
      --listen-addr value               Listen address (format: <ip|interface>[:port]) (default 0.0.0.0:2377)
      --task-history-limit int          Task history retention limit (default 5)

```
3. 重新构建dockerswarm
```
[root@localhost ~]# docker swarm init --advertise-addr 192.168.1.10
Swarm initialized: current node (c90eizeosemz0tmek43wn7sgz) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join \
    --token SWMTKN-1-4tjw3ipl4q8fubebtqddilseavunlx0c62zxy9335lnbwg4z32-452mb3ydiluncfg3jylzhl2fl \
    192.168.1.10:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

4. 查看dokcer信息
```
[root@manager ~]# docker info
Containers: 0
 Running: 0
 Paused: 0
 Stopped: 0
Images: 0
Server Version: 1.12.1
Storage Driver: devicemapper
 Pool Name: docker-253:1-2194292-pool
 Pool Blocksize: 65.54 kB
 Base Device Size: 10.74 GB
 Backing Filesystem: xfs
 Data file: /dev/loop0
 Metadata file: /dev/loop1
 Data Space Used: 11.8 MB
 Data Space Total: 107.4 GB
 Data Space Available: 20.23 GB
 Metadata Space Used: 581.6 kB
 Metadata Space Total: 2.147 GB
 Metadata Space Available: 2.147 GB
 Thin Pool Minimum Free Space: 10.74 GB
 ```
 5.  查看加入swarm信息的提示
 ```
 [root@manager ~]# docker swarm join-token worker
To add a worker to this swarm, run the following command:

    docker swarm join \
    --token SWMTKN-1-4tjw3ipl4q8fubebtqddilseavunlx0c62zxy9335lnbwg4z32-452mb3ydiluncfg3jylzhl2fl \
    192.168.1.10:2377
```

6. 查看swarm库
```
[root@manager ~]# docker node ls
ID                           HOSTNAME               STATUS  AVAILABILITY  MANAGER STATUS
2r7syy8e0m6l6k7sevwc2esrw *  localhost.localdomain  Ready   Active        Leader
88a2t1ugmwiyqnv5e1ric2208    work2                  Ready   Active        
d5g58lapvkij8fz1gu1b7pr0f    work1                  Ready   Active 
```

7.创建docker 容器
```
[root@manager docker_images]# docker service create --replicas 1 --name mycentos centos:latest ping baidu.com
205awctv9lkx74e3fq1riapyb

#在这个时候，也可以去查看我们的docker ps 会产生进程

[root@manager docker_images]# docker service create --replicas 1 --name myping alpine ping baidu.com
22ofar870thbtbv7b4l83qpza
```
8. 使用service查看状态
```

[root@manager docker_images]# docker service ls
ID            NAME    REPLICAS  IMAGE   COMMAND
22ofar870thb  myping  1/1       alpine  ping baidu.com

[root@manager docker_images]# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
4411e1092c95        alpine:latest       "ping baidu.com"    26 seconds ago      Up 24 seconds                           myping.1.ezc32seuixxf659aqc5qzrz5j
```

9. 查看service的详细信息
```
[root@manager docker_images]# docker service inspect 205
[
    {
        "ID": "205awctv9lkx74e3fq1riapyb",
        "Version": {
            "Index": 21
        },
        "CreatedAt": "2018-12-23T05:55:30.178432808Z",
        "UpdatedAt": "2018-12-23T05:55:30.178432808Z",
        "Spec": {
            "Name": "mycentos",
            "TaskTemplate": {
                "ContainerSpec": {
                    "Image": "centos:latest",
                    "Args": [
                        "ping",
                        "baidu.com"
                    ]
                },
                "Resources": {
                    "Limits": {},
                    "Reservations": {}
                },
                "RestartPolicy": {
                    "Condition": "any",
                    "MaxAttempts": 0
                },
                "Placement": {}
            },
            "Mode": {
                "Replicated": {
                    "Replicas": 1
                }
            },
            "UpdateConfig": {
                "Parallelism": 1,
                "FailureAction": "pause"
            },
            "EndpointSpec": {
                "Mode": "vip"
            }
        },
        "Endpoint": {
            "Spec": {}
        },
        "UpdateStatus": {
            "StartedAt": "0001-01-01T00:00:00Z",
            "CompletedAt": "0001-01-01T00:00:00Z"
        }
    }
]
```
10 .查看简略的信息
```
[root@manager docker_images]# docker service inspect --pretty 205
ID:		205awctv9lkx74e3fq1riapyb
Name:		mycentos
Mode:		Replicated
 Replicas:	1
Placement:
UpdateConfig:
 Parallelism:	1
 On failure:	pause
ContainerSpec:
 Image:		centos:latest
 Args:		ping baidu.com
Resources:
```
11.删除容器
```
[root@manager docker_images]# docker service rm mycentos
mycentos
[root@manager docker_images]# docker service ls
ID  NAME  REPLICAS  IMAGE  COMMAND
```

12.在已存在的基础上添加容器
```
[root@manager docker_images]# docker service scale myping=3
myping scaled to 3
[root@manager docker_images]# docker service ls
ID            NAME    REPLICAS  IMAGE   COMMAND
22ofar870thb  myping  1/3       alpine  ping baidu.com

[root@manager docker_images]# docker service ps myping 
ID                         NAME      IMAGE   NODE                   DESIRED STATE  CURRENT STATE               ERROR
ezc32seuixxf659aqc5qzrz5j  myping.1  alpine  localhost.localdomain  Running        Running 5 minutes ago       
3d0jfrkzr2quxh9vtsvioblox  myping.2  alpine  work2                  Running        Running about a minute ago  
66qnchecp0ivva578mhl6mzij  myping.3  alpine  work1                  Running        Running about a minute ago  
```

13.灰度升级
```
# 先创建一个service
docker service create --replicas 3 --name redis redis:3.0.6
#升级service
docker service update --image redis:3.0.7 redis

[root@manager docker_images]# docker service ps redis
ID                         NAME         IMAGE        NODE                   DESIRED STATE  CURRENT STATE                ERROR
c0db8up37fwgv8hbn3kqqnzws  redis.1      redis:3.0.7  work2                  Running        Running about a minute ago   
08u1qkwt7j3iwn307vkd5s56d   \_ redis.1  redis:3.0.6  work1                  Shutdown       Shutdown about a minute ago  
0s2g2qngjv74toujqw27b585h  redis.2      redis:3.0.7  work1                  Running        Running 21 seconds ago       
1cqzdogekzefzx4sht7iyyoaq   \_ redis.2  redis:3.0.6  localhost.localdomain  Shutdown       Shutdown 58 seconds ago      
8e5blhsfx5hkx9jmjv4o4i15s  redis.3      redis:3.0.7  localhost.localdomain  Running        Preparing 10 seconds ago     
5d7g1q26dpawqhzcryvclxjaz   \_ redis.3  redis:3.0.6  work2                  Shutdown       Shutdown 9 seconds ago    

```
14. 跨主机的网络Overlay
```
#创建网络
docker network create --driver overlay my-network
#将容器加入
docker service create --replicas 3 --network my-network --name my-web nginx
# 默认情况下，将service介入overlay网络下，swarm会给service分配一个VIP，Vip与一个包含service名称的DNS记录
#形成映射关系，这个serives的所有container共享这条DNS，Swarm也会创建一个load balance将访问的VIP流量均衡到所有的tack上
#验证

docker service create --name my-busybox --network my-netwrok busybox sleep 30000

docker exec -it my-busybox sh

nslookup my-web

nslookup task.my-web
```
15 .高可用
```
#将woerk2下线
docker node update --availability drain worker2
#查看worker2信息
docker node inspect --pretty worker2
#将worker2上线
docker nodeupdate --availability active worker2
```
16.容灾处理
```
#对worker节点升级为manager

docker node ls

docker node promote worker1 #将worker1升级为备份manager

docker node demote可以给manager降级
```
work1

```
[root@work1 ~] systemctl start docker
[root@work1 ~] docker swarm join \
>     --token SWMTKN-1-4tjw3ipl4q8fubebtqddilseavunlx0c62zxy9335lnbwg4z32-452mb3ydiluncfg3jylzhl2fl \
>     192.168.1.10:2377
this node joined a swarm as a== worker.

[root@work1 ~]# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
0eab70a5b3c0        alpine:latest       "ping baidu.com"    21 seconds ago      Up 18 seconds                           myping.3.66qnchecp0ivva578mhl6mzij

```

docker容器的监控：
```
docker run  --vloume=/var/run:/var/run:rw  --vloume=/var/lib/docker:/var/lib/docker:ro --vloume=/sys/fs/cgroup:/sys/fs/cgorup:ro   --publish=8080:8080 --detach=true google/cadvisor
```