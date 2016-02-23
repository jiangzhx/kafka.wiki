### 前提
阅读本模块代码，需要有java nio的知识    
[学习测试java nio 服务器端类](https://gist.github.com/jiangzhx/7d6bf1aa9bfdc77e0790)          
[学习测试java nio 客户端类](https://gist.github.com/jiangzhx/873be8d349f6849454a7)     
[IBM-NIO 入门](http://www.ibm.com/developerworks/cn/education/java/j-nio/j-nio.html)

### SocketServer
* 一台服务器，可以启动多个broker对应不同的 协议://IP:port,默认的为PLAINTEXT://:9092,可以用逗号分隔listeners=ssl://192.1.1.8:9093, plaintext://10.1.1.5:9092     
* 每个broker启动num.network.threads*endpoints(listeners)个Processor,每个Processor都指向同一个RequestChannel当作队列
* 每个broker包含一个ConnectionQuotas链接配额
* 每个broker包含多个Acceptor，每一个endpoint创建一个Acceptor，同时SocketServer使用mutable.Map[EndPoint, Acceptor]保持了对所有Acceptor的引用

### RequestChannel
* 包含的核心三个类 Request, Response, Session
* 包含俩个参数：totalProcessorThreads=numProcessorThreads(默认3) * endpoints.size, maxQueuedRequests(queued.max.requests，默认500)
* 初始化responseQueues = new Array[BlockingQueue[RequestChannel.Response]](numProcessors)
* 初始化requestQueue = new ArrayBlockingQueue[RequestChannel.Request](queueSize)




### ConnectionQuotas
. 包含俩个参数：maxConnectionsPerIp(max.connections.per.ip每个IP可以保持的连接数，可以用来限流,默认值2147483647), maxConnectionsPerIpOverrides针对独立IP来限制，max.connections.per.ip.overrides=192.168.1.1:5(允许5个链接), 192.168.1.3:0(禁止创建链接) 非常重要的参数，这样就可以把broker放到外网，只限制个别IP可以访问。`max.connections.per.ip=0
max.connections.per.ip.overrides=192.168.1.1:20` 解释为禁止任何IP创建链接，仅仅允许192.168.1.1创建20个链接。参考链接[Limit the maximum number of connections per ip address](https://issues.apache.org/jira/browse/KAFKA-1512)


### KafkaChannel
* 包含TransportLayer, Authenticator, NetworkReceive, Send四个核心模块

### Acceptor
* 包含一个java.nio.Selector [Java NIO系列教程（六） Selector](http://ifeve.com/selectors/)
* 与Selector一起使用时，Channel必须处于非阻塞模式下。serverChannel.configureBlocking(false) 是必须的
* 包含多个Processor,并在构造的时候使用Utils.newThread启动Processor，并且会在Processor完全启动以后CountDownLatch.countDown()标记Acceptor启动成功。
* accept链接以后，使用round robin(currentProcessor = (currentProcessor + 1) % processors.length)算法交付给processor处理
* 每accept一个链接，就做以下处理`      connectionQuotas.inc(socketChannel.socket().getInetAddress)
      socketChannel.configureBlocking(false);
      socketChannel.socket().setTcpNoDelay(true);
      socketChannel.socket().setKeepAlive(true);
      socketChannel.socket().setSendBufferSize(sendBufferSize);` 然后交付给processor。

### Processor
* 构造了一个org.apache.kafka.common.network.Selector
* 基于不同的protocol，使用ChannelBuilders创建不同的channelBuilder。默认是PlaintextChannelBuilder。
* SocketChannel通过Kselector的register方法channelBuilder.buildChannel成KafkaChannel


### TransportLayer
* 默认是PlaintextTransportLayer

