---
title: Java IO 与 NIO 深入解析
date: 2026-06-14 18:00:00
tags:
  - Java
  - IO
  - NIO
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 5.1 字节流与字符流

### 5.1.1 IO 流体系

```text
字节流（处理所有二进制数据）
├── InputStream（输入）
│   ├── FileInputStream
│   ├── ByteArrayInputStream
│   ├── FilterInputStream
│   │   ├── BufferedInputStream
│   │   └── DataInputStream
│   └── ObjectInputStream
└── OutputStream（输出）
    ├── FileOutputStream
    ├── FilterOutputStream
    │   ├── BufferedOutputStream
    │   └── DataOutputStream
    └── ObjectOutputStream

字符流（处理文本数据，自动编解码）
├── Reader（输入）
│   ├── InputStreamReader（字节→字符的桥梁）
│   │   └── FileReader
│   ├── BufferedReader
│   └── StringReader
└── Writer（输出）
    ├── OutputStreamWriter（字符→字节的桥梁）
    │   └── FileWriter
    ├── BufferedWriter
    └── PrintWriter
```

### 5.1.2 字节流 vs 字符流

| 特性 | 字节流 | 字符流 |
|------|--------|--------|
| 处理单位 | 1 字节 | 1 字符（可能多字节） |
| 适用场景 | 二进制文件（图片、视频、音频） | 文本文件（txt、csv、json） |
| 编码处理 | 无 | 自动处理字符编码 |
| 基类 | InputStream / OutputStream | Reader / Writer |

```java
// 字节流读写
try (FileInputStream fis = new FileInputStream("input.txt");
     FileOutputStream fos = new FileOutputStream("output.txt")) {
    byte[] buffer = new byte[1024];
    int len;
    while ((len = fis.read(buffer)) != -1) {
        fos.write(buffer, 0, len);
    }
}

// 字符流读写
try (BufferedReader br = new BufferedReader(new FileReader("input.txt"));
     BufferedWriter bw = new BufferedWriter(new FileWriter("output.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {
        bw.write(line);
        bw.newLine();
    }
}
```

---

## 5.2 缓冲流与装饰器模式

### 5.2.1 装饰器模式在 IO 中的应用

IO 流的设计是经典的装饰器模式：在基础功能上逐层添加增强功能。

```java
// 层层装饰：FileInputStream → BufferedInputStream → DataInputStream（使用 try-with-resources 安全关闭）
try (DataInputStream dis = new DataInputStream(
        new BufferedInputStream(
            new FileInputStream("data.bin")))) {
    // 读取各种基本类型
    int id = dis.readInt();
    String name = dis.readUTF();
    double price = dis.readDouble();
}
```

**为什么需要缓冲流？**

```text
无缓冲：每次 read/write 都触发系统调用（用户态→内核态），开销大
有缓冲：先读到缓冲区（默认 8192 字节），批量处理，减少系统调用次数
性能提升：通常 10~100 倍
```

### 5.2.2 常用装饰流

```java
// BufferedReader：带缓冲的字符流，提供 readLine()
try (BufferedReader br = new BufferedReader(new FileReader("test.txt"))) {
    String firstLine = br.readLine();
}

// PrintWriter：方便的打印输出，支持 println、printf
try (PrintWriter pw = new PrintWriter(new FileWriter("out.txt"))) {
    pw.println("Hello");
    pw.printf("Name: %s, Age: %d%n", "Tom", 25);
}

// DataOutputStream：按大端序写入基本类型与 modified UTF-8 字符串
try (DataOutputStream dos = new DataOutputStream(new FileOutputStream("data.bin"))) {
    dos.writeInt(100);
    dos.writeDouble(3.14);
    dos.writeUTF("hello");
}
```

---

## 5.3 文件操作与序列化

### 5.3.1 传统文件操作（File 与 RandomAccessFile）

**1. `java.io.File`（文件/目录元信息操作）**

