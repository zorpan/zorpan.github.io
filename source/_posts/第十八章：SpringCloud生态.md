---
title: Spring Cloud 微服务治理全解析
date: 2026-06-18 12:00:00
tags:
  - Spring Cloud
  - Nacos
  - Sentinel
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

> **版本基线说明**：本文代码与配置以当前主流生产栈 **Spring Boot 3.2+ / Spring Cloud 2023.x+ / Spring Cloud Alibaba 2023.x+ / Nacos 2.x / Seata 2.x** 为准，同时对历史淘汰组件（Eureka 2.x、Ribbon、Hystrix、Zuul 1.x、Spring Cloud Sleuth）的演进路径作清晰标注。

## 18.1 服务注册与发现（Nacos / Eureka / Consul）

### 18.1.1 Nacos 核心配置与工作机制

Nacos 同时提供**动态服务发现**与**配置管理**能力，是国内 Spring Cloud 微服务体系的事实标准。

```yaml
# application.yml
spring:
  application:
    name: order-service                      # 必填：注册到 Nacos 的服务名（决定调用方路由名）
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        # 注意：namespace 必须填 Nacos 控制台生成的命名空间 ID（如 UUID 或自定义 ID），
        # 不能填命名空间“显示名称”，否则无法匹配并会默认落回 public 空间！
        namespace: dev-env-id
        group: ORDER_GROUP                   # 默认 DEFAULT_GROUP，跨 group 不可互相发现
        ephemeral: true                      # true=临时实例（默认，AP）；false=持久实例（CP）
        weight: 1.0                          # 实例权重（0~100），用于加权路由与灰度下线
```

```java
// 服务提供者（user-service）
@RestController
@RequestMapping("/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public UserDTO getUser(@PathVariable("id") Long id) {
        return userService.findById(id);
    }
}
```

### 18.1.2 Nacos 健康检查机制（临时实例 vs 持久实例）

Nacos 支持 **AP（Distro 协议）** 与 **CP（Raft 协议）** 双模式切换，两类实例的健康检查机制**完全不同**：

| 实例类型 | 配置项 | 一致性模型 | 健康检查方式 | 异常实例处理 |
|---------|-------|-----------|-------------|-------------|
| **临时实例（默认）** | `ephemeral: true` | **AP（Distro 协议）** | **客户端主动保活**：Nacos 1.x 为 HTTP 定时心跳（默认 5s 一次，15s 不健康，30s 剔除）；**Nacos 2.x 升级为 gRPC 长连接保活**，连接断开即快速感知 | 超时或断连后直接从注册表**剔除** |
| **持久实例** | `ephemeral: false` | **CP（Raft 协议）** | **Nacos 服务端主动探活**：支持 TCP、HTTP、MySQL 三种主动检查方式 | 探活失败仅标记 `healthy=false`，**不会自动删除实例**（适合数据库/DNS 等静态节点） |

> **雪崩保护阈值（Protect Threshold）**：取值 `[0, 1]`。当某服务健康实例占比低于阈值时（如大面积网络抖动导致误剔除），Nacos 会触发保护机制，把该服务的所有实例（含不健康实例）一并返回给消费者，防止全部流量压垮仅存的少量健康实例而引发雪崩。

### 18.1.3 主流注册中心对比

| 特性 | Nacos（2.x 推荐） | Eureka（1.x 维护） | Consul |
|------|------------------|------------------|--------|
| **CAP 模型** | **AP / CP 可切换**（临时 AP，持久 CP） | AP | CP（Raft 强一致） |
| **健康检查** | 临时实例：客户端心跳/gRPC 保活；持久实例：服务端 TCP/HTTP/MySQL 主动探活 | 客户端定时心跳（默认 30s） | 服务端/Agent 主动探活（TCP/HTTP/gRPC/Script） |
| **配置中心** | 内置支持 | 不支持 | 支持（KV 存储） |
| **雪崩保护** | 支持（保护阈值） | 支持（自我保护模式） | 不支持 |
| **社区与维护状态** | 活跃（Apache/阿里生态主力） | **Eureka 2.x 已停止开源维护**，1.x 仅小修维护 | 活跃（云原生/多语言常用） |

---

## 18.2 服务调用（OpenFeign / RestTemplate）

### 18.2.1 OpenFeign 声明式调用实战

OpenFeign 通过**接口 + Spring MVC 注解 + JDK 动态代理**将远程 HTTP 调用伪装为本地方法调用，底层无缝集成 Spring Cloud LoadBalancer 与熔断器。

**1. 启动类开启扫描与配置熔断开关：**

```java
@SpringBootApplication
@EnableFeignClients(basePackages = "com.example.order.client")
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

```yaml
spring:
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true              # 使用 Spring Cloud CircuitBreaker（Resilience4j）时开启
      client:
        config:
          default:                 # 全局默认超时配置，也可替换为具体服务名
            connect-timeout: 2000
            read-timeout: 5000
      httpclient:
        hc5:
          enabled: true            # 使用 Apache HttpClient 5 连接池，替代默认无池化的 HttpURLConnection
