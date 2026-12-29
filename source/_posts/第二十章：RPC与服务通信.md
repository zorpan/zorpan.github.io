---
title: RPC 原理与 Dubbo、gRPC 实战
date: 2026-06-18 16:00:00
tags:
  - RPC
  - Dubbo
  - gRPC
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 20.1 RPC 原理与手写简易 RPC 框架

RPC（Remote Procedure Call，远程过程调用）的核心目标是**屏蔽底层网络通信、编解码、序列化与服务寻址细节**，让开发者像调用本地 Java 接口方法一样调用远端机器上的服务。

### 20.1.1 RPC 完整调用链路

```text
[调用方 Consumer]                                          [提供方 Provider]
业务代码调用 userService.getUser(1L)
   │
   ▼
1. 客户端动态代理（Stub / Proxy）拦截方法调用
   │ 封装 RpcRequest（接口名、方法名、参数类型、参数值）
   ▼
2. 服务发现与负载均衡（从本地缓存选取目标实例 IP:Port）
   │
   ▼
3. 序列化（Java 对象 → 二进制字节流，如 Protobuf/Fastjson2）
   │
   ▼
4. 协议编码（拼接固定协议头 + 数据长度，解决 TCP 粘包/拆包）
   │
   └───────────────────── TCP / HTTP/2 网络传输 ────────────────────▶ 5. 协议解码（按长度帧切分完整报文）
                                                                         │
                                                                         ▼
                                                                      6. 反序列化（还原 RpcRequest）
                                                                         │
                                                                         ▼
                                                                      7. 服务端调度（Skeleton）
                                                                         从本地服务表查找实现类并反射/字节码调用
                                                                         │
8. 解码 & 反序列化 RpcResponse ◀─────── 网络回传响应帧 ───────────────────┘ 封装返回值或异常 RpcResponse
   │
   ▼
业务代码拿到返回值（或抛出远端异常）
```

### 20.1.2 为什么需要自定义协议头？（TCP 粘包与拆包）

TCP 是**面向字节流的传输协议**，不感知上层“一条消息”的边界。连续发送两次 RPC 请求，接收方可能一次读到两条粘在一起的数据（**粘包**），也可能只读到半条数据（**拆包**）。

主流 RPC 框架通过在消息体前加**定长协议头 + Body 长度字段（Length-Field-Based Framing）**划定报文边界：

```text
+------------+----------+-------+---------+--------------+------------+--------------------+
| Magic (4B) | Ver (1B) | Codec | MsgType | RequestId(8B)| Length(4B) |   Payload (N B)    |
+------------+----------+-------+---------+--------------+------------+--------------------+
  魔数校验      版本号     序列化   请求/响应/   异步多路复用    Body 字节数   序列化后的真实业务数据
  防非法报文              算法ID   心跳标识     请求响应配对    防粘包拆包
```

### 20.1.3 手写简易 RPC 框架（核心原理骨架）

下面用纯标准 JDK 编写一个**零第三方依赖、可直接编译运行**的精简 RPC 框架骨架，覆盖动态代理（正确过滤 `Object` 方法）、自定义长度帧编解码（解决粘包拆包）、服务端服务注册与反射调度、以及安全的网络资源关闭。

> **进阶阅读提示**：本文代码重在剥离框架外壳、看透 RPC 本质；关于基于 **Netty 长连接多路复用 + 注册中心 + 负载均衡 + 自定义 SPI** 的生产级进阶实现，详见本系列 **第 30.2 节（手写简易版 RPC 框架）**。

#### 1. 传输模型与自定义协议编解码

