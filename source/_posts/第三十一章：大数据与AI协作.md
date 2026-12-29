---
title: 大数据生态与 AI 协作实践
date: 2026-06-22 14:00:00
tags:
  - 大数据
  - Flink
  - AI
  - Spring AI
  - RAG
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。

<!-- more -->

## 31.1 Java 与大数据生态（Hadoop、Spark、Flink 入门）

Java / JVM 生态是大数据基础设施的绝对基石——Hadoop、HBase、Kafka、Spark、Flink、Elasticsearch 等核心引擎几乎全部运行在 JVM 之上。业务后端工程师理解大数据生态的边界与实时流计算原理，有助于做好数据同步（CDC）、实时风控、实时数仓与业务系统的协同设计。

### 31.1.1 三大生态全景与演进现状

```text
Hadoop 生态（离线存储与批处理基石）：
├── HDFS         分布式文件系统（高吞吐大文件存储）
├── YARN         集群资源调度管理器
├── MapReduce    初代离线批处理引擎（落盘多、延迟高，已逐步被 Spark/Tez 取代）
└── Hive         数据仓库工具（将 SQL 转化为分布式计算作业）

Spark 生态（内存计算与统一批流引擎）：
├── Spark Core             基于 RDD 的分布式内存计算引擎
├── Spark SQL              结构化数据批处理主力（Catalyst 优化器）
├── Structured Streaming   【推荐】基于 DataFrame/Dataset 的统一流批处理引擎
├── Spark Streaming        【已标记 Legacy/Deprecated】旧版 DStream 微批 API，新项目勿用
└── Spark MLlib            分布式机器学习库

Flink 生态（事件驱动的实时计算事实标准）：
├── DataStream API         流批一体的核心底层编程 API（支持 BATCH / STREAMING 模式）
├── Table API & Flink SQL  声明式流批统一 SQL 引擎（日常实时数仓开发主力）
├── State & Checkpoint     分布式状态管理与 Chandy-Lamport 容错快照
├── Flink CEP              复杂事件处理（实时风控、异常规则匹配）
└── Flink CDC              基于 Debezium 无锁读取数据库 Binlog 实现实时入湖/入仓
```

> **API 演进提醒：**
> 1. **Spark**：旧版 `Spark Streaming (DStream)` 已在 Spark 3.4+ 被官方标记为 **Legacy / Deprecated**，官方统一推荐使用 **Structured Streaming**。
> 2. **Flink**：旧版纯批处理 **`DataSet API` 已在 Flink 1.18+ 正式废弃并在 Flink 2.0 中移除**，批流一体全面统一至 `DataStream API`（通过 `RuntimeExecutionMode.BATCH` / `STREAMING` 切换）与 `Table API / Flink SQL`。

### 31.1.2 核心框架对比与 Exactly-Once 严谨语义

| 框架 | 处理模型 | 典型延迟 | 吞吐量 | Exactly-Once 语义说明 | 核心场景 |
|-----|---------|---------|-------|---------------------|---------|
| **MapReduce** | 磁盘离线批处理 | 分钟~小时级 | 高 | 批作业失败重算天然保证结果一致 | 遗留超大规模离线 ETL |
| **Spark Structured Streaming** | 微批（Micro-Batch）为主，可选连续模式 | 百毫秒~秒级 | 极高 | 需 Source 可重放 + Checkpoint + Sink 幂等/原子提交 | 离线数仓、T+1 / 近实时 ETL、机器学习 |
| **Apache Flink** | 原生事件驱动逐条流处理 | **毫秒级** | 高 | **端到端 Exactly-Once** 依赖：可重放 Source + Checkpoint Barrier + 两阶段提交/幂等 Sink | 实时大屏、实时风控、实时推荐、CDC 同步 |

