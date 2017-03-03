redis 虽然是个比较简单的 K-v 内存数据库，但麻雀虽小，五脏俱全。
其支持 master - slave 模式 ， 并且可以通过 redis-sentinel 来实现 主备的切换。

> redis 自动主备切换是由 redis-sentinel 来完成的， 当 master down 掉了之后 ， 分布在 不同的节点上还活着的 sentinel 会进行投票 。从 sentinel 的 LOG 中可以看到投票的过程。   

```
19515:X 03 Mar 11:13:19.138 # +try-failover master mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:19.311 # +vote-for-leader ede9f18c31a67c67992cdf92bf3451fd614fda3d 2
19515:X 03 Mar 11:13:19.311 # a6515a05c12c37811472bea28a8f5fc1f8502c46 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:19.311 # a16f36e4ebb017f52677365af9d381ab412a3ee9 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:19.727 # 67b3df110be0260743f9ca68bd91bba73c68bc96 voted for a6515a05c12c37811472bea28a8f5fc1f8502c46 2
19515:X 03 Mar 11:13:20.844 # +config-update-from sentinel a6515a05c12c37811472bea28a8f5fc1f8502c46 12.10.133.132 26379 @ mymaster 12.10.133.132 6379
19515:X 03 Mar 11:13:20.844 # +switch-master mymaster 12.10.133.132 6379 12.10.133.130 6379

```