```java
import java.io.*;

// 统一请求对象
public class RpcRequest implements Serializable {
    private static final long serialVersionUID = 1L;
    private String interfaceName;
    private String methodName;
    private Class<?>[] parameterTypes;
    private Object[] arguments;

    public RpcRequest(String interfaceName, String methodName,
                      Class<?>[] parameterTypes, Object[] arguments) {
        this.interfaceName = interfaceName;
        this.methodName = methodName;
        this.parameterTypes = parameterTypes;
        this.arguments = arguments;
    }

    public String getInterfaceName() { return interfaceName; }
    public String getMethodName() { return methodName; }
    public Class<?>[] getParameterTypes() { return parameterTypes; }
    public Object[] getArguments() { return arguments; }
}

// 统一响应对象
public class RpcResponse implements Serializable {
    private static final long serialVersionUID = 1L;
    private Object data;
    private String errorMessage;

    public static RpcResponse ok(Object data) {
        RpcResponse r = new RpcResponse();
        r.data = data;
        return r;
    }

    public static RpcResponse fail(String errorMessage) {
        RpcResponse r = new RpcResponse();
        r.errorMessage = errorMessage;
        return r;
    }

    public Object getData() { return data; }
    public String getErrorMessage() { return errorMessage; }
    public boolean isSuccess() { return errorMessage == null; }
}

/**
 * 简易长度前缀帧编解码器：Magic(4B) + Length(4B) + Body(N B)
 * 彻底消除 TCP 粘包/拆包边界问题；生产环境会替换掉 JDK 序列化为 Protobuf/Fastjson2
 */
public final class RpcFrameCodec {
    private static final int MAGIC = 0xCAFEBABE;
    private static final int MAX_FRAME_SIZE = 10 * 1024 * 1024; // 防恶意超大包 OOM

    private RpcFrameCodec() {}

    public static void writeFrame(DataOutputStream out, Object payload) throws IOException {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
            oos.writeObject(payload);
        }
        byte[] bytes = baos.toByteArray();
        out.writeInt(MAGIC);
        out.writeInt(bytes.length);
        out.write(bytes);
        out.flush();
    }

    public static Object readFrame(DataInputStream in) throws IOException, ClassNotFoundException {
        int magic = in.readInt();
        if (magic != MAGIC) {
            throw new IOException("非法协议魔数: 0x" + Integer.toHexString(magic));
        }
        int length = in.readInt();
        if (length <= 0 || length > MAX_FRAME_SIZE) {
            throw new IOException("非法报文长度: " + length);
        }
        byte[] body = new byte[length];
        in.readFully(body); // 阻塞读满精确 length 字节，彻底解决半包/拆包
        try (ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(body))) {
            return ois.readObject();
        }
    }
}
```

#### 2. 客户端动态代理（过滤 Object 方法 + 安全关闭连接）

```java
import java.io.*;
import java.lang.reflect.Proxy;
import java.net.InetSocketAddress;
import java.net.Socket;

public final class RpcProxy {
    private RpcProxy() {}

    @SuppressWarnings("unchecked")
    public static <T> T create(Class<T> serviceInterface, String host, int port, int timeoutMs) {
        return (T) Proxy.newProxyInstance(
                serviceInterface.getClassLoader(),
                new Class<?>[]{serviceInterface},
                (proxy, method, args) -> {
                    // 关键细节：拦截 Object 原生方法（toString / hashCode / equals）本地处理，
                    // 严禁把调试日志或集合操作误发成远程 RPC 调用！
                    if (method.getDeclaringClass() == Object.class) {
                        return switch (method.getName()) {
                            case "toString" -> "RpcProxy[" + serviceInterface.getName() + "]";
                            case "hashCode" -> System.identityHashCode(proxy);
                            case "equals" -> proxy == args[0];
                            default -> method.invoke(proxy, args);
                        };
                    }

                    RpcRequest request = new RpcRequest(
                            serviceInterface.getName(),
                            method.getName(),
                            method.getParameterTypes(),
                            args
                    );

                    // 使用 try-with-resources 确保 Socket 与流在正常或异常路径均安全关闭
                    try (Socket socket = new Socket()) {
                        socket.connect(new InetSocketAddress(host, port), timeoutMs);
                        socket.setSoTimeout(timeoutMs);

                        DataOutputStream out = new DataOutputStream(new BufferedOutputStream(socket.getOutputStream()));
                        DataInputStream in = new DataInputStream(new BufferedInputStream(socket.getInputStream()));

                        RpcFrameCodec.writeFrame(out, request);
                        RpcResponse response = (RpcResponse) RpcFrameCodec.readFrame(in);
                        if (!response.isSuccess()) {
                            throw new RuntimeException("远端服务执行失败: " + response.getErrorMessage());
                        }
                        return response.getData();
                    }
                }
        );
    }
}
```

#### 3. 服务端注册中心与反射执行器