# 若使用 Spring Cloud Alibaba Sentinel 接管 Feign 降级，则改配：
# feign:
#   sentinel:
#     enabled: true
```

**2. 声明客户端、降级工厂与请求拦截器：**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.openfeign.FallbackFactory;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.*;

@FeignClient(
    name = "order-service",
    // url = "${order.service.url}", // 警告：配置 url 会绕过注册中心与负载均衡直连！仅调用外部第三方 URL 时使用
    fallbackFactory = OrderClientFallbackFactory.class
)
public interface OrderClient {

    @PostMapping("/orders")
    OrderDTO createOrder(@RequestBody CreateOrderCmd cmd);

    // 务必显式指定 @PathVariable("id") 名称，避免未开启 -parameters 编译参数时报错
    @GetMapping("/orders/{id}")
    OrderDTO getOrder(@PathVariable("id") Long id);
}

/**
 * 注意导入 org.springframework.cloud.openfeign.FallbackFactory
 * 相比 fallback，fallbackFactory 能拿到异常原因 cause，便于精准日志告警与差异化降级
 */
@Slf4j
@Component
public class OrderClientFallbackFactory implements FallbackFactory<OrderClient> {
    @Override
    public OrderClient create(Throwable cause) {
        return new OrderClient() {
            @Override
            public OrderDTO createOrder(CreateOrderCmd cmd) {
                log.error("调用 order-service 创建订单失败, cmd={}", cmd, cause);
                throw new BizException("订单服务暂时不可用，请稍后重试");
            }

            @Override
            public OrderDTO getOrder(Long id) {
                log.warn("调用 order-service 查询订单降级, id={}, cause={}", id, cause.getMessage());
                return OrderDTO.degraded(id);
            }
        };
    }
}
```

**3. 使用 `RequestInterceptor` 透传 Token 与 TraceId：**

微服务间通过 Feign 转发调用时，原始 HTTP 请求头（如用户 JWT、灰度标记、自定义 TraceId）默认不会自动带给下游，需要注册 `RequestInterceptor`：

```java
@Configuration
public class FeignHeaderConfig {
    @Bean
    public RequestInterceptor authHeaderInterceptor() {
        return template -> {
            // 注意：若开启了线程池隔离（异步线程调用 Feign），RequestContextHolder 默认为 ThreadLocal 拿不到上下文，
            // 需改用信号量隔离或透传上下文（如 TransmittableThreadLocal / Micrometer Context Propagation）
            ServletRequestAttributes attrs =
                    (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
            if (attrs != null) {
                HttpServletRequest request = attrs.getRequest();
                String auth = request.getHeader(HttpHeaders.AUTHORIZATION);
                if (auth != null) {
                    template.header(HttpHeaders.AUTHORIZATION, auth);
                }
                String grayTag = request.getHeader("X-Gray-Version");
                if (grayTag != null) {
                    template.header("X-Gray-Version", grayTag);
                }
            }
        };
    }
}
```

### 18.2.2 RestTemplate 与 Spring 6 RestClient 对比

除 OpenFeign 外，Spring 生态还提供命令式与新一代流畅式 HTTP 客户端：

```java
@Configuration
public class HttpClientConfig {

    // 1. 传统 RestTemplate（经典项目常见，Spring 6 进入维护期，不再新增特性）
    @Bean
    @LoadBalanced // 核心注解：注入 LoadBalancerInterceptor，使 http://user-service/... 能解析服务名
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    // 2. Spring Framework 6.1+ / Boot 3.2+ 推荐：同步流畅式 RestClient
    @Bean
    @LoadBalanced
    public RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }
}
```

```java
// 使用 RestTemplate 调用
UserDTO user1 = restTemplate.getForObject("http://user-service/users/{id}", UserDTO.class, 1001L);

// 使用 Spring 6 RestClient 调用（流畅 API，支持状态码细粒度处理，无需引入 WebFlux 响应式栈）
UserDTO user2 = loadBalancedRestClientBuilder.build()
        .get()
        .uri("http://user-service/users/{id}", 1001L)
        .retrieve()
        .body(UserDTO.class);
```

| 客户端 | 编程风格 | 响应式 / 阻塞 | 2026 选型建议 |
|-------|---------|-------------|--------------|
| **OpenFeign** | 声明式接口 | 同步阻塞（适配虚拟线程） | Spring Cloud 内部微服务互调**首选**，代码最简洁、治理集成完善 |
| **RestClient（Spring 6.1+）** | 流畅链式 / `@HttpExchange` 声明式 | 同步阻塞 | Spring 官方**替代 `RestTemplate` 的现代方案**，适合动态 URL 或渐进替代 Feign |
| **RestTemplate** | 命令式模板方法 | 同步阻塞 | 进入维护模式，老项目继续维护，新代码优先用 `RestClient` |
| **WebClient** | 响应式流（Reactor） | 异步非阻塞 | Gateway 或全栈 WebFlux 响应式服务必选 |

---

## 18.3 负载均衡（Spring Cloud LoadBalancer / Ribbon）

### 18.3.1 Ribbon 退场与 Spring Cloud LoadBalancer

> **重要版本变更**：Netflix Ribbon 已进入维护停更状态，并**于 Spring Cloud 2020.0（Ilford）版本起被彻底移除**。在 Spring Boot 3 / Spring Cloud 2023+ 中，无需也不应再配置过时的 `spring.cloud.loadbalancer.ribbon.enabled: false`，引入 `spring-cloud-starter-loadbalancer` 即可直接使用官方客户端负载均衡器 **Spring Cloud LoadBalancer（SCL）**。

### 18.3.2 内置策略与加权/自定义策略实现

**Spring Cloud LoadBalancer 官方仅内置两种策略**：
1. **`RoundRobinLoadBalancer`（轮询，默认）**：依次均匀分发请求；
2. **`RandomLoadBalancer`（随机）**：从健康实例中随机选取。

> **常见误区纠正**：Spring Cloud LoadBalancer **没有内置 `Weighted`（加权）策略**！如果希望按机器配置权重或 Nacos 权重分流，有两种标准做法：

#### 方式一：启用 Nacos 权重与同集群优先策略（Spring Cloud Alibaba）

