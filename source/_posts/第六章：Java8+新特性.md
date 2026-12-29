---
title: Java 8~25 新特性全解析
date: 2026-06-14 20:00:00
tags:
  - Java
  - Lambda
  - Stream
  - 新特性
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 6.1 Lambda 表达式与函数式接口

### 6.1.1 Lambda 语法

```java
// 完整形式
Comparator<String> comp1 = (String a, String b) -> { return a.length() - b.length(); };

// 省略参数类型与 return（编译器自动推断）
Comparator<String> comp2 = (a, b) -> a.length() - b.length();

// 单参数省略括号
list.forEach(item -> System.out.println(item));

// 无参数
Runnable r = () -> System.out.println("hello");
```

### 6.1.2 函数式接口

**只有一个抽象方法的接口**（推荐用 `@FunctionalInterface` 标注，由编译器校验；可包含多个 `default`、`static` 方法以及 `Object` 类公有方法的声明）。

```java
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);  // 唯一的抽象方法

    // 可以有默认方法和静态方法
    default <V> Function<V, R> compose(Function<? super V, ? extends T> before) {
        return v -> apply(before.apply(v));
    }
}
```

**JDK 内置的常用函数式接口：**

| 接口 | 方法 | 说明 | 示例 |
|------|------|------|------|
| `Function<T, R>` | `R apply(T t)` | 转换 | `s -> s.length()` |
| `Predicate<T>` | `boolean test(T t)` | 判断 | `s -> s.isEmpty()` |
| `Consumer<T>` | `void accept(T t)` | 消费 | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | 生产 | `() -> new ArrayList<>()` |
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | 双参转换 | `(a, b) -> a + b` |
| `UnaryOperator<T>` | `T apply(T t)` | 一元操作 | `s -> s.toUpperCase()` |

---

## 6.2 Stream API

### 6.2.1 Stream 的特点与创建

**核心特点：**
- **不存储数据**：Stream 不是数据结构，是对数据源的视图
- **不修改源**：操作产生新的 Stream，不直接修改底层集合
- **延迟执行**：中间操作是惰性的，遇到终止操作才触发实际计算
- **一次性**：Stream 被消费后不能重复使用，再次操作会抛 `IllegalStateException`

**常见创建方式：**

```java
// 1. 从集合创建
List<String> list = Arrays.asList("a", "b", "c");
Stream<String> stream = list.stream();
Stream<String> parallelStream = list.parallelStream();

// 2. 从数组创建
IntStream arrStream = Arrays.stream(new int[]{1, 2, 3});  // 返回 IntStream（3 个 int 元素）
// 陷阱对比：Stream.of(new int[]{1, 2, 3}) 由于泛型不支持基本类型，
// 返回的是只有 1 个元素的 Stream<int[]>，而非 3 个整数！
Stream<int[]> trapStream = Stream.of(new int[]{1, 2, 3});

// 3. 直接创建
Stream<String> s = Stream.of("a", "b", "c");

// 4. 生成无限流（通常配合 limit 截断）
Stream<Integer> naturals = Stream.iterate(0, n -> n + 1);  // 0, 1, 2, 3...
Stream<Double> randoms = Stream.generate(Math::random);    // 随机数

// 5. 基本类型流（避免装箱/拆箱开销）
IntStream intStream = IntStream.range(1, 10);        // 1~9
IntStream intStream2 = IntStream.rangeClosed(1, 10); // 1~10
```

### 6.2.2 中间操作（延迟执行）

```java
// filter：过滤
list.stream().filter(s -> s.length() > 3);

// map：映射转换
list.stream().map(String::toUpperCase);

// flatMap：扁平化映射（一对多）
List<List<Integer>> nested = Arrays.asList(
    Arrays.asList(1, 2), Arrays.asList(3, 4));
List<Integer> flat = nested.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());  // [1, 2, 3, 4]

// sorted：排序
list.stream().sorted(Comparator.comparing(String::length));

// distinct：去重
list.stream().distinct();

// limit / skip：截取
list.stream().limit(5);   // 取前 5 个
list.stream().skip(2);    // 跳过前 2 个

// peek：调试观察用，不应包含修改外部状态的副作用
list.stream().peek(System.out::println).collect(Collectors.toList());
```