```java
import java.io.*;
import java.lang.reflect.Method;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.Map;
import java.util.concurrent.*;

public class MiniRpcServer {
    private final Map<String, Object> serviceRegistry = new ConcurrentHashMap<>();
    private final ExecutorService workerPool = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors() * 2);

    public <T> void register(Class<T> interfaceType, T implementation) {
        serviceRegistry.put(interfaceType.getName(), implementation);
    }

    public void start(int port) throws IOException {
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            while (!Thread.currentThread().isInterrupted()) {
                Socket client = serverSocket.accept();
                workerPool.execute(() -> handleConnection(client));
            }
        } finally {
            workerPool.shutdown();
        }
    }

    private void handleConnection(Socket socket) {
        try (socket;
             DataInputStream in = new DataInputStream(new BufferedInputStream(socket.getInputStream()));
             DataOutputStream out = new DataOutputStream(new BufferedOutputStream(socket.getOutputStream()))) {
            RpcRequest req = (RpcRequest) RpcFrameCodec.readFrame(in);
            RpcResponse resp = invokeLocal(req);
            RpcFrameCodec.writeFrame(out, resp);
        } catch (Exception e) {
            // 生产环境应使用 SLF4J 记录异常日志
            System.err.println("RPC 请求处理异常: " + e.getMessage());
        }
    }

    private RpcResponse invokeLocal(RpcRequest req) {
        try {
            Object target = serviceRegistry.get(req.getInterfaceName());
            if (target == null) {
                return RpcResponse.fail("未找到服务实现: " + req.getInterfaceName());
            }
            Method method = target.getClass().getMethod(req.getMethodName(), req.getParameterTypes());
            Object result = method.invoke(target, req.getArguments());
            return RpcResponse.ok(result);
        } catch (Exception e) {
            Throwable cause = e.getCause() != null ? e.getCause() : e;
            return RpcResponse.fail(cause.getClass().getSimpleName() + ": " + cause.getMessage());
        }
    }
}
```

---

## 20.2 Dubbo 核心架构与使用

Apache Dubbo 是国内 Java 生态使用最广泛的开源高性能 RPC 与微服务治理框架，当前主流版本为 **Dubbo 3.x**。

### 20.2.1 正确的 Dubbo 核心架构图

> **常见绘图误区纠正**：注册中心（Registry）**只负责元数据注册与推送，绝不转发实际业务 RPC 流量**！消费方拿到地址列表后直接与提供方建立长连接点对点直连调用；即使注册中心短暂宕机，Consumer 依然可以靠本地缓存继续调用已发现的 Provider。

```text
                        ┌────────────────────────────────────┐
                        │     Registry 注册中心              │
                        │    (Nacos / ZooKeeper)             │
                        └──────▲──────────────────────┬──────┘
                               │ 1. register          │ 3. notify
                               │   (注册实例地址)      │   (动态推送变更)
                               │                      │
                               │ 2. subscribe         │
                               │   (订阅目标服务)      │
                    ┌──────────┴──────────┐    ┌──────▼──────────────┐
                    │      Provider       │◀───│      Consumer       │
                    │     (服务提供方)     │ 4. │     (服务消费方)     │
                    └──────────┬──────────┘invoke└─────────┬─────────┘
                               │        (点对点直连调用)     │
                               │ 5. 异步上报指标/调用统计    │
                               ▼                           ▼
                        ┌────────────────────────────────────┐
                        │   Monitor / Prometheus Metrics     │
                        └────────────────────────────────────┘
```

### 20.2.2 Dubbo 3 核心演进（2026 主流特性）

1. **应用级服务发现（Application-Level Service Discovery）**：
   - Dubbo 2.x 采用**接口级注册**（1 个应用有 50 个接口、部署 100 台机器，就会在注册中心写入 5000 条 URL 记录），大规模集群极易撑爆 ZooKeeper/Nacos 内存，且无法与 Kubernetes Service / Spring Cloud 互通。
   - **Dubbo 3 默认转向应用级注册**：只按应用实例粒度注册（100 台机器仅 100 条实例记录），接口元数据通过元数据中心或直连拉取，**注册中心内存占用直降 90%**，原生融入云原生生态。
2. **Triple 协议（新一代推荐协议）**：
   - 传统私有二进制 `dubbo` 协议难以穿透防火墙与 API 网关，且跨语言成本高。
   - Dubbo 3 主推 **Triple 协议（`tri`）**：**基于 HTTP/2 构建、原生 100% 兼容 gRPC 协议**，同时支持 Unary 一元调用与 Streaming 流式通信，既支持 Protobuf 跨语言，也支持直接写 Java 接口平滑迁移！