```yaml
spring:
  cloud:
    nacos:
      discovery:
        cluster-name: SHANGHAI               # 声明所属机房/集群，优先路由至同集群实例降低跨机房延迟
    loadbalancer:
      nacos:
        enabled: true                        # 激活 NacosLoadBalancer，自动读取 Nacos 权重 + 同集群优先
      cache:
        enabled: true                        # 引入 Caffeine 缓存服务实例列表，减少频繁查注册中心
        ttl: 30s
```

#### 方式二：自定义 `ReactorServiceInstanceLoadBalancer`（以随机或自定义加权为例）

```java
// 注意：该配置类不能放在 @ComponentScan 扫描路径下（不要加 @Configuration），否则会对所有下游服务全局生效！
public class CustomLoadBalancerConfig {
    @Bean
    public ReactorLoadBalancer<ServiceInstance> weightedLoadBalancer(
            Environment environment,
            LoadBalancerClientFactory factory) {
        String serviceId = environment.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        // 示例：切换为内置随机策略；如需自定义权重，可实现 ReactorServiceInstanceLoadBalancer 接口
        return new RandomLoadBalancer(
                factory.getLazyProvider(serviceId, ServiceInstanceListSupplier.class),
                serviceId
        );
    }
}

// 在启动类或配置类上按目标服务粒度绑定
@LoadBalancerClient(name = "user-service", configuration = CustomLoadBalancerConfig.class)
@Configuration
public class LoadBalancerBindingConfig {
}
```

---

## 18.4 服务熔断与降级（Sentinel / Resilience4j / Hystrix）

在微服务链路 `A → B → C` 中，一旦底层服务 `C` 变慢或故障，`B` 和 `A` 的工作线程会被迅速耗尽，最终导致整个系统**级联雪崩**。容错组件通过限流、隔离、熔断和降级把故障控制在最小爆炸半径内。

### 18.4.1 Alibaba Sentinel 实战与关键机制纠正

```java
@Service
@Slf4j
public class UserQueryService {

    private final UserClient userClient;

    public UserQueryService(UserClient userClient) {
        this.userClient = userClient;
    }

    /**
     * 核心易错点纠正：
     * 1. blockHandler 处理所有 BlockException（包括限流 FlowException、熔断降级 DegradeException、
     *    热点 ParamFlowException、系统保护 SystemBlockException、授权 AuthorityException）！
     * 2. fallback 负责处理业务异常（Throwable）；仅当未配置 blockHandler 时，fallback 才会兜底处理 BlockException。
     */
    @SentinelResource(
        value = "getUserById",
        blockHandler = "handleBlock",
        fallback = "handleFallback"
    )
    public UserDTO getUser(Long id) {
        return userClient.getUser(id);
    }

    // 签名要求：参数列表与原方法一致，末尾多一个 BlockException；返回值一致
    public UserDTO handleBlock(Long id, BlockException ex) {
        if (ex instanceof DegradeException) {
            log.warn("触发熔断降级, id={}", id);
        } else {
            log.warn("触发流控/系统保护, id={}, rule={}", id, ex.getRule());
        }
        return UserDTO.degraded(id, "系统繁忙，请稍后再试");
    }

    // 签名要求：参数列表与原方法一致，末尾可选加一个 Throwable
    public UserDTO handleFallback(Long id, Throwable ex) {
        log.error("业务调用异常降级, id={}", id, ex);
        return UserDTO.degraded(id, "服务异常兜底数据");
    }
}
```

**Sentinel 核心防护矩阵：**
- **流控模式**：直接（保护自身）、关联（写接口高负载时限流读接口）、链路（仅针对特定入口链路限流，需关闭 `web-context-unify`）。
- **流控效果**：快速失败（直接拒绝）、**Warm Up（冷启动预热，基于令牌桶，防止冷系统瞬间被大流量打死）**、**排队等待（基于漏桶，匀速放行削峰）**。
- **熔断策略（状态机：Closed → Open → Half-Open）**：

| 熔断策略 | 触发条件 | 典型场景 |
|---------|---------|---------|
| **慢调用比例** | 统计窗口内请求数 ≥ 最小请求数，且 RT > 最大 RT 的请求占比 ≥ 阈值 | 下游数据库锁表/接口响应变慢，防线程池打满 |
| **异常比例** | 统计窗口内异常请求占比 ≥ 阈值 | 下游接口间歇性报错 |
| **异常数** | 统计窗口内异常总数 ≥ 阈值 | 低 QPS 核心接口精确错误计数保护 |

> **生产必做**：Sentinel Dashboard 默认把规则存在客户端内存中，重启即丢失！生产环境务必采用 **Push 模式**，将流控/熔断规则持久化到 **Nacos / Apollo** 并实时推送给各微服务实例。

### 18.4.2 Resilience4j 实战（Spring Cloud 官方推荐）

**Resilience4j** 是专为 Java 8+ 函数式编程设计的轻量级容错库，无重依赖，是 Spring Cloud CircuitBreaker 的官方默认实现。

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      orderServiceCb:
        sliding-window-type: COUNT_BASED         # 基于请求数（也可选 TIME_BASED 时间窗口）
        sliding-window-size: 20                  # 滑动窗口大小
        minimum-number-of-calls: 10              # 触发熔断计算的最小样本数
        failure-rate-threshold: 50               # 失败率达到 50% 跳闸为 OPEN
        slow-call-duration-threshold: 2s         # 超过 2 秒计为慢调用
        slow-call-rate-threshold: 80             # 慢调用占比达 80% 同样熔断
        wait-duration-in-open-state: 10s         # 熔断开启持续 10 秒后进入 HALF_OPEN
        permitted-number-of-calls-in-half-open-state: 5  # 半开状态放行 5 个探测请求
  retry:
    instances:
      orderServiceRetry:
        max-attempts: 3                          # 最多尝试 3 次（含首次），仅用于幂等接口！
        wait-duration: 300ms