> **面试避坑：流处理框架的 Exactly-Once 并不是“开箱自动实现”！**
> Flink 引擎自身通过 **Chandy-Lamport 分布式快照算法（Checkpoint Barrier）** 只能保证**框架内部状态**的精确一次；要实现**端到端（End-to-End）Exactly-Once**，必须同时满足三个条件：
> 1. **Source 支持数据重放**：如 Kafka 能按 Checkpoint 保存的 Offset 回溯消费；
> 2. **引擎内部开启 Checkpoint**：出现故障时将算子状态回滚至最近一次成功快照；
> 3. **Sink 支持幂等写入或两阶段提交（2PC）**：例如写入支持事务的 `KafkaSink`（`DeliveryGuarantee.EXACTLY_ONCE`）或按主键 `UPSERT` 幂等写入数据库/Redis。

### 31.1.3 Flink DataStream 最小可运行 WordCount 示例

以下示例基于现代 Flink 1.18+ / 1.20 DataStream API（使用 Lambda 时通过 `.returns(...)` 显式声明类型以绕过 Java 泛型擦除限制）：

```java
import org.apache.flink.api.common.typeinfo.Types;
import org.apache.flink.api.java.tuple.Tuple2;
import org.apache.flink.streaming.api.datastream.DataStream;
import org.apache.flink.streaming.api.environment.StreamExecutionEnvironment;
import org.apache.flink.util.Collector;

public class FlinkWordCountJob {

    public static void main(String[] args) throws Exception {
        // 1. 获取流执行环境（本地自动启动 MiniCluster，提交集群自动对接 YARN/K8s）
        StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
        env.setParallelism(2);

        // 2. 构造数据源（生产环境通常替换为 KafkaSource）
        DataStream<String> textStream = env.fromData(
                "java flink realtime stream",
                "flink stream processing with java",
                "java spring ai rag"
        );

        // 3. 分词、按单词分组并实时累加统计
        DataStream<Tuple2<String, Integer>> counts = textStream
                .flatMap((String line, Collector<Tuple2<String, Integer>> out) -> {
                    for (String word : line.toLowerCase().split("\\s+")) {
                        if (!word.isEmpty()) {
                            out.collect(Tuple2.of(word, 1));
                        }
                    }
                })
                .returns(Types.TUPLE(Types.STRING, Types.INT))
                .keyBy(tuple -> tuple.f0)
                .sum(1);

        // 4. 输出结果并触发作业执行
        counts.print();
        env.execute("Flink DataStream WordCount");
    }
}
```

---

## 31.2 Java 接入 AI 能力（LangChain4j / Spring AI）

在大模型应用爆发的今天，Java 后端不再需要为了调 LLM 强行重写一套 Python 服务。借助 **Spring AI 1.0 GA** 与 **LangChain4j 1.0**，Java 团队可以直接复用现有的权限体系、分布式事务、可观测性与企业微服务资产，快速落地智能问答、Agent 工具调用与企业知识库。

### 31.2.1 Spring AI 1.0 GA 实战（对话、流式输出、RAG、Tool Calling 与 MCP）

Spring AI 1.0 GA 已将向量检索 Advisor 拆分为独立模块，使用 `QuestionAnswerAdvisor` 时需引入对应依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-advisors-vector-store</artifactId>
</dependency>
```

**1. 完整可编译的 `AIController`（普通对话 + SSE 流式输出 + RAG + Tool Calling）：**

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.vectorstore.QuestionAnswerAdvisor;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

@RestController
@RequestMapping("/api/ai")
public class AIController {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final OrderTools orderTools;

    public AIController(ChatClient.Builder builder,
                        VectorStore vectorStore,
                        OrderTools orderTools) {
        this.chatClient = builder
                .defaultSystem("你是一位严谨的 Java 架构师与智能客服助手，回答需准确简明。")
                .build();
        this.vectorStore = vectorStore;
        this.orderTools = orderTools;
    }

    // 1. 基础同步对话
    @GetMapping("/chat")
    public String chat(@RequestParam String message) {
        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }

    // 2. SSE 流式输出（打字机效果，大幅降低首字等待焦虑）
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> streamChat(@RequestParam String message) {
        return chatClient.prompt()
                .user(message)
                .stream()
                .content();
    }

    // 3. RAG 知识库问答（Spring AI 1.0 GA 需使用 QuestionAnswerAdvisor.builder()）
    @GetMapping("/ask")
    public String askWithRag(@RequestParam String question) {
        QuestionAnswerAdvisor qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
                .searchRequest(SearchRequest.builder()
                        .similarityThreshold(0.75)
                        .topK(5)
                        .build())
                .build();

        return chatClient.prompt()
                .user(question)
                .advisors(qaAdvisor)
                .call()
                .content();
    }

    // 4. Tool Calling（让大模型按需调用企业内部业务工具查询实时数据）
    @GetMapping("/assistant")
    public String orderAssistant(@RequestParam String question) {
        return chatClient.prompt()
                .user(question)
                .tools(orderTools)
                .call()
                .content();
    }
}
```