3. **默认序列化演进：Fastjson2**：
   - 从 **Dubbo 3.2+** 开始，默认序列化协议已从传统的 Hessian2 切换为性能更强、安全性更完善的 **Fastjson2**（并继续兼容 Hessian2、Protobuf、Kryo 等按需切换）。
4. **增强型 SPI 扩展机制**：
   - 相比 JDK 原生 `ServiceLoader`（一次性实例化全部实现、不支持按需加载与依赖注入），Dubbo SPI 通过 `@SPI("defaultKey")` 支持**按 Key 懒加载**、**`@Adaptive` 自适应代理**（运行时根据 URL 参数动态选协议或负载均衡）、**自动 setter 注入（IoC）**及 **Wrapper 包装类（AOP）**，几乎所有核心组件（协议、负载均衡、序列化、集群容错、Filter）均可热插拔替换。

### 20.2.3 负载均衡与集群容错策略

- **负载均衡（LoadBalance）**：
  - `Random`（加权随机，**默认**）
  - `RoundRobin`（平滑加权轮询）
  - `LeastActive`（最少活跃调用数，慢机器自动少分流量）
  - `ShortestResponse`（最短响应时间加权随机）
  - `ConsistentHash`（一致性哈希，相同参数路由到同一节点，适合有本地缓存的服务）
- **集群容错（Cluster）**：
  - `Failover`（失败自动重试其他节点，**默认 `retries=2` 即最多调 3 次**——**非幂等写接口如扣款/下单务必设为 `retries=0`！**）
  - `Failfast`（快速失败，仅调用一次，写操作推荐）
  - `Failsafe`（失败安全，吞掉异常打日志，适合审计日志/埋点）
  - `Failback`（失败自动恢复，后台定时重试）
  - `Forking`（并行调用多个节点，只要一个成功即返回，牺牲资源换低延迟）
  - `Broadcast`（广播调用全部节点，用于刷新集群本地缓存）

### 20.2.4 Dubbo 3 实战配置与服务拆分代码

```yaml
# application.yml（以 Provider 为例）
spring:
  application:
    name: user-provider

dubbo:
  application:
    name: ${spring.application.name}
    register-mode: instance               # Dubbo 3 推荐：应用级服务发现（instance）
  registry:
    address: nacos://127.0.0.1:8848?namespace=dev-env-id
  protocol:
    name: tri                             # 使用新一代 Triple 协议（基于 HTTP/2，兼容 gRPC）
    port: 50051
    serialization: fastjson2              # Dubbo 3.2+ 默认序列化
  provider:
    timeout: 3000
    retries: 0                            # 全局保守设为 0，仅在幂等读接口显式开启重试
```

**服务提供者（Provider）：**

```java
// 位于 user-provider 工程
@DubboService(version = "1.0.0", timeout = 3000)
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;

    public UserServiceImpl(UserMapper userMapper) {
        this.userMapper = userMapper;
    }

    @Override
    public UserDTO getUser(Long id) {
        return userMapper.selectById(id);
    }
}
```

**服务消费者（Consumer）：**

```java
// 位于 order-consumer 工程
@Service
public class OrderFacadeService {

    // 读接口幂等，可开启 retries = 2；写接口务必配置 cluster = "failfast", retries = 0
    @DubboReference(
        version = "1.0.0",
        loadbalance = "shortestresponse",
        timeout = 2000,
        retries = 2,
        check = false    // 启动时不强校验提供方在线，防止循环依赖导致启动卡死
    )
    private UserService userService;

    public UserDTO loadBuyerInfo(Long userId) {
        return userService.getUser(userId);
    }
}
```

---

## 20.3 gRPC 与 Protobuf

gRPC 是 Google 开源的高性能、跨语言 RPC 框架，底层依托 **`HTTP/2`** 传输协议与 **Protocol Buffers（Protobuf）** 接口定义语言（IDL）及二进制序列化，是云原生时代（Kubernetes、Go/Java/Python/C++ 混合架构）的通信首选。

### 20.3.1 完整可编译的 Protobuf 定义（`user.proto`）

