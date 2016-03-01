### KafkaController
#### 选择器
* OfflinePartitionLeaderSelector  
  * 离线或者创建新partion的时候，都会用来选举replica leader
  * 如果没有broker在isr中，unclean.leader.election.enable为false，抛出NoReplicaOnlineException
  * 如果没有broker在isr中，unclean.leader.election.enable为true
    * 判断是否有存活的replicas,如果没有存活的，抛出NoReplicaOnlineException
    * 判断是否有存活的replicas，如果有存活的，newLeader = liveAssignedReplicas.head 为 leader
  * 如果有broker在isr中，liveReplicasInIsr.head 为 leader
* ReassignedPartitionLeaderSelector 当启动新的broker，或者broker死亡的时候，或者partition rebalance时，进行partition leader重新分配，
* PreferredReplicaPartitionLeaderSelector 需要细看
* ControlledShutdownLeaderSelector 当需要关闭controll的时候，先转移replica的leader
* ZookeeperLeaderElector 使用Zookeeper进行master选举
  * controllerElector = new ZookeeperLeaderElector(controllerContext, ZkUtils.ControllerPath, onControllerFailover,
    onControllerResignation, config.brokerId)
  * onControllerFailover 

#### 状态机
* PartitionStateMachine  partition状态机
  * initializePartitionState() 初始化Partition状态(OnlinePartition|OfflinePartition|NewPartition)
  * triggerOnlinePartitionStateChange() 尝试把(OfflinePartition|NewPartition)修正成OnlinePartition,使用OfflinePartitionLeaderSelector进行处理具体工作

* ReplicaStateMachine    Replica状态机
  * initializeReplicaState 初始化Replica状态(ReplicaDeletionIneligible|OnlineReplica)
  * handleStateChanges(controllerContext.allLiveReplicas(), OnlineReplica)
    * NewReplica --> OnlineReplica  增加replicaid到currentAssignedReplicas
    * OnlineReplica,OfflineReplica,ReplicaDeletionIneligible -> OnlineReplica 

  * 各种状态可以变化的关系
    * NonExistentReplica -> NewReplica 
    * NewReplica -> OnlineReplica
    * OnlineReplica,OfflineReplica -> OnlineReplica
    * NewReplica,OnlineReplica,OfflineReplica,ReplicaDeletionIneligible -> OfflineReplica
    * OfflineReplica -> ReplicaDeletionStarted
    * ReplicaDeletionStarted -> ReplicaDeletionSuccessful
    * ReplicaDeletionStarted -> ReplicaDeletionIneligible
    * ReplicaDeletionSuccessful -> NonExistentReplica

#### 相关
* TopicDeletionManager 
  * 使用ReentrantLock来进行锁
  * doWork()里面 先判断是否所有的replica已经删除了topic，如果删除成功completeDeleteTopic
    * 注销在该topic上面的相关partition的在zookeeper上面listener监听
    * 使用replicaStateMachine通知该topic状态变成ReplicaDeletionSuccessful
    * 当上一步成功以后，把该topic状态改成NonExistentReplica
    * replica处理完成以后，先把partition的状态改成OfflinePartition,下一步NonExistentPartition
    * 从当前topicsToBeDeleted队列，删除topic
    * 删除操作完成
* startup()
  * registerSessionExpirationListener 注册zookeeper的subscribeStateChanges
      * 当handleNewSession的时候，先把当前服务都暂停onControllerResignation。
  * 然后使用ZookeeperLeaderElector 进行leader elect先选出controll leader。每台机器的controll同时向zookeeper注册"/controller_path"节点，注册公共就被选为leader，如果被抢会抛出ZkNodeExistsException。后续的replica leader都由该leader选举    [Leader Election算法](http://www.jasongj.com/2015/04/24/KafkaColumn2/)


### ControllerBrokerRequestBatch