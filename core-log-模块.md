### Log
1. scheduler.schedule("flush-log", () => flush(newOffset), delay = 0L) 异步的flush数据到磁盘    
在deleteOldSegments和maybeRoll俩个方法调用的时候，刷新当前内存数据到磁盘    
每次append数据到segment的时候maybeRoll都会执行，并根据以下条件，是否触发roll->flush数据到磁盘      
  * segment.size > config.segmentSize(1 * 1024 * 1024 * 1024) - messagesSize 文件大于1G    
  * segment.size > 0 && time.milliseconds - segment.created > config.segmentMs - segment.rollJitterMs 文件大于0，并且当前时间减去创建时间大于日志的最大的存活时间(默认7天)，注：rollJitterMs默认为0，如果不为0，会计算一个Utils.abs(scala.util.Random.nextInt()) % math.min(segmentJitterMs, segmentMs)当作随机数,猜测是为了必须时间到了以后，全部数据一次触发roll
  * segment.index.isFull 可以存储的最大索引个数为(10 * 1024 * 1024/8) 每一个entrie存储8个字节。这么计算可以存储1310720个日志    
2. 通过源码可以知道，单个节点的kafka，没办法保证数据100%落地，他的数据刷新时在满足以上条件时触发。如果是多机情况下，replica保证数据在多台机器共存，只有一个节点的kafka触发了roll操作，数据就会准确落地。

3. Log模块使用ConcurrentSkipListMap[java.lang.Long, LogSegment]指向磁盘数据，ConcurrentSkipListMap当你往中插入数据时，它使用key来排序它们，所以，所有元素将是有序的。通过观察kafka的日志文件，index文件最后一行offset: 523441301 position: 1073683205的offset会小于下一个log文件的文件名



### LogSegment
1. 每一个log,都包含俩个文件,.index对应代码OffsetIndex.scala, .log对应的FileMessageSet.scala

### FileMessageSet
1. 在一些老的linux系统或者windows系统,可以在server.properties中配置    
  log.preallocate=true默认为false    
  log.segment.bytes可以决定初始化大小默认为1G,源码里面推荐512 * 1024 *1024    
  以上俩个参数，是为了提高文件系统效率    
  相关材料 [KIP-20](https://cwiki.apache.org/confluence/display/KAFKA/KIP-20+-+Enable+log+preallocate+to+improve+consume+performance+under+windows+and+some+old+Linux+file+system)

### OffsetIndex
1. [src/main/scala/kafka/log/OffsetIndex.scala](https://github.com/jiangzhx/kafka/blob/trunk/core/src/main/scala/kafka/log/OffsetIndex.scala#L62)    
 val raf = new RandomAccessFile(file, "rw")  
 val idx = raf.getChannel.map(FileChannel.MapMode.READ_WRITE, 0, len) _#映射到内存,提高读取效率_    
 由于数据是map到内存的，如果程序异常，内存数据没有刷新到硬盘，索引会损坏。