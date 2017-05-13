## ByteBuffer用法  

* [NIO Buffer介绍](http://ifeve.com/buffers/)  

* Buffer读写数据遵循以下四个步骤：
  - 写入数据到Buffer
  - 调用flip()方法
  - 从Buffer中读取数据
  - 调用clear()方法或者compact()方法

* 以SocketChannel为例  

- 方式一：byteBuffer.get()  

```
ByteBuffer byteBuffer = ByteBuffer.allocate(1024);
int bytesRead = socketChannel.read(byteBuffer);
// 对方发送的字节数可能超过allocate分配的长度，所以在while循环最后一行代码还需要read，直到byteRead=0时才表示一次完整的数据读取完了。
// 注意最后有两个不可见字符（可能时回车换行，待确认）
while (bytesRead > 0) {
    byteBuffer.flip(); // 上面的代码执行read，然后再flip。
    // hasRemaining是判断position是否小于limit。byteBuffer.get()执行一次postion会加1
    while (byteBuffer.hasRemaining()) {
        System.out.print((char) byteBuffer.get());
    }

    byteBuffer.clear(); //make buffer ready for writing
    bytesRead = socketChannel.read(byteBuffer);
}
```  

- 方法二：byteBuffer.get(byte[], 0, byte[].length)  

```  
// 从ByteBuffer转成byte[]的方法, ByteBuffer.get后, position会发生变化, 如果再读取需要调用clear函数
byte[] nextBytes = new byte[byteBuffer.remaining()];
byteBuffer.get(nextBytes, 0, nextBytes.length);
```  