**2. Spring AI 1.0 `@Tool` 工具定义（Function / Tool Calling）：**

通过 `@Tool` 和 `@ToolParam` 注解把普通 Spring Bean 方法暴露为大模型可调用的工具，Spring AI 会自动生成 JSON Schema、拦截模型的工具调用意图、执行本地 Java 方法并将结果回填给模型生成自然语言回复：

```java
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class OrderTools {

    @Tool(description = "根据订单号查询订单的实时支付与物流状态")
    public OrderStatusResult queryOrderStatus(
            @ToolParam(description = "订单编号，例如 ORD20260622001") String orderNo) {
        // 生产环境在此调用 OrderService / 数据库查询真实记录
        return new OrderStatusResult(orderNo, "已发货", "顺丰速运 SF1234567890", "预计明日送达");
    }

    public record OrderStatusResult(String orderNo, String status, String trackingNo, String eta) {}
}
```

**3. MCP（Model Context Protocol）标准化接入简介：**

当企业需要把数据库、GitLab、Jira、K8s 运维能力统一接入多种 AI 应用时，逐一编写私有 Tool 胶水代码会导致严重碎片化。**MCP（模型上下文协议）** 定义了类似“AI 领域的 USB-C”开放标准：
- **作为 MCP Client**：Spring Boot 应用引入 `spring-ai-starter-mcp-client`，即可通过配置连接任意第三方 MCP Server（如文件系统、GitHub、PostgreSQL MCP），并将远程工具自动注册到 `ChatClient`；
- **作为 MCP Server**：引入 `spring-ai-starter-mcp-server-webmvc`，将已标注 `@Tool` 的企业内部 Java 服务发布为标准 MCP 接口，供 IDE、桌面助手或跨团队 Agent 安全调用。

### 31.2.2 LangChain4j 1.0 实战

> **版本变更提示：** LangChain4j 1.0 正式版已将旧版核心接口 **`ChatLanguageModel` 重命名为 `ChatModel`**（流式接口同步更名为 `StreamingChatModel`）。

LangChain4j 通过声明式 `AiServices` 动态代理把 Prompt 模板、对话记忆（`ChatMemory`）、工具调用与 RAG 检索器（`ContentRetriever`）优雅地封装在 Java 接口背后：

```java
import dev.langchain4j.data.segment.TextSegment;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.embedding.EmbeddingModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.model.openai.OpenAiEmbeddingModel;
import dev.langchain4j.rag.content.retriever.ContentRetriever;
import dev.langchain4j.rag.content.retriever.EmbeddingStoreContentRetriever;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import dev.langchain4j.store.embedding.EmbeddingStore;
import dev.langchain4j.store.embedding.inmemory.InMemoryEmbeddingStore;

public class LangChain4jRagDemo {

    interface TechAssistant {
        @SystemMessage("你是一位资深 Java 技术专家，请仅基于提供的参考资料准确回答问题。")
        @UserMessage("{{question}}")
        String ask(@V("question") String question);
    }

    public static void main(String[] args) {
        String apiKey = System.getenv("OPENAI_API_KEY");

        // 1. 初始化 LangChain4j 1.0 ChatModel（替代旧版 ChatLanguageModel）
        ChatModel chatModel = OpenAiChatModel.builder()
                .apiKey(apiKey)
                .modelName("gpt-4o-mini")
                .temperature(0.2)
                .build();

        // 2. 初始化向量模型与向量存储（生产环境替换为 PgVectorEmbeddingStore / QdrantEmbeddingStore）
        EmbeddingModel embeddingModel = OpenAiEmbeddingModel.builder()
                .apiKey(apiKey)
                .modelName("text-embedding-3-small")
                .build();
        EmbeddingStore<TextSegment> embeddingStore = new InMemoryEmbeddingStore<>();

        // 写入示例知识片段
        TextSegment segment = TextSegment.from("Java 21 正式引入虚拟线程（Virtual Threads），由 JVM 轻量调度，大幅提升高并发 I/O 吞吐。");
        embeddingStore.add(embeddingModel.embed(segment).content(), segment);

        // 3. 构建 RAG ContentRetriever
        ContentRetriever contentRetriever = EmbeddingStoreContentRetriever.builder()
                .embeddingStore(embeddingStore)
                .embeddingModel(embeddingModel)
                .maxResults(5)
                .minScore(0.75)
                .build();

        // 4. 装配声明式 AI Service 并提问
        TechAssistant assistant = AiServices.builder(TechAssistant.class)
                .chatModel(chatModel)
                .contentRetriever(contentRetriever)
                .build();

        String answer = assistant.ask("Java 21 的虚拟线程有什么优势？");
        System.out.println(answer);
    }
}
```

