---
title: Spring Boot 深度解析：自动装配原理与启动流程
date: 2026-06-17 12:00:00
tags:
  - Spring Boot
  - 自动装配
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。本文以 **Spring Boot 3.x** 为主线，并清晰标注 **Spring Boot 2.x → 3.x** 的核心演进差异。

<!-- more -->

## 14.1 自动装配原理（@EnableAutoConfiguration 源码）

### 14.1.1 `@SpringBootApplication` 组合注解

```java
@SpringBootApplication
// 核心等价于以下三个注解的组合：
// @SpringBootConfiguration    标记当前类为 Spring Boot 配置类（本质是 @Configuration）
// @EnableAutoConfiguration    开启自动装配，导入自动配置类
// @ComponentScan              扫描主类所在包及其子包下的组件
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 14.1.2 `@EnableAutoConfiguration` 源码流程与版本演进

```text
@EnableAutoConfiguration
  ├── @AutoConfigurationPackage（注册主类所在包，供 JPA 实体 / MyBatis Mapper 等扫描使用）
  └── @Import(AutoConfigurationImportSelector.class)  // 实现 DeferredImportSelector，晚于用户配置类解析
        └── process() → getAutoConfigurationEntry()
              ├── 1. getCandidateConfigurations()：加载所有候选自动配置类
              │      ├── Spring Boot 2.6 及之前：
              │      │     SpringFactoriesLoader.loadFactoryNames(EnableAutoConfiguration.class, classLoader)
              │      │     读取 META-INF/spring.factories
              │      ├── Spring Boot 2.7（过渡版本）：
              │      │     同时兼容 META-INF/spring.factories（已弃用）与 AutoConfiguration.imports
              │      └── Spring Boot 3.0+（彻底移除 spring.factories 自动配置支持）：
              │            ImportCandidates.load(AutoConfiguration.class, getBeanClassLoader())
              │            仅读取 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
              ├── 2. removeDuplicates()：去重
              ├── 3. getExclusions()：移除 exclude / spring.autoconfigure.exclude 指定的排除类
              └── 4. configurationClassFilter.filter()：基于 META-INF/spring-autoconfigure-metadata.properties 预过滤
                     （通过 OnClassCondition / OnBeanCondition / OnWebApplicationCondition 快速剪枝，
                       无需加载不满足条件的类字节码，大幅提升启动速度）
```

**核心设计亮点：**
1. **为什么实现 `DeferredImportSelector`？**
   `AutoConfigurationImportSelector` 实现了 `DeferredImportSelector`（`ImportSelector` 的延迟子接口），保证 Spring 先解析完所有**用户自定义的 `@Configuration` 与 `@Bean`**，最后才处理自动配置类。这样自动配置类中的 `@ConditionalOnMissingBean` 才能准确感知用户是否已经自定义了同名/同类型 Bean，实现“用户配置优先，自动配置兜底”。
2. **两级条件过滤机制：**
   - **第一级（预过滤）**：在类加载前读取 `META-INF/spring-autoconfigure-metadata.properties`，通过 `AutoConfigurationImportFilter` 直接过滤掉类路径缺少依赖或非对应 Web 类型的候选类，避免无谓的反射与字节码加载；
   - **第二级（精确评估）**：对通过预过滤的配置类，解析其类与方法上的 `@Conditional*` 注解，按需将 `@Bean` 注册进 IoC 容器。

---

## 14.2 Starter 机制与自定义 Starter

Starter 是 Spring Boot“约定大于配置”的落地载体，本质是 **依赖聚合 + 自动装配** 的组合。

### 14.2.1 命名规范与双模块结构

- **命名规范**（官方强制区分，避免冲突）：
  - Spring Boot 官方 Starter：`spring-boot-starter-{name}`（如 `spring-boot-starter-web`、`spring-boot-starter-data-redis`）
  - 第三方 / 企业自定义 Starter：`{name}-spring-boot-starter`（如 `mybatis-spring-boot-starter`、`sms-spring-boot-starter`）
- **推荐双模块结构**：
  - `{name}-spring-boot-autoconfigure`：包含 `@ConfigurationProperties`、`@AutoConfiguration` 及 `AutoConfiguration.imports` 注册文件；
  - `{name}-spring-boot-starter`：空壳聚合模块（仅保留 `pom.xml`），统一引入 `autoconfigure` 模块与所需第三方库依赖。

```text
sms-spring-boot-starter-parent/
├── sms-spring-boot-autoconfigure/
│   ├── src/main/java/com/example/sms/
│   │   ├── SmsProperties.java
│   │   ├── SmsClient.java
│   │   └── SmsAutoConfiguration.java
│   ├── src/main/resources/META-INF/spring/
│   │   └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
│   └── pom.xml
└── sms-spring-boot-starter/
    └── pom.xml   # 聚合依赖 sms-spring-boot-autoconfigure 与底层 SDK