```

```java
@Service
@Slf4j
public class OrderFacade {

    private final OrderClient orderClient;

    public OrderFacade(OrderClient orderClient) {
        this.orderClient = orderClient;
    }

    // 注意默认切面优先级：Retry 在 CircuitBreaker 外层（若需每次重试都计入熔断统计，合理配置 aspectOrder）
    @CircuitBreaker(name = "orderServiceCb", fallbackMethod = "queryOrderFallback")
    @Retry(name = "orderServiceRetry")
    public OrderDTO queryOrder(Long orderId) {
        return orderClient.getOrder(orderId);
    }

    private OrderDTO queryOrderFallback(Long orderId, Throwable ex) {
        log.warn("Resilience4j 熔断/降级触发, orderId={}, cause={}", orderId, ex.getMessage());
        return OrderDTO.degraded(orderId);
    }
}
```

### 18.4.3 Sentinel vs Resilience4j vs Hystrix 对比

> **历史纠偏**：Netflix **Hystrix 已于 2018 年停止新功能开发并在 Spring Cloud 2020.0+ 中移除**。但需要注意，Hystrix 并非“只有线程池和信号量隔离”——它本身具备完整的**熔断器（滑动窗口错误率）、Fallback 降级、请求缓存与请求合并（HystrixCollapser）**能力，只是因为缺乏原生的精细流控/热点限流能力、架构相对沉重且停止维护，才被 Sentinel 与 Resilience4j 取代。

| 特性 | Sentinel | Resilience4j | Hystrix（已停更） |
|------|---------|-------------|------------------|
| **隔离策略** | 并发线程数限流（信号量思想，轻量无上下文切换） | 信号量舱壁 / 固定线程池舱壁 | 线程池隔离（默认）+ 信号量隔离 |
| **熔断机制** | 慢调用比例 / 异常比例 / 异常数 | 异常率 / 慢调用率（COUNT/TIME 窗口） | 异常率（滑动窗口） |
| **限流能力** | 极强（QPS/WarmUp/排队/热点参数/集群流控） | 基础 RateLimiter | 不原生支持（偏熔断隔离） |
| **控制台与动态规则** | 官方 Dashboard + Nacos/Apollo 动态推送 | 无自带控制台（靠 Actuator + Prometheus） | Hystrix Dashboard（已停止演进） |
| **适用生态** | Spring Cloud Alibaba、国内中大型微服务首选 | 国际社区、标准 Spring Cloud 项目首选 | 仅遗留老系统维护 |

---

## 18.5 网关（Spring Cloud Gateway / Zuul）

### 18.5.1 核心工作原理

Spring Cloud Gateway（Reactive 版）基于 **Spring WebFlux + Project Reactor + Netty** 非阻塞 IO 构建，单机可轻松支撑数万级并发连接：

```text
Client Request
     │
     ▼
Gateway Handler Mapping（按 Route Predicate 断言匹配目标路由）
     │
     ▼
Filtering Web Handler（组装 GlobalFilter + 当前路由 GatewayFilter 链）
     │
     ├──▶ Pre Filters（鉴权、限流、日志染色、重写路径）
     │        │
     │        ▼
     │   NettyRoutingFilter（通过 LoadBalancer 转发至下游微服务）
     │        │
     └──◀ Post Filters（补充响应头、脱敏、记录耗时指标）
     │
     ▼
