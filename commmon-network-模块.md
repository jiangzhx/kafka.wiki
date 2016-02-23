### Selector
* 核心逻辑，register channel到org.apache.kafka.common.network.Selector
```scala
//在core/network/SocketServer中由protocol决定channelBuilder的子类，默认为PlaintextChannelBuilder
private val channelBuilder = ChannelBuilders.create(protocol, Mode.SERVER, LoginType.SERVER, channelConfigs)
//封装SocketChannel到KafkaChannel
public void register(String id, SocketChannel socketChannel) throws ClosedChannelException {
    SelectionKey key = socketChannel.register(nioSelector, SelectionKey.OP_READ);
    KafkaChannel channel = channelBuilder.buildChannel(id, key, maxReceiveSize);
    key.attach(channel);
    this.channels.put(id, channel);
}
```


* 使用LinkedHashMap来做LRUCache
[基于LinkedHashMap的LRUCache实现](https://tonydeng.github.io/2015/07/16/linkedhashmap-based-lrucache-implementation/)
```java
this.lruConnections = new LinkedHashMap<String, Long>(16, .75F, true)
```


* 处理所有和I/O相关的工作，并且不会blocking。包括完成连接，关闭连接，初始化send,并且处理sends和receives
```
public void poll(long timeout) throws IOException

```

### Send

### NetworkReceive
* [A Guide To The Kafka Protocol](https://cwiki.apache.org/confluence/display/KAFKA/A+Guide+To+The+Kafka+Protocol)