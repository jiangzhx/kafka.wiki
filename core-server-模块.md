### Kafka.scala 整个项目的入口类 
> 获取所有的配置文件 
> kafkaServerStartable 启动 项目

### kafkaServerStartable.scala, KafkaServer.scala    
> 以此启动如下服务    
1. [LogManager](https://github.com/jiangzhx/kafka/wiki/core-log-%E6%A8%A1%E5%9D%97)    
2. SocketServer    
3. ReplicaManager    
4. KafkaController    
5. GroupCoordinator    