```protobuf
syntax = "proto3";

package com.example.user.v1;

// 生成独立的 Java 类文件，避免所有消息挤在一个大外部类里
option java_multiple_files = true;
option java_package = "com.example.user.grpc.v1";
option java_outer_classname = "UserServiceProto";

service UserService {
  // 1. Unary（一元调用）：一请求一响应，类似普通方法调用
  rpc GetUser (GetUserRequest) returns (UserResponse);

  // 2. Server Streaming（服务端流）：单次请求，服务端持续推送多条结果（如分页流式导出、行情订阅）
  rpc ListUsers (ListUsersRequest) returns (stream UserResponse);
}

message GetUserRequest {
  int64 id = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  string department = 2;
}

message UserResponse {
  int64 id = 1;
  string name = 2;
  int32 age = 3;
}
```

### 20.3.2 gRPC 四种通信模式与高效原因

| 通信模式 | 定义形式 | 典型场景 |
|---------|---------|---------|
| **Unary（一元 RPC）** | `rpc A(Req) returns (Resp)` | 90% 常规微服务接口查询与下单 |
| **Server Streaming（服务端流）** | `rpc B(Req) returns (stream Resp)` | 大数据集流式导出、实时股价推送、大模型 Token 流式输出 |
| **Client Streaming（客户端流）** | `rpc C(stream Req) returns (Resp)` | 客户端分片上传大文件、IoT 设备持续上报传感器指标后汇总 |
| **Bidirectional Streaming（双向流）** | `rpc D(stream Req) returns (stream Resp)` | 实时聊天室、在线协同编辑、双向实时风控交互 |

**为什么 gRPC 比传统 HTTP/1.1 + JSON 快得多？**
1. **HTTP/2 多路复用**：单个 TCP 连接上并发交错传输多个逻辑流（Stream），彻底消除 HTTP/1.1 队头阻塞与频繁建连开销；配合 **HPACK 头部压缩**大幅减少元数据体积。
2. **Protobuf 紧凑二进制编码**：基于 **Tag-Length-Value（TLV）** 编码，传输中**不携带字段名字符串**，只传输字段编号（如 `1`、`2`）与类型，并对整数采用 **Varint 变长编码**（小整数只占 1 字节，负数结合 ZigZag 编码），序列化体积极小（通常仅为 JSON 的 1/3 ~ 1/5）且解析极快。

### 20.3.3 Java 端 gRPC 服务端与客户端实现

通过 `protobuf-maven-plugin` 编译上述 `user.proto` 后，会自动生成 `UserServiceGrpc` 与消息类。

**服务端实现（继承 `*ImplBase`）：**

```java
import com.example.user.grpc.v1.*;
import io.grpc.Server;
import io.grpc.ServerBuilder;
import io.grpc.stub.StreamObserver;
import java.io.IOException;
import java.util.List;

public class UserGrpcServiceImpl extends UserServiceGrpc.UserServiceImplBase {

    @Override
    public void getUser(GetUserRequest request, StreamObserver<UserResponse> responseObserver) {
        UserResponse response = UserResponse.newBuilder()
                .setId(request.getId())
                .setName("Alice")
                .setAge(28)
                .build();
        responseObserver.onNext(response);
        responseObserver.onCompleted(); // 必须显式标记流结束，否则客户端会一直挂起直至超时
    }

    @Override
    public void listUsers(ListUsersRequest request, StreamObserver<UserResponse> responseObserver) {
        List<UserResponse> users = List.of(
                UserResponse.newBuilder().setId(1L).setName("Alice").setAge(28).build(),
                UserResponse.newBuilder().setId(2L).setName("Bob").setAge(31).build()
        );
        // 服务端流式逐条推送
        users.forEach(responseObserver::onNext);
        responseObserver.onCompleted();
    }

    public static void main(String[] args) throws IOException, InterruptedException {
        Server server = ServerBuilder.forPort(9090)
                .addService(new UserGrpcServiceImpl())
                .build()
                .start();
        Runtime.getRuntime().addShutdownHook(new Thread(server::shutdown));
        server.awaitTermination();
    }
}
```

**客户端调用（`ManagedChannel` + `BlockingStub`）：**