### 6.2.3 终止操作

```java
// 遍历
list.stream().forEach(System.out::println);

// 收集为集合
List<String> result = list.stream().collect(Collectors.toList());
Set<String> set = list.stream().collect(Collectors.toSet());
String joined = list.stream().collect(Collectors.joining(", "));

// 聚合操作
long count = list.stream().filter(s -> s.startsWith("a")).count();
int sum = IntStream.range(1, 101).sum();           // 5050
OptionalInt max = IntStream.range(1, 101).max();

// reduce：归约
int product = IntStream.rangeClosed(1, 5).reduce(1, (a, b) -> a * b);  // 120

// 分组
Map<Integer, List<String>> grouped = list.stream()
    .collect(Collectors.groupingBy(String::length));

// 分区
Map<Boolean, List<String>> partitioned = list.stream()
    .collect(Collectors.partitioningBy(s -> s.length() > 3));

// 查找与匹配
Optional<String> first = list.stream().filter(s -> s.startsWith("a")).findFirst();
boolean anyMatch = list.stream().anyMatch(s -> s.contains("x"));
boolean allMatch = list.stream().allMatch(s -> s.length() > 0);
```

### 6.2.4 并行流（Parallel Stream）

通过 `collection.parallelStream()` 或 `stream.parallel()` 可将流切换为并行执行。其底层依赖 **`ForkJoinPool.commonPool()`**（全局公共线程池，默认并行度为 `Runtime.getRuntime().availableProcessors() - 1`），通过 `Spliterator` 递归拆分任务并利用工作窃取（Work-Stealing）调度。

**1. 共享可变状态的线程安全陷阱：**

```java
// 反例：多线程并发向非线程安全的 ArrayList 写入，会导致丢元素、null 值甚至 ArrayIndexOutOfBoundsException！
List<Integer> unsafeList = new ArrayList<>();
IntStream.range(0, 10_000).parallel().forEach(unsafeList::add);  // 错误！

// 正例：使用无状态收集器 collect / toList，框架会为各线程独立收集再安全合并
List<Integer> safeList = IntStream.range(0, 10_000)
    .parallel()
    .boxed()
    .collect(Collectors.toList());
```

**2. 适用场景与避坑指南：**
- **适用**：数据量足够大 + **CPU 密集型**无状态计算 + 数据源易于均分（数组、`ArrayList`、`IntStream.range`）。
- **不适用**：
  - 数据量小（线程拆分与合并开销大于计算本身）；
  - 数据源不易拆分（如 `LinkedList`、`Stream.iterate`）；
  - **阻塞 I/O 操作**（网络请求、数据库查询）——会长时间占满 JVM 全局 `ForkJoinPool.commonPool()`，拖垮同一进程中其他并行流和未指定线程池的 `CompletableFuture` 任务！

**3. 自定义线程池隔离：**

如需隔离并行流资源，可将流计算提交到专属 `ForkJoinPool` 中执行（工作线程会优先使用当前所属的 `ForkJoinPool`）：

```java
ForkJoinPool customPool = new ForkJoinPool(4);
try {
    long total = customPool.submit(() ->
        LongStream.rangeClosed(1, 1_000_000)
            .parallel()
            .sum()
    ).get();
} finally {
    customPool.shutdown();
}
```

> **面试考点：Stream 的中间操作和终止操作？**
> 中间操作（`filter`、`map`、`sorted` 等）返回新的 Stream，是惰性的，不会立即执行。终止操作（`collect`、`forEach`、`reduce` 等）触发实际计算，遍历数据源并产生结果。一个 Stream 只能被消费一次。

---

## 6.3 Optional 优雅处理空值

### 6.3.1 创建 Optional

```java
Optional<String> opt1 = Optional.of("hello");           // 不能为 null，否则立即抛 NPE
Optional<String> opt2 = Optional.ofNullable(rawValue);  // 允许为 null
Optional<String> opt3 = Optional.empty();               // 空的 Optional
```

### 6.3.2 使用 Optional