Client Response
```

### 18.5.2 路由配置与 Redis 令牌桶限流（避坑完整版）

使用 `RequestRateLimiter` 过滤器时，**必须引入 `spring-boot-starter-data-redis-reactive` 依赖并配置 `key-resolver`**。由于 `RequestRateLimiter` 的 `denyEmptyKey` 默认值为 `true`，若缺失 `key-resolver` 会导致**所有请求直接返回 `403 Forbidden`**！

```yaml
spring:
  data:
    redis:
      host: 127.0.0.1
      port: 6379
  cloud:
    gateway:
      routes:
        - id: user-service-route
          uri: lb://user-service                     # lb:// 开启 Spring Cloud LoadBalancer 负载均衡
          predicates:
            - Path=/api/user/**
            - Method=GET,POST
          filters:
            - StripPrefix=1                          # 去掉前缀 /api，转发为 /user/**
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@ipKeyResolver}"    # 必填！SpEL 引用下方定义的 KeyResolver Bean
                redis-rate-limiter.replenishRate: 20 # 每秒向令牌桶填充 20 个令牌（稳态 QPS）
                redis-rate-limiter.burstCapacity: 40 # 令牌桶最大容量 40（允许瞬时突发）
                redis-rate-limiter.requestedTokens: 1
```

```java
@Configuration
public class RateLimitConfig {
    /** 按客户端 IP 维度限流（也可按用户 ID 或请求路径限流） */
    @Bean("ipKeyResolver")
    public KeyResolver ipKeyResolver() {
        return exchange -> {
            String ip = Optional.ofNullable(exchange.getRequest().getHeaders().getFirst("X-Forwarded-For"))
                    .map(xff -> xff.split(",")[0].trim())
                    .orElseGet(() -> Optional.ofNullable(exchange.getRequest().getRemoteAddress())
                            .map(addr -> addr.getAddress().getHostAddress())
                            .orElse("unknown"));
            return Mono.just(ip);
        };
    }
}
```

### 18.5.3 自定义全局过滤器（统一 JWT 鉴权）

```java
@Component
@Slf4j
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    private static final List<String> WHITE_LIST = List.of("/api/auth/login", "/api/auth/register");
    private final JwtValidator jwtValidator;

    public AuthGlobalFilter(JwtValidator jwtValidator) {
        this.jwtValidator = jwtValidator;
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getURI().getPath();
        if (WHITE_LIST.stream().anyMatch(path::startsWith)) {
            return chain.filter(exchange);
        }

        String authHeader = exchange.getRequest().getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            return unauthorized(exchange, "缺少有效认证令牌");
        }

        try {
            String userId = jwtValidator.verifyAndExtractUserId(authHeader.substring(7));
            // 将解析后的用户身份透传给下游微服务（并清除客户端伪造的同名头）
            ServerHttpRequest mutatedRequest = exchange.getRequest().mutate()
                    .headers(h -> h.remove("X-User-Id"))
                    .header("X-User-Id", userId)
                    .build();
            return chain.filter(exchange.mutate().request(mutatedRequest).build());
        } catch (Exception e) {
            log.warn("网关鉴权失败, path={}, reason={}", path, e.getMessage());
            return unauthorized(exchange, "令牌无效或已过期");
        }
    }

    private Mono<Void> unauthorized(ServerWebExchange exchange, String msg) {
        ServerHttpResponse response = exchange.getResponse();
        response.setStatusCode(HttpStatus.UNAUTHORIZED);
        response.getHeaders().setContentType(MediaType.APPLICATION_JSON);
        DataBuffer buffer = response.bufferFactory()
                .wrap(("{\"code\":401,\"message\":\"" + msg + "\"}").getBytes(StandardCharsets.UTF_8));
        return response.writeWith(Mono.just(buffer));
    }

    @Override
    public int getOrder() {
        return -100; // 数值越小越先执行
    }
}
```

### 18.5.4 Spring Cloud Gateway vs Zuul 对比与新形态

| 特性 | Spring Cloud Gateway (WebFlux) | Spring Cloud Gateway Server MVC | Zuul 1.x（已淘汰） | Zuul 2.x |
|------|-------------------------------|--------------------------------|-------------------|----------|
| **底层模型** | Netty + WebFlux（异步非阻塞） | Spring MVC Servlet（适配 JDK 21 虚拟线程） | Servlet 阻塞 IO | Netty 异步非阻塞 |
| **Spring Cloud 支持** | 官方主力推荐 | Spring Boot 3.2+ / SC 2023.0+ 新增 | **SC 2020.0+ 已移除** | 未纳入官方集成 |
| **开发门槛** | 需了解 Reactor 响应式编程 | 传统同步编程，无缝衔接 MVC 生态 | 低 | 中 |
| **适用场景** | 高并发网关首选 | 不想引入 WebFlux 且已使用 JDK 21 虚拟线程的团队 | 不建议使用 | 仅 Netflix 系自研 |

---

## 18.6 配置中心（Nacos Config / Apollo）

### 18.6.1 Spring Boot 3 接入 Nacos Config

Spring Boot 3 / Spring Cloud 2023+ 默认**不再启用 `bootstrap.yml`**，官方标准做法是在 `application.yml` 中通过 **`spring.config.import`** 声明导入远程配置：

```yaml
# application.yml
spring:
  application:
    name: order-service
  profiles:
    active: dev
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        namespace: dev-env-id              # 同样必须填写命名空间 ID
        group: DEFAULT_GROUP
        file-extension: yaml
  config:
    import:
      # 必配！optional: 表示配置不存在时不阻断启动；也支持挂载多个公共配置文件
      - optional:nacos:${spring.application.name}-${spring.profiles.active}.yaml
      - optional:nacos:common-middleware.yaml?group=COMMON_GROUP&refreshEnabled=true
```

### 18.6.2 动态配置刷新：`@RefreshScope` vs `@ConfigurationProperties`

```java
// 方式一：@ConfigurationProperties（推荐！天然支持配置热更新、类型安全、无动态代理重建开销）
@Component
@ConfigurationProperties(prefix = "order.trade")
@Data
public class OrderTradeProperties {
    private int autoCancelMinutes = 30;
    private boolean graySwitch = false;
}

// 方式二：@RefreshScope + @Value（仅用于少量零散字段；刷新时会销毁并重新初始化该 Bean）
@RefreshScope
@RestController
public class DemoConfigController {
    @Value("${order.trade.auto-cancel-minutes:30}")
    private int autoCancelMinutes;

