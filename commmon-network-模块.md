### Selector
1. 核心逻辑，register channel到org.apache.kafka.common.network.Selector
```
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

2. asdfasdf
```
public void poll(long timeout) throws IOException

```

### Send

### NetworkReceive