```java
// 获取值（注意 orElse 与 orElseGet 的区别：orElse 的参数总是会先求值，orElseGet 仅在为空时惰性调用）
String v1 = opt1.get();                                 // 为空抛 NoSuchElementException（不推荐直接调用）
String v2 = opt1.orElse("default");                     // 为空返回默认值
String v3 = opt1.orElseGet(() -> computeDefault());     // 为空时惰性计算默认值
String v4 = opt1.orElseThrow(() -> new RuntimeException("值为空")); // 为空抛自定义异常

// 判断与消费
opt1.isPresent();                                       // 是否有值
opt1.isEmpty();                                         // 是否为空（JDK 11+）
opt1.ifPresent(v -> System.out.println(v));             // 有值时执行
opt1.ifPresentOrElse(                                   // (JDK 9+) 有值/空值分支处理
    v -> System.out.println(v),
    () -> System.out.println("empty")
);

// 链式转换
Optional<Integer> length = Optional.ofNullable(name)
    .filter(n -> !n.isEmpty())
    .map(String::length)
    .map(len -> len * 2);

// flatMap：避免嵌套 Optional<Optional<T>>
Optional<String> city = getUser(id)
    .flatMap(User::getAddress)
    .map(Address::getCity);
```

**最佳实践：**
- 不要对 `Optional` 直接调用 `get()` 而不先判断，优先使用 `orElse` / `orElseGet` / `orElseThrow`
- `Optional` 仅用作**方法返回值**，不要用作类字段、方法参数或集合元素（`Optional` 未实现 `Serializable`）
- 用 `map`/`flatMap` 链式处理替代多层嵌套 `if (x != null)` 判断

---

## 6.4 方法引用与构造器引用

当 Lambda 表达式的函数体仅仅是直接调用一个已有方法或构造器时，可用 `::` 语法简化为方法引用，共四种形式：

| 类型 | 语法 | 等价 Lambda 示例 |
|------|------|------------------|
| 静态方法引用 | `ClassName::staticMethod` | `s -> Integer.parseInt(s)` |
| 绑定实例方法引用（对象已知） | `instance::instanceMethod` | `() -> str.toUpperCase()` |
| 未绑定实例方法引用（首参作调用者） | `ClassName::instanceMethod` | `(a, b) -> a.equals(b)` |
| 构造器/数组构造器引用 | `ClassName::new` / `Type[]::new` | `() -> new ArrayList<>()` / `n -> new String[n]` |

```java
// 1. 静态方法引用
Function<String, Integer> toInt = Integer::parseInt;

// 2. 实例方法引用（对象已知）
String str = "hello";
Supplier<String> upper = str::toUpperCase;

// 3. 实例方法引用（对象未知，第一个参数作为方法接收者）
BiPredicate<String, String> equals = String::equals;

// 4. 构造器引用与数组构造器引用
Supplier<List<String>> listFactory = ArrayList::new;
Function<Integer, List<String>> sizedList = ArrayList::new;
IntFunction<String[]> arrayFactory = String[]::new;
String[] arr = List.of("a", "b").toArray(String[]::new);
```

---

## 6.5 接口默认方法与静态方法

```java
public interface Vehicle {
    // 抽象方法
    void start();

    // 默认方法（JDK 8+）：让接口在不破坏已有实现类的前提下平滑演进（如 Collection.stream()）
    default void honk() {
        System.out.println("beep beep!");
    }

    // 静态方法（JDK 8+）：接口专属工厂或工具方法，不被实现类继承
    static Vehicle create() {
        return () -> System.out.println("starting");
    }
}

// 解决多接口默认方法冲突（菱形继承问题）
interface A {
    default void hello() { System.out.println("A"); }
}

interface B {
    default void hello() { System.out.println("B"); }
}

class C implements A, B {
    @Override
    public void hello() {
        A.super.hello();  // 显式选择 A 的实现（规则：类优先于接口，子接口优先于父接口，同级冲突必须显式重写）
    }
}
```

---

## 6.6 Java 9~25 重要新特性概览

### 6.6.1 Java 9