    @GetMapping("/config/timeout")
    public int timeout() {
        return autoCancelMinutes;
    }
}
```

### 18.6.3 Nacos Config 推拉原理与 Apollo 对比

- **Nacos 1.x（长轮询 Long Polling）**：客户端发起带 30 秒超时的 HTTP 请求携带配置 MD5；期间无变更则服务端 Hold 住请求直到 29.5s 返回空；若期间配置修改则立即唤醒返回变更的 DataId，客户端再拉取最新配置。
- **Nacos 2.x（gRPC 双向流推送）**：客户端与服务端维持长连接，配置变更时服务端直接通过 gRPC 主动推送通知，毫秒级生效且彻底消除海量长轮询线程占用。客户端本地同时落盘快照（`~/nacos/config`），Nacos 宕机时仍可容灾启动。

| 维度 | Nacos Config | Apollo（携程开源） |
|------|-------------|-------------------|
| **部署架构** | 极简（与注册中心合一，1 套集群搞定） | 较重（Meta/Config Service、Admin Service、Portal、MySQL） |
| **推送机制** | 1.x 长轮询 / 2.x gRPC 实时推送 | HTTP 长轮询（Spring `DeferredResult`，默认 60s） |
| **版本治理与灰度** | 支持基础历史回滚与 Beta 发布 | **极强**：细粒度灰度发布、配置对比、审批流、完善权限审计 |
| **选型建议** | 绝大多数微服务团队首选，运维最轻 | 对配置变更合规审计、灰度发布流程要求极严的大型企业/金融团队 |

---

## 18.7 链路追踪（SkyWalking / Zipkin / Sleuth）

一次用户下单可能穿过网关、订单、库存、优惠券、支付等十几个服务。分布式链路追踪通过全局唯一的 **`TraceId`** 与单步操作 **`SpanId`**，将散落各节点的调用耗时与异常还原为完整调用树。

> **重要演进说明**：**Spring Cloud Sleuth 在 Spring Boot 3 / Spring Cloud 2022.0+ 中已正式退役**，其核心能力已全面迁移至 **Micrometer Tracing**（提供统一观测门面，底层可无缝桥接 **Brave → Zipkin** 或 **OpenTelemetry → OTLP/Jaeger/Grafana Tempo**）。

### 18.7.1 方案一：Micrometer Tracing + Zipkin（Spring Boot 3 标准）

只需引入 `micrometer-tracing-bridge-brave`（或 `micrometer-tracing-bridge-otel`）与 `zipkin-reporter-brave`，无需业务代码埋点即可自动在 RestClient / OpenFeign / Gateway / MQ 间通过 **W3C Trace Context（`traceparent` 请求头）** 传播上下文，并自动注入日志 MDC：

```yaml
management:
  tracing:
    sampling:
      probability: 1.0          # 开发环境 100% 采样；生产高 QPS 建议 0.1（10%）或按尾部错误采样
  zipkin:
    tracing:
      endpoint: http://127.0.0.1:9411/api/v2/spans

logging:
  pattern:
    # 自动在每行日志中打印 [服务名, traceId, spanId]，便于 ELK/Loki 按 traceId 一键串联全链路日志
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

### 18.7.2 方案二：Apache SkyWalking（无侵入 APM 生产首选）

SkyWalking 基于 **Java Agent（ByteBuddy 字节码增强）** 实现零代码侵入的分布式追踪与性能剖析（APM）：

```text
微服务 JVM（挂载 skywalking-agent.jar）
   │  gRPC 上报 Trace Segment / JVM Metrics / 慢 SQL
   ▼
OAP Server 集群（流式聚合分析、拓扑绘制、告警计算）
   │
   ├──▶ Storage（BanyanDB / Elasticsearch / MySQL）
   └──▶ SkyWalking UI（全链路拓扑图、接口 P99、火焰图 Profiling）
```

**核心概念**：
- **Trace**：一次端到端请求的完整调用链（唯一 `TraceId`）。
- **Segment**：单个微服务进程内部执行的一组关联 Span 集合。
- **Span**：最小追踪单元，分为 `EntrySpan`（服务入口，如 Controller）、`LocalSpan`（本地方法）和 `ExitSpan`（远程出口，如 RPC/MySQL/Redis 调用）。

**接入命令与 Logback MDC 透传：**

```bash
java -javaagent:/opt/skywalking-agent/skywalking-agent.jar \
     -Dskywalking.agent.service_name=order-service \
     -Dskywalking.collector.backend_service=127.0.0.1:11800 \
     -jar order-service.jar
```

引入 `apm-toolkit-logback-1.x` 后，在 `logback-spring.xml` 中配置 `TraceIdPatternLogbackLayout`，即可用 `%tid` 直接把 SkyWalking TraceId 输出到业务日志：

```xml
<encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
    <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.TraceIdPatternLogbackLayout">
        <Pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%tid] [%thread] %-5level %logger{36} - %msg%n</Pattern>
    </layout>
</encoder>
```

### 18.7.3 SkyWalking vs Zipkin vs OpenTelemetry 对比

| 特性 | Apache SkyWalking | Zipkin (+ Micrometer) | OpenTelemetry（OTel） |
|------|------------------|----------------------|----------------------|
| **接入方式** | Java Agent 字节码增强（**零代码依赖**） | 需引入 Starter / Bridge 依赖 | Agent 或 SDK 均支持（CNCF 统一标准） |
| **功能定位** | 全功能 APM（链路 + 拓扑 + JVM + 慢 SQL + 剖析） | 轻量级链路追踪展示 | 统一采集标准（Traces + Metrics + Logs） |
| **性能开销** | 极低，国内大厂大规模验证 | 极低 | 低，云原生长期演进方向 |

---

## 18.8 分布式事务（Seata AT/TCC/Saga 模式）

微服务拆分数据库后，单机数据库的 `@Transactional` 无法跨越多个服务库。**Apache Seata** 定义了三个核心角色协同管理全局事务：

- **TC（Transaction Coordinator，事务协调者）**：独立部署的 Seata Server，维护全局事务和分支事务状态，负责驱动全局提交或全局回滚。
- **TM（Transaction Manager，事务管理器）**：嵌入全局事务发起方微服务中（标注 `@GlobalTransactional` 的入口），负责向 TC 申请开启、提交或回滚全局事务。
- **RM（Resource Manager，资源管理器）**：嵌入各参与方微服务中，管理各自数据库分支资源，向 TC 注册分支事务、汇报状态，并接收 TC 指令执行提交或回滚。

