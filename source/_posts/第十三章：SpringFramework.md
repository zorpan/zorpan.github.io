---
title: Spring Framework 深度解析：IoC、AOP 与 Bean 生命周期
date: 2026-06-17 10:00:00
tags:
  - Spring
  - IoC
  - AOP
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。以下示例均基于 **Spring Framework 6 / Spring Boot 3**（JDK 17+、`jakarta.*` 命名空间），并在关键处对比 Spring 5 / Boot 2.x 的演进差异。

<!-- more -->

## 13.1 Spring IoC 容器与 Bean 生命周期

### 13.1.1 IoC 核心思想

IoC（Inversion of Control，控制反转）的核心是将对象的创建、组装和生命周期管理交给 Spring 容器，而不是由业务代码手动 `new` 对象并硬编码依赖。

```text
传统方式：业务代码主动创建并组装依赖（强耦合）
UserDao dao = new UserDao();
UserService service = new UserService(dao);

IoC 方式：Spring 容器统一托管 Bean 并自动注入依赖（松耦合）
@Service
public class UserService {
    private final UserDao userDao;
    public UserService(UserDao userDao) { this.userDao = userDao; }
}
```

### 13.1.2 Bean 的作用域

| 作用域 | 说明 | 典型场景 |
|--------|------|----------|
| `singleton` | 默认作用域，每个 Spring IoC 容器中仅存在唯一实例，容器管理其完整生命周期（含销毁） | Service、Dao、无状态工具 Bean |
| `prototype` | 每次获取（`getBean()` 或注入）都会创建新实例；**容器不管理其销毁阶段** | 有状态对象、临时上下文对象 |
| `request` | 每个 HTTP 请求创建一个实例，请求结束后销毁（仅 Web 环境） | 请求级上下文、请求追踪对象 |
| `session` | 每个 HTTP Session 创建一个实例，Session 失效后销毁（仅 Web 环境） | 用户会话级状态（传统 Web 应用） |
| `application` | 整个 Web 应用的 `ServletContext` 生命周期内唯一（仅 Web 环境） | 全局应用级共享配置或统计缓存 |
| `websocket` | 每个 WebSocket 会话生命周期内唯一（仅 WebSocket 环境） | WebSocket 长连接会话状态 |

> **注意 `prototype` 的销毁机制**：对于 `prototype` 作用域的 Bean，容器在完成实例化、属性填充、初始化并交付给调用方之后，便不再持有该对象的引用，因此容器关闭时**不会**回调其 `@PreDestroy`、`DisposableBean.destroy()` 或自定义 `destroy-method`。若持有文件句柄、网络连接等资源，必须由调用方自行清理。

### 13.1.3 Bean 的完整生命周期

在 `AbstractAutowireCapableBeanFactory.doCreateBean()` 中，单例 Bean 的精确执行顺序如下：

```text
1. 实例化（Instantiation）
   ├── InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation()（可返回代理直接短路）
   ├── createBeanInstance()：通过反射调用构造方法或工厂方法创建 Bean 实例
   └── InstantiationAwareBeanPostProcessor.postProcessAfterInstantiation()

2. 属性填充（Populate Properties）
   ├── InstantiationAwareBeanPostProcessor.postProcessProperties()
   │   ├── AutowiredAnnotationBeanPostProcessor：解析并注入 @Autowired / @Value / @Inject
   │   └── CommonAnnotationBeanPostProcessor：解析并注入 @Resource
   └── 应用显式 PropertyValues（如 XML <property> 配置）

3. 基础 Aware 回调（invokeAwareMethods，仅回调 BeanFactory 级接口）
   ├── BeanNameAware.setBeanName()
   ├── BeanClassLoaderAware.setBeanClassLoader()
   └── BeanFactoryAware.setBeanFactory()

4. BeanPostProcessor 前置处理（postProcessBeforeInitialization）
   ├── ApplicationContextAwareProcessor：依次回调 EnvironmentAware、EmbeddedValueResolverAware、
   │   ResourceLoaderAware、ApplicationEventPublisherAware、MessageSourceAware、
   │   ApplicationContextAware.setApplicationContext() 等容器级 Aware 接口
   └── CommonAnnotationBeanPostProcessor（继承自 InitDestroyAnnotationBeanPostProcessor）：
       触发 @PostConstruct 注解方法

5. 初始化（invokeInitMethods）
   ├── InitializingBean.afterPropertiesSet()
   └── 自定义 init-method（或 @Bean(initMethod = "...")）

6. BeanPostProcessor 后置处理（postProcessAfterInitialization）
   └── AbstractAutoProxyCreator 等在此为匹配的 Bean 创建 AOP 动态代理

7. Bean 就绪（存入一级缓存 singletonObjects，可供业务使用）

8. 销毁（Destroy，仅 singleton 等由容器托管销毁的作用域，容器关闭时触发）
   ├── DestructionAwareBeanPostProcessor.postProcessBeforeDestruction()
   │   └── CommonAnnotationBeanPostProcessor：触发 @PreDestroy 注解方法
   ├── DisposableBean.destroy()
   └── 自定义 destroy-method（或 @Bean(destroyMethod = "...")）
```