```java
// 模块系统（JPMS / Project Jigsaw）
module com.example.myapp {
    requires java.sql;
    exports com.example.api;
}

// 集合工厂方法（不可变集合，不允许 null 元素）
List<String> list = List.of("a", "b", "c");
Map<String, Integer> map = Map.of("a", 1, "b", 2);
Set<Integer> set = Set.of(1, 2, 3);

// 接口私有方法（供 default / static 方法内部复用逻辑）
public interface MyInterface {
    private void helper() { }
}

// 改进的 try-with-resources（JDK 9+：外部资源变量须为 final 或 effectively final）
InputStream is = new FileInputStream("test.txt");
try (is) {
    // ...
}
```

### 6.6.2 Java 10

```java
// 局部变量类型推断（var，JEP 286）
var list = new ArrayList<String>();  // 推断为 ArrayList<String>
var stream = list.stream();          // 推断为 Stream<String>
var map = Map.of("a", 1);            // 推断为 Map<String, Integer>
// var 仅用于带初始化器的局部变量，不能用于方法参数、返回值、类字段，也不能初始化为 null
```

### 6.6.3 Java 11（LTS）

```java
// String 新增实用方法
" ".isBlank();                // true（仅含空白字符，支持 Unicode 空白）
" hello ".strip();            // "hello"（去除首尾 Unicode 空白，比 trim() 更完善）
"hello\nworld".lines();       // Stream<String>
"hello".repeat(3);            // "hellohellohello"

// Files 新增便捷读写方法
String content = Files.readString(Path.of("test.txt"));
Files.writeString(Path.of("out.txt"), "content");

// 标准化 HttpClient API（java.net.http.HttpClient，支持 HTTP/2 与异步调用）

// var 可以用于 Lambda 形参（便于在参数上添加 @NonNull 等注解）
list.sort((var a, var b) -> a.length() - b.length());
```

### 6.6.4 Java 14

```java
// switch 表达式正式版（JEP 361）
String result = switch (day) {
    case MONDAY, FRIDAY -> "工作日";
    case SATURDAY, SUNDAY -> "周末";
    default -> "其他";
};

// Helpful NullPointerExceptions（JEP 358，精准指出链式调用中哪个变量为 null）
// Record 首次预览（JEP 359，于 JDK 16 JEP 395 正式发布）
```

### 6.6.5 Java 15

```java
// 文本块正式版（Text Blocks，JEP 378）
String json = """
        {
            "name": "Tom",
            "age": 25
        }
        """;

// Sealed Classes（密封类首次预览，JEP 360，于 JDK 17 JEP 409 正式发布）
public sealed class Shape permits Circle, Rectangle, Triangle { }
public final class Circle extends Shape { }
public non-sealed class Rectangle extends Shape { }
public final class Triangle extends Shape { }
```

### 6.6.6 Java 16

```java
// 1. instanceof 模式匹配正式版（JEP 394）：免去手动强转
Object obj = "hello";
if (obj instanceof String s && s.length() > 3) {
    System.out.println(s.toUpperCase());
}

// 2. Record 正式版（JEP 395）：不可变数据载体
public record Point(int x, int y) {
    // 紧凑构造器（Compact Constructor）：用于校验，禁止显式给 this.x / this.y 赋值
    public Point {
        if (x < 0 || y < 0) throw new IllegalArgumentException("坐标不能为负");
    }
}
Point p = new Point(1, 2);
int x = p.x();  // 自动生成访问器 x()、y() 及 equals/hashCode/toString

// 3. Stream.toList() 便捷终止操作（返回不可变 List，允许包含 null 元素）
List<String> upperList = List.of("a", "b").stream()
    .map(String::toUpperCase)
    .toList();
```

### 6.6.7 Java 17（LTS）

```java
// 1. Sealed Classes 正式版（JEP 409）：精确限制允许继承/实现的子类集合
public sealed interface Payment permits Alipay, WechatPay { }
public final class Alipay implements Payment { }
public final class WechatPay implements Payment { }

// 2. Context-Specific Deserialization Filters（JEP 415）：按上下文动态配置反序列化过滤器
// 3. Foreign Function & Memory API（JEP 412）：在 JDK 17 中处于第一轮孵化（Incubator），
//    经多轮孵化与预览后于 JDK 22（JEP 454）正式发布
```