```java
@Service
public class OrderCheckoutService {
    private final OrderMapper orderMapper;
    private final StorageClient storageClient;
    private final AccountClient accountClient;

    // TM 入口：开启全局事务，生成全局唯一 XID 并通过请求头自动传播给下游 RM
    @GlobalTransactional(name = "checkout-order-tx", timeoutMills = 60000, rollbackFor = Exception.class)
    public void checkout(Long userId, Long skuId, int count, BigDecimal amount) {
        orderMapper.insert(Order.create(userId, skuId, count, amount)); // RM1：订单库
        storageClient.deduct(skuId, count);                             // RM2：库存库
        accountClient.debit(userId, amount);                            // RM3：账户库（若余额不足抛异常，TC 协调全部回滚）
    }
}
```

### 18.8.1 AT 模式（默认推荐，业务无侵入）

AT（Automatic Transaction）模式是**演化版两阶段提交**，通过代理 JDBC `DataSource` 拦截 SQL 自动生成反向回滚日志（需在每个业务库创建 `undo_log` 表）：

```text
Seata AT 执行全流程：
1. TM 向 TC 申请开启全局事务，TC 生成全局唯一 XID 并沿调用链透传
2. 各 RM 执行本地分支事务（一阶段）：
   ├── 解析业务 SQL 语义，查询修改前数据快照（before image）
   ├── 执行业务 SQL
   ├── 查询修改后数据快照（after image）
   ├── 将 before/after image 写入同库 undo_log 表（与业务 SQL 处于同一本地事务）
   ├── 向 TC 注册分支并【申请记录级全局锁（Global Lock）】
   └── 本地事务提交并释放数据库本地行锁（极大缩短锁持有时间）
3. 二阶段提交（全局成功）：
   ├── TC 立即响应成功，异步通知各 RM 批量删除对应 undo_log 记录
   └── 释放全局锁
4. 二阶段回滚（任一分支异常）：
   ├── TC 通知各 RM 执行补偿回滚
   ├── RM 查询 undo_log 并做【脏写校验】：比对当前数据库行与 after image
   │   ├── 一致：基于 before image 生成反向 SQL 回滚并删除 undo_log
   │   └── 不一致：说明已被其他非 Seata 事务篡改，拒绝覆盖并触发告警/人工介入
   └── 释放全局锁
```

> **AT 模式隔离级别陷阱（高频面试考点）**：
> 因为一阶段本地事务已提前提交，**全局视角下 AT 模式的默认隔离级别是读未提交（Read Uncommitted）**——如果其他普通查询直接 `SELECT`，可能读到后续会被全局回滚的脏数据。
> **如何达到读已提交（Read Committed）？** 在并发敏感的查询语句中显式加上 **`SELECT ... FOR UPDATE`**。Seata 的 `SelectForUpdateExecutor` 会拦截该语句并向 TC 校验全局锁：如果该行正被另一个未结束的全局事务锁定，则自旋重试等待其释放，从而阻断脏读！

### 18.8.2 TCC 模式（高性能，需手写三阶段）

TCC（Try - Confirm - Cancel）将事务逻辑完全上移到业务接口层，不依赖数据库代理与 `undo_log`，性能极高（适合高并发账务/库存冻结）：
- **Try**：完成所有业务检查并**预留资源**（如账户余额 `available - 100`，`frozen + 100`）；
- **Confirm**：确认执行业务，使用 Try 阶段预留的资源（`frozen - 100`），要求只要 Try 成功，Confirm 必然成功；
- **Cancel**：释放 Try 阶段预留的资源（`frozen - 100`，`available + 100`）。

**TCC 生产落地必须解决三大经典难题**（需在业务库建立分支事务控制表，以 `xid + branch_id` 为唯一键并记录状态）：

| 难题 | 成因 | 标准解法 |
|------|------|---------|
| **幂等性** | 网络超时导致 TC 重复回调 Confirm 或 Cancel | 执行前查控制表状态，已执行过直接返回成功；更新状态与业务 SQL 放同一本地事务 |
| **空回滚** | Try 请求因网络丢包/阻塞未到达 RM，全局超时触发 Cancel 直接到达 | Cancel 发现控制表中**无 Try 记录**时，不扣减/解冻业务资源，而是**插入一条“已空回滚”记录**并返回成功 |
| **防悬挂** | 发生空回滚后，之前堵在网络里的 Try 请求迟到抵达 RM，若继续执行会导致资源永久冻结 | Try 执行前先检查控制表，发现**已存在空回滚记录**则直接拒绝执行（依赖唯一键冲突或显式判断） |

### 18.8.3 Saga 模式与 XA 模式

- **Saga 模式（长事务首选）**：将一个长流程拆解为多个本地短事务 `T1 → T2 → T3`，每个正向操作都有对应的业务补偿 `C1、C2、C3`。若 `T3` 失败，则反向依次执行 `C2 → C1`。适合跨多外部系统、耗时长（甚至跨第三方银行回调）的流程；缺点是不保证隔离性（需业务应对脏读）且同样需做好幂等、空补偿与防悬挂。
- **XA 模式（强一致两阶段）**：Seata 第四种模式，直接依托数据库原生 XA 协议。一阶段执行 SQL 但**不提交本地事务，全程持有数据库行锁**，直到二阶段收到 TC 的全局提交/回滚指令才真正提交或回滚。优点是全局强一致且对业务无侵入，缺点是锁持有时间贯穿整个 RPC 链路、吞吐量显著低于 AT/TCC。

### 18.8.4 Seata 四种模式选型对比

