---
title: JVM 深度解析：内存模型、GC 与调优实战
date: 2026-06-15 16:00:00
tags:
  - Java
  - JVM
  - 垃圾回收
  - 性能调优
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 10.1 JVM 内存模型（运行时数据区）

> **概念辨析（面试必分清）：JVM 运行时数据区 vs JMM**
> 很多资料口语化地把 JVM 的内存分区称为“JVM 内存模型”，但面试中必须准确区分两者：
> - **JVM 运行时数据区（JVM 内存结构）**：指 JVM 进程在物理/虚拟内存上的区域划分（堆、虚拟机栈、方法区/元空间、程序计数器等），属于**内存布局层面**；
> - **JMM（Java Memory Model，Java 内存模型）**：指多线程并发编程中定义主内存、工作内存交互规范与 `happens-before` 规则的抽象模型，属于**并发可见性与有序性规范层面**（详见第九章 9.4）。

### 10.1.1 运行时数据区全景

```text
┌─────────────────────────────────────────────────────────────┐
│                         JVM 进程                             │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                 线程私有（每个线程一份）                 │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │ 程序计数器    │  │ 虚拟机栈      │  │ 本地方法栈    │ │ │
│  │  │ (PC Register) │  │ (VM Stack)   │  │ (Native Stack)│ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                      线程共享                           │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │                   堆 (Heap)                       │  │ │
│  │  │  ┌───────────────┐  ┌─────────────────────────┐  │  │ │
│  │  │  │ 新生代         │  │ 老年代 (Old Gen)         │  │  │ │
│  │  │  │ Eden │ S0 │ S1│  │ 对象实例、静态变量、       │  │  │ │
│  │  │  └───────────────┘  │ 字符串常量池 (JDK 7+)     │  │  │ │
│  │  │                     └─────────────────────────┘  │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                堆外 / 本地内存 (Native Memory)          │ │
│  │  ┌──────────────────────┐  ┌────────────────────────┐  │ │
│  │  │ 元空间 (Metaspace)    │  │ 代码缓存 (CodeCache)    │  │ │
│  │  │ 类元数据、运行时常量池 │  │ JIT 编译后的本地机器码  │  │ │
│  │  └──────────────────────┘  └────────────────────────┘  │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │ 直接内存 (Direct Memory，NIO DirectByteBuffer)    │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 10.1.2 各区域详解

**程序计数器（PC Register）**
- 线程私有，记录当前线程正在执行的字节码指令地址
- JVM 规范中唯一不会抛出 `OutOfMemoryError` 的区域
- 执行 `native` 本地方法时，计数器值为空（Undefined）

**虚拟机栈（VM Stack）**
- 线程私有，每个方法调用对应压入一个栈帧（包含：局部变量表、操作数栈、动态链接、方法返回地址）
- 栈深度超限（如无限递归）→ 抛出 `StackOverflowError`
- **HotSpot 细节**：虽然《JVM 规范》允许虚拟机栈动态扩展失败时抛出 OOM，但 **HotSpot 不支持单个线程栈的动态扩展**；在 HotSpot 中单线程栈溢出只会抛 `StackOverflowError`，只有在**创建新线程申请栈内存失败**时才会抛出 `OutOfMemoryError: unable to create native thread`

**本地方法栈（Native Method Stack）**
- 与虚拟机栈作用类似，但为 `native` 方法服务
- HotSpot 虚拟机中将本地方法栈与虚拟机栈合二为一

**堆（Heap）**
- 线程共享，几乎所有对象实例与数组都在堆上分配，是 GC 管理的核心区域
- **重要归属**：从 **JDK 7 起，静态变量（随 `java.lang.Class` 对象存放）与字符串常量池（StringTable）已从永久代移至堆中**
- 物理上可以不连续，逻辑上连续，可通过 `-Xms` / `-Xmx` 控制初始与最大堆大小

**方法区 / 元空间（Metaspace）与 CodeCache**
- **JDK 7 及之前**：方法区由**永久代（PermGen）**实现，属于 JVM 进程管理的独立内存区（**独立于 `-Xmx` 控制的 Java 堆**，通过 `-XX:PermSize` / `-XX:MaxPermSize` 配置）
- **JDK 8+**：永久代被移除，改由使用操作系统本地内存的**元空间（Metaspace）**实现，主要存储类元数据（`InstanceKlass`）、运行时常量池（非字符串字面量部分）等
- **CodeCache（代码缓存区）**：JIT 即时编译器编译后的**本地机器码独立存放在堆外 CodeCache 中**（可通过 `-XX:ReservedCodeCacheSize` 调整），而非存放在元空间或堆中

**直接内存（Direct Memory / 堆外内存）**
- 不属于《JVM 规范》定义的运行时数据区，而是通过 NIO 的 `ByteBuffer.allocateDirect()`（底层调用 `Unsafe.allocateMemory()`）直接在操作系统本地内存中分配的区域
- **优势**：避免数据在 Java 堆和 Native 堆之间来回拷贝（零拷贝基础，Netty 等高性能网络框架重度依赖）
- **回收与限制**：默认上限约等于 `-Xmx`，可通过 `-XX:MaxDirectMemorySize` 显式限制；由关联 `DirectByteBuffer` 的 `Cleaner`（基于虚引用）在 GC 时触发释放，若申请超限会抛出 `OutOfMemoryError: Direct buffer memory`

> **面试考点：JDK 8 为什么用元空间替代永久代？**
> 1. 永久代大小固定且受限于独立配置，类动态生成多（如反射/代理）时极易发生 `PermGen space` OOM；
> 2. 字符串常量池与静态变量在 JDK 7 就已移入堆中，永久代拆分意义不大；
> 3. 元空间使用本地内存，默认可按需动态扩展（生产仍建议通过 `-XX:MaxMetaspaceSize` 设上限防止耗尽宿主机内存）；
> 4. 方便 HotSpot 与 JRockit（原本无永久代）代码库合并。

---

## 10.2 垃圾回收算法

### 10.2.1 对象存活判定

**引用计数法：**
- 每个对象维护引用计数器，被引用 +1，失效 -1
- 致命缺点：无法解决对象间循环引用问题，HotSpot JVM 不采用

**可达性分析（GC Roots）：**
- 从一系列 GC Roots 根对象出发，沿引用链向下遍历，不可达的对象判定为可回收垃圾
- 常见 GC Roots：
  - 虚拟机栈帧局部变量表中引用的对象
  - 方法区中类静态属性引用的对象（静态变量本身位于堆中，作为类根引用遍历）
  - 方法区中常量引用的对象（如字符串常量池引用）
  - 本地方法栈 JNI（Native 方法）引用的对象
  - 被 `synchronized` 同步锁持有的对象
  - JVM 内部引用（如基本类型 `Class` 对象、常驻异常对象、系统类加载器）

### 10.2.2 四种引用类型

| 引用类型 | GC 时回收时机 | 典型用途 |
|---------|--------------|---------|
| 强引用 `Object o = new Object()` | 宁抛 OOM 也不回收 | 普通对象引用 |
| 软引用 `SoftReference` | 内存不足（将发生 OOM 前）回收 | 内存敏感型缓存 |
| 弱引用 `WeakReference` | 只要发生 GC 无论内存是否充足均回收 | `ThreadLocalMap` 的 key、`WeakHashMap` |
| 虚引用 `PhantomReference` | 随时可回收，无法通过 `get()` 获取对象 | 配合 `ReferenceQueue` 追踪回收并清理堆外资源（如 `Cleaner`） |

### 10.2.3 垃圾回收算法

**标记-清除（Mark-Sweep）**
- 标记所有存活或待回收对象，然后统一清除
- 缺点：产生大量不连续内存碎片，大对象分配易提前触发 Full GC

**标记-复制（Copying）**
- 将存活对象复制到另一块空闲区域，然后整块清空原区域
- 优点：无内存碎片，分配高效；缺点：可用空间有折损
- 适用：新生代（对象朝生夕死，默认 `Eden:S0:S1 = 8:1:1`，单次可用空间占新生代 90%）

**标记-整理（Mark-Compact）**
- 标记存活对象后向内存一端紧凑移动，直接清理边界外内存
- 优点：无碎片；缺点：需移动存活对象并更新所有引用指针，STW 停顿开销较大
- 适用：老年代

**分代收集理论**
- 基于弱分代假说与强分代假说，新生代（存活率低）采用标记-复制算法，老年代（存活率高）采用标记-清除或标记-整理算法。

---

## 10.3 垃圾收集器

### 10.3.1 收集器全景图

```text
新生代                        老年代
Serial ──────────────────→ Serial Old
ParNew ──────────────────→ CMS（JDK 9 废弃，JDK 14 移除）/ Serial Old
Parallel Scavenge ───────→ Parallel Old / Serial Old