### 6.6.8 Java 21（LTS）

```java
// 1. Virtual Threads 虚拟线程正式版（JEP 444）
Thread.startVirtualThread(() -> {
    System.out.println("I'm a virtual thread!");
});

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> System.out.println("task in virtual thread"));
}

// 2. Pattern Matching for switch 正式版（JEP 441）
String result = switch (obj) {
    case Integer i when i > 0 -> "positive int: " + i;
    case Integer i            -> "int: " + i;
    case String s             -> "str: " + s;
    case null                 -> "null";
    default                   -> "other";
};

// 3. Record Patterns 记录模式正式版（JEP 440）
static void printSum(Object obj) {
    if (obj instanceof Point(int x, int y)) {
        System.out.println(x + y);
    }
}

// 4. Sequenced Collections 有序集合正式版（JEP 431）
SequencedCollection<String> seqList = new ArrayList<>();
seqList.addFirst("a");
seqList.addLast("b");
seqList.getFirst();  // "a"
seqList.getLast();   // "b"
seqList.reversed();  // 反转视图
```

### 6.6.9 Java 22~25（LTS）重要演进

**1. Java 22：**
- **Foreign Function & Memory (FFM) API 正式版（JEP 454）**：用纯 Java 安全高效地调用本地 C/C++ 库函数及操作堆外内存（`Arena`、`MemorySegment`、`Linker`），全面替代繁琐易错的 JNI。
- **未命名变量与模式 `_` 正式版（JEP 456）**：使用 `_` 显式忽略不会用到的变量或模式组件，提升代码清晰度：

```java
try {
    int num = Integer.parseInt("abc");
} catch (NumberFormatException _) {
    System.out.println("格式无效");
}

map.forEach((_, v) -> System.out.println(v));
if (obj instanceof Point(int x, _)) {
    System.out.println("仅关心 x = " + x);
}
```

**2. Java 24：**
- **Stream Gatherers 正式版（JEP 485）**：提供 `Stream.gather(Gatherer)`，首次允许开发者优雅地自定义中间操作，并内置固定窗口、滑动窗口、前缀折叠等常用 Gatherer：

```java
// 按固定大小 3 分窗：[[1, 2, 3], [4, 5, 6], [7]]
List<List<Integer>> windows = Stream.of(1, 2, 3, 4, 5, 6, 7)
    .gather(Gatherers.windowFixed(3))
    .toList();
```

- **Synchronize Virtual Threads without Pinning（JEP 491）**：**彻底解决虚拟线程在 `synchronized` 同步块内阻塞时钉住（Pinning）底层载体平台线程的问题**。虚拟线程在 `synchronized` 内部挂起时可直接卸载（unmount）并释放载体线程，传统依赖 `synchronized` 的生态库（如旧版 JDBC 驱动、日志框架）无需改写为 `ReentrantLock` 即可无缝释放虚拟线程高并发潜力。

**3. Java 25（LTS）：**
- **Scoped Values 正式版（JEP 506）**：面向虚拟线程设计的不可变作用域上下文共享机制，生命周期有明确边界、零内存泄漏风险、子任务共享零拷贝，用于替代传统的 `ThreadLocal`：

```java
private static final ScopedValue<String> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, "alice").run(() -> {
    System.out.println("当前用户: " + CURRENT_USER.get());
});
```

- **Compact Source Files and Instance Main Methods 正式版（JEP 512）**：简化脚本与教学程序编写，允许省略显式类声明，直接编写 `void main()` 实例主方法。
- **Flexible Constructor Bodies 正式版（JEP 513）**：放宽构造器首行限制，允许在调用 `super(...)` 或 `this(...)` 之前执行参数校验与局部变量预处理（但此前不可引用未初始化的 `this`）。
- **Compact Object Headers 正式版（JEP 519）**：将 64 位 HotSpot JVM 的对象头从 12~16 字节压缩至 **8 字节**（通过 `-XX:+UseCompactObjectHeaders` 启用），显著降低堆内存占用并提升 CPU 缓存命中率。

---

## 面试精选

### 1. Lambda 表达式的本质是什么？和匿名内部类有什么区别？

