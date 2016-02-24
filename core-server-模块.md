### Kafka 整个项目的入口类 
* 获取所有的配置文件 
* kafkaServerStartable 启动 项目

### kafkaServerStartable, KafkaServer 以此启动如下服务    
* [LogManager](https://github.com/jiangzhx/kafka/wiki/core-log-%E6%A8%A1%E5%9D%97)    
* SocketServer    
* ReplicaManager    
* KafkaController    
* GroupCoordinator    


### ReplicaManager
* KafkaScheduler kafka-scheduler- 线程池，做实际工作的
* [LogManager](https://github.com/jiangzhx/kafka/wiki/core-log-%E6%A8%A1%E5%9D%97#logsegment)
* Pool
* ReplicaFetcherManager
* isrChangeSet isr全称in-sync replicas，该partition存活的节点
* 当replicaManager.startup()时，启动maybeShrinkIsr,maybePropagateIsrChanges俩个方法的定时任务    
    * maybeShrinkIsr 检查每个partition的replica,算法如下 `candidateReplicas.filter(r => (time.milliseconds - r.lastCaughtUpTimeMs) > maxLagMs)` 距离上次响应时间大于replica.lag.time.max.ms(默认10000ms)，如果大于就从isr中删除。
    * maybePropagateIsrChanges 定时符合以下`(isrChangeSet.nonEmpty &&
        (lastIsrChangeMs.get() + ReplicaManager.IsrChangePropagationBlackOut < now ||
          lastIsrPropagationMs.get() + ReplicaManager.IsrChangePropagationInterval < now))`条件同步isr变化到zookeeper