整堆 / 现代低延迟收集器：
G1（JDK 9+ 默认）
ZGC（超低延迟，JDK 21 分代 ZGC / JDK 23 默认 / JDK 24 移除非分代）
Shenandoah（超低延迟，并发整理，OpenJDK 支持）
```

### 10.3.2 Serial / Serial Old

- 单线程收集，全程 STW（Stop-The-World）
- 简单高效、内存占用极低，适合客户端或单核/极小内存容器环境
- 新生代采用标记-复制，老年代采用标记-整理

### 10.3.3 ParNew

- `Serial` 收集器的**多线程并行版本**，作用于新生代，采用标记-复制算法（仍需 STW）
- **历史核心定位**：在多核 CPU 上比 Serial 更高效，且是**除 Serial 外唯一能与 CMS 收集器配合工作的新生代收集器**（随着 CMS 在 JDK 14 被移除，ParNew 实际退出主流舞台）

### 10.3.4 Parallel Scavenge / Parallel Old（JDK 8 默认）

- 多线程并行收集，核心目标是**高吞吐量**
- 吞吐量 = `运行用户代码时间 / (运行用户代码时间 + GC 耗时)`
- 适合后台离线计算、批处理等对单次停顿不敏感的场景
- 关键参数：`-XX:MaxGCPauseMillis`（最大停顿目标）、`-XX:GCTimeRatio`（吞吐量占比）、`-XX:+UseAdaptiveSizePolicy`（自适应调节）

### 10.3.5 CMS（Concurrent Mark Sweep）

- 面向低停顿的老年代并发收集器（标记-清除算法）
- 四个核心阶段：
  1. **初始标记（STW）**：仅标记 GC Roots 直接关联对象，耗时极短
  2. **并发标记**：沿引用链遍历整张对象图，与用户线程并发执行
  3. **重新标记（STW）**：修正并发标记期间因用户线程修改产生的引用变动（增量更新）
  4. **并发清除**：清除不可达对象，与用户线程并发执行
- **缺点**：对 CPU 资源敏感；并发阶段会产生**浮动垃圾**（若老年代预留空间不足触发 `Concurrent Mode Failure`，会退化为单线程 `Serial Old` Full GC）；基于标记-清除会产生**内存碎片**
- **版本状态**：**JDK 9 废弃（JEP 291），JDK 14 正式移除（JEP 363）**

### 10.3.6 G1（Garbage-First，JDK 9+ 默认）

- 整堆收集器，逻辑分代、物理分区，兼顾吞吐量与可预测低停顿（`-XX:MaxGCPauseMillis=200`）
- 将整个 Java 堆划分为多个等大的 **Region**：传统大小为 `1MB ~ 32MB`（2 的幂次），**JDK 18+ 已将大堆场景下的 Region 上限提升至 `512MB`**，大幅降低超大对象触发 Humongous 分配的概率
- 每个 Region 动态扮演 `Eden`、`Survivor`、`Old` 或 `Humongous`（对象大小超过单个 Region 容量 50% 时分配）
- **三种 GC 活动明确区分**：
  1. **Young GC**：仅回收新生代（Eden + Survivor）Region，多线程并行 STW 复制
  2. **Mixed GC**：老年代占比达到阈值（IHOP）后先触发并发标记周期（初始标记 STW → 并发标记 → 最终标记 STW 处理 SATB → 清理），随后按回收价值排序优先回收所有新生代 Region + 部分高收益老年代 Region（多线程复制整理，STW）
  3. **Full GC**：对象分配速率远超回收速率导致晋升/疏散失败（Evacuation Failure）时退化触发，整堆标记-整理（JDK 10+ 改为多线程并行 Full GC，仍停顿较长，线上应尽量避免）

### 10.3.7 ZGC

- Oracle 主导的超低延迟整堆并发收集器（支持从几百 MB 到 16TB 级超大堆）
- 核心技术：**染色指针（Colored Pointers）** + **读屏障（Load Barrier）**，实现并发标记、并发转移、并发重定位，几乎全程不 STW
- **演进里程碑**：
  - JDK 11 实验引入，JDK 15 正式生产可用；
  - **JDK 16+（JEP 376 并发线程栈处理）**：最大停顿时间压低至 **`< 1ms`**（亚毫秒级），且停顿不随堆大小线性增长；
  - **JDK 21（JEP 439）**：正式引入**分代 ZGC**（`-XX:+UseZGC -XX:+ZGenerational`），大幅降低高分配速率下的内存与 CPU 开销；
  - **JDK 23（JEP 474）**：分代 ZGC 成为**默认模式**；
  - **JDK 24（JEP 490）**：正式**移除非分代 ZGC 模式**。

### 10.3.8 Shenandoah

- Red Hat 主导的超低延迟整堆并发收集器（OpenJDK 12 实验引入，JDK 15 正式转正；注：Oracle JDK 未内置，Temurin/Corretto/Red Hat OpenJDK 等发行版可用）
- 同样基于 Region 布局，与 G1 最大的本质区别在于它实现了**并发整理/疏散（Concurrent Evacuation）**——通过**读屏障（Load Reference Barrier，JDK 13+ 替代早期 Brooks Forwarding Pointer）**保证用户线程与 GC 并发移动对象时访问到最新副本
- 停顿时间与堆大小无关（通常亚毫秒至数毫秒级）；因为不依赖染色指针，支持 32 位 JVM 与压缩对象指针（Compressed OOPs）

### 10.3.9 七大垃圾收集器汇总对比

| 收集器 | 作用区域 | 核心算法 | 关键特点 | 版本与适用场景 |
|--------|---------|---------|---------|---------------|
| **Serial** | 新生代 | 标记-复制 | 单线程 STW，开销极小 | 客户端、单核极小堆 |
| **ParNew** | 新生代 | 标记-复制 | 多线程并行 STW，曾专配 CMS | 多核新生代（随 CMS 移除淡出） |
| **Parallel Scavenge/Old** | 新生代/老年代 | 复制 / 标记-整理 | 多线程并行，吞吐量优先 | JDK 8 默认；后台计算/批处理 |
| **CMS** | 老年代 | 标记-清除 | 并发低停顿、有碎片与浮动垃圾 | **JDK 9 废弃，JDK 14 移除** |
| **G1** | 整堆（分 Region） | 局部复制（全局标记-整理） | 可预测停顿，JDK 18+ Region 上限 512MB | JDK 9+ 默认；大堆通用首选 |
| **ZGC** | 整堆 | 染色指针 + 读屏障并发整理 | JDK 16+ `< 1ms` 停顿，JDK 21 分代/23 默认/24 仅分代 | 超大堆、极低延迟在线业务 |
| **Shenandoah** | 整堆（分 Region） | 读屏障并发整理 | 并发疏散，停顿与堆大小无关，不依赖染色指针 | OpenJDK 低延迟业务 |

---

## 10.4 类加载机制与双亲委派模型

### 10.4.1 类的生命周期

```text
加载 ─→ 验证 ─→ 准备 ─→ 解析 ─→ 初始化 ─→ 使用 ─→ 卸载
        └────── 连接 ──────┘
