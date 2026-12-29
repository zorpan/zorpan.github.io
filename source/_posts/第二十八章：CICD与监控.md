---
title: CI/CD 流水线与监控告警体系
date: 2026-06-21 12:00:00
tags:
  - CI/CD
  - 监控
  - Prometheus
  - ELK
  - OpenTelemetry
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 28.1 Jenkins / GitHub Actions 流水线

**CI（持续集成）** 强调每次代码提交后自动执行静态检查、编译与单元测试，尽早暴露集成问题；**CD（持续交付 / 持续部署）** 强调将通过验证的制品打包为不可变镜像并自动化发布至测试、预发乃至生产环境，消除人工上线风险。

```text
代码提交 (Push / PR)
   │
   ▼
静态检查 (Checkstyle / SonarQube) ──► 单元测试 & 编译打包 (Maven / Gradle)
   │
   ▼（仅主分支 Push 触发）
构建容器镜像并推送仓库 (GHCR / Harbor) ──► 部署测试环境 & 集成测试 ──► 审批/灰度发布生产 (K8s / Helm)
```

### 28.1.1 GitHub Actions 生产级 Java 流水线

编写 GitHub Actions 工作流时，常见三个隐蔽缺陷：① 忘记登录镜像仓库且未写完整 Registry 路径；② `pull_request` 触发时也执行 `docker push` 导致 PR 误推镜像或权限失败；③ `mvn test` 后再执行 `mvn package` 重复编译且未开启 Maven 缓存。下面是修正后的规范示例：

```yaml
name: Java CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read
  packages: write   # 推送镜像到 GitHub Container Registry (GHCR) 所需权限

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 21 with Maven cache
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      # 合并测试与打包，避免重复编译；-B 开启批处理模式减少日志噪音
      - name: Build and run unit tests
        run: mvn -B clean package

      # 仅在主分支 push 时执行镜像登录、构建与推送，避免 PR 误推送
      - name: Log in to GitHub Container Registry
        if: github.event_name == 'push'
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        if: github.event_name == 'push'
        run: |
          # Docker 镜像名要求全小写；若仓库名均为小写也可直接使用 ghcr.io/${{ github.repository }}:${{ github.sha }}
          IMAGE_TAG="ghcr.io/${{ github.repository }}:${{ github.sha }}"
          IMAGE_TAG="${IMAGE_TAG,,}"
          docker build -t "$IMAGE_TAG" .
          docker push "$IMAGE_TAG"
```

### 28.1.2 Jenkins 声明式流水线（`Jenkinsfile`）

企业内网与私有化 Kubernetes 集群中，**Jenkins 声明式流水线（Declarative Pipeline）** 依然是主流选择，通过将 `Jenkinsfile` 纳入代码仓库实现 Pipeline as Code：

```groovy
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3.9'
    }

    environment {
        APP_NAME   = 'order-service'
        REGISTRY   = 'harbor.example.com/prod'
        IMAGE_TAG  = "${env.GIT_COMMIT.take(8)}-${env.BUILD_NUMBER}"
        FULL_IMAGE = "${REGISTRY}/${APP_NAME}:${IMAGE_TAG}"
    }

    options {
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn -B clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Code Quality Check') {
            steps {
                withSonarQubeEnv('SonarServer') {
                    sh 'mvn -B sonar:sonar'
                }
            }
        }

        stage('Build & Push Image') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'harbor-creds',
                    usernameVariable: 'HARBOR_USER',
                    passwordVariable: 'HARBOR_PASS'
                )]) {
                    sh '''
                        echo "$HARBOR_PASS" | docker login harbor.example.com -u "$HARBOR_USER" --password-stdin
                        docker build -t "$FULL_IMAGE" .
                        docker push "$FULL_IMAGE"
                    '''
                }
            }
        }

        stage('Deploy to K8s') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([file(credentialsId: 'k8s-prod-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        helm upgrade --install "$APP_NAME" ./charts/"$APP_NAME" \
                          --namespace prod --create-namespace \
                          --set image.tag="$IMAGE_TAG" \
                          --atomic --timeout 5m
                    '''
                }
            }
        }
    }

    post {
        failure {
            echo "流水线执行失败：${env.JOB_NAME} #${env.BUILD_NUMBER}，发送告警通知"
        }
        always {
            cleanWs()
        }
    }
}
```