```java
File dir = new File("/tmp/demo");
if (!dir.exists()) {
    dir.mkdirs();                     // 递归创建目录
}
File file = new File(dir, "note.txt");
System.out.println("是否存在: " + file.exists());
System.out.println("是否文件: " + file.isFile());
System.out.println("文件大小: " + file.length());
File[] children = dir.listFiles();    // 列出子项（目录不存在或无权限时返回 null）
```

> **局限性**：`File` 的删除/重命名等方法仅返回 `boolean`（失败无明确异常原因），对符号链接和文件属性支持也较弱，现代项目推荐优先使用 5.5 节的 NIO.2 `Path` 与 `Files` API。

**2. `RandomAccessFile`（随机位置读写，支持断点续传）**

`RandomAccessFile` 既可读也可写（模式 `"r"`、`"rw"`、`"rws"`、`"rwd"`），通过文件指针 `seek(long pos)` 跳转到任意字节偏移处读写，常用于大文件分片下载/断点续传：

```java
try (RandomAccessFile raf = new RandomAccessFile("chunk.dat", "rw")) {
    raf.seek(1024);                   // 定位到第 1024 字节偏移处
    raf.writeUTF("resume-data");
    long currentPos = raf.getFilePointer();
    raf.seek(1024);                   // 回到偏移处读取
    String content = raf.readUTF();
}
```

### 5.3.2 序列化与反序列化

```java
// 对象必须实现 Serializable 接口
public class User implements Serializable {
    private static final long serialVersionUID = 1L;  // 版本控制

    private String name;
    private transient String password;  // transient 字段不序列化

    // static 字段不序列化（属于类而非对象）

    public User(String name, String password) {
        this.name = name;
        this.password = password;
    }

    public String getName() { return name; }
    public String getPassword() { return password; }
}

// 序列化
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("user.dat"))) {
    oos.writeObject(new User("Tom", "123"));
}

// 反序列化
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.dat"))) {
    User user = (User) ois.readObject(); // 反序列化后 user.getPassword() 为 null
}
```

**serialVersionUID 的作用：**
- 序列化时写入数据流，反序列化时用于验证版本一致性
- 如果不显式声明，JVM 会根据类的结构自动生成一个，修改类后反序列化可能失败
- 建议显式声明 `private static final long serialVersionUID = 1L;`

> **面试考点：serialVersionUID 不一致会怎样？**
> 反序列化时抛出 `InvalidClassException`。因为 JVM 比较序列化数据中的 serialVersionUID 与当前类的 serialVersionUID，不一致说明类结构已变更，为避免数据错误直接拒绝反序列化。

---

## 5.4 NIO 核心：Buffer、Channel、Selector

### 5.4.1 传统 IO vs NIO

| 特性 | 传统 IO | NIO |
|------|---------|-----|
| 模型 | 面向流（Stream） | 面向缓冲区（Buffer） |
| 阻塞 | 阻塞 IO | 非阻塞 IO |
| 多路复用 | 不支持 | Selector 支持 |
| 线程模型 | 一连接一线程 | 一线程管理多连接 |

### 5.4.2 Buffer（缓冲区）

```java
// 核心属性
// capacity：容量，不可变
// position：当前读写位置
// limit：读写界限
// mark：标记位置

// 创建 Buffer
ByteBuffer buffer = ByteBuffer.allocate(1024);        // 堆内存
ByteBuffer directBuffer = ByteBuffer.allocateDirect(1024);  // 堆外直接内存（减少 JVM 堆与本地内存间的一次拷贝）

// 写入数据
buffer.put("hello".getBytes(StandardCharsets.UTF_8));

// 切换到读模式：flip() 将 limit 设为 position，position 设为 0
buffer.flip();

// 场景一：全部读完后用 clear() 切回写模式
while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get());
}
// clear()：将 position = 0, limit = capacity（数据未物理擦除，后续写入会覆盖）
buffer.clear();

// 场景二：仅读取了部分数据，需要保留未读数据并继续写入时用 compact()
// 注意：不可在 clear() 之后再调用 compact()，否则会把整个未写区当作剩余数据搬移！
buffer.put("world".getBytes(StandardCharsets.UTF_8));
buffer.flip();
byte first = buffer.get();  // 仅消费了 1 字节，还剩 "orld" 未读
// compact()：将未读数据 [position, limit) 拷贝到数组头部，position 设为未读字节数，且重置 limit = capacity
buffer.compact();
```

