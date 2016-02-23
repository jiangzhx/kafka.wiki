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
* 核心代码，从channel读取数据
```java
//伪代码
ByteBuffer size

public long readFromReadableChannel(ReadableByteChannel channel) throws IOException {
    int read = 0;
    if (size.hasRemaining()) {
        //默认读取4个字节放到缓冲对象size里
        int bytesRead = channel.read(size);
        if (bytesRead < 0)
            throw new EOFException();
        //从channel里面已经读取的总数据量
        read += bytesRead;
        //判断是否读齐4个字节(int)
        if (!size.hasRemaining()) {
            size.rewind();
            //获取收到数据的字节数
            int receiveSize = size.getInt();
            if (receiveSize < 0)
                throw new InvalidReceiveException("Invalid receive (size = " + receiveSize + ")");
            if (maxSize != UNLIMITED && receiveSize > maxSize)
                throw new InvalidReceiveException("Invalid receive (size = " + receiveSize + " larger than " + maxSize + ")");
            //根据receiveSize大小，申请buffer的内存大小
            this.buffer = ByteBuffer.allocate(receiveSize);
        }
    }
    if (buffer != null) {
        //如果buffer内存申请成功，从channel里面读取buffer长度的数据
        int bytesRead = channel.read(buffer);
        if (bytesRead < 0)
            throw new EOFException();
        //通过上面代码可以知道当前的read=size(int)+size.getInt()=4字节+后续内容的实际大小
        read += bytesRead;
    }

    return read;
}
```
* [A Guide To The Kafka Protocol](https://cwiki.apache.org/confluence/display/KAFKA/A+Guide+To+The+Kafka+Protocol)