### 28.1.3 主流 CI/CD 工具对比

| 维度 | GitHub Actions | Jenkins | GitLab CI/CD |
|-----|---------------|---------|--------------|
| **部署模式** | 云原生托管（也支持 Self-hosted Runner） | 自建主机或 K8s 动态 Agent | SaaS 或私有化 GitLab Runner |
| **生态插件** | Marketplace 丰富、YAML 声明简洁 | 1800+ 插件，高度可定制但维护成本较高 | 与代码仓库、制品库、Issue 深度一体 |
| **适用场景** | 开源项目、云上敏捷团队 | 企业内网复杂发布审批、异构旧系统 | 私有化全栈 DevOps 研发效能平台 |

---

## 28.2 日志体系（ELK / EFK Stack）

微服务拆分为几十个 Pod 后，登录单机用 `tail -f` 排查日志已不现实，必须构建**集中化、结构化、可关联 TraceId** 的日志平台。

### 28.2.1 ELK 与 EFK 架构演进

```text
传统高吞吐 ELK 架构（虚机/大规模流量削峰）：
Java App ──► Filebeat ──► Kafka（削峰缓冲）──► Logstash（过滤/解析）──► Elasticsearch ──► Kibana

云原生容器 EFK 架构（K8s DaemonSet 轻量采集）：
Java App (stdout JSON) ──► Fluent Bit / Fluentd（节点 DaemonSet）──► Elasticsearch ──► Kibana
```

**为什么容器环境更推荐 EFK（尤其是 Fluent Bit）？**

| 采集组件 | 实现语言 | 内存占用 | 核心特点与定位 |
|---------|---------|---------|---------------|
| **Logstash** | JRuby / JVM | 高（500MB~2GB+） | 插件与 Grok 解析能力极强，适合作为集中清洗节点，**不适合直接部署在每台业务宿主机** |
| **Filebeat** | Go | 低（几十 MB） | 轻量日志搬运工，擅长采集宿主机日志文件并转发至 Kafka/Logstash/ES |
| **Fluentd** | Ruby + C | 中（100~300MB） | CNCF 毕业项目，生态插件极丰富，原生支持 K8s 元数据注入（Pod/Namespace/Label） |
| **Fluent Bit** | C | 极低（几 MB~十几 MB） | Fluentd 轻量版，高性能低资源，已成为 K8s DaemonSet 容器日志采集的事实首选 |

### 28.2.2 结构化日志规范

- **统一输出 JSON 格式**：在 Spring Boot 中使用 `logstash-logback-encoder` 将日志输出为 JSON 到 `stdout`，包含 `timestamp`、`level`、`service`、`traceId`、`spanId`、`thread`、`logger`、`message`、`stack_trace`，免去 Logstash 正则解析（Grok）的昂贵 CPU 消耗。
- **日志级别纪律**：生产环境默认 `INFO`，仅对异常告警打 `ERROR`（业务校验失败如密码错误应打 `WARN`/`INFO` 避免告警风暴）；敏感字段（手机号、身份证、Token）必须统一脱敏。

### 28.2.3 MDC 链路日志：杜绝泄漏串号与异步透传

SLF4J 的 `MDC`（Mapped Diagnostic Context）底层基于 `ThreadLocal`。Web 容器（如 Tomcat）使用**线程池复用线程**，如果仅调用 `MDC.put(...)` 而不清理，下一个请求复用该线程时就会打印出上一个请求的 `traceId`（串号），甚至造成 `ThreadLocal` 内存泄漏。