```

### 14.2.2 代码与注册实现（Spring Boot 3 规范）

**1. 引入配置元数据处理器（生成 IDEA 自动提示）**：在 `autoconfigure` 模块的 `pom.xml` 中加入 `spring-boot-configuration-processor`，编译时会自动生成 `META-INF/spring-configuration-metadata.json`：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

**2. 定义配置属性类、业务客户端与自动配置类：**

```java
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

@ConfigurationProperties(prefix = "sms")
public class SmsProperties {
    private boolean enabled = true;
    private String endpoint = "https://sms.example.com";
    private String apiKey;

    public boolean isEnabled() { return enabled; }
    public void setEnabled(boolean enabled) { this.enabled = enabled; }
    public String getEndpoint() { return endpoint; }
    public void setEndpoint(String endpoint) { this.endpoint = endpoint; }
    public String getApiKey() { return apiKey; }
    public void setApiKey(String apiKey) { this.apiKey = apiKey; }
}

public class SmsClient {
    private final String endpoint;
    private final String apiKey;

    public SmsClient(String endpoint, String apiKey) {
        this.endpoint = endpoint;
        this.apiKey = apiKey;
    }

    public String getEndpoint() { return endpoint; }
    public String getApiKey() { return apiKey; }
}

@AutoConfiguration
@ConditionalOnClass(SmsClient.class)
@ConditionalOnProperty(prefix = "sms", name = "enabled", havingValue = "true", matchIfMissing = true)
@EnableConfigurationProperties(SmsProperties.class)
public class SmsAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean // 用户未自定义 SmsClient 时才由 Starter 创建默认实例
    public SmsClient smsClient(SmsProperties properties) {
        return new SmsClient(properties.getEndpoint(), properties.getApiKey());
    }
}
```

**3. 注册自动配置类：**

- **Spring Boot 2.7+ / 3.x**（推荐且 Boot 3 唯一方式）：创建 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，每行一个全限定类名：

```text
com.example.sms.SmsAutoConfiguration
```

- **仅需兼容 Spring Boot 2.6 及以下时**：额外提供 `META-INF/spring.factories`：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.sms.SmsAutoConfiguration
```

---

## 14.3 Spring Boot 启动流程详解

