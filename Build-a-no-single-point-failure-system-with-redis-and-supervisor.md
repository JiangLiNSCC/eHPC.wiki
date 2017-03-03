
# 无单点故障的消息系统 

celery 消息系统虽然可以分布式部署，并且每个worker 都是对等的，没有管理节点，但是其需要设置一个 数据库后端 。 那么这个数据库后端就成了一个单点故障源。

目前是使用 redis 来作为 backend , 基于 redis 的一些特性， 这里配置了一套方案可以系统遇到 backend 所在的节点崩溃时自动将celery worker backend 迁移到备用节点 。

这套系统其实依赖两个工具， redis 自带的 redis-sentinel 和 用于监控进程的 supervisor （其实也可以自己写脚本进行后台监控，但用supervisor 更方便管理） .

此种配置方案并不只可用于 celery ， 实际可以用于多种类似的场景。 

## redis-sentinel 哨兵

redis 虽然是个比较简单的 K-v 内存数据库，但麻雀虽小，五脏俱全。
其支持 master - slave 模式 ， 并且可以通过 redis-sentinel 来实现 主备的切换。

> redis 自动主备切换是由 redis-sentinel 来完成的， 当 master down 掉了之后 ， 分布在 不同的节点上还活着的 sentinel 会进行投票 。从 sentinel 的 LOG 中可以看到投票的过程。   

```
19515:X 03 Mar 11:08:24.425 # Sentinel ID is ede9f18c31a67c67992cdf92bf3451fd614fda3d
19515:X 03 Mar 11:08:24.425 # +monitor master mymaster 12.10.133.132 6379 quorum 2
19515:X 03 Mar 11:08:24.426 * +slave slave 12.10.133.131:6379 12.10.133.131 6379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:08:24.599 * +slave slave 12.10.133.130:6379 12.10.133.130 6379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:08:26.331 * +sentinel sentinel a6515a05c12c37811472bea28a8f5fc1f8502c46 12.10.133.132 26379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:09:08.814 * +sentinel sentinel 67b3df110be0260743f9ca68bd91bba73c68bc96 12.10.133.130 26379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:10:35.633 * +sentinel sentinel a16f36e4ebb017f52677365af9d381ab412a3ee9 12.11.71.132 26379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:19.072 # +sdown master mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:19.138 # +odown master mymaster 12.10.133.132 6379 #quorum 2/2
19515:X 03 Mar 11:13:19.138 # +new-epoch 2
19515:X 03 Mar 11:13:19.138 # +try-failover master mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:19.311 # +vote-for-leader ede9f18c31a67c67992cdf92bf3451fd614fda3d 2
19515:X 03 Mar 11:13:19.311 # a6515a05c12c37811472bea28a8f5fc1f8502c46 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:19.311 # a16f36e4ebb017f52677365af9d381ab412a3ee9 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:19.727 # 67b3df110be0260743f9ca68bd91bba73c68bc96 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:20.844 # +config-update-from sentinel a6515a05c12c37811472bea28a8f5fc1f8502c46 12.10.133.132 26379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:20.844 # +switch-master mymaster 12.10.133.132 6379 12.10.133.130 6379
```

LOG 中 "19515:X 03 Mar 11:08:24.425" 到 "19515:X 03 Mar 11:10:35.633" 是正常情况下的日志，哨兵 ede9f18c31a67c67992cdf92bf3451fd614fda3d 监控着 mymaster 12.10.133.132 , 并检测到 2 个 slave   12.10.133.131 和  12.10.133.130 。 同时还监控到 3 个 其他的哨兵 ： a651... ， 67b3... , a16f... . 

"19515:X 03 Mar 11:13:19.072" 的时候，检测到了原来的 master down 掉了 ， 然后开始了 try-failover 的过程 。 
ede9 自己投票给了 自己 ede9  ， 而 另外三个都投票给了 a651  。 后面就是 a651 给出的建议了 ， 把 mymaster 从 132 换到了 130 。

如果去看 a651 的日志，则可以看到 ：