> **面试高频纠错点：**
> 1. `ApplicationContextAware` **并不是**在 `invokeAwareMethods()` 中执行的，而是在 `BeanPostProcessor.postProcessBeforeInitialization()` 内部由 `ApplicationContextAwareProcessor` 触发。
> 2. `@PostConstruct` 同样是在 `postProcessBeforeInitialization()` 内部由 `CommonAnnotationBeanPostProcessor` 执行，因此它**早于** `InitializingBean.afterPropertiesSet()` 和 `init-method`。
> 3. `@Autowired` 属性注入发生在**第 2 步属性填充阶段**的 `AutowiredAnnotationBeanPostProcessor.postProcessProperties()`，而不是在 `postProcessBeforeInitialization()` 阶段。

---

## 13.2 依赖注入（DI）的实现原理

### 13.2.1 三种注入方式

```java
// 1. 构造器注入（官方强烈推荐：依赖不可变、便于单元测试、启动期暴露循环依赖）
@Service
public class UserService {
    private final UserDao userDao;

    // Spring 4.3+ 若类只有一个构造方法，可省略 @Autowired
    public UserService(UserDao userDao) {
        this.userDao = userDao;
    }
}

// 2. 字段注入（简洁但不利于测试与不可变性，且易掩盖依赖过多问题）
@Service
public class OrderQueryService {
    @Autowired
    private UserDao userDao;
}

// 3. Setter 注入（适用于可选依赖或需要动态重配的场景）
@Service
public class NotificationService {
    private UserDao userDao;

    @Autowired(required = false)
    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }
}
```

### 13.2.2 `@Autowired` 底层实现与多 Bean 匹配顺序

`@Autowired` 的依赖解析由 `AutowiredAnnotationBeanPostProcessor` 驱动，并最终委托给 `DefaultListableBeanFactory.resolveDependency()` 完成：

1. **元数据扫描**：在 `postProcessMergedBeanDefinition()` 阶段，反射扫描目标类及其父类上的 `@Autowired`、`@Value`、`@Inject` 字段与方法，构建并缓存 `InjectionMetadata`。
2. **属性注入执行**：在 `populateBean()` → `postProcessProperties()` 中遍历 `InjectionMetadata`，针对每个注入点封装 `DependencyDescriptor`，调用 `beanFactory.resolveDependency()`。
3. **候选 Bean 查找与决策顺序（`doResolveDependency`）**：

```text
DefaultListableBeanFactory.resolveDependency()
  ├── 处理 Optional<T>、ObjectProvider<T>、@Lazy（生成延迟代理）
  ├── 处理集合类型（List<T>、Map<String, T>、数组：收集所有匹配类型的 Bean）
  └── 单 Bean 解析：
      1. findAutowireCandidates()：按目标类型（含泛型）查找候选 Bean，并应用 @Qualifier 过滤
      2. 若候选数 == 0：required = true 则抛出 NoSuchBeanDefinitionException；否则注入 null
      3. 若候选数 == 1：直接返回该 Bean
      4. 若候选数 > 1（determineAutowireCandidate 决策优先级）：
         ① @Qualifier（在步骤 1 已优先筛选限定名）
         ② @Primary（仅允许唯一一个标有 @Primary 的候选 Bean，多个会抛异常）
         ③ @Priority（jakarta.annotation.Priority，数值越小优先级越高）
         ④ 按字段名 / 构造器参数名与候选 Bean 名称精确匹配
         ⑤ 仍无法唯一确定 → 抛出 NoUniqueBeanDefinitionException
```

### 13.2.3 `@Autowired` vs `@Resource`

| 特性 | `@Autowired` | `@Resource` |
|------|-------------|-------------|
| 来源 | Spring 框架注解（`org.springframework.beans.factory.annotation`） | JSR-250 规范；**JDK 11（JEP 320）已将其从 JDK 中移除**，Spring 6 / Boot 3 迁至 **`jakarta.annotation.Resource`**（Boot 2.x 为 `javax.annotation.Resource`） |
| 底层处理器 | `AutowiredAnnotationBeanPostProcessor` | `CommonAnnotationBeanPostProcessor` |
| 查找策略 | 按类型查找；多候选时依次按 `@Qualifier` → `@Primary` → `@Priority` → 字段名匹配 | **未指定 `name`**：默认先按字段名/属性名查找，找不到再降级按类型查找；**显式指定 `name`**：**只按名称查找，找不到直接抛异常，绝不降级按类型查找** |
| 指定名称方式 | 配合 `@Qualifier("beanName")` | 直接使用 `name` 属性，如 `@Resource(name = "userDao")` |
| 构造器注入 | 支持 | 不支持（仅可用于字段和单参数 Setter 方法） |

---

## 13.3 AOP 与动态代理（JDK Proxy / CGLIB）

### 13.3.1 AOP 核心概念

| 概念 | 说明 |
|------|------|
| 切面（Aspect） | 横切关注点的模块化封装（如日志、事务、鉴权） |
| 连接点（Join Point） | 程序执行过程中的候选点（Spring AOP 仅支持**方法执行**级别） |
| 切入点（Pointcut） | 匹配连接点的表达式（如 `execution(* com.example.service.*.*(..))`、`@annotation(...)`） |
| 通知（Advice） | 在切入点执行的增强逻辑 |
| 织入（Weaving） | 将切面应用到目标对象并生成代理对象的过程（Spring AOP 为运行时织入） |

### 13.3.2 五种通知类型与执行顺序

