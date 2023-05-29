* # jni 调用
*  高效的jni调用，使用java分配堆外内存（系统内存），C++直接使用,内存一旦分配，可重复使用，不要随意重新分配、使用、释放，将堆外内存池化；再将c++做为高效计算时不存在内存使用方式转换，计算结果集也是放入Java分配的内存中，或者返回给结果集元素的地址，结果集由java层去组织。
（c++分配内存java使用，可能内存使用控制不当导致内存溢出,（内存总限制=堆内内存+堆外内存）< 系统内存）

* //申请堆外内存
* public static ByteBuffer allocateDirect(int capacity)
* //申请堆内内存
* public static ByteBuffer allocate(int capacity) 
* //原始字节包装成ByteBuffer
* public static ByteBuffer wrap(byte[] array, int offset, int length)
* //原始字节包装成ByteBuffer
* public static ByteBuffer wrap(byte[] array)
* //创建共享此缓冲区内容的新字节缓冲区
* public abstract ByteBuffer duplicate()
* //分片，创建一个新的字节缓冲区
* //新ByteBuffer的开始位置是此缓冲区的当前位置position
* public abstract ByteBuffer slice()
* //获取字节内容
* public abstract byte get()
* //从ByteBuffer偏移offset的位置，获取length长的字节数组，然后返回当前ByteBuffer对象
* public ByteBuffer get(byte[] dst, int offset, int length)
* //设置byte内存
* public abstract ByteBuffer put(byte b);
* //以offset为起始位置设置length长src的内容，并返回当前ByteBuffer对象
* public ByteBuffer put(byte[] src, int offset, int length长)
* //将没有读完的数据移到到缓冲区的初始位置，position设置为最后一没读字节数据的下个索引，limit重置为为capacity
* //读->写模式，相当于flip的反向操作
* public abstract ByteBuffer compact()
* //是否是直接内存
* public abstract boolean isDirect()