```java
import com.example.user.grpc.v1.*;
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;
import java.util.Iterator;
import java.util.concurrent.TimeUnit;

public class UserGrpcClient {
    public static void main(String[] args) throws InterruptedException {
        // 生产环境应复用单例 ManagedChannel（线程安全，底层复用 HTTP/2 长连接），并启用 TLS
        ManagedChannel channel = ManagedChannelBuilder.forAddress("127.0.0.1", 9090)
                .usePlaintext() // 仅本地测试用明文；线上请配置 TLS/mTLS
                .build();
        try {
            UserServiceGrpc.UserServiceBlockingStub stub = UserServiceGrpc.newBlockingStub(channel)
                    .withDeadlineAfter(3, TimeUnit.SECONDS); // 生产必配超时 Deadline！

            // 1. 一元调用
            UserResponse user = stub.getUser(GetUserRequest.newBuilder().setId(1L).build());
            System.out.println("Unary 响应: " + user.getName());

            // 2. 服务端流式接收
            Iterator<UserResponse> stream = stub.listUsers(
                    ListUsersRequest.newBuilder().setPageSize(20).setDepartment("R&D").build());
            while (stream.hasNext()) {
                UserResponse item = stream.next();
                System.out.println("Stream 项: id=" + item.getId() + ", name=" + item.getName());
            }
        } finally {
            channel.shutdown().awaitTermination(5, TimeUnit.SECONDS);
        }
    }
}
```

---

## 20.4 序列化对比（JSON、Hessian、Protobuf、Kryo）

序列化是 RPC 性能的头号 CPU 热点之一。选型必须在**性能、字节体积、跨语言能力、类结构向前/向后兼容性以及反序列化安全性**之间做综合权衡。

### 20.4.1 主流序列化协议全方位对比

| 序列化框架 | 编解码速度 | 报文体积 | 可读性 | 跨语言支持 | 前后向兼容性 | 典型定位 |
|-----------|-----------|---------|-------|-----------|------------|---------|
| **JSON（Jackson / Fastjson2）** | 中（Fastjson2 较快，JSONB 极快） | 较大（文本带字段名） | **极佳** | **原生全语言** | 好（忽略未知字段） | 对外开放 REST API、Dubbo 3.2+ 默认（Fastjson2） |
| **Protobuf** | **极快** | **极小** | 差（二进制） | **官方全语言（IDL 生成）** | **极佳**（按字段编号兼容） | gRPC / Triple 跨语言微服务、高性能内网通信首选 |
| **Hessian2** | 较快 | 中等 | 差（二进制） | **支持多语言（以 Java 生态为主，含 Go/Python/C++ 等社区实现）** | 较好（依赖字段名匹配） | Dubbo 2.x 历史默认协议，兼容老系统 |
| **Kryo** | **极快** | **极小** | 差（二进制） | 仅 Java（强绑定 JVM） | **较弱**（需特配兼容序列化器） | 极速内部缓存、Spark/Flink 计算节点间传输 |
| **Apache Fury（Fory）** | **顶尖（JIT 代码生成+零拷贝）** | **极小** | 差（二进制） | **支持多语言**（Java/Python/Go/C++/Rust） | 支持（Schema 兼容模式） | 新一代高性能 Java 对象图/跨语言序列化方案 |

### 20.4.2 工程踩坑客观评估与选型指南

- **警惕 Kryo 的三大生产陷阱**：
  1. **非线程安全**：`Kryo` 实例绝对不能在多线程间直接共享，必须配合 **`ThreadLocal<Kryo>` 或官方 `Pool<Kryo>`** 对象池使用；
  2. **类演化兼容性弱**：默认 `FieldSerializer` 按字段名排序紧密写入，只要模型类增删或改名字段，旧数据立刻反序列化错乱！若要持久化或滚动发版，必须切换为 `TaggedFieldSerializer` 或 `CompatibleFieldSerializer`（会损失部分性能与体积优势）；
  3. **反序列化安全风险**：默认允许反序列化任意类路径上的类，存在 RCE 攻击面，必须开启类白名单注册 `kryo.setRegistrationRequired(true)`，切勿用于不可信外部输入。
- **Fastjson2 与 Apache Fury 的演进价值**：
  - **Fastjson2**：针对 JSON 文本与二进制格式 **JSONB** 深度利用 JDK SIMD/向量化优化，默认关闭不安全的 `AutoType`，成为 Dubbo 3.2+ 默认序列化；
  - **Apache Fury（现已更名 Apache Fory）**：通过运行时动态 JIT 代码生成大幅降低反射开销，且原生支持共享引用/循环引用及安全类校验，在纯 Java 高吞吐传输与跨语言二进制场景表现突出。