**1. 同步 Web 请求的正确清理姿势（`try-finally`）：**

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TraceIdFilter extends OncePerRequestFilter {

    private static final String TRACE_ID_HEADER = "X-Trace-Id";
    private static final String MDC_TRACE_ID_KEY = "traceId";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        String traceId = request.getHeader(TRACE_ID_HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString().replace("-", "");
        }

        try {
            MDC.put(MDC_TRACE_ID_KEY, traceId);
            response.setHeader(TRACE_ID_HEADER, traceId);
            filterChain.doFilter(request, response);
        } finally {
            // 必须在 finally 中移除，防止 Tomcat 线程复用导致的 traceId 串号和内存泄漏
            MDC.remove(MDC_TRACE_ID_KEY);
        }
    }
}
```

**2. 异步线程池透传 MDC 方案：**

由于 `MDC` 基于普通 `ThreadLocal`，使用 `@Async`、`ExecutorService` 或 `CompletableFuture.supplyAsync` 提交任务到子线程时，`traceId` 会直接丢失。生产上有三种主流解法：

- **方案 A：Spring `TaskDecorator` 装饰器（轻量、无额外依赖）**

```java
@Configuration
public class AsyncThreadPoolConfig {

    @Bean("bizTaskExecutor")
    public ThreadPoolTaskExecutor bizTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("biz-async-");
        executor.setTaskDecorator(runnable -> {
            // 在主线程提交任务瞬间捕获当前 MDC 上下文快照
            Map<String, String> callerContext = MDC.getCopyOfContextMap();
            return () -> {
                Map<String, String> previousContext = MDC.getCopyOfContextMap();
                try {
                    if (callerContext != null) {
                        MDC.setContextMap(callerContext);
                    } else {
                        MDC.clear();
                    }
                    runnable.run();
                } finally {
                    // 执行完毕恢复子线程原有上下文，避免污染线程池
                    if (previousContext != null) {
                        MDC.setContextMap(previousContext);
                    } else {
                        MDC.clear();
                    }
                }
            };
        });
        executor.initialize();
        return executor;
    }
}
```

- **方案 B：阿里开源 `TransmittableThreadLocal`（TTL）**：通过 `TtlExecutors.getTtlExecutorService(...)` 或 Java Agent 无侵入包装所有线程池。
- **方案 C：Spring Boot 3 `Micrometer Context Propagation`（官方推荐）**：统一封装 `ContextSnapshotFactory`，同时解决 MDC、Trace Context 与 Reactor 响应式链路的跨线程上下文传播。

---

## 28.3 监控告警（Prometheus + Grafana）

日志擅长回答“**单次请求为什么报错**”，而指标监控（Metrics）擅长回答“**系统整体此刻是否健康、趋势是否恶化**”。云原生监控的黄金组合是 **Prometheus + Grafana + AlertManager**。

```text
Spring Boot App (/actuator/prometheus)
        ▲
        │ HTTP Pull（定期抓取，默认 15s）
        │
  Prometheus Server（TSDB 时序库 + PromQL 引擎 + 规则评估）
     ├──► Grafana（仪表盘可视化展示）
     └──► AlertManager（告警去重 / 分组 / 抑制 / 静默 ──► 企微 / 钉钉 / Slack / PagerDuty）
```

### 28.3.1 Spring Boot 3 集成 Micrometer & Prometheus

引入 Maven 依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

在 `application.yml` 中暴露指标端点，并开启 HTTP 请求耗时直方图分桶（用于跨实例精确聚合 P95/P99）：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    tags:
      application: ${spring.application.name}
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 50ms,100ms,200ms,500ms,1s,3s
```

业务自定义指标埋点示例（如统计订单创建量与支付处理耗时）：

```java
@Service
public class OrderMetricsService {

    private final Counter orderCreatedCounter;
    private final Timer paymentProcessTimer;

    public OrderMetricsService(MeterRegistry registry) {
        this.orderCreatedCounter = Counter.builder("biz_order_created_total")
                .description("订单创建总数")
                .tag("channel", "app")
                .register(registry);
        this.paymentProcessTimer = Timer.builder("biz_payment_duration_seconds")
                .description("支付处理耗时")
                .publishPercentileHistogram()
                .register(registry);
    }

    public void recordOrderCreated() {
        orderCreatedCounter.increment();
    }

    public void recordPayment(Runnable action) {
        paymentProcessTimer.record(action);
    }
}
```

### 28.3.2 Prometheus 四大核心指标类型