```java
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.AfterThrowing;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

@Slf4j
@Aspect
@Component
public class LogAspect {

    /** 抽离公共切入点，避免重复编写表达式 */
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceMethods() {
    }

    @Before("serviceMethods()")
    public void before(JoinPoint jp) {
        log.debug("前置通知: {}", jp.getSignature().toShortString());
    }

    @After("serviceMethods()")
    public void after(JoinPoint jp) {
        log.debug("最终通知（无论是否异常均执行）: {}", jp.getSignature().toShortString());
    }

    @AfterReturning(pointcut = "serviceMethods()", returning = "result")
    public void afterReturning(Object result) {
        log.debug("返回通知: result={}", result);
    }

    @AfterThrowing(pointcut = "serviceMethods()", throwing = "ex")
    public void afterThrowing(Exception ex) {
        log.warn("异常通知: {}", ex.getMessage());
    }

    @Around("serviceMethods()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed(); // 执行目标方法
        } finally {
            // 放在 finally 中可确保目标方法抛异常时仍记录耗时；
            // 若直接写在 proceed() 之后且未 catch/finally，异常发生时后半段不会执行
            log.info("方法 {} 耗时: {}ms",
                    pjp.getSignature().toShortString(),
                    System.currentTimeMillis() - start);
        }
    }
}
```

**同一切面内通知执行顺序（Spring 5.2.7+ / Spring Boot 2.3+，含 Spring 6 / Boot 3）：**
- **正常执行**：`@Around` 前半段 → `@Before` → 目标方法 → `@AfterReturning` → `@After` → `@Around` 后半段
- **异常执行**：`@Around` 前半段 → `@Before` → 目标方法（抛异常） → `@AfterThrowing` → `@After` → `@Around` 的 `catch`/`finally` 块

> **版本差异提示**：在 Spring 5.2.7 之前的旧版本中，`@After` 会早于 `@AfterReturning` / `@AfterThrowing` 执行；Spring 5.2.7+ 已调整为 `@AfterReturning` / `@AfterThrowing` 先于 `@After`。另外，`@Around` 后半段代码**仅在放在 `try-catch` 或 `try-finally` 中**时才会于异常路径下执行。

### 13.3.3 AOP 代理创建时机与 JDK Proxy vs CGLIB

```text
BeanPostProcessor.postProcessAfterInitialization()
    └── AbstractAutoProxyCreator.wrapIfNecessary()
        ├── 匹配当前容器中的所有 Advisor（切面通知器）
        ├── 若存在匹配的 Advisor，则通过 ProxyFactory 创建代理对象：
        │   ├── Spring Framework 原生默认：proxyTargetClass = false（有接口用 JDK 代理，无接口用 CGLIB）
        │   ├── Spring Boot 2.0+ / 3.x 默认配置：spring.aop.proxy-target-class = true（优先用 CGLIB，可显式改为 false 关闭）
        │   └── 特例：无具体实现类的接口代理（如 MyBatis Mapper、JPA Repository）始终使用 JDK 动态代理
        └── 返回代理对象替换原始 Bean
```

| 对比维度 | JDK 动态代理 | CGLIB 动态代理（Spring 内置重新打包版） |
|----------|-------------|----------------------------------------|
| 实现原理 | 基于接口，运行时通过 `Proxy.newProxyInstance()` 生成接口实现类 | 基于继承，底层使用 ASM 字节码框架生成目标类的子类 |
| 目标类要求 | 必须实现至少一个接口（或本身就是无实现类的接口） | 无需实现接口 |
| 无法代理的场景 | 未在接口中声明的方法 | `final` 类（无法继承）、`final` / `private` / `static` 方法（无法重写） |
| 构造器调用 | 不额外调用目标类构造器 | Spring 通过 Objenesis 绕过构造器直接分配子类实例，避免无参构造限制 |
| 性能表现 | 代理类生成快；现代 JDK（17+）下方法反射经 JIT 优化后两者执行性能几乎持平 | 首次生成字节码略慢，通过 `FastClass` 索引直接调用方法 |
| Spring Boot 2.0+/3.x 行为 | 配置 `spring.aop.proxy-target-class=false` 且有接口时启用；无实现类接口必用 | 默认启用（`spring.aop.proxy-target-class=true`） |

### 13.3.4 `@Transactional` 声明式事务原理与 8 大高频失效场景

**底层原理**：`@Transactional` 本质是 Spring AOP 的典型应用。容器启动时 `ProxyTransactionManagementConfiguration` 注册事务切面，运行时由 `TransactionInterceptor` 拦截代理方法调用：
1. 方法执行前，通过 `PlatformTransactionManager` 获取数据库连接并关闭自动提交，同时借助 `TransactionSynchronizationManager` 将连接资源绑定到当前线程的 **`ThreadLocal`** 中；
2. 执行目标业务方法（方法内所有 JDBC/MyBatis 操作均从当前线程 `ThreadLocal` 复用同一连接）；
3. 若正常返回则提交事务；若抛出匹配回滚规则的异常则回滚事务；最后在 `finally` 中清理 `ThreadLocal` 并归还连接。

**8 大高频事务失效场景：**