```text
写模式：
+---------+-------+
| data... | empty |    position = 已写入数据末尾
+---------+-------+    limit = capacity

flip() 后（读模式）：
+---------+
| data... |            position = 0
+---------+            limit = 原 position

compact() 后（保留未读数据，切回写模式）：
+--------+--------+
| unread | empty  |    position = unread.length
+--------+--------+    limit = capacity
```

### 5.4.3 Channel（通道）

```java
// 文件读取与写入（全部使用 try-with-resources，目标加 TRUNCATE_EXISTING 避免残留旧文件尾部字节）
try (FileChannel inChannel = FileChannel.open(Paths.get("test.txt"), StandardOpenOption.READ);
     FileChannel outChannel = FileChannel.open(Paths.get("out.txt"),
         StandardOpenOption.WRITE, StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING)) {
    ByteBuffer buffer = ByteBuffer.allocate(1024);
    while (inChannel.read(buffer) != -1) {
        buffer.flip();
        while (buffer.hasRemaining()) {
            outChannel.write(buffer);
        }
        buffer.clear();
    }
}

// 文件复制（零拷贝：循环调用 transferTo，兼容单次传输上限，支持 > 2GB 大文件）
try (FileChannel src = FileChannel.open(Paths.get("src.txt"), StandardOpenOption.READ);
     FileChannel dst = FileChannel.open(Paths.get("dst.txt"),
         StandardOpenOption.WRITE, StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING)) {
    long position = 0;
    long size = src.size();
    while (position < size) {
        long transferred = src.transferTo(position, size - position, dst);
        if (transferred <= 0) {
            break;
        }
        position += transferred;
    }
}
```

### 5.4.4 Selector（多路复用器）

```java
// 创建 Selector 与服务端通道
try (Selector selector = Selector.open();
     ServerSocketChannel serverChannel = ServerSocketChannel.open()) {

    serverChannel.bind(new InetSocketAddress(8080));          // 1. 绑定监听端口
    serverChannel.configureBlocking(false);                   // 必须是非阻塞模式
    serverChannel.register(selector, SelectionKey.OP_ACCEPT);

    while (true) {
        selector.select();  // 阻塞，直到有事件就绪

        Set<SelectionKey> selectedKeys = selector.selectedKeys();
        Iterator<SelectionKey> iter = selectedKeys.iterator();

        while (iter.hasNext()) {
            SelectionKey key = iter.next();
            iter.remove();  // 必须手动移除，否则下次还会重复处理

            if (!key.isValid()) {
                continue;
            }

            if (key.isAcceptable()) {
                // 新连接到达
                ServerSocketChannel ssc = (ServerSocketChannel) key.channel();
                SocketChannel clientChannel = ssc.accept();
                if (clientChannel != null) {                  // 2. 非阻塞 accept() 可能返回 null，必须判空
                    clientChannel.configureBlocking(false);
                    clientChannel.register(selector, SelectionKey.OP_READ);
                }
            } else if (key.isReadable()) {
                // 可读数据
                SocketChannel clientChannel = (SocketChannel) key.channel();
                ByteBuffer buffer = ByteBuffer.allocate(1024);
                int n = clientChannel.read(buffer);
                if (n == -1) {                                // 3. 对端关闭连接，必须 cancel 并 close，防止 CPU 100% 空转死循环
                    key.cancel();
                    clientChannel.close();
                } else if (n > 0) {
                    buffer.flip();
                    // 处理读取到的数据...
                }
            }
        }
    }
}
```

**四种事件类型：**
- `OP_ACCEPT`：服务端接受连接
- `OP_CONNECT`：客户端连接就绪
- `OP_READ`：可读
- `OP_WRITE`：可写

---

## 5.5 NIO.2 与 Path/Files API