| 维度 | AT 模式 | TCC 模式 | Saga 模式 | XA 模式 |
|------|--------|---------|----------|--------|
| **一致性** | 最终一致（默认读未提交，加 `FOR UPDATE` 可读已提交） | 最终一致 | 最终一致 | **强一致（ACID）** |
| **业务侵入性** | 无侵入（需建 `undo_log`） | 高（手写 Try/Confirm/Cancel） | 中高（编写正向与补偿逻辑） | 无侵入 |
| **性能与锁开销** | 较高（一阶段释放本地锁，维护全局锁） | **最高**（无全局 DB 锁，靠业务冻结） | 高（无锁） | 较低（全程持有 DB 行锁） |
| **典型适用场景** | 80% 常规微服务的跨库短事务 | 高并发核心资金/库存扣减 | 超长事务、集成第三方外部接口 | 低并发、要求严格强一致的传统库事务 |

---

## 面试精选

### 1. Nacos 和 Eureka 的核心区别是什么？Nacos 如何做健康检查？

- **核心区别**：Nacos 同时支持 **AP（临时实例，Distro）和 CP（持久实例，Raft）** 切换，且内置配置中心与命名空间隔离，社区持续活跃；Eureka 仅支持 AP、无配置中心，且 **Eureka 2.x 已停止维护**。
- **健康检查**：Nacos 并非所有实例都由服务端主动探活——默认的**临时实例（AP）由客户端主动保活**（1.x 为 HTTP 定时心跳，2.x 为 gRPC 长连接保活，断连即摘除）；只有**持久实例（CP）才由服务端主动发起 TCP/HTTP/MySQL 探活**，异常时仅标记不健康而不删除。

### 2. OpenFeign 的底层原理是什么？配置时有哪些常见坑？

- **原理**：启动时 `@EnableFeignClients` 扫描 `@FeignClient` 接口并注册 `FactoryBean`，运行时通过 JDK 动态代理将接口方法调用封装为 HTTP 请求模板，经 `RequestInterceptor` 加工后，借助 Spring Cloud LoadBalancer 解析服务名选择实例，由底层 HTTP 客户端（推荐 Apache HttpClient 5）发起网络调用。
- **常见坑**：① 配了 `url` 会绕过注册中心直连；② 漏写 `@PathVariable("id")` 名称导致解析失败；③ 漏开 `spring.cloud.openfeign.circuitbreaker.enabled`（或 `feign.sentinel.enabled`）导致降级不生效；④ 未配 `RequestInterceptor` 导致 Token / TraceId 丢失。

### 3. Sentinel 中 `blockHandler` 和 `fallback` 有什么区别？和 Hystrix/Resilience4j 怎么比？

- **严格区别**：在 Sentinel 中，**限流（`FlowException`）和熔断降级（`DegradeException`）都是 `BlockException` 的子类，因此两者触发时都会走 `blockHandler`**；而 **`fallback` 负责处理业务异常**，仅在未指定 `blockHandler` 时才会兜底 `BlockException`。
- **对比选型**：Hystrix 已停更并从 Spring Cloud 移除（它虽具备熔断、降级、线程池/信号量隔离与请求合并，但缺乏精细流控）；国内生态首选 **Sentinel**（强在多维度流控、热点限流、系统自适应与控制台动态推规则）；标准国际 Spring Cloud 生态首选轻量函数式的 **Resilience4j**。

### 4. Spring Cloud Gateway 为什么性能优于 Zuul 1.x？使用限流过滤器要注意什么？

- **性能差异**：Zuul 1.x 基于 Servlet 同步阻塞模型（每请求占一线程），下游变慢极易耗尽线程池；Spring Cloud Gateway（WebFlux）基于 **Netty + Project Reactor 非阻塞事件循环**，少量线程即可支撑超高并发连接。（Spring Boot 3.2+ 也提供适配虚拟线程的 Gateway Server MVC 方案。）
- **限流避坑**：使用内置 `RequestRateLimiter`（Redis + Lua 令牌桶）时，必须引入 `spring-boot-starter-data-redis-reactive` 并在配置中显式绑定 `key-resolver`，否则默认 `denyEmptyKey=true` 会导致请求直接返回 `403 Forbidden`。

### 5. Seata AT 模式的执行原理是什么？为什么可能发生脏读或脏写？

- **原理**：一阶段拦截 SQL 记录 `before/after image` 到 `undo_log`，向 TC 申请记录级全局锁后立即提交本地事务释放本地锁；二阶段提交异步删 `undo_log`，回滚则先比对当前记录与 `after image` 校验脏写，通过后用 `before image` 反向补偿。
- **脏读与脏写防护**：一阶段提交后其他查询默认可读到未决数据（**全局读未提交**），需对关键查询加 **`SELECT ... FOR UPDATE`** 走 TC 全局锁校验实现读已提交；脏写靠全局锁（写写互斥）与二阶段 `after image` 比对双重兜底，一旦检测到非 Seata 外部修改立即中止自动回滚并告警。

### 6. TCC 模式的空回滚、幂等和防悬挂分别怎么解决？

核心是在各参与者业务库引入**分支事务控制表（`xid + branch_id` 唯一索引 + 状态字段）**：
- **幂等**：Confirm/Cancel 执行前校验控制表状态，已处理直接返回成功；
- **空回滚**：Try 未到达但 Cancel 先到，查无 Try 记录时不执行业务释放，直接写入一条“已空回滚”记录并返回成功；
- **防悬挂**：迟到的 Try 到达后先查控制表（或插 Try 记录触发唯一键冲突），若发现已存在空回滚记录则直接拒绝执行，避免资源被永久冻结。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十七章：微服务理论' %} ｜ ➡️ 下一篇：{% post_link '第十九章：消息中间件' %}
