### SocketServer
1. 一台服务器，可以启动多个broker对应不同的 协议://IP:port,默认的为PLAINTEXT://:9092,可以用逗号分隔listeners=ssl://192.1.1.8:9093, plaintext://10.1.1.5:9092     
2. 每个broker启动num.network.threads个Processor,每个Processor都包含一个RequestChannel当作队列
3. 每个broker包含一个ConnectionQuotas链接配额


### RequestChannel
1. 包含俩个参数：totalProcessorThreads=numProcessorThreads(默认3) * endpoints.size, maxQueuedRequests(queued.max.requests，默认500)


### ConnectionQuotas
1.包含俩个参数：maxConnectionsPerIp(max.connections.per.ip每个IP可以保持的连接数，可以用来限流,默认值2147483647), maxConnectionsPerIpOverrides针对独立IP来限制，max.connections.per.ip.overrides=192.168.1.1:5(允许5个链接), 192.168.1.3:0(禁止创建链接) 非常重要的参数，这样就可以把broker放到外网，只限制个别IP可以访问。`max.connections.per.ip=0
max.connections.per.ip.overrides=192.168.1.1:20` 解释为禁止任何IP创建链接，仅仅允许192.168.1.1创建20个链接