### 31.2.3 Spring AI vs LangChain4j 选型参考

| 对比维度 | Spring AI 1.0 GA | LangChain4j 1.0 |
|---------|------------------|-----------------|
| **框架耦合度** | 深度集成 Spring Boot 自动装配、Actuator 可观测性与 Micrometer | 纯 Java 独立库，不依赖 Spring（同时也提供 Spring Boot / Quarkus Starter） |
| **编程风格** | Fluent API（`ChatClient` + `Advisor` 责任链），贴近 Spring 惯用法 | 声明式接口代理（`AiServices`）+ 丰富开箱文档解析器与 Agent 抽象 |
| **选型建议** | 现有系统全面基于 Spring Boot 3，追求生态统一与长期官方维护 | 非 Spring 工程、或需要更细粒度的文档切片/多源解析与定制 RAG 管道 |

---

## 31.3 向量数据库与 RAG 检索增强生成

通用大语言模型存在三大企业落地痛点：**知识截止日期滞后、不了解企业私有文档、容易一本正经地产生“幻觉（Hallucination）”**。相比动辄花费高昂算力微调模型权重，**RAG（Retrieval-Augmented Generation，检索增强生成）** 是成本最低、知识实时更新且支持溯源引用的企业级首选方案。

### 31.3.1 生产级 RAG 全链路架构

```text
【离线索引阶段 (Ingestion Pipeline)】
企业文档(PDF/Markdown/Confluence) ──► 文本清洗与分块(Chunking) ──► Embedding 向量化 ──► 写入向量库 + 全文索引(BM25)

【在线问答阶段 (Retrieval & Generation Pipeline)】
用户提问 ──► 查询改写(Query Rewrite) ──► 混合检索(向量召回 + BM25 关键词)
                                              │
                                              ▼ (RRF 融合 Top 20)
                                      Rerank 精排模型 (Cross-Encoder 取 Top 5)
                                              │
                                              ▼
                               拼接 Prompt (System + 召回上下文 + 用户问题) ──► LLM 生成带引用来源的回答
```

### 31.3.2 主流向量数据库选型对比

| 向量数据库 | 形态与协议 | 核心索引能力 | Java / Spring AI 支持 | 适用场景与选型建议 |
|-----------|-----------|-------------|---------------------|-------------------|
| **PostgreSQL (`pgvector`)** | 关系库扩展（开源） | HNSW / IVFFlat + 完整 SQL 事务与权限过滤 | 官方一级支持 | **中小团队及千万级以下向量首选**：复用现有 PG 运维体系，业务表与向量天然联表/ACID 一致 |
| **Qdrant** | Rust 独立引擎（Apache 2.0） | 高性能 HNSW、量化压缩、丰富 Payload 过滤 | 官方一级支持 | 追求低延迟、高吞吐与轻量容器化部署的中大型向量检索 |
| **Milvus** | 分布式云原生引擎（Apache 2.0） | HNSW / IVF / DiskANN，支持十亿级分片 | 官方一级支持 | 超大规模十亿级向量库、多租户独立 AI 平台 |
| **Redis Stack (Vector)** | 内存引擎扩展 | HNSW / FLAT，极致毫秒级响应 | 官方一级支持 | 已有 Redis 集群、中小规模热点语义缓存与低延迟检索 |
| **Elasticsearch** | 分布式搜索引擎 | 原生 **BM25 全文 + HNSW 稠密向量** | 官方一级支持 | 天然需要混合检索（Hybrid Search）且团队已有 ES 集群 |
| **Pinecone / Weaviate** | 全托管 SaaS / 开源引擎 | HNSW + 混合搜索 / 多模态 | 官方支持 | 海外云上免运维（Pinecone）或多模态探索（Weaviate） |