```
7952:X 03 Mar 11:13:14.448 # +elected-leader master mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:14.448 # +failover-state-select-slave master mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:14.549 # +selected-slave slave 12.10.133.130:6379 12.10.133.130 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:14.549 * +failover-state-send-slaveof-noone slave 12.10.133.130:6379 12.10.133.130 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:14.633 * +failover-state-wait-promotion slave 12.10.133.130:6379 12.10.133.130 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:15.562 # +promoted-slave slave 12.10.133.130:6379 12.10.133.130 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:15.562 # +failover-state-reconf-slaves master mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:15.562 * +slave-reconf-sent slave 12.10.133.131:6379 12.10.133.131 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:16.190 # -odown master mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:16.343 * +slave-reconf-inprog slave 12.10.133.131:6379 12.10.133.131 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:17.395 * +slave-reconf-done slave 12.10.133.131:6379 12.10.133.131 6379 @ mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:17.461 # +failover-end master mymaster 12.10.133.132 6379
7952:X 03 Mar 11:13:17.461 # +switch-master mymaster 12.10.133.132 6379 12.10.133.130 6379
7952:X 03 Mar 11:13:17.461 * +slave slave 12.10.133.131:6379 12.10.133.131 6379 @ mymaster 12.10.133.130 6379
7952:X 03 Mar 11:13:17.461 * +slave slave 12.10.133.132:6379 12.10.133.132 6379 @ mymaster 12.10.133.130 6379
7952:X 03 Mar 11:13:47.473 # +sdown slave 12.10.133.132:6379 12.10.133.132 6379 @ mymaster 12.10.133.130 6379

```
 
自己被选出来之后（+elected-leader） , 开始解放奴隶（failover-state-select-slave） ， 将其中一个slave 提升为master (failover-state-send-slaveof-noone slave 12.10.133.130:6379) , 然后检测?（ +failover-state-wait-promotion , +promoted-slave ） , 通过后将 mymaster  重设到新节点上 ( +failover-state-reconf-slaves)，  然后重设其他的从节点 （ +slave-reconf-sent slave ） ... ...

### redis 的设置过程 ：

在每个节点上 启动 redis server 
```
cd  .../config/redis
## clean

../../3.2.4/bin/redis-cli shutdown
../../3.2.4/bin/redis-cli -p 26379 shutdown

## 生成配置文件并启动 server 

cp redis.conf $HOSTNAME.redis.conf
../../3.2.4/bin/redis-server $HOSTNAME.redis.conf

# 如果是重启server 不需要重新生产 配置文件了 ， 哨兵会修改配置文件

```

在主节点上 ：

```
../../3.2.4/bin/redis-cli slaveof no one
```

在从节点上 ：

```
../../3.2.4/bin/redis-cli slaveof cn16356 6379
```

在需要的节点上配置并启动哨兵 ：

```
cp sentinel.conf $HOSTNAME.sentinel.conf
../../3.2.4/bin/redis-sentinel $HOSTNAME.sentinel.conf
```

#### 配置文件 

redis.conf ：（比较默认配置不同的地方）

```
bind 0.0.0.0

```

这样能直接通过 ip 访问 ， 也可以通过 localhost 访问本地的 


sentinel.conf  ： （比较默认不同的地方）

```
bind 0.0.0.0
sentinel monitor mymaster 12.10.133.132 6379 2
```

## supervisor 守护管理工具

supervisor 是个不错的创建守护进程的工具。

通过 redis-sentinel 可实现 redis 的 主备和自动切换， 但是需要用 redis 的程序如何知道 redis 的地址换了呢 ？

> 本来我是想通过修改 celery 使其能从一个 List 中检测可用的  backend , 但是花了很多精力修改后放弃了 ， backend 熟悉被多个对象继承并 cached 了 ， 很难保障每个 对象的属性都能正常重新获取，而且这样修改很容易引发难以发现的bug 。

目前采用了一个简单有(cu)效(bao) 的方案来解决此问题 ：