```

- **加载**：通过类全限定名获取字节流 → 转化为方法区/元空间运行时数据结构 → 在堆中生成 `Class` 对象
- **验证**：文件格式、元数据、字节码、符号引用四重校验
- **准备**：为类静态变量分配内存并设**零值**（如 `static int a = 10` 此时 `a = 0`；**特例：`static final` 修饰的编译期常量**，如 `static final int MAX = 100`，因字节码带有 `ConstantValue` 属性，在准备阶段即直接赋值为 `100`）
- **解析**：将常量池中的符号引用替换为直接引用
- **初始化**：执行类构造器 `<clinit>()`（按源码顺序执行 `static` 变量显式赋值与静态代码块）

### 10.4.2 双亲委派模型（含 JDK 9+ 模块化演进）

```text
              ┌────────────────────────────────────────────┐
              │       Bootstrap ClassLoader（启动类加载器）  │ ← C++ 实现，JDK 8 加载 rt.jar，
              │       （Java 层获取返回 null）               │   JDK 9+ 加载 java.base 等核心模块
              └─────────────────────┬──────────────────────┘
                                    │ 委派
              ┌─────────────────────▼──────────────────────┐
              │  Extension ClassLoader（JDK 8：lib/ext）    │ ← JDK 9+ 模块化移除 rt.jar 与 ext，
              │  Platform ClassLoader （JDK 9+：平台模块）   │   改由 Platform ClassLoader 替代
              └─────────────────────┬──────────────────────┘
                                    │ 委派
              ┌─────────────────────▼──────────────────────┐
              │  Application ClassLoader（应用类加载器）     │ ← 加载 classpath / modulepath 用户代码
              └─────────────────────┬──────────────────────┘
                                    │ 委派
              ┌─────────────────────▼──────────────────────┐
              │  Custom ClassLoader（自定义类加载器）        │ ← 业务热部署、加密类加载、隔离插件
              └────────────────────────────────────────────┘
