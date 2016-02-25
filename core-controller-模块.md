### KafkaController
* OfflinePartitionLeaderSelector  
  * 离线或者创建新partion的时候，都会用来选举replica leader
  * 如果没有broker在isr中，unclean.leader.election.enable为false，抛出NoReplicaOnlineException
  * 如果没有broker在isr中，unclean.leader.election.enable为true
    * 判断是否有存活的replicas,如果没有存活的，抛出NoReplicaOnlineException
    * 判断是否有存活的replicas，如果有存活的，newLeader = liveAssignedReplicas.head 为 leader
  * 如果有broker在isr中，liveReplicasInIsr.head 为 leader

* ReassignedPartitionLeaderSelector  


* PreferredReplicaPartitionLeaderSelector
* ControlledShutdownLeaderSelector



* PartitionStateMachine  partition状态机
* ReplicaStateMachine    Replica状态机
* ZookeeperLeaderElector 使用Zookeeper进行master选举
  * controllerElector = new ZookeeperLeaderElector(controllerContext, ZkUtils.ControllerPath, onControllerFailover,
    onControllerResignation, config.brokerId)
  * onControllerFailover 
* OfflinePartitionLeaderSelector
* ReassignedPartitionLeaderSelector
* PreferredReplicaPartitionLeaderSelector
* ControlledShutdownLeaderSelector
* ControllerBrokerRequestBatch
* TopicDeletionManager 
* startup()
  * registerSessionExpirationListener 注册zookeeper的subscribeStateChanges
      * 当handleNewSession的时候，先把当前服务都暂停onControllerResignation。
  * 然后使用ZookeeperLeaderElector 进行leader elect先选出controll leader。每台机器的controll同时向zookeeper注册"/controller_path"节点，注册公共就被选为leader，如果被抢会抛出ZkNodeExistsException。后续的replica leader都由该leader选举    [Leader Election算法](http://www.jasongj.com/2015/04/24/KafkaColumn2/)