### 31.3.3 Spring AI 1.0 GA 向量库读写与文档切片实战

以下示例严格采用 **Spring AI 1.0 GA** 正式 Builder API（修正旧版里程碑的 `new SimpleVectorStore(...)` 与 `SearchRequest.query(...).withTopK(...)` 废弃写法）：

```java
import org.springframework.ai.document.Document;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.SimpleVectorStore;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.List;
import java.util.Map;

@Configuration
public class VectorStoreConfig {

    // 本地演示使用 SimpleVectorStore.builder()；生产环境直接注入 PgVectorStore / QdrantVectorStore / MilvusVectorStore
    @Bean
    public VectorStore vectorStore(EmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }

    public List<Document> ingestAndSearch(VectorStore vectorStore) {
        // 1. 准备原始文档并附带元数据（用于多租户隔离与来源溯源）
        List<Document> rawDocs = List.of(
                new Document("Java 21 引入的虚拟线程由 JVM 调度，适合高并发阻塞 I/O 场景，避免平台线程耗尽。",
                        Map.of("category", "java", "version", "21")),
                new Document("G1 垃圾收集器将堆划分为多个等大 Region，通过停顿预测模型控制 STW 时间。",
                        Map.of("category", "jvm", "version", "21"))
        );

        // 2. 文档切片（避免单段文本超出 Embedding 上限或语义被稀释）
        TokenTextSplitter splitter = new TokenTextSplitter();
        List<Document> chunks = splitter.apply(rawDocs);
        vectorStore.add(chunks);

        // 3. 构建 Spring AI 1.0 GA SearchRequest（支持 TopK、相似度阈值与元数据过滤）
        SearchRequest request = SearchRequest.builder()
                .query("什么是虚拟线程？")
                .topK(5)
                .similarityThreshold(0.70)
                .filterExpression("category == 'java'")
                .build();

        return vectorStore.similaritySearch(request);
    }
}
```

### 31.3.4 生产级 RAG 效果调优四大关键技术

很多团队搭完 Demo 后发现“答非所问”，根因往往不在大模型本身，而在检索环节。生产调优重点抓好四件事：

1. **HNSW 近似最近邻索引原理**：
   - 高维向量（如 1536 维）暴力逐条计算余弦相似度在百万级数据上极其缓慢。主流向量库普遍采用 **HNSW（Hierarchical Navigable Small World，分层导航小世界图）**——思想类比 Redis 的**跳表（SkipList）**在高维空间的图扩展：顶层图连接稀疏用于快速跨越区域粗定位，逐层向下进入稠密图精细搜索最近邻，在内存充足时兼顾极高召回率与毫秒级延迟。
2. **精细化文档切片（Chunking）**：
   - 切得太碎会丢失上下文主语，切得太大又会引入无关噪音。通用起点是 **300~600 Tokens 配合 10%~20% Overlap（重叠窗口）**，并优先按 Markdown 标题/段落边界切分；进阶实践可采用 **父子文档检索（Small-to-Big）**——用细粒度子块做高精准向量匹配，命中后把对应的完整父段落喂给大模型生成回答。
3. **混合检索（Hybrid Search：BM25 + 向量）+ RRF 融合**：
   - 纯稠密向量擅长语义泛化（“内存溢出”匹配到“OOM”），但对**精确错误码、接口路径、商品型号**（如 `ERR_CONN_RESET`、`JDK-8301234`）表现很差。生产上应同时发起 **BM25 关键词检索** 与 **向量检索**，通过 **RRF（Reciprocal Rank Fusion，倒数排名融合）** 合并双路结果：`Score(d) = Σ 1 / (k + rank(d))`（通常取 `k = 60`）。