```

> **常见误区纠正**：并非所有 `javax.*` 都由 `Extension ClassLoader` 加载！例如 `javax.sql.*`、`javax.xml.*` 等核心扩展在 JDK 8 时期就已经打包在 `rt.jar` 中由 `Bootstrap ClassLoader` 加载；JDK 8 的 `Extension ClassLoader` 负责 `$JAVA_HOME/jre/lib/ext` 目录，而在 **JDK 9+ 模块化（JPMS）**中 `rt.jar` 和 `ext` 目录已被彻底移除，取而代之的是按模块划分归属的 `Bootstrap` 与 **`Platform ClassLoader`**。

**双亲委派的价值：**
- **安全性**：防止用户自定义 `java.lang.String` 篡改替换 JDK 核心类
- **唯一性**：避免同一个类在继承链中被重复加载

### 10.4.3 打破双亲委派的典型场景

1. **JDBC / JNDI（线程上下文类加载器 TCCL）**：`DriverManager` 位于核心库由 Bootstrap 加载，需要加载厂商提供的数据库驱动实现（位于 classpath），因此借助 `Thread.currentThread().getContextClassLoader()`（默认 AppClassLoader）反向委派 SPI 加载。
2. **Tomcat 类加载架构（多应用隔离）**：

```text
                    Common ClassLoader（Tomcat 与所有 WebApp 共享）
                       ╱                                     ╲
                      ╱                                       ╲
       Catalina ClassLoader                           Shared ClassLoader
    （Tomcat 自身专用，对 WebApp 不可见）              （所有 WebApp 共享，对 Tomcat 不可见）
                                                               │
                                               ┌───────────────┴───────────────┐
                                               ▼                               ▼
                                     WebApp ClassLoader 1           WebApp ClassLoader 2
                                     （应用 A 独立隔离）              （应用 B 独立隔离）
```

> **细节注意**：`Catalina` 与 `Shared` 是 `Common` 下的**兄弟节点**（不是串行父子关系）。此外，`WebApp ClassLoader` 并非彻底抛弃委派——为了安全，它会**先委派 Bootstrap / Platform 加载 JDK 核心类**，之后对业务应用类优先自行在 `WEB-INF/classes` 和 `WEB-INF/lib` 中加载，找不到再向上委派给 `Shared` → `Common`。

3. **OSGi / 热部署框架**：模块化网状类加载，实现模块级动态热插拔与版本共存。

---

## 10.5 自定义类加载器

### 10.5.1 遵循双亲委派（重写 `findClass`）

```java
import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path; // 注：Path.of() 为 JDK 11+ API，JDK 8 请改用 Paths.get(path)