| 指标类型 | 语义特征 | 典型例子 | PromQL 常用函数 |
|---------|---------|---------|----------------|
| **Counter（计数器）** | 只增不减（仅在进程重启时归零） | HTTP 请求总数、异常总数、下单总量 | `rate()`、`increase()` |
| **Gauge（仪表盘）** | 可增可减的瞬时值 | JVM 堆内存使用量、当前活跃线程数、连接池活跃数 | `avg()`、`max()`、`min()` |
| **Histogram（直方图）** | 按预设桶（`le` bucket）累计观测次数，**支持多实例聚合求分位数** | HTTP 接口响应延迟分布、SQL 执行耗时 | `histogram_quantile()` + `sum by (le)` |
| **Summary（摘要）** | 在客户端直接计算好分位数（如 0.95/0.99），**无法跨多个 Pod 合并聚合** | 单机延迟分布监控 | 直接查询，不适合多实例集群求总 P99 |

### 28.3.3 实战 PromQL 查询（围绕 RED 方法）

面向微服务推荐 **RED 方法**（Rate 请求速率、Errors 错误率、Duration 响应延迟），面向底层资源辅以 **USE 方法**（Utilization 使用率、Saturation 饱和度、Errors 错误）：

```text
# 1. Rate：计算 order-service 过去 1 分钟的总 QPS
sum(rate(http_server_requests_seconds_count{application="order-service"}[1m]))

# 2. Errors：计算 5xx 服务端错误率（百分比）
100 * (
  sum(rate(http_server_requests_seconds_count{application="order-service", status=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_server_requests_seconds_count{application="order-service"}[5m])), 1e-9)
)

# 3. Duration：按接口 URI 聚合计算集群 P99 响应时间（秒）
histogram_quantile(
  0.99,
  sum by (le, uri) (rate(http_server_requests_seconds_bucket{application="order-service"}[5m]))
)

# 4. JVM 堆内存使用率（按实例统计）
100 * (
  sum by (instance) (jvm_memory_used_bytes{application="order-service", area="heap"})
  /
  sum by (instance) (jvm_memory_max_bytes{application="order-service", area="heap"})
)
```

### 28.3.4 AlertManager 告警规则示例

告警设计应遵循“**面向症状而非原因、避免抖动与告警风暴**”的原则，合理设置 `for` 持续窗口并配置 AlertManager 的分组（Grouping）、抑制（Inhibition，例如宿主机宕机时抑制其上所有 Pod 告警）与静默（Silence，发布变更窗口屏蔽噪音）：

```yaml
groups:
  - name: java-service-alerts
    interval: 30s
    rules:
      - alert: HighHttp5xxErrorRate
        expr: |
          (
            sum by (application) (rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
            /
            clamp_min(sum by (application) (rate(http_server_requests_seconds_count[5m])), 1e-9)
          ) > 0.01
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.application }} 5xx 错误率超过 1%"
          description: "服务 {{ $labels.application }} 过去 5 分钟 5xx 错误率达到 {{ $value | humanizePercentage }}，请立即排查！"

      - alert: HighHttpP99Latency
        expr: |
          histogram_quantile(
            0.99,
            sum by (le, application) (rate(http_server_requests_seconds_bucket[5m]))
          ) > 1.0
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.application }} P99 响应延迟超过 1s"
          description: "当前 P99 延迟为 {{ printf \"%.2f\" $value }}s，可能存在慢 SQL 或下游超时。"
```

---

## 28.4 APM 与分布式链路追踪（SkyWalking / Pinpoint / OpenTelemetry）

当一次用户下单经过网关 → 订单服务 → 库存服务 → 支付服务 → MySQL/Redis/MQ 等十余个节点时，需要 **APM（应用性能监控）与分布式链路追踪（Distributed Tracing）** 将跨进程调用串联成完整调用树，精准定位慢节点与异常源头。

### 28.4.1 分布式链路追踪核心概念