```java
// Path：文件路径
Path path1 = Paths.get("/home", "user", "test.txt");
Path path2 = Path.of("/home/user/test.txt");  // JDK 11+
Path src = Path.of("/home/user/src.txt");
Path dst = Path.of("/home/user/dst.txt");

// Files：文件操作工具类
Files.createDirectories(Path.of("/home/user/newDir"));
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.deleteIfExists(path1);
String text = Files.readString(path2);            // JDK 11+，默认 UTF-8 读取全部内容
Files.writeString(path2, "content");              // JDK 11+
List<String> lines = Files.readAllLines(path2);
byte[] bytes = Files.readAllBytes(path2);
```

---

## 5.6 文件监控服务（WatchService）

```java
try (WatchService watchService = FileSystems.getDefault().newWatchService()) {
    Path dir = Path.of("/home/user/watch");
    dir.register(watchService,
        StandardWatchEventKinds.ENTRY_CREATE,
        StandardWatchEventKinds.ENTRY_MODIFY,
        StandardWatchEventKinds.ENTRY_DELETE);

    while (true) {
        WatchKey key = watchService.take();  // 阻塞等待文件系统事件
        for (WatchEvent<?> event : key.pollEvents()) {
            System.out.println(event.kind() + ": " + event.context());
        }
        // reset() 返回 false 说明被监控目录已失效（如被删除或不可访问），应退出循环
        if (!key.reset()) {
            break;
        }
    }
}
```

---

## 面试精选

### 1. IO 和 NIO 的区别？

IO 面向流，阻塞式，一个连接一个线程；NIO 面向缓冲区，非阻塞式，通过 Selector 实现多路复用，一个线程管理多个连接。NIO 适合高并发、连接数多但每个连接数据量不大的场景（如聊天服务器）；传统 IO 适合连接少、数据量大的场景（如文件传输）。

### 2. NIO 的三大核心组件？

Buffer：数据容器，核心属性有 capacity、position、limit。Channel：双向数据通道（FileChannel、SocketChannel 等）。Selector：多路复用器，一个线程通过 Selector 监控多个 Channel 的 IO 事件（ACCEPT、CONNECT、READ、WRITE）。

### 3. 什么是零拷贝？Java 中怎么实现？

传统 IO：数据经历 磁盘→内核缓冲区→用户缓冲区→内核缓冲区→网卡，4 次拷贝 4 次上下文切换。零拷贝：数据直接在内核态传输，减少用户态和内核态之间的拷贝。Java 中 `FileChannel.transferTo()` 底层使用操作系统的 sendfile 系统调用实现零拷贝。MappedByteBuffer 也是零拷贝的一种方式。

### 4. ByteBuffer 的 flip、clear、compact 的区别？

- `flip()`：切换写模式到读模式，`limit = position`，`position = 0`。
- `clear()`：在数据全部读完后重置为写模式，`position = 0`，`limit = capacity`（底层字节数组未物理擦除，后续写入覆盖）。
- `compact()`：在仅读取部分数据时使用，将未读数据 `[position, limit)` 拷贝到缓冲区头部，`position` 设为未读数据长度，**同时将 `limit` 重置为 `capacity`**，以便继续向尾部追加写入（不可在 `clear()` 后误调 `compact()`）。

### 5. 什么是序列化？serialVersionUID 的作用？

序列化是将对象转换为字节流的过程，反序列化是逆过程。对象必须实现 Serializable 接口。serialVersionUID 用于版本控制，反序列化时比较版本号是否一致。不一致会抛 InvalidClassException。static 和 transient 字段不参与序列化。

### 6. 装饰器模式在 IO 中的应用？

IO 流的设计就是装饰器模式。基础流（如 FileInputStream）提供基本的字节读写，装饰流（如 BufferedInputStream、DataInputStream）在不修改基础流的前提下增加缓冲、读写基本类型等增强功能。可以层层嵌套，灵活组合。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第四章：泛型编程' %} ｜ ➡️ 下一篇：{% post_link '第六章：Java8+新特性' %}