1. run_sentinel ： 在本地启动一个 redis-sentinel .
2. run_worker ： 询问哨兵现在谁才是老大 /HOME/nscc-gz_jiangli/virtualenv/3.2.4/bin/redis-cli -p 26379 sentinel get-master-addr-by-name mymaster  ， 获取master 的 ip 信息 。 将 IP 写到 环境变量 ， celery 从环境变量中 获取 backend 的设置信息 。
3. monitor_worker ：不停的询问 哨兵现在谁才是老大 ， 如果结果变了， 就重启 run_worker . 

```
supervisord -c ./runworker.conf 

supervisorctl start run_sentinel
supervisorctl start runworker
supervisorctl start moni_worker

```

runworker.conf 的结尾 ： 
```
[program:runworker]
command=./runworker.sh
directory=/HOME/nscc-gz_jiangli/virtualenv/eHPC_ln9_dev/newt-p3
user=root
autostart=false
autorestart=true
startsecs=10
stopasgroup=true
killasgroup=true
[program:run_sentinel]
command=./run_sentinel.sh
directory=/HOME/nscc-gz_jiangli/virtualenv/eHPC_ln9_dev/newt-p3
user=nscc-gz_jiangli
autostart=false
autorestart=true
stopasgroup=true
killasgroup=true
startsecs=10
[program:moni_worker]
command=./moni_worker.sh
directory=/HOME/nscc-gz_jiangli/virtualenv/eHPC_ln9_dev/newt-p3
user=root
autostart=false
;autorestart=true
;stopasgroup=true
;killasgroup=true
```

 run_sentinel.sh : 

```
#!/bin/sh
cd /HOME/nscc-gz_jiangli/virtualenv/config/redis
../../3.2.4/bin/redis-cli -p 26379 shutdown
sleep 5
cp sentinel.conf $HOSTNAME.sentinel.conf
../../3.2.4/bin/redis-sentinel $HOSTNAME.sentinel.conf
```

 cat runworker.sh : 

```
#!/bin/sh
source /HOME/nscc-gz_jiangli/virtualenv/workonln2.sh 
ps aux | grep celery | grep worker | awk '{print $2}' | xargs -i kill -9 {}
REDIS_SERVER=`/HOME/nscc-gz_jiangli/virtualenv/3.2.4/bin/redis-cli -p 26379 sentinel get-master-addr-by-name mymaster`
cd /HOME/nscc-gz_jiangli/virtualenv/eHPC_ln9_dev/newt-p3
C_FORCE_ROOT=1   celery -A newt worker -Q ln3 -l info --maxtasksperchild=1    &> ../../logs/$HOSTNAME.worker
```

* ps aux ... 可能并不需要了，因为在 supervisor 里配置了 stopasgroup=true ， killasgroup=true


cat moni_worker.sh  ： 

```
#!/bin/sh

REDIS_SERVER=`/HOME/nscc-gz_jiangli/virtualenv/3.2.4/bin/redis-cli -p 26379 sentinel get-master-addr-by-name mymaster`
echo 'REDIS SERVER (MASTER ) ON  :' $REDIS_SERVER
while [ 's' == 's'  ] ; do
 REDIS_SERVER_NEW=`/HOME/nscc-gz_jiangli/virtualenv/3.2.4/bin/redis-cli -p 26379 sentinel get-master-addr-by-name mymaster`
 if [ "s$REDIS_SERVER" == "s$REDIS_SERVER_NEW" ] ; then
    a=a
 else
    echo [ "s$REDIS_SERVER" == "s$REDIS_SERVER_NEW" ] 
    REDIS_SERVER=$REDIS_SERVER_NEW
    echo 'change to :' $REDIS_SERVER  
    supervisorctl restart runworker
 fi
 sleep 3
done

```

## refs 

* [Redis主从复制和集群配置](http://blog.csdn.net/u011204847/article/details/51307044)
* [supervisor 基础详解](http://lixcto.blog.51cto.com/4834175/1539136)
* [Run supervisor](http://supervisord.org/running.html)
* [CentOS下supervisor安装与使用](http://blog.csdn.net/fanhenghui/article/details/51745517)