- **Trace（调用链）**：一次端到端请求经过的所有节点集合，由全局唯一的 `traceId` 串联。
- **Span（跨度）**：链路中的一个基本工作单元（一次 HTTP 调用、一次 RPC、一条 SQL 执行或一次 MQ 消费），包含 `spanId`、`parentSpanId`、起止时间戳、Tags（如 `http.status_code=200`）与异常事件 Logs。
- **Context Propagation（上下文传播）**：跨进程传递链路上下文的机制。目前行业统一标准是 **W3C Trace Context**，通过 HTTP 请求头 `traceparent: 00-<trace-id>-<parent-id>-<trace-flags>` 与 `tracestate` 传递，取代了早年各家私有头不互通的割裂局面。
- **Sampling（采样策略）**：全量采集高并发链路存储成本极高，因此需要采样：
  - **头部采样（Head-based Sampling）**：在入口网关决定是否采样（如 10%），实现简单但可能漏掉偶发慢请求；
  - **尾部采样（Tail-based Sampling）**：收集器缓存完整链路后再决策，**对报错或耗时 > 1s 的异常请求 100% 保留**，正常请求按低比例采样。

### 28.4.2 行业统一标准：OpenTelemetry 与 Spring Boot 3 Micrometer Tracing

云原生可观测性的三大支柱（**Metrics 指标、Logs 日志、Traces 链路**）正在全面向 **OpenTelemetry（OTel）** 收敛，通过统一的 OTLP 协议与 OTel Collector 解耦应用和后端存储（Jaeger / Tempo / Prometheus / SkyWalking）。

> **版本演进注意：** Spring Boot 3 已**正式废弃**旧版 Spring Cloud Sleuth，全面迁移至 **Micrometer Tracing** 门面，底层可无缝桥接 OpenTelemetry 或 Brave，并在日志中自动注入 `traceId` 与 `spanId`。

Spring Boot 3 接入 Micrometer Tracing + OpenTelemetry 示例：

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1   # 生产环境按需设置采样率（如 10%），开发调试可设 1.0
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

### 28.4.3 Apache SkyWalking 架构与 Java Agent 挂载

SkyWalking 是国内 Java 生态落地最广泛的 APM 平台，采用 **Java Agent + Byte Buddy 字节码增强** 实现**零代码侵入**埋点（自动拦截 Spring MVC、Dubbo、Feign、MyBatis/JDBC、Redis、Kafka 等主流组件）：

```text
Java App (+ SkyWalking Java Agent 字节码探针)
        │ gRPC 上报 Trace / Metrics / Profiling
        ▼
SkyWalking OAP Server（流式聚合分析、拓扑计算、告警）
        │
        ├──► BanyanDB / Elasticsearch（持久化存储）
        └──► SkyWalking UI（全链路拓扑、慢 SQL 排行、JVM 面板、线程剖析）
```

在容器或宿主机中只需在 `JAVA_OPTS` 挂载 Agent 参数即可生效：

```bash
java \
  -javaagent:/opt/skywalking-agent/skywalking-agent.jar \
  -Dskywalking.agent.service_name=order-service \
  -Dskywalking.collector.backend_service=skywalking-oap.observability:11800 \
  -XX:MaxRAMPercentage=75.0 \
  -jar /app/app.jar
```

### 28.4.4 主流 APM 与链路追踪方案对比

| 维度 | Apache SkyWalking | Pinpoint | OpenTelemetry + Tempo / Jaeger |
|-----|------------------|----------|-------------------------------|
| **探针方式** | Java Agent 字节码增强（无侵入，也兼容 OTLP） | Java Agent 字节码增强（无侵入） | OTel Java Agent 或 Micrometer Tracing SDK |
| **追踪粒度** | 服务/组件级（支持按需开启代码级 Profiling） | **方法调用栈级（极细粒度）**，排障直观但性能损耗略高 | 组件级 + 自定义 Span，标准开放 |
| **底层存储** | BanyanDB（自研时序库）/ Elasticsearch / MySQL | 强依赖 HBase（运维较重） | 对象存储（Grafana Tempo）或 ES/Cassandra（Jaeger） |
| **多语言与生态** | Java / Go / Node.js / Python / Envoy Mesh | 主要强在 Java / PHP / Node.js | **全语言云原生统一标准（CNCF 事实规范）** |
| **选型建议** | 国内 Java 微服务开箱即用首选，生态成熟 | 专注单链路方法级深度追踪的老牌 Java 团队 | 多语言云原生架构、希望与 Grafana/Prometheus 统一整合 |