```text
SpringApplication.run(Application.class, args) 完整启动流程：

阶段一：构造 SpringApplication 实例（new SpringApplication(primarySources)）
├── 1. 保存主配置类（primarySources）
├── 2. 推断 Web 应用类型（WebApplicationType.deduceFromClasspath()）：
│      ├── SERVLET：类路径存在 Spring MVC（DispatcherServlet）
│      ├── REACTIVE：类路径存在 Spring WebFlux 且无 Servlet
│      └── NONE：普通非 Web 应用
├── 3. 从 META-INF/spring.factories 加载扩展组件：
│      ├── BootstrapRegistryInitializer（启动上下文初始化器）
│      ├── ApplicationContextInitializer（容器刷新前初始化器）
│      └── ApplicationListener（应用事件监听器）
│      （注意：SpringApplicationRunListener 并非在构造方法加载，而是在 run() 中加载）
└── 4. 推断主应用启动类（deduceMainApplicationClass）

阶段二：执行 run(args) 方法
├── 1. 启动计时器，创建 DefaultBootstrapContext 并回调 BootstrapRegistryInitializer
├── 2. 配置 headless 模式（java.awt.headless=true）
├── 3. 调用 getRunListeners(args)：从 META-INF/spring.factories 加载 SpringApplicationRunListener
│      （默认实现为 EventPublishingRunListener），发布 ApplicationStartingEvent
├── 4. 准备环境 prepareEnvironment()：
│      └── 封装命令行参数、系统属性、环境变量、application.yml/.properties，发布 ApplicationEnvironmentPreparedEvent
├── 5. 打印 Banner
├── 6. 创建 ApplicationContext 容器（createApplicationContext()）：
│      ├── SERVLET  → AnnotationConfigServletWebServerApplicationContext
│      ├── REACTIVE → AnnotationConfigReactiveWebServerApplicationContext
│      └── NONE     → AnnotationConfigApplicationContext
├── 7. 准备容器 prepareContext()：
│      ├── 关联 Environment，执行所有 ApplicationContextInitializer
│      ├── 发布 ApplicationContextInitializedEvent
│      ├── 加载主配置类的 BeanDefinition（如 Application.class）
│      └── 发布 ApplicationPreparedEvent
├── 8. 刷新容器 refreshContext() → 调用 AbstractApplicationContext.refresh()（核心）：
│      ├── invokeBeanFactoryPostProcessors()：解析 @Configuration、执行 @ComponentScan 与自动装配
│      ├── registerBeanPostProcessors()：注册所有 BeanPostProcessor
│      ├── initMessageSource() / initApplicationEventMulticaster()：国际化与事件广播器
│      ├── onRefresh()：创建嵌入式 WebServer（Tomcat / Jetty / Undertow），此时尚未启动端口监听！
│      ├── finishBeanFactoryInitialization()：实例化所有非懒加载的单例 Bean
│      └── finishRefresh()：触发 LifecycleProcessor.onRefresh()
│            └── 调用 WebServerStartStopLifecycle.start() → 真正启动 WebServer 并开始监听端口！
├── 9. afterRefresh()（扩展钩子）
├── 10. 发布 ApplicationStartedEvent
├── 11. 调用 ApplicationRunner / CommandLineRunner（按 @Order 顺序执行启动后任务）
├── 12. 发布 ApplicationReadyEvent（应用完全就绪，可对外提供服务）
└── 13. 返回 ApplicationContext
```

> **源码细节辨析：**
> 很多资料误以为嵌入式 Tomcat 是在 `onRefresh()` 里就开始对外监听端口的。实际上在 Spring Boot 2.3+ / 3.x 中，`onRefresh()` 的 `createWebServer()` 只负责**创建并初始化 WebServer 实例**；真正的端口绑定与启动监听发生在所有单例 Bean 全部就绪后的 **`finishRefresh()` → `WebServerStartStopLifecycle.start()`** 中，从而避免了 Bean 尚未初始化完成就有流量打入的问题。

---

## 14.4 条件注解（@Conditional 系列）

Spring Boot 的按需装配完全建立在 Spring 4 引入的 `@Conditional` 元注解之上，所有内置条件注解均继承自 `SpringBootCondition`。