- **最终选型口诀**：
  - **对外开放 API / 前端交互**：无脑选 **JSON**（Jackson / Fastjson2）；
  - **跨语言内部高并发 RPC**：首选 **Protobuf**（搭配 gRPC 或 Dubbo 3 Triple）；
  - **纯 Java Dubbo 3 微服务**：直接使用默认 **Fastjson2**（或 Protobuf）；
  - **大数据计算 / 极致内部缓存压缩**：评估 **Apache Fury** 或做好池化与白名单隔离的 **Kryo**。

---

## 面试精选

### 1. RPC 和 HTTP（REST）有什么本质区别？

- **定位不同**：RPC 是一种**远程调用范式/架构理念**（让远程调用像本地方法一样透明），它并不绑定某一种传输协议，底层既可以用私有 TCP（Dubbo 2），也可以直接跑在 **HTTP/2** 上（gRPC、Dubbo 3 Triple）；而 HTTP 是一种**应用层传输协议**。
- **工程差异**：传统 RESTful HTTP/1.1 + JSON 强调资源语义与通用跨端可读性，适合对外暴露 API；RPC 框架（Dubbo/gRPC）则聚焦内网服务间高频调用，普遍采用二进制紧凑序列化、长连接多路复用，并内置服务发现、负载均衡、熔断容错等全套治理能力，吞吐更高、延迟更低。

### 2. RPC 底层为什么会出现 TCP 粘包和拆包？如何解决？

TCP 是面向字节流的无边界传输协议，操作系统缓冲区会按 MSS/拥塞窗口合并小包或拆分大包，导致接收方一次 `read` 可能读到半条或多条请求。主流 RPC 框架统一采用**自定义定长协议头 + 长度字段（`Magic + Version + Codec + RequestId + Length + Payload`）**方案（在 Netty 中对应 `LengthFieldBasedFrameDecoder`），先按固定头解析出 `Length`，再精确读取 `Length` 字节的完整报文。

### 3. 手写 RPC 动态代理时为什么要特殊处理 `Object` 类方法？

Java 中所有接口的代理对象都隐式继承自 `Object`，当打印日志（`toString()`）、放进 `HashMap`（`hashCode()`/`equals()`）或 IDE 调试器查看代理变量时，都会触发 `InvocationHandler.invoke`。如果不判断 `method.getDeclaringClass() == Object.class` 并在本地直接返回，这些本地元操作就会被错误封装为远程网络 RPC 请求发给服务端，引发莫名其妙的超时或异常。

### 4. Dubbo 3 相比 Dubbo 2 有哪些核心升级？注册中心挂了还能调用吗？

- **核心升级**：① **应用级服务发现**取代接口级注册，注册中心存储压力下降约 90%，原生对接 K8s 与 Spring Cloud；② 推出基于 HTTP/2 且原生兼容 gRPC 的 **Triple 协议**，穿透网关友好且支持流式调用；③ Dubbo 3.2+ 默认序列化升级为 **Fastjson2**。
- **注册中心宕机容灾**：**可以继续调用！** 注册中心只参与地址发布与订阅，不位于 Consumer → Provider 的直连数据链路上；Consumer 在内存与本地磁盘都会缓存已拉取的提供方地址列表，注册中心短时不可用时已有调用不受影响（仅无法感知新上线或新下线的实例）。

### 5. gRPC 为什么高性能？Proto 文件为什么能做到向前/向后兼容？

- **高性能**：传输层基于 **HTTP/2**（单连接多路复用 + HPACK 头部压缩），序列化层基于 **Protobuf**（TLV 二进制 + Varint 变长整型编码，无冗余字段名文本）。
- **兼容性**：Protobuf 编解码依靠的是**字段编号（Tag Number）**而非字段名。新增字段时旧端直接跳过未知编号；删除废弃字段时用 `reserved` 保留编号不再复用，即可保证微服务灰度滚动发布期间新旧版本无痛互通。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十九章：消息中间件' %} ｜ ➡️ 下一篇：{% post_link '第二十一章：分布式系统核心' %}