| 序号 | 失效场景 | 原因剖析 | 解决方案 |
|------|----------|----------|----------|
| 1 | **方法非 `public` 修饰** | `AbstractFallbackTransactionAttributeSource` 默认只解析 `public` 方法的 `@Transactional` 元数据，`private`/`protected`/包私有方法返回 `null` | 将事务方法改为 `public` |
| 2 | **同类内部 `this` 自调用** | `this.innerMethod()` 直接调用原始对象方法，绕过了 Spring AOP 代理对象与 `TransactionInterceptor` | 拆分到独立 Service、注入自身代理 Bean（配合 `@Lazy`），或使用 `TransactionTemplate` |
| 3 | **异常被 `try-catch` 吞掉未抛出** | 异常未向外传播，事务拦截器误以为执行成功而直接提交 | 重新抛出异常，或在 `catch` 中手动调用 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |
| 4 | **`rollbackFor` 异常类型不匹配** | 默认仅对 **`RuntimeException` 和 `Error`** 回滚，抛出受检异常（如 `IOException`、`SQLException`）时不会回滚 | 显式声明 `@Transactional(rollbackFor = Exception.class)` |
| 5 | **数据库引擎不支持事务** | 例如 MySQL 表的存储引擎为 MyISAM（不支持 ACID 事务） | 将表引擎改为 **InnoDB** |
| 6 | **类或方法被 `final` / `static` 修饰** | CGLIB 无法继承 `final` 类或重写 `final` 方法，`static` 方法属于类无法被动态代理拦截 | 移除 `final` / `static` 修饰符 |
| 7 | **事务传播行为配置不当** | 如 `NOT_SUPPORTED`（以非事务运行并挂起外层事务）、`NEVER`（外层有事务直接抛异常）、`SUPPORTS`（外层无事务时不新建事务） | 根据业务诉求选用 `REQUIRED`（默认）或 `REQUIRES_NEW` |
| 8 | **方法内开启多线程异步执行** | 事务连接存储在当前线程的 `ThreadLocal` 中，新线程脱离了主线程的事务上下文，子线程的 DB 操作不在同一事务内，无法随主线程一起回滚 | 避免在单一本地事务内跨线程写库；或改用编程式事务/分布式事务/事件解耦 |

> 前提提醒：若目标对象本身未被 Spring 容器管理（如手动 `new` 出来，或类未加 `@Service`/`@Component`），自然没有代理对象，`@Transactional` 同样不会生效。

---

## 13.4 事件机制（ApplicationEvent）

Spring 事件机制基于观察者模式（`ApplicationEventMulticaster` 广播器），用于同一应用内的业务解耦（如订单创建后触发库存扣减、消息通知、积分发放）。

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.ApplicationEvent;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.context.event.EventListener;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

// 1. 方式一：继承 ApplicationEvent 定义事件
public class OrderCreatedEvent extends ApplicationEvent {
    private final Order order;

    public OrderCreatedEvent(Object source, Order order) {
        super(source);
        this.order = order;
    }

    public Order getOrder() {
        return order;
    }
}

// 1. 方式二（Spring 4.2+ 推荐）：直接使用普通 POJO / Java 17+ Record，Spring 会自动封装为 PayloadApplicationEvent
public record OrderPaidEvent(Long orderId, Long userId) {}

// 2. 发布事件
@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        // 保存订单到数据库...
        publisher.publishEvent(new OrderCreatedEvent(this, order));
    }
}

// 3. 监听事件
@Slf4j
@Component
public class OrderEventListener {

    /** 同步监听：与发布者在同一个线程、同一个事务内执行 */
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        log.info("同步处理订单创建事件: orderId={}", event.getOrder().getId());
    }

    /**
     * 异步监听：必须配合配置类上的 @EnableAsync 生效；
     * 生产环境强烈建议自定义线程池（指定 executor 名称），避免默认无界队列或无限制建线程风险
     */
    @Async("eventTaskExecutor")
    @EventListener
    public void onOrderCreatedAsync(OrderCreatedEvent event) {
        log.info("异步发送通知: orderId={}", event.getOrder().getId());
    }

    /**
     * 事务绑定监听器：确保仅在发布方数据库事务「成功提交后」才执行，
     * 避免出现事务回滚但短信/MQ 消息却已发出的不一致问题！
     */
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void afterOrderCommit(OrderCreatedEvent event) {
        log.info("订单事务已提交，发送 MQ/更新缓存: orderId={}", event.getOrder().getId());
    }

    /**
     * 注意：若在 AFTER_COMMIT 阶段还需要执行新的数据库写操作，
     * 必须声明 Propagation.REQUIRES_NEW 开启全新事务，因为原事务已提交关闭
     */
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void recordAuditLog(OrderCreatedEvent event) {
        log.info("新事务记录审计日志: orderId={}", event.getOrder().getId());
    }
}
```

> **实战注意事项：**
> - 使用 `@Async` 时，务必在配置类标注 `@EnableAsync` 并声明自定义 `ThreadPoolTaskExecutor`（核心线程数、最大线程数、有界队列、拒绝策略）；纯 Spring Framework 中默认的 `SimpleAsyncTaskExecutor` 每次都会创建新线程，高并发下极易引发 OOM。
> - `@TransactionalEventListener` 默认要求发布方处于活跃事务中；如果发布方可能没有事务仍希望监听器触发，需设置 `fallbackExecution = true`。

---

## 13.5 国际化与资源管理

### 13.5.1 国际化（`MessageSource`）

Spring 通过 `MessageSource` 接口提供多语言国际化（i18n）支持，`ApplicationContext` 本身继承了 `MessageSource`。常见实现类为 `ResourceBundleMessageSource` 和支持热重载的 `ReloadableResourceBundleMessageSource`。

**1. 在 `src/main/resources/i18n/` 下准备多语言资源文件：**

`messages_zh_CN.properties`：
```properties
order.created=订单 {0} 创建成功，实付金额 {1} 元
user.not.found=未找到 ID 为 {0} 的用户
```

`messages_en_US.properties`：
```properties
order.created=Order {0} created successfully, amount paid: {1}
user.not.found=User with ID {0} not found
```

**2. 配置与使用（结合 `LocaleContextHolder`）：**

```java
import java.nio.charset.StandardCharsets;
import java.util.Locale;
import org.springframework.context.MessageSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.i18n.LocaleContextHolder;
import org.springframework.context.support.ResourceBundleMessageSource;
import org.springframework.stereotype.Service;

