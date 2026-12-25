---
title: "向量存储"
description: "框架内置内存向量库，重启后资料会丢，适合试用。正式使用时在项目里注册一个 EmbeddingStore 就能换成 pgvector、Milvus 等向量库，本页说明接入步骤、注意事项和数据管理方法。"
---
# 向量存储

## 介绍

向量库保存文档切分后的片段和向量，RAG 检索时从这里找出和问题最接近的内容。

框架只内置了内存向量库。需要持久化时，在项目里注册自己的向量库，`RagService` 和 `RAG` 对话模式的用法都不变。

**核心特性:**

- **内存存储开箱即用** - 不需要部署任何服务，适合试用和测试
- **可以替换** - 注册一个 `EmbeddingStore` Bean，框架就会改用它
- **配错会启动失败** - 填了没有接入的类型时直接报错，不会悄悄退回内存存储

## 怎么选

| 方案 | 框架内置 | 重启后保留 | 多台机器共享 | 适合 |
|------|------|------|------|------|
| 内存 | 是 | 否 | 否 | 试用、测试 |
| pgvector | 否，需自己接入 | 是 | 是 | 已经在用 PostgreSQL，不想多部署一套服务 |
| Milvus | 否，需自己接入 | 是 | 是 | 资料量很大，有人维护独立的向量库 |

LangChain4j 支持的其他向量库也可以按同样的方式接入。

## 内存存储

### 配置

```yaml
langchain4j:
  rag:
    enabled: true
    vector-store-type: memory
```

这是默认方式。启动时日志会提示：「RAG 正在使用内存向量库：重启后资料丢失，多台机器之间不共享」。

### 启动时重新导入

资料不多时，可以每次启动都重新导入一遍：

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class KnowledgeLoader implements ApplicationRunner {

    private final RagService ragService;
    private final IArticleService articleService;

    @Override
    public void run(ApplicationArguments args) {
        // articleService 换成自己的业务
        for (ArticleVo article : articleService.listAll()) {
            ragService.addDocument(
                String.valueOf(article.getId()), article.getTitle(), article.getContent(), null);
        }
        log.info("知识库导入完成");
    }
}
```

每次导入都会重新调用向量接口，按量计费的服务会重复产生费用。资料较多时，建议换成能持久化的向量库。

## 接入自己的向量库

以 pgvector 为例。Milvus 等其他向量库只是依赖和创建方式不同。

### 1. 准备数据库

PostgreSQL 需要先安装 pgvector 扩展。它可以是业务库以外的独立数据库，业务库用 MySQL 也不影响。

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 2. 添加依赖

在使用 RAG 的业务模块里添加：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-pgvector</artifactId>
    <version>1.14.1-beta24</version>
</dependency>
```

版本要和框架里的 LangChain4j（1.14.1）配套。升级 LangChain4j 时，这里也要一起改。

### 3. 注册向量库

连接信息写在自己的配置项里：

```yaml
rag-store:
  host: ${RAG_STORE_HOST:localhost}
  port: ${RAG_STORE_PORT:5432}
  database: ${RAG_STORE_DATABASE:rag}
  user: ${RAG_STORE_USER:postgres}
  password: ${RAG_STORE_PASSWORD:}

langchain4j:
  embedding:
    # 要和向量模型实际输出的维度一致
    dimension: 1024
  rag:
    enabled: true
```

```java
@Configuration
public class VectorStoreConfig {

    @Bean
    public EmbeddingStore<TextSegment> embeddingStore(
            @Value("${rag-store.host}") String host,
            @Value("${rag-store.port}") Integer port,
            @Value("${rag-store.database}") String database,
            @Value("${rag-store.user}") String user,
            @Value("${rag-store.password}") String password,
            @Value("${langchain4j.embedding.dimension}") Integer dimension) {
        return PgVectorEmbeddingStore.builder()
            .host(host)
            .port(port)
            .database(database)
            .user(user)
            .password(password)
            .table("rag_segment")
            .dimension(dimension)
            .createTable(true)
            .build();
    }
}
```

注册以后，框架不再创建内存向量库，`vector-store-type` 也不再起作用。

### 4. 确认接入成功

1. 启动日志里不再出现「RAG 正在使用内存向量库」
2. 调用 `addDocument` 后，表里能看到数据
3. 重启应用，再检索同一个问题，仍然能查到

### 对向量库的要求

`RagService` 的更新、删除和知识库隔离都依赖按元数据过滤。接入的向量库要支持：

| 能力 | 用在哪里 |
|------|------|
| 检索时按元数据过滤 | 只查指定的知识库 |
| 按条件删除 | 更新时删掉旧内容、删除文档 |
| 清空 | `clearAll()` |

不支持按条件删除的向量库，更新和删除文档时会报错。选型前先查它的 LangChain4j 集成说明。

片段的元数据里有这些字段，排查数据时可以对照：

| 字段 | 说明 |
|------|------|
| `id` | 文档编号 |
| `name` | 文档名称，没有传则没有这个字段 |
| `knowledgeBaseId` | 知识库编号，按字符串保存，`0` 表示公共资料 |
| `version` | 每次入库生成的新值，用来区分新旧内容 |
| `index` | 这一段在文档里的序号 |

参考: ruoyi-common/ruoyi-common-langchain4j/src/main/java/plus/ruoyi/common/langchain4j/config/LangChain4jAutoConfiguration.java

## 数据管理

### 跟着业务数据更新

在业务数据变化时同步更新知识库，不需要定期清空重建：

```java
@Service
@RequiredArgsConstructor
public class ArticleKnowledgeService {

    private final RagService ragService;

    /** 新增和修改都调用它，旧内容会被替换 */
    public void save(ArticleVo article) {
        ragService.addDocument(
            String.valueOf(article.getId()), article.getTitle(), article.getContent(), null);
    }

    public void delete(Long articleId) {
        ragService.removeDocument(String.valueOf(articleId));
    }
}
```

向量化要请求外部接口，耗时较长。不要放在数据库事务里执行，可以等事务提交后再异步处理。

### 全部重建

更换向量模型，或者调整了分段长度以后，需要重新入库：

```java
public void rebuild(List<ArticleVo> articles) {
    ragService.clearAll();
    articles.forEach(articleKnowledgeService::save);
}
```

`clearAll()` 会清空所有知识库，重建完成之前检索不到资料，建议在使用人数少的时候执行。只调整了分段长度时，可以不清空，直接逐篇重新入库。

### 备份

向量可以由原文重新生成，原文才是需要备份的数据。原文保存在业务库或文件存储里，向量库丢失后重新入库即可。

## 常见问题

### 把 vector-store-type 改成 pgvector 后启动失败

这个配置项不会自动接入向量库。按上面的步骤注册 `EmbeddingStore`，或者改回 `memory`。

### 入库时提示向量维度不一致

表的维度和向量模型输出的维度不同。把 `langchain4j.embedding.dimension` 改成模型的实际维度，删掉原来的表重新创建，再重新入库。

### 从内存存储换成 pgvector，数据怎么迁移

不需要迁移。接入完成后，用原文重新入库一遍。

### 接入后检索变慢

先看时间花在哪里：检索前要调用一次向量接口，这一步往往比查询向量库更慢。确认是向量库慢，再按它的官方文档添加索引。