4. **Rerank 精排（Cross-Encoder）**：
   - 双塔 Embedding 模型只独立编码 Query 和 Document，无法捕捉字词间的深度交互。先用混合检索快速粗排召回 Top 20~50，再用 **Cross-Encoder 精排模型**（如 BGE-Reranker、Cohere Rerank）对候选片段逐一深度打分，仅保留最相关的 Top 3~5 送入 LLM，既能显著压低幻觉，又能大幅节省 Token 费用。

---

## 面试精选

### 1. Flink 和 Spark Structured Streaming 的核心区别是什么？业务上如何选型？

- **架构与延迟**：Flink 是原生事件驱动的逐条流处理引擎，延迟可达毫秒级，原生支持精准的事件时间（Event Time）、Watermark 乱序处理与灵活的状态机（State）；Spark Structured Streaming 默认采用微批（Micro-Batch）模型，吞吐极高，延迟通常在百毫秒到秒级。
- **选型建议**：需要毫秒级响应、复杂窗口与实时状态管理（如实时风控、实时监控、CDC 同步）优先选 **Flink**；以离线数仓批处理为主、兼顾近实时 ETL 与机器学习流水线且已有 Spark 基础设施，优先选 **Spark Structured Streaming**。

### 2. 流式计算框架如何保证端到端 Exactly-Once？

仅靠 Flink 内部 Checkpoint 只能保证内部算子状态不重不漏（At-Least-Once / 内部 Exactly-Once）。要做到**端到端精确一次**，需要全链路协同：① Source 可按位点重放（如 Kafka）；② Flink 通过注入 Checkpoint Barrier 对齐异步快照持久化状态；③ Sink 必须支持**幂等写**（基于业务主键 UPSERT）或**两阶段提交（2PC）**——在 Checkpoint 完成时才正式提交下游事务（如 Kafka 事务生产者配合下游 `read_committed` 隔离级别）。

### 3. 企业落地 RAG 系统时，如果经常出现检索不准或模型幻觉，你会从哪些维度优化？

遵循“**数据清洗 → 切片索引 → 召回精排 → 生成护栏**”四层排查优化：
1. **入库质量**：清理 PDF 表格错乱与页眉页脚噪音，采用按语义/标题边界切片 + Overlap 重叠窗口，或采用父子块索引保留上下文；
2. **召回升级**：由纯向量检索升级为 **BM25 + 向量混合检索（RRF 融合）**，引入 Query 改写/多路扩写，并通过 Metadata 元数据过滤缩小检索空间；
3. **精排过滤**：接入 Cross-Encoder Rerank 模型对粗排 Top 20 精排取 Top 5，并设置最低相似度阈值，无高置信度资料时宁可拒答；
4. **生成约束**：在 System Prompt 中严格约束“仅依据参考片段作答并标注引用来源，找不到明确回答未知”，配合离线评测集（如召回率 Recall@K、忠实度 Faithfulness）持续回归迭代。

### 4. 大模型的 Tool Calling（Function Calling）和 MCP 是什么关系？底层如何工作？

- **Tool Calling 底层流程**：应用在发给 LLM 的请求中附上可用工具的名称、描述和参数 JSON Schema → LLM 推理后并不直接生成最终答案，而是返回结构化的“工具调用意图（函数名 + 参数 JSON）” → Java 应用（Spring AI / LangChain4j）在本地安全执行对应 Java 方法并拿到真实结果 → 将结果作为 Tool Message 再次发回给 LLM → LLM 综合真实数据组织自然语言返回给用户。
- **MCP 的价值**：Tool Calling 解决“模型如何调用函数”，而 **MCP（Model Context Protocol）** 解决“工具、数据源和 Prompt 如何在不同 AI 应用之间标准化复用与解耦部署”，避免每个项目重复开发 GitHub/DB/内部系统适配器。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第三十章：中间件设计' %} ｜ ➡️ 下一篇：{% post_link '附录A：Java开发工具链' %}