@Configuration
public class I18nConfig {
    // Spring Boot 中也可直接在 application.yml 配置 spring.messages.basename=i18n/messages
    @Bean
    public MessageSource messageSource() {
        ResourceBundleMessageSource source = new ResourceBundleMessageSource();
        source.setBasenames("i18n/messages");
        source.setDefaultEncoding(StandardCharsets.UTF_8.name());
        source.setFallbackToSystemLocale(false);
        return source;
    }
}

@Service
public class I18nMessageService {
    private final MessageSource messageSource;

    public I18nMessageService(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    /** Web 请求中 DispatcherServlet 会通过 LocaleResolver 解析 Accept-Language 并绑定到 LocaleContextHolder */
    public String getMessage(String code, Object... args) {
        Locale locale = LocaleContextHolder.getLocale();
        return messageSource.getMessage(code, args, code, locale);
    }
}
```

### 13.5.2 资源抽象与加载（`Resource` & `ResourceLoader`）

JDK 原生的 `java.net.URL` 在读取类路径（classpath）或相对路径资源时不够统一。Spring 定义了 `Resource` 接口屏蔽底层存储差异：

| `Resource` 实现类 | 路径前缀 | 说明 |
|-------------------|----------|------|
| `ClassPathResource` | `classpath:` | 从类路径加载资源（位于 `src/main/resources` 或依赖 JAR 内） |
| `FileSystemResource` | `file:` | 从本地文件系统加载资源 |
| `UrlResource` | `http:` / `https:` / `ftp:` / `file:` | 通过 URL 访问网络或本地资源 |
| `ByteArrayResource` | 无 | 封装内存中的字节数组 |
| `InputStreamResource` | 无 | 封装已打开的 `InputStream`（仅支持单次读取） |

**`ResourceLoader` 与 `PathMatchingResourcePatternResolver`：**
- `ResourceLoader` 根据路径前缀自动选择对应的 `Resource` 实现（`ApplicationContext` 实现了其子接口 `ResourcePatternResolver`）。
- `PathMatchingResourcePatternResolver` 支持 Ant 风格通配符与 **`classpath*:`**（扫描所有 JAR 包及类路径目录，而 `classpath:` 仅返回第一个匹配的资源）。

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import org.springframework.core.io.Resource;
import org.springframework.core.io.ResourceLoader;
import org.springframework.core.io.support.PathMatchingResourcePatternResolver;
import org.springframework.stereotype.Component;

@Component
public class ResourceDemo {
    private final ResourceLoader resourceLoader;

    public ResourceDemo(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }

    /** 单资源加载：根据前缀自动选择 ClassPathResource / FileSystemResource / UrlResource */
    public String readSingleFile(String location) throws IOException {
        Resource resource = resourceLoader.getResource(location); // 如 "classpath:config/demo.txt"
        return resource.getContentAsString(StandardCharsets.UTF_8); // Spring 6 新增便捷方法
    }

    /** 通配符批量加载：扫描所有 classpath 与依赖 jar 中的 SQL 模板 */
    public Resource[] scanAllTemplates() throws IOException {
        PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
        return resolver.getResources("classpath*:templates/**/*.sql");
    }
}
```

---

## 13.6 Spring 循环依赖与三级缓存

### 13.6.1 什么是循环依赖

```java
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;
}
```

> **重要演进（Spring Boot 2.6+ / 3.x）**：从 **Spring Boot 2.6** 开始，官方默认**禁止循环依赖**（`spring.main.allow-circular-references=false`），遇到循环依赖会直接在启动阶段抛出 `BeanCurrentlyInCreationException`。
> 生产中优先建议通过**重构代码解耦**（抽离公共组件、使用事件机制）解决；若需临时兼容，可在某一方依赖上标注 **`@Lazy`** 延迟注入代理，不建议长期在配置文件开启 `spring.main.allow-circular-references=true`。

### 13.6.2 三级缓存底层结构

在 `DefaultSingletonBeanRegistry` 中定义了三级缓存（注意 `singletonFactories` 的底层类型是 **`HashMap`** 而非 `ConcurrentHashMap`，其并发访问由容器内部锁保障）：

```java
// 一级缓存（成品池）：存放完全初始化完成的单例 Bean
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

// 二级缓存（半成品池）：存放已实例化（或已提前生成 AOP 代理）但尚未完成初始化的早期 Bean 引用
private final Map<String, Object> earlySingletonObjects = new ConcurrentHashMap<>(16);

// 三级缓存（工厂池）：存放生成早期引用的 ObjectFactory（Lambda），用于按需延迟创建 AOP 代理
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);
```

### 13.6.3 解决流程（以 A → B → A 单例属性注入为例）

```text
1. 创建 A：
   ├── 反射实例化 A（尚未填充属性）
   ├── 将 A 的 ObjectFactory 放入三级缓存：
   │   singletonFactories.put("a", () -> getEarlyBeanReference("a", mbd, beanA))
   └── 属性填充 A，发现依赖 B → 触发 getBean("b")

2. 创建 B：
   ├── 反射实例化 B，并将 B 的 ObjectFactory 放入三级缓存
   └── 属性填充 B，发现依赖 A → 触发 getBean("a")

3. 获取 A（命中三级缓存）：
   ├── 依次查询 一级缓存(无) → 二级缓存(无) → 三级缓存(命中)
   ├── 调用 factory.getObject() → 执行 getEarlyBeanReference()：
   │   ├── 若 A 不需要 AOP 代理：直接返回原始 A 实例
   │   └── 若 A 需要 AOP 代理：提前创建代理对象，并将 beanName 记录到 earlyProxyReferences
   └── 将结果放入二级缓存 earlySingletonObjects，同时从三级缓存移除

4. B 完成注入与初始化：
   ├── B 注入 A 的早期引用，完成自身初始化与后置处理
   └── B 放入一级缓存 singletonObjects

5. A 继续完成后续流程：
   ├── A 拿到完整的 B 完成属性填充，执行 Aware / 初始化回调
   ├── postProcessAfterInitialization()：检查 earlyProxyReferences，
   │   若第 3 步已提前创建过代理则跳过，避免重复代理！
   ├── 从二级缓存取出早期暴露的引用（保证最终放入一级缓存的与 B 持有的是同一个代理对象）
   └── A 放入一级缓存 singletonObjects，清除二/三级缓存中的 A
```

### 13.6.4 为什么必须用三级缓存而不是两级？

这是一个常被答偏的经典面试题，需要从**去掉三级**和**去掉二级**两个维度同时解释：

1. **为什么不能去掉三级缓存（只留一级 + 二级）？**
   - 若在刚实例化完 A 就直接把原始对象放进二级缓存，那么一旦 A 需要 AOP 代理，B 注入的将是原始对象而不是代理对象；
   - 若在刚实例化完 A 就立即为所有 Bean 创建 AOP 代理再放进二级缓存，则会**破坏 Spring 正常的 Bean 生命周期**（无循环依赖时，AOP 代理应在属性填充与初始化完成后的 `postProcessAfterInitialization()` 中创建）。
   - 三级缓存通过 `ObjectFactory` 延迟执行 `getEarlyBeanReference()`：无循环依赖时不会提前代理；只有真正发生循环依赖时才按需提前创建代理，并借助 `AbstractAutoProxyCreator.earlyProxyReferences` 集合防止后续重复代理。
2. **为什么不能去掉二级缓存（只留一级 + 三级）？**
   - 当存在**多方循环依赖**（例如 `A → B → A` 且 `A → C → A`）时，若没有二级缓存存放 `factory.getObject()` 已经生成的早期代理对象，B 和 C 会分别调用三级缓存工厂，导致**重复生成多个不同的代理实例，破坏单例原则**。二级缓存确保整个循环链中所有依赖方拿到的是同一个早期引用。

### 13.6.5 哪些循环依赖无法通过三级缓存直接解决？

| 场景 | 能否直接解决 | 原因与处理方式 |
|------|-------------|----------------|
| 单例字段注入 / Setter 注入 | 支持（Boot 2.6+ 需显式开启或解耦） | 对象实例化后先暴露工厂到三级缓存，再填充属性 |
| 构造器注入 | **默认无法解决** | 实例化阶段就需要依赖对象，此时无法提前暴露工厂；但可在其中一方构造器参数加 **`@Lazy`** 注入延迟代理来打破循环 |
| `prototype` 作用域 | **无法解决** | 多例 Bean 不经过单例三级缓存 |
| 标注 `@Async` 的循环依赖 | **会报错** | `@Async` 由 `AsyncAnnotationBeanPostProcessor` 创建代理，它**未实现 `SmartInstantiationAwareBeanPostProcessor.getEarlyBeanReference()`**。三级缓存暴露给 B 的是原始对象，而 A 在 `postProcessAfterInitialization()` 中又生成了新的异步代理对象，最终 Spring 校验发现“早期暴露引用 ≠ 最终代理对象”，抛出 `BeanCurrentlyInCreationException`（解法：在注入方加 `@Lazy`） |

---

## 13.7 FactoryBean 与 BeanFactory 区别

- **`BeanFactory`**：Spring IoC 容器的根接口，负责读取 `BeanDefinition`、创建和管理所有 Bean（如 `DefaultListableBeanFactory`、`ApplicationContext`）。
- **`FactoryBean<T>`**：一个由容器管理的**特殊 Bean 接口**，用于封装复杂对象的自定义创建逻辑（典型应用：MyBatis 的 `MapperFactoryBean`、Spring 的 `ProxyFactoryBean`）。

```java
import org.springframework.beans.factory.FactoryBean;
import org.springframework.stereotype.Component;

@Component("myComplexObject")
public class MyFactoryBean implements FactoryBean<ComplexObject> {

    @Override
    public ComplexObject getObject() {
        // 自定义复杂的装配、代理或外部资源初始化逻辑
        return new ComplexObject();
    }

    @Override
    public Class<?> getObjectType() {
        return ComplexObject.class;
    }

    @Override
    public boolean isSingleton() {
        return true;
    }
}
// context.getBean("myComplexObject")  → 返回 getObject() 创建的 ComplexObject 实例
// context.getBean("&myComplexObject") → 返回 MyFactoryBean 工厂实例本身（前缀 BeanFactory.FACTORY_BEAN_PREFIX）
```

---

## 13.8 Spring 扩展点（BeanPostProcessor、BeanFactoryPostProcessor 等）

### 13.8.1 容器级扩展点（BeanFactory 级别）

```java
import org.springframework.beans.BeansException;
import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.beans.factory.config.BeanFactoryPostProcessor;
import org.springframework.beans.factory.config.ConfigurableListableBeanFactory;
import org.springframework.beans.factory.support.BeanDefinitionBuilder;
import org.springframework.beans.factory.support.BeanDefinitionRegistry;
import org.springframework.beans.factory.support.BeanDefinitionRegistryPostProcessor;
import org.springframework.stereotype.Component;

/**
 * 在标准 BeanFactoryPostProcessor 之前执行，常用于动态注册新的 BeanDefinition
 * （如 MyBatis 的 MapperScannerConfigurer）
 */
@Component
public class MyBeanDefinitionRegistryPostProcessor implements BeanDefinitionRegistryPostProcessor {

    @Override
    public void postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry) throws BeansException {
        BeanDefinition bd = BeanDefinitionBuilder
                .genericBeanDefinition(DynamicService.class)
                .getBeanDefinition();
        registry.registerBeanDefinition("dynamicService", bd);
    }

    /**
     * 注意：Spring 6.1+ 已为该方法提供默认空实现，
     * 显式重写可同时兼容 Spring 5.x / 6.0 及 Spring 6.1+
     */
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
        // 可进一步修改已注册的 BeanDefinition
    }
}

/**
 * 在所有 BeanDefinition 加载完成、Bean 实例化之前执行，用于修改 Bean 定义元数据
 * （如 PropertySourcesPlaceholderConfigurer 解析 ${...} 占位符）
 */
@Component
public class MyBeanFactoryPostProcessor implements BeanFactoryPostProcessor {

    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
        if (beanFactory.containsBeanDefinition("dynamicService")) {
            BeanDefinition bd = beanFactory.getBeanDefinition("dynamicService");
            bd.setLazyInit(true);
        }
    }
}
```

### 13.8.2 Bean 级扩展点

```java
import org.springframework.beans.BeansException;
import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.stereotype.Component;

@Component
public class MyBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
        // 初始化前增强（ApplicationContextAware、@PostConstruct 均在此阶段由内置处理器触发）
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
        // 初始化后增强（AOP 代理对象在此阶段返回）
        return bean;
    }
}
```

其他高频扩展接口：
- `InstantiationAwareBeanPostProcessor`：介入 Bean 实例化前后（`postProcessBeforeInstantiation` / `postProcessAfterInstantiation`）及属性注入（`postProcessProperties`）。
- `DestructionAwareBeanPostProcessor`：介入 Bean 销毁前（`@PreDestroy` 由此触发）。
- `SmartInitializingSingleton`：所有非懒加载单例 Bean 全部实例化并初始化完成后回调 `afterSingletonsInstantiated()`（适合做全局注册表汇总）。

### 13.8.3 核心扩展点完整触发时序

```text
1. ApplicationContextInitializer.initialize()                // Spring Boot 容器 refresh 前初始化上下文
2. BeanDefinitionRegistryPostProcessor.postProcessBeanDefinitionRegistry() // 动态注册 BeanDefinition
3. BeanFactoryPostProcessor.postProcessBeanFactory()         // 修改 BeanDefinition 元数据
4. InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation()    // 实例化前（可短路返回代理）
5. Bean 构造方法实例化（createBeanInstance）
6. InstantiationAwareBeanPostProcessor.postProcessAfterInstantiation()     // 实例化后
7. InstantiationAwareBeanPostProcessor.postProcessProperties()             // @Autowired / @Value / @Resource 注入
8. BeanNameAware / BeanClassLoaderAware / BeanFactoryAware                 // invokeAwareMethods()
9. BeanPostProcessor.postProcessBeforeInitialization()                     // 含 ApplicationContextAware、@PostConstruct
10. InitializingBean.afterPropertiesSet() → init-method                    // Bean 初始化
11. BeanPostProcessor.postProcessAfterInitialization()                     // AOP 代理包装
12. SmartInitializingSingleton.afterSingletonsInstantiated()               // 所有单例就绪后回调
13. ContextRefreshedEvent → ApplicationRunner / CommandLineRunner          // 容器刷新完成 & Boot 启动收尾
14. DestructionAwareBeanPostProcessor(@PreDestroy) → DisposableBean.destroy() → destroy-method // 容器关闭销毁
```

---

## 面试精选

### 1. Spring IoC 的原理？

IoC（控制反转）将对象的创建与依赖管理交给 Spring 容器。容器通过解析配置（注解 / Java Config / XML）生成 `BeanDefinition` 注册到 `BeanFactory`，再通过反射实例化 Bean、借助 `AutowiredAnnotationBeanPostProcessor` 与 `DefaultListableBeanFactory.resolveDependency()` 自动完成依赖注入，并管理单例 Bean 的完整生命周期。推荐优先使用构造器注入。

### 2. Bean 的生命周期？

实例化（`createBeanInstance`）→ 属性填充（`postProcessProperties()` 完成 `@Autowired`/`@Value`/`@Resource` 注入）→ 基础 Aware 回调（`invokeAwareMethods()` 回调 `BeanNameAware`/`BeanClassLoaderAware`/`BeanFactoryAware`）→ `BeanPostProcessor.postProcessBeforeInitialization()`（内部依次触发 `ApplicationContextAware` 和 `@PostConstruct`）→ 初始化（`InitializingBean.afterPropertiesSet()` → `init-method`）→ `BeanPostProcessor.postProcessAfterInitialization()`（AOP 代理创建）→ 就绪使用 → 容器关闭销毁（`@PreDestroy` → `DisposableBean.destroy()` → `destroy-method`；`prototype` Bean 的销毁不由容器管理）。

### 3. AOP 的实现原理？JDK 代理和 CGLIB 的区别？

Spring AOP 基于动态代理实现，通常在 `BeanPostProcessor.postProcessAfterInitialization()` 阶段由 `AbstractAutoProxyCreator` 创建代理对象。JDK 动态代理基于接口生成实现类，CGLIB 基于 ASM 继承目标类生成子类（无法代理 `final` 类和 `final`/`private`/`static` 方法）。Spring Framework 原生默认有接口走 JDK 代理、无接口走 CGLIB；**Spring Boot 2.0+（含 3.x）默认设置 `spring.aop.proxy-target-class=true` 优先使用 CGLIB**，但并非强制，可配置为 `false` 关闭；对于无实现类的纯接口（如 MyBatis Mapper）仍使用 JDK 动态代理。

### 4. Spring 怎么解决循环依赖？哪些场景无法解决？

通过三级缓存：一级缓存 `singletonObjects` 存成品单例，二级缓存 `earlySingletonObjects` 存早期引用，三级缓存 `singletonFactories`（底层为 `HashMap`）存 `ObjectFactory`。创建 A 实例化后先将工厂放入三级缓存，填充 B 时 B 反向从三级缓存获取 A 的早期引用并升入二级缓存，待 B 完成后 A 再完成初始化并进入一级缓存。
三级缓存支持**单例字段注入和 Setter 注入**；构造器注入默认无法解决，但配合 **`@Lazy`** 可打破循环；`prototype` 作用域不走缓存无法解决；`@Async` 因 `AsyncAnnotationBeanPostProcessor` 未实现 `getEarlyBeanReference()` 会导致早期暴露引用与最终代理不一致而报错。另外 **Spring Boot 2.6+ 默认禁止循环依赖**，推荐优先重构解耦。

### 5. 为什么需要三级缓存而不是两级？

- **不能去掉三级缓存**：如果实例化后就立即判断是否创建代理放入二级缓存，会破坏无循环依赖 Bean 的正常生命周期（正常代理应在初始化后的后置处理阶段创建）；三级缓存的 `ObjectFactory` 实现了**仅在发生循环依赖时按需提前代理**，并由 `earlyProxyReferences` 避免重复代理。
- **不能去掉二级缓存**：当存在多方循环依赖（如 `A` 同时被 `B` 和 `C` 依赖）时，没有二级缓存缓存已生成的早期引用，多次调用三级缓存工厂会重复创建不同代理对象，破坏单例语义。

### 6. `@Autowired` 和 `@Resource` 的区别？

`@Autowired` 是 Spring 注解，默认按类型注入，多候选时按 `@Qualifier` → `@Primary` → `@Priority` → 字段名顺序决策。`@Resource` 是 JSR-250 注解，JDK 11 已将其从标准库移除，Spring 6 / Boot 3 迁至 `jakarta.annotation.Resource`；未指定 `name` 时先按字段名查找、找不到再降级按类型查找，而**显式指定 `name` 时只按名称查找，绝不降级按类型查找**。

### 7. `@Transactional` 常见失效场景有哪些？

核心 8 大场景：① 方法非 `public`；② 同类内部 `this` 自调用绕过代理；③ `try-catch` 吞掉异常未抛出；④ 未配置 `rollbackFor = Exception.class` 导致受检异常不回滚；⑤ 数据库存储引擎不支持事务（如 MyISAM）；⑥ 类或方法被 `final`/`static` 修饰无法被 CGLIB 代理；⑦ 传播行为配置不当（如 `NOT_SUPPORTED`/`NEVER`）；⑧ 方法内开多线程异步操作脱离当前线程的 `ThreadLocal` 事务上下文。

### 8. FactoryBean 和 BeanFactory 的区别？

`BeanFactory` 是 Spring IoC 容器的根接口，负责创建和管理所有 Bean；`FactoryBean` 是一个特殊 Bean，通过 `getObject()` 封装复杂对象的自定义创建逻辑。调用 `getBean("name")` 返回的是 `FactoryBean.getObject()` 产出的对象，调用 `getBean("&name")` 才返回 `FactoryBean` 本身（如 MyBatis 的 `MapperFactoryBean`）。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十二章：Redis' %} ｜ ➡️ 下一篇：{% post_link '第十四章：SpringBoot' %}