| 条件注解 | 生效条件 | 典型用途 |
|---------|----------|----------|
| `@ConditionalOnClass` | 类路径中存在指定类 | 仅当引入某 SDK（如 Redis、Jackson）时启用自动配置 |
| `@ConditionalOnMissingClass` | 类路径中不存在指定类 | 降级或互斥配置 |
| `@ConditionalOnBean` | 容器中存在指定类型/名称的 Bean | 依赖某基础 Bean 存在才注册增强组件 |
| `@ConditionalOnMissingBean` | 容器中不存在指定类型/名称的 Bean | **最常用**：允许用户自定义 Bean 覆盖默认实现 |
| `@ConditionalOnSingleCandidate` | 容器中指定类型只有一个 Bean（或有唯一 `@Primary`） | 如 `JdbcTemplate` 依赖唯一 `DataSource` |
| `@ConditionalOnProperty` | 指定配置属性存在且值匹配 | 通过开关（如 `feature.enabled=true`）控制功能启停 |
| `@ConditionalOnResource` | 类路径或指定位置存在对应资源文件 | 如存在特定证书或配置文件时装配 |
| `@ConditionalOnWebApplication` | 当前为 Web 应用（可细分 `SERVLET` / `REACTIVE`） | Web MVC / WebFlux 自动配置 |
| `@ConditionalOnNotWebApplication` | 当前为非 Web 应用 | 批处理/命令行应用专用配置 |
| `@ConditionalOnExpression` | SpEL 表达式求值为 `true` | 复杂组合条件判断 |

> **自动配置类顺序控制**：由于 `@ConditionalOnBean` / `@ConditionalOnMissingBean` 依赖其他自动配置类的执行先后，Spring Boot 3 推荐使用 `@AutoConfiguration(after = DataSourceAutoConfiguration.class)` 或 `@AutoConfiguration(before = ...)` 显式声明配置类加载顺序（替代旧版独立的 `@AutoConfigureAfter` / `@AutoConfigureBefore`）。

---

## 14.5 配置加载机制与多环境管理

### 14.5.1 配置加载优先级（从高到低）

```text
1. 命令行参数：--server.port=8080
2. SPRING_APPLICATION_JSON（环境变量或系统属性中内联的 JSON）
3. ServletConfig / ServletContext 初始化参数、JNDI 属性
4. Java 系统属性：-Dserver.port=8080
5. 操作系统环境变量：SERVER_PORT=8080
6. 外部目录的 application-{profile}.properties / .yml
7. 包内 classpath 的 application-{profile}.properties / .yml
8. 外部目录的 application.properties / .yml
9. 包内 classpath 的 application.properties / .yml
10. @Configuration 类上的 @PropertySource
11. 默认属性：SpringApplication.setDefaultProperties()
```

**同级配置文件查找目录与扩展名优先级（从高到低）：**
- **外部优先于内部**：`file:./config/*/` → `file:./config/` → `file:./` → `classpath:/config/` → `classpath:/`（方便容器化/运维外挂配置覆盖打进 JAR 包的默认配置）。
- **扩展名优先级**：同一目录下，**`.properties` 优先级高于 `.yml` / `.yaml`**（即 `application.properties` 会覆盖 `application.yml` 中的同名键）。

### 14.5.2 多环境管理（Profiles）

**方式一：拆分为独立文件（生产强烈推荐，职责清晰）**

`application.yml`（公共配置与默认激活环境）：
```yaml
spring:
  application:
    name: order-service
  profiles:
    active: dev # 生产部署通常通过环境变量 SPRING_PROFILES_ACTIVE=prod 覆盖
```

`application-dev.yml`：
```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/dev_db?useSSL=false&serverTimezone=Asia/Shanghai
```

`application-prod.yml`：
```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://prod-db.internal:3306/prod_db?useSSL=true&serverTimezone=Asia/Shanghai
```

**方式二：单文件多文档 YAML（Spring Boot 2.4+ / 3.x 规范）**

若将多环境写在同一个 `application.yml` 中，必须使用 `---` 分隔文档，并通过 **`spring.config.activate.on-profile`** 指定所属环境（注意：旧版 `spring.profiles` 属性在 Boot 2.4 起已弃用，Boot 3 中已彻底移除）：

```yaml
spring:
  profiles:
    active: dev
---
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8080
---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 80
```

---