public class MyClassLoader extends ClassLoader {
    private final String classDir;

    public MyClassLoader(String classDir) {
        this.classDir = classDir;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            byte[] data = loadClassBytes(name);
            return defineClass(name, data, 0, data.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }

    private byte[] loadClassBytes(String name) throws IOException {
        String filePath = classDir + File.separatorChar
            + name.replace('.', File.separatorChar) + ".class";
        return Files.readAllBytes(Path.of(filePath));
    }
}

// 使用提示：若 com.example.User 已经在当前项目的 classpath 下，
// 由于双亲委派机制会直接由 Application ClassLoader 加载，不会进入自定义 findClass()！
// 必须将目标 .class 文件移出 classpath，放到独立目录（如 /tmp/classes）才会走 findClass()。
MyClassLoader loader = new MyClassLoader("/tmp/classes");
Class<?> clazz = loader.loadClass("com.example.User");
Object instance = clazz.getDeclaredConstructor().newInstance();
```

### 10.5.2 打破双亲委派（重写 `loadClass` 时的安全检查）

若需要像 Tomcat / 插件隔离框架那样优先自己加载类，需重写 `loadClass(String name, boolean resolve)`，但**必须强制将 JDK 核心与平台包继续委派给父加载器**（否则破坏安全沙箱，且 JVM 禁止自定义加载器定义 `java.*` 包下的类，会直接抛 `SecurityException`）：

```java
@Override
protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {
        Class<?> c = findLoadedClass(name);
        if (c == null) {
            // 强制将 JDK 核心/平台类委派给父加载器，保障安全沙箱
            if (name.startsWith("java.") || name.startsWith("javax.")
                || name.startsWith("sun.") || name.startsWith("jdk.")) {
                c = getParent().loadClass(name);
            } else {
                try {
                    c = findClass(name); // 优先从自定义路径加载
                } catch (ClassNotFoundException e) {
                    c = super.loadClass(name, false); // 加载不到再兜底委派父加载器
                }
            }
        }
        if (resolve) {
            resolveClass(c);
        }
        return c;
    }
}
```

---

## 10.6 JIT 编译与逃逸分析

### 10.6.1 JIT 即时编译

```text
Java 源码 ─→ javac ─→ 字节码 (.class) ─→ 解释执行（启动快，执行较慢）
                                               │ 热点代码探测（方法调用/回边计数器）
                                               ▼
                                    JIT 分层编译（C1 / C2）─→ 本地机器码存入 CodeCache（极快）
```

- **C1 编译器（Client Compiler）**：编译速度快，执行基础优化（方法内联、去虚拟化等）
- **C2 编译器（Server Compiler）**：编译耗时较长，但执行深度激进优化（逃逸分析、标量替换、循环展开、分支预测等）
- **分层编译（Tiered Compilation，JDK 8+ 默认开启）**：结合解释执行（Level 0）、C1（Level 1~3）与 C2（Level 4），兼顾冷启动速度与长期峰值吞吐量

### 10.6.2 逃逸分析（Escape Analysis）

C2 编译器在编译期分析对象的动态作用域，判断其是否“逃逸”出当前方法（方法逃逸）或当前线程（线程逃逸）。

```java
// 未逃逸：Point 实例仅在方法内部使用，未作为返回值或赋给外部共享字段
public int compute() {
    Point p = new Point(1, 2);
    return p.x + p.y;
}
```

**基于逃逸分析的核心优化：**

1. **标量替换（Scalar Replacement）与“栈上分配”的真实情况**：
   - 理论上，未逃逸对象可直接在栈上分配随栈帧销毁免去 GC；
   - **但 HotSpot JVM 并未独立实现完整对象的栈上分配**，而是通过**标量替换**达到同等甚至更优的效果：将无法再拆解的基本类型/引用称为“标量”，将对象称为“聚合量”；若对象未逃逸，JIT 直接将其拆解为若干独立基本类型局部变量（`new Point(1, 2)` → `int x = 1; int y = 2;`），直接分配在**栈帧局部变量表或 CPU 寄存器**中，根本不在堆上创建对象，也就完全没有 GC 压力。
2. **同步消除 / 锁消除（Lock Elimination）**：
   - 若对象未逃逸出当前线程（如方法内部局部变量 `StringBuffer`），JIT 会自动消除该对象上的 `synchronized` 锁操作。

---

## 10.7 JVM 调优实战

### 10.7.1 常用 JVM 参数

```bash
# ===== 1. 堆与元空间基础配置 =====
-Xms2g                    # 初始堆大小（生产建议与 -Xmx 一致，避免运行时扩缩容抖动）
-Xmx2g                    # 最大堆大小
-XX:MetaspaceSize=256m    # 首次触发元空间 Full GC（类卸载）的水位阈值（注意：不是初始分配大小！）
-XX:MaxMetaspaceSize=256m # 元空间最大上限，防止动态类泄漏耗尽宿主机内存

# ===== 2. 收集器配置（注意：G1 严禁手动设置 -Xmn！）=====
# 方案 A：使用 Parallel 等传统分代收集器时，可显式指定新生代大小
# -XX:+UseParallelGC -Xmn768m

