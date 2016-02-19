### 索引文件映射到内存
> [src/main/scala/kafka/log/OffsetIndex.scala](https://github.com/jiangzhx/kafka/blob/trunk/core/src/main/scala/kafka/log/OffsetIndex.scala#L62)    
> val raf = new RandomAccessFile(file, "rw")  
> val idx = raf.getChannel.map(FileChannel.MapMode.READ_WRITE, 0, len) _#映射到内存,提高读取效率_