## 14.6 Actuator 监控与健康检查

### 14.6.1 生产安全配置与 K8s 探针

> **安全红线警示**：生产环境**严禁**配置 `management.endpoints.web.exposure.include: "*"`！全量暴露会把 `/actuator/env`（可能含密钥/凭据）、`/actuator/heapdump`（可直接下载完整堆内存转储）、`/actuator/beans`、`/actuator/mappings`、`/actuator/shutdown` 等高危端点暴露给外部攻击者。

**生产推荐配置**（最小暴露 + 独立内网管理端口 + 探针开启 + 鉴权）：

```yaml
management:
  server:
    port: 8081                 # 独立监控端口，网关/防火墙禁止公网访问
    address: 127.0.0.1         # 仅允许内网/本机 Prometheus 与探针采集（K8s 内可绑定 Pod 内网 IP）
  endpoints:
    web:
      exposure:
        include: health,info,prometheus  # 仅按需暴露必要端点，严禁 "*"
  endpoint:
    health:
      show-details: when-authorized      # 仅授权用户可见健康详情，避免泄露组件拓扑
      probes:
        enabled: true                    # 开启 K8s 存活/就绪探针端点
```

常用核心端点：
- `/actuator/health`：总体健康状态（`UP` / `DOWN` / `OUT_OF_SERVICE`）
- `/actuator/health/liveness`：Kubernetes **存活探针（Liveness Probe）**，失败时由 K8s 重启 Pod
- `/actuator/health/readiness`：Kubernetes **就绪探针（Readiness Probe）**，失败时从 Service 摘除流量而不重启 Pod
- `/actuator/prometheus`：Micrometer 暴露给 Prometheus 抓取的指标数据
- `/actuator/info`：应用版本、Git 提交等元数据信息

### 14.6.2 自定义 `HealthIndicator`

```java
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class ThirdPartyApiHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        try {
            boolean reachable = checkRemoteGateway();
            if (reachable) {
                return Health.up()
                        .withDetail("gateway", "payment-gateway")
                        .withDetail("status", "reachable")
                        .build();
            }
            return Health.down()
                    .withDetail("gateway", "payment-gateway")
                    .withDetail("reason", "ping timeout")
                    .build();
        } catch (Exception ex) {
            return Health.down(ex).build();
        }
    }

    private boolean checkRemoteGateway() {
        // 实际项目中可执行轻量级心跳探活
        return true;
    }
}
```

### 14.6.3 Spring Boot 2.x → 3.x 核心升级要点

| 升级维度 | Spring Boot 2.x | Spring Boot 3.x |
|----------|-----------------|-----------------|
| JDK 基线 | JDK 8 / 11 / 17 | 最低要求 **JDK 17+**（基于 Spring Framework 6） |
| Jakarta EE 命名空间 | `javax.*`（Servlet、Validation、JPA、Annotation） | 全面迁至 **`jakarta.*`**（`jakarta.servlet.*`、`jakarta.validation.*`、`jakarta.persistence.*` 等） |
| 自动配置注册文件 | `META-INF/spring.factories`（2.7 起过渡双支持） | 彻底移除 `spring.factories` 自动配置支持，仅支持 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |
| 云原生与 AOT | 需引入实验性 Spring Native | 原生内置 **AOT 编译与 GraalVM Native Image** 支持，冷启动毫秒级 |
| 可观测性（Observability） | Spring Cloud Sleuth + Micrometer | 统一升级为 **Micrometer Observation API**（Metrics + Tracing 一体化） |
| 常见破坏性变更 | 路由末尾斜杠默认兼容；支持 `WebSecurityConfigurerAdapter` | 末尾斜杠默认不自动匹配；Spring Security 6 彻底移除 `WebSecurityConfigurerAdapter`，改用 `SecurityFilterChain` Bean |

---

## 面试精选

### 1. Spring Boot 自动装配的原理？