# 方案 B：使用 G1 收集器（千万不要设置 -Xmn 或 -XX:NewRatio，否则破坏 G1 动态调整新生代 Region 的能力，导致停顿目标失效！）
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200

# 方案 C：使用分代 ZGC（JDK 21 开启，JDK 23+ 默认分代）
# -XX:+UseZGC -XX:+ZGenerational

# ===== 3. GC 日志参数（JDK 8 vs JDK 9+/17/21 对照）=====
# JDK 8 写法：
# -XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/app/gc.log -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=100M

# JDK 9+ / JDK 17 / JDK 21 统一日志写法（JEP 158）：
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=100m

# ===== 4. OOM 自动堆转储 =====
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/app/heapdump.hprof
```

### 10.7.2 常用诊断与监控工具

**1. JDK 命令行工具**

```bash
# jps：查看本机 Java 进程 PID 与主类
jps -l

# jinfo：查看/动态修改部分 JVM 参数
jinfo -flags <PID>

# jstack：导出线程栈快照（排查死锁、CPU 100%、线程阻塞）
jstack <PID> > thread.dump

# jmap：查看堆对象统计或导出堆转储（注意：生产大堆导出会短暂 STW，尽量先摘流量）
jmap -histo:live <PID> | head -n 30
jmap -dump:live,format=b,file=heap.hprof <PID>

# jstat：持续观察各内存区占比与 YGC/FGC 次数及耗时
jstat -gcutil <PID> 1000 10  # 每秒打印 1 次，共 10 次
```

**2. VisualVM（图形化诊断工具）**
- 支持本地进程自动发现与远程 JMX 连接，可直观查看 **CPU 抽样热点、堆/元空间实时曲线、线程状态时间轴、死锁检测**，并直接打开分析 `.hprof` 堆转储文件（独立版本从官网下载，JDK 9+ 已从标准 JDK 剥离）。

**3. Arthas（阿里开源线上诊断神器，无需重启 JVM）**

```bash
# 启动并 attach 目标 Java 进程
java -jar arthas-boot.jar

# 常用高频实战命令（进入 Arthas 交互终端后执行）：
dashboard                                                     # 实时大盘：线程、堆/非堆内存、GC、CPU 概览
thread -n 3                                                   # 查看当前 CPU 占用最高的 3 个线程栈
thread -b                                                     # 一键定位阻塞其他线程的锁持有者（查死锁/锁竞争）
trace com.example.OrderService createOrder                    # 追踪方法内部每一步子调用耗时，定位慢接口瓶颈
watch com.example.OrderService createOrder '{params,returnObj,throwExp}' -x 2  # 实时观测入参、返回值与异常
jad com.example.OrderService                                  # 反编译线上运行中的字节码，核对发布代码是否生效
```

---

## 10.8 OOM 问题排查与线上案例

### 10.8.1 常见 OOM 类型

| OOM 类型（`java.lang.OutOfMemoryError`） | 核心原因 | 排查方向 |
|----------------------------------------|---------|---------|
| `Java heap space` | 堆内存耗尽，无法为新对象分配空间 | 集合内存泄漏？大对象/大查询未分页？`-Xmx` 过小？ |
| `Metaspace` | 元空间满，类元数据无法加载 | 动态代理/反射/Groovy 脚本持续生成新类且类加载器无法回收？ |
| `GC overhead limit exceeded` | 超过 98% 时间在做 GC 但回收不到 2% 堆空间 | 存在内存泄漏或堆容量已到极限 |
| `Direct buffer memory` | 堆外直接内存耗尽 | Netty `ByteBuf` 未 `release()`？`-XX:MaxDirectMemorySize` 过小？ |
| `Unable to create new native thread` | 操作系统无法再创建本地线程 | 线程泄漏/无限制创建线程池？OS `ulimit -u` 或 `pid_max` 偏小？ |

> **区分注意：`StackOverflowError` 不属于 OOM！**
> `StackOverflowError` 与 `OutOfMemoryError` 同为 `VirtualMachineError` 的子类，但它是**单线程调用栈深度超限**（常见于无终止条件递归或相互循环调用，可通过 `-Xss` 调整单线程栈大小），并非内存分配耗尽的 OOM。

### 10.8.2 标准排查步骤

```text
1. 确认错误类型与监控曲线 → 查看异常堆栈，并用 jstat / Grafana 确认老年代是否呈锯齿状上升（回收不掉）
2. 获取堆转储文件 → 优先利用 -XX:+HeapDumpOnOutOfMemoryError 自动落盘，或摘流量后 jmap -dump
3. 使用 MAT 分析快照 → 查看 Leak Suspects 报告与 Dominator Tree（支配树），按 Retained Heap 降序找大头
4. 追溯 GC Roots 引用链 → 右键对象 → Path to GC Roots (exclude weak/soft references) 定位强引用持有者
5. 结合代码与日志修复 → 修复泄漏根因或调整 JVM 参数，压测验证老年代回落正常
```

### 10.8.3 线上 OOM 排查实战案例（MAT 定位静态缓存泄漏）

- **故障现象**：某订单报表服务上线 3 天后，监控告警频繁触发 Full GC，接口 RT 从 50ms 飙升至 5s，最终抛出 `java.lang.OutOfMemoryError: Java heap space` 进程重启。
- **第一步（现场指标确认）**：执行 `jstat -gcutil <PID> 2000` 观察到老年代占比 `O` 长期卡在 `99.8%`，`FGC` 每 10 秒增加 1 次，每次回收后老年代几乎不下降——**典型内存泄漏特征**（而非单纯突发大流量）。
- **第二步（获取并导入堆快照）**：服务已配置 `-XX:+HeapDumpOnOutOfMemoryError`，直接拉取自动生成的 `heapdump.hprof` 导入 **Eclipse MAT**。
- **第三步（定位泄漏点）**：
  1. 打开 MAT 的 **Dominator Tree**，发现一个 `java.util.concurrent.ConcurrentHashMap` 实例的 **Retained Heap** 高达 `3.4 GB`（占 4G 堆的 85%），内部存有 180 万条报表缓存对象；
  2. 右键该对象执行 **Path to GC Roots → exclude all phantom/weak/soft etc. references**，迅速追踪到业务类 `ReportExportService` 中的 `private static final Map<String, byte[]> EXPORT_CACHE = new ConcurrentHashMap<>();`；
  3. 排查代码发现：导出任务以 `userId + timestamp` 作为 key 写入静态 Map，只放不删且无容量上限与过期淘汰，导致历史报表字节数组永久强引用无法被 GC 回收。
- **第四步（修复与验证）**：将无界静态 Map 替换为 **Caffeine 有界本地缓存**（设置 `maximumSize(500)` + `expireAfterWrite(10, TimeUnit.MINUTES)`）或改为导出流式写入对象存储 OSS 后返回下载链接；灰度上线观察 24 小时，老年代稳定在 25%~40% 周期性回落，Full GC 归零。

---

## 10.9 字节码结构与执行引擎

### 10.9.1 class 文件结构

```text
ClassFile {
    u4 magic;                    // 魔数：0xCAFEBABE
    u2 minor_version;            // 次版本号
    u2 major_version;            // 主版本号（52=JDK 8, 61=JDK 17, 65=JDK 21）
    u2 constant_pool_count;      // 常量池计数
    cp_info constant_pool[];     // 常量池
    u2 access_flags;             // 访问标志（public、abstract、final 等）
    u2 this_class;               // 当前类索引
    u2 super_class;              // 父类索引
    u2 interfaces_count;         // 接口计数
    u2 interfaces[];             // 接口索引表
    u2 fields_count;             // 字段计数
    field_info fields[];         // 字段表
    u2 methods_count;            // 方法计数
    method_info methods[];       // 方法表（字节码位于 Code 属性中）
    u2 attributes_count;         // 属性计数
    attribute_info attributes[]; // 属性表
}
```

### 10.9.2 查看字节码

```bash
# 使用 javap 反编译查看常量池、局部变量表与字节码指令
javap -v -p MyClass.class