---

## 面试精选

### 1. 一条完整的生产级 CI/CD 流水线包含哪些阶段？如何避免错误代码上线？

完整阶段包括：代码提交触发 → 静态规范与安全扫描（Checkstyle / SonarQube / 依赖漏洞扫描）→ 单元测试与构建打包 → 镜像构建与推送（仅主分支/Release Tag 推送，PR 只做校验）→ 自动化部署测试环境与冒烟/集成测试 → 人工审批或自动金丝雀灰度发布生产 → 发布后监控指标自动巡检，若 5xx 或 P99 异常则通过 `helm rollback` 或 `--atomic` 自动回滚。

### 2. 线上收到“下单接口 P99 延迟飙升 + 5xx 告警”，你的立体化排查思路是什么？

遵循 **Metrics（定范围）→ Traces（定节点）→ Logs（定根因）→ Profiling/Arthas（定代码）** 的四步法：
1. **看监控（Prometheus/Grafana）**：确认是单个 Pod 故障还是全集群故障，检查最近是否有发布变更、流量突增、JVM GC 停顿或数据库连接池打满。
2. **查链路（SkyWalking / OTel）**：筛选报错或耗时 > 1s 的 Trace，在调用树中直接锁定耗时瓶颈（例如是下游库存 RPC 超时，还是某条 SQL 走了全表扫描）。
3. **搜日志（ELK/EFK）**：用链路中的 `traceId` 一键串联该请求经过的所有微服务上下文日志，查看完整异常堆栈与入参。
4. **在线诊断（Arthas）**：若是代码内部死循环、锁竞争或隐蔽逻辑问题，使用 `arthas` 的 `thread -n 3`、`trace`、`watch` 命令定位具体行号，避免盲目重启丢失现场。

### 3. Prometheus 的 Pull 模型有什么优缺点？Histogram 和 Summary 的核心区别？

- **Pull 模型优势**：服务端掌控抓取频率、不容易被故障应用疯狂上报压垮；天然能通过 `up` 指标判断目标实例是否存活；与 K8s Service Discovery 无缝结合。缺点是对短生命周期离线任务（Batch Job）需额外借助 Pushgateway，且跨防火墙场景部署略繁琐。
- **Histogram vs Summary**：Summary 在客户端直接计算分位数，**无法对多台机器的 P99 求平均或再聚合**；Histogram 按桶统计计数，支持在 PromQL 中先 `sum by (le)` 合并整个微服务集群的所有 Pod 数据，再用 `histogram_quantile(0.99, ...)` 计算准确的全局 P99。

### 4. 在异步线程池场景下使用 MDC 记录 TraceId 会遇到什么问题？如何解决？

问题有两个：① **线程复用串号与内存泄漏**——Web 请求结束若未在 `finally` 中调用 `MDC.remove()`，后续请求复用该线程会错误继承旧 TraceId；② **跨线程上下文丢失**——`MDC` 基于 `ThreadLocal`，提交任务到线程池后子线程拿不到主线程的 TraceId。
解决方案：入口 Filter 严格用 `try-finally` 清理；异步线程池通过 Spring `TaskDecorator` 拷贝主线程 MDC 快照并在子线程 `finally` 还原，或使用 `TransmittableThreadLocal`、Spring Boot 3 的 `Micrometer Context Propagation` 实现全链路透传。

### 5. SkyWalking 的 Java Agent 为什么不需要修改业务代码就能采集链路？

JVM 启动时通过 `-javaagent` 参数在 `main()` 执行前回调 Agent 的 `premain()` 方法，利用 `java.lang.instrument.Instrumentation` 注册类文件转换器（`ClassFileTransformer`），在类加载阶段借助 **Byte Buddy** 动态修改目标框架类（如 Tomcat `CoyoteAdapter`、OkHttp、Feign、JDBC `PreparedStatement`）的字节码，在方法前后织入创建 Span、透传 W3C/SW8 Header 与统计耗时的逻辑，从而实现业务代码零侵入。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第二十七章：容器化与云原生' %} ｜ ➡️ 下一篇：{% post_link '第二十九章：软件架构设计' %}