`@EnableAutoConfiguration` 通过 `@Import` 导入实现了 `DeferredImportSelector` 的 `AutoConfigurationImportSelector`（确保自动配置晚于用户自定义配置类解析）。加载候选自动配置类的方式经历了演进：**Boot 2.6 及前**通过 `SpringFactoriesLoader.loadFactoryNames()` 读取 `META-INF/spring.factories`；**Boot 2.7** 过渡双支持；**Boot 3.0+** 彻底移除 `spring.factories` 自动配置支持，改为由 `ImportCandidates.load(AutoConfiguration.class, classLoader)` 读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`。随后经去重、排除、基于 `spring-autoconfigure-metadata.properties` 的快速预过滤及 `@Conditional*` 条件注解精确评估，将满足条件的 Bean 注册进容器。

### 2. `@SpringBootApplication` 包含哪些注解？

核心由三个注解组成：`@SpringBootConfiguration`（标记配置类）、`@EnableAutoConfiguration`（开启自动装配，导入 `AutoConfigurationImportSelector` 与 `@AutoConfigurationPackage`）、`@ComponentScan`（扫描主类所在包及其子包下的组件）。

### 3. Spring Boot 的启动流程？

分为两阶段：① 构造 `SpringApplication`：推断应用类型（`SERVLET`/`REACTIVE`/`NONE`），从 `spring.factories` 加载 `BootstrapRegistryInitializer`、`ApplicationContextInitializer`、`ApplicationListener`；② 执行 `run()`：通过 `getRunListeners()` 加载 `SpringApplicationRunListener` → 准备 `Environment` → 创建对应类型的 `ApplicationContext` → `prepareContext()` 加载主类定义 → `refreshContext()` 执行 `refresh()`（解析自动配置、`onRefresh()` 创建嵌入式 WebServer、实例化所有非懒加载单例 Bean、`finishRefresh()` 通过 `WebServerStartStopLifecycle.start()` 真正启动端口监听）→ 执行 `ApplicationRunner`/`CommandLineRunner` → 发布 `ApplicationReadyEvent`。

### 4. 怎么自定义一个 Starter？

遵循 `{name}-spring-boot-starter` 命名规范，推荐拆分为 `autoconfigure` + `starter` 双模块：1）创建 `@ConfigurationProperties` 配置属性类，并引入 `spring-boot-configuration-processor` 生成配置提示元数据；2）编写 `@AutoConfiguration` 自动配置类，结合 `@ConditionalOnClass`、`@ConditionalOnProperty`、`@ConditionalOnMissingBean` 按需注册 Bean；3）在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中注册自动配置类全限定名（如需兼容 Boot 2.6 及前再补 `spring.factories`）；4）由空壳 starter 模块聚合依赖供业务方引入。

### 5. `@Conditional` 注解的作用？

`@Conditional` 是 Spring Boot 按需装配的核心，只有当条件判断为 `true` 时，目标配置类或 `@Bean` 方法才会生效。高频注解包括 `@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty`、`@ConditionalOnWebApplication`、`@ConditionalOnSingleCandidate` 等，配合 `DeferredImportSelector` 实现了“默认装配 + 用户可覆盖”的设计。

### 6. Spring Boot 配置文件的加载优先级与多环境管理？

加载优先级从高到低：命令行参数 > `SPRING_APPLICATION_JSON` > Java 系统属性（`-D`）> 环境变量 > 外部 `application-{profile}` > 内部 `application-{profile}` > 外部 `application` > 内部 `application` > `@PropertySource` > 默认属性。其中外部目录（`./config/`、`./`）高于 `classpath:/`，同目录下 `.properties` 高于 `.yml`。多环境推荐使用独立 `application-{profile}.yml` 文件，单文件多文档场景在 Boot 2.4+/3.x 中需使用 `spring.config.activate.on-profile` 指定环境。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十三章：SpringFramework' %} ｜ ➡️ 下一篇：{% post_link '第十五章：SpringMVC' %}