# 常见字节码指令速览：
# 加载/存储：iload, aload, istore, astore
# 算术运算：iadd, isub, imul, idiv
# 流程控制：if_icmpne, if_icmpeq, goto
# 栈帧操作：dup, pop, swap
# 方法调用：invokevirtual, invokeinterface, invokespecial, invokestatic, invokedynamic
# 对象创建：new, newarray, anewarray
```

### 10.9.3 执行引擎核心原理

JVM 执行引擎负责将字节码解释或编译为机器指令执行，其核心设计包括三个方面：

**1. 基于栈的字节码执行模型**
- HotSpot 执行引擎采用**基于栈（Stack-based）的指令集架构**（对比基于寄存器的 x86 / Dalvik）：指令不显式携带寄存器地址，而是围绕当前栈帧的**局部变量表**与**操作数栈**完成计算。
- 例如计算 `a + b`：先通过 `iload_1`、`iload_2` 将两个整数压入操作数栈，再执行无操作数指令 `iadd` 弹出栈顶两数相加并将结果压栈，最后 `istore_3` 存回局部变量表。
- **优势**：指令编码紧凑、完全不依赖底层 CPU 物理寄存器数量，具备极佳的跨平台可移植性；指令条数略多但热点代码会经 JIT 编译为高效的基于寄存器本地机器码。

**2. 解释器与分层编译协同（混合模式 `-Xmixed`）**
- 启动初期由**模板解释器**逐条翻译执行字节码，保证极快冷启动；
- 同时通过方法调用计数器与循环回边计数器监控热点代码，触发 C1/C2 **分层编译**，并通过 **OSR（On-Stack Replacement，栈上替换）** 支持在长循环执行中途直接切换到编译后的高效机器码。

**3. 方法分派与虚方法表（vtable）**
- **静态分派（编译期确定 → 方法重载 Overload）**：根据变量的**静态类型**（声明类型）在编译期就确定要调用的方法签名。
- **动态分派（运行期确定 → 方法重写 Override）**：对于 `invokevirtual` 指令，运行期根据操作数栈顶对象的**实际类型**查找最终方法实现，这是 Java 多态的底层基石。
- **虚方法表（vtable）与接口方法表（itable）**：为了避免每次动态分派都沿继承链逐级向上搜索父类方法元数据，JVM 在类连接阶段为每个类在方法区构建一张 **`vtable`**（接口调用对应 `itable`）。子类未重写的方法在 `vtable` 中保持与父类相同的索引偏移并直接指向父类入口，重写的方法则替换为子类实现地址；运行期只需通过对象类型指针按固定偏移 O(1) 查表跳转即可。

---

## 面试精选

### 1. JVM 内存结构有哪些区域？和 JMM 有什么区别？

JVM 运行时数据区是物理/逻辑内存分区，而 JMM 是多线程并发可见性与有序性规范。运行时数据区包括——线程私有：程序计数器、虚拟机栈（HotSpot 不支持单线程栈动态扩展）、本地方法栈；线程共享：堆（存放对象实例、数组，JDK 7+ 还包括静态变量和字符串常量池）、方法区/元空间（使用本地内存，存类元数据与运行时常量池）。此外还有堆外的 **CodeCache**（存 JIT 本地机器码）与 **直接内存（Direct Memory）**（NIO 堆外缓冲）。

### 2. 垃圾回收算法有哪些？

标记-清除（产生碎片）、标记-复制（无碎片但可用空间有折损，适合朝生夕死的新生代）、标记-整理（无碎片但移动对象 STW 开销大，适合老年代）、分代收集（新生代复制，老年代清除/整理）。HotSpot 新生代默认 `Eden:S0:S1 = 8:1:1`。

### 3. G1 和 CMS 的区别？

CMS 是老年代收集器，采用标记-清除（有内存碎片、易触发浮动垃圾与 Concurrent Mode Failure），**JDK 9 已废弃、JDK 14 已移除**。G1 是 JDK 9+ 默认的整堆收集器，按等大 Region（JDK 18+ 上限 512MB）管理内存，局部采用复制整理避免碎片，支持 Young GC / Mixed GC / Full GC，并通过 `-XX:MaxGCPauseMillis` 实现可预测低停顿（注意使用 G1 严禁手动设置 `-Xmn`）。

### 4. 什么是双亲委派？为什么要这样设计？

类加载时先向上委托父加载器尝试加载，仅当父加载器无法加载时才由自己加载（JDK 9+ 模块化后由 `Platform ClassLoader` 替代 `Extension ClassLoader`）。目的是保证核心类库安全（防止伪造 `java.lang.String`）与类唯一性。打破场景：JDBC SPI（线程上下文类加载器）、Tomcat（`Common` 下分 `Catalina`/`Shared` 兄弟节点，`WebApp` 先委派核心类再优先自行加载业务类）、OSGi。

### 5. 什么时候触发 Full GC？

1）老年代空间不足；2）元空间达到 `-XX:MetaspaceSize` 阈值或空间不足；3）显式调用 `System.gc()`（建议执行，可用 `-XX:+DisableExplicitGC` 禁用）；4）CMS 出现 `Concurrent Mode Failure` 或 G1 出现疏散失败（Evacuation Failure）；5）**空间分配担保失败**（JDK 6u24 之后规则：Minor GC 前若老年代最大连续可用空间既小于新生代所有对象总大小，又小于历次晋升老年代的平均大小，则直接触发 Full GC；或 Minor GC 后实际存活对象仍超过老年代剩余空间）。

### 6. 如何排查线上 OOM？

1）先看异常类型（`Java heap space`、`Metaspace`、`Direct buffer memory` 等，注意 `StackOverflowError` 不是 OOM）并用 `jstat` 确认老年代是否持续回收不掉；2）利用 `-XX:+HeapDumpOnOutOfMemoryError` 或摘流量后 `jmap -dump` 获取 `.hprof` 堆快照；3）使用 Eclipse MAT 查看 Dominator Tree / Leak Suspects 定位最大 Retained Heap 对象；4）追踪 Path to GC Roots（排除弱/软引用）找到泄漏代码；5）配合 Arthas（`dashboard`/`watch`/`trace`）定位热点调用路径并修复验证。

### 7. 什么是逃逸分析？HotSpot 真的实现了栈上分配吗？

逃逸分析是 C2 JIT 在编译期分析对象作用域是否逃逸出方法或线程的技术。主要优化包括**标量替换**与**锁消除**。需要注意的是，**HotSpot JVM 并未独立实现完整对象的“栈上分配”**，而是通过**标量替换**将未逃逸对象拆解为独立的基本类型局部变量，直接存储在栈帧局部变量表或 CPU 寄存器中，从而间接达到免堆分配、免 GC 的效果。

### 8. JDK 8 为什么要用元空间替代永久代？

1）永久代独立于 `-Xmx` 堆且大小固定，动态生成类多时易 `PermGen space` OOM；2）字符串常量池与静态变量在 JDK 7 已迁至堆中；3）元空间使用本地内存，默认可动态扩展（生产应同时配 `-XX:MetaspaceSize` 和 `-XX:MaxMetaspaceSize`）；4）便于 HotSpot 与 JRockit 架构合并。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第九章：多线程与并发编程' %} ｜ ➡️ 下一篇：{% post_link '第十一章：MySQL数据库' %}