Lambda 并非单纯的匿名内部类语法糖：
1. **底层实现不同**：匿名内部类在编译期会生成独立的 `Outer$1.class` 文件；Lambda 通过 `invokedynamic` 字节码指令，在运行时由 `LambdaMetafactory` 动态生成并链接函数式接口实现（无捕获状态的 Lambda 还可复用单例，减少内存开销）。
2. **`this` 指向不同**：匿名内部类中的 `this` 指向该匿名内部类实例自身；Lambda 中的 `this` 指向**外围宿主类实例**（词法作用域）。
3. **适用范围不同**：匿名内部类可继承抽象类/具体类或实现含多个抽象方法的接口；Lambda 只能用于只有一个抽象方法的**函数式接口**。

### 2. Stream 的中间操作和终止操作的区别？

中间操作（`filter`、`map`、`sorted`、`gather`）返回新 Stream，延迟执行，支持链式调用。终止操作（`collect`、`toList`、`forEach`、`reduce`）触发实际计算，遍历数据源产生结果。一个 Stream 只能被消费一次，多次终止操作会抛 `IllegalStateException`。

### 3. 什么是函数式接口？有哪些常见的？

只有一个抽象方法的接口（可以有多个默认方法、静态方法和 `Object` 公有方法声明），用 `@FunctionalInterface` 注解标注。常见的有：`Function`（转换）、`Predicate`（判断）、`Consumer`（消费）、`Supplier`（生产）、`BiFunction`（双参转换）、`UnaryOperator`（一元操作）。

### 4. Optional 的正确用法？和 null 的区别？

`Optional` 是容器对象，用于让“可能为空”的语义在 API 签名上显式化。正确用法：作为方法返回值（替代返回 `null`）、用 `map`/`flatMap` 链式处理、用 `orElse`/`orElseGet`/`orElseThrow` 处理空值。不要用 `Optional` 作为类字段、方法参数或集合元素。

### 5. Java 8 的 Stream 和集合有什么区别？

集合是数据容器，存储数据，可以多次遍历；Stream 是对数据源的计算视图，不存储数据，只能消费一次。集合通常立即执行操作；Stream 支持延迟执行（惰性求值），中间操作不会立即计算。Stream 支持并行处理（`parallelStream`），底层默认使用 `ForkJoinPool.commonPool()`。

### 6. Record 是什么？有什么限制？

Record 是 Java 16 正式引入（JEP 395）的不可变数据载体类。语法 `record Point(int x, int y) {}`，自动生成规范构造器、访问器（`x()`、`y()`）、`equals`、`hashCode`、`toString`。限制与构造器规则如下：
1. 隐式 `final`，不能被继承，也不能 `extends` 其他类（隐式继承 `java.lang.Record`），但可以实现接口；
2. 不能声明额外的实例字段（只能声明 `static` 字段）；
3. **构造器限制**：在**紧凑构造器（Compact Constructor）中禁止显式给组件字段赋值**（编译器会在构造器末尾自动赋值）；在**规范构造器（Canonical Constructor）中可以且必须为所有组件字段赋值**；定义**非规范构造器（重载构造器）时，首行必须通过 `this(...)` 委托调用其他构造器**。

### 7. Virtual Threads 是什么？和传统线程有什么区别？

虚拟线程（Java 21 正式，JEP 444）是 JVM 管理的轻量级线程，采用 M:N 调度模型，不一对一绑定操作系统线程。创建与上下文切换成本极低（按需在堆上弹性分配栈帧，而非平台线程固定的 ~1MB 栈空间），可轻松并发运行百万级任务。虚拟线程在遇到阻塞 I/O 时会自动挂起并释放底层载体平台线程，非常适合高并发 I/O 密集型场景；而在 **JDK 24（JEP 491）** 之后，虚拟线程在 `synchronized` 块内阻塞引发的 pinning 问题也已彻底解决。通过 `Thread.startVirtualThread()` 或 `Executors.newVirtualThreadPerTaskExecutor()` 创建。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第五章：IO与NIO' %} ｜ ➡️ 下一篇：{% post_link '第七章：面向对象深入设计' %}
