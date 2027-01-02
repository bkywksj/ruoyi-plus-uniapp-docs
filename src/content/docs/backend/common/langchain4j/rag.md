---
title: "RAG 检索增强"
description: "RAG 模式先从知识库里检索相关资料，再让 AI 依据资料回答，并返回资料出处。本页说明怎么开启、怎么入库和更新文档、怎么按知识库隔离，以及相似度、分段等参数怎么调。"
---
# RAG 检索增强

## 介绍

RAG（Retrieval-Augmented Generation，检索增强生成）让 AI 依据你自己的资料回答问题：先从知识库里找出和问题相关的片段，再把片段和问题一起发给模型。

**核心特性:**

- **先检索再回答** - 对话模式选 `RAG` 即可，检索、拼提示词、记录会话由框架完成
- **返回资料出处** - 响应里带上用到的文档编号、名称、片段和得分，聊天窗口会列在回答下面
- **能接着追问** - 追问里没有提到主题时，会连着上一个问题一起检索
- **文档可更新和删除** - 同一编号再次入库会替换旧内容
- **按知识库隔离** - 只检索请求里指定的知识库，不指定时只查公共资料
- **按句子切分** - 识别中英文句末标点，相邻两段按完整句子重叠
- **向量模型单独配置** - 可以和聊天模型用不同的厂商


<div class="vp-callout vp-callout-warning"><p class="vp-callout-title">默认的向量库只在内存里</p>

框架只内置了内存向量库：重启后资料会丢，多台机器之间不共享，适合试用。正式使用需要在项目里接入自己的向量库，做法见「向量存储」一页。

</div>


## 工作流程

### 文档入库

```text
原始文档
   │
   ▼
按句子切成多段        每段不超过 chunk-size，相邻两段重叠不超过 chunk-overlap
   │
   ▼
调用向量模型          按 batch-size 分批
   │
   ▼
写入新内容            写入成功后，再删除同一编号的旧内容
```

向量化要调用外部接口，放在写库之前。中途失败时旧内容还在，不会变成查不到。

### 检索和回答

```text
用户问题
   │
   ▼
转成向量，检索指定的知识库     低于 min-score 的片段不返回；追问时连着上一个问题再查一次
   │
   ▼
把资料和问题拼成提示词         没有查到资料时，让模型说明没有查到
   │
   ▼
带着会话历史调用模型           资料只随这一轮发送，历史里只保存用户原话和回答
   │
   ▼
返回回答和资料出处
```

资料不进会话历史。否则每一轮都会重复带上之前的资料，历史很快被占满。

### 核心组件

| 组件 | 类名 | 职责 |
|------|------|------|
| 对话服务 | `ChatService` | `RAG` 模式的入口，负责检索、提问和返回出处 |
| RAG 服务 | `RagService` | 文档入库、更新、删除、检索，拼提示词 |
| 嵌入服务 | `EmbeddingService` | 调用向量模型，把文本转成向量 |
| 文档切分 | `SentenceDocumentSplitter` | 按句子切分文档 |
| 向量库 | `EmbeddingStore` | 保存和检索向量，默认是内存实现 |

参考: ruoyi-common/ruoyi-common-langchain4j/src/main/java/plus/ruoyi/common/langchain4j/core/

## 快速开始

### 1. 开启 RAG 并配置向量模型

```yaml
langchain4j:
  # 聊天模型
  default-provider: deepseek

  # 向量模型：DeepSeek 没有向量接口，需要另外指定一家
  embedding:
    provider: qianwen
    api-key: ${EMBEDDING_API_KEY:}
    model-name: text-embedding-v4

  rag:
    enabled: true
```

`rag.enabled` 默认是 `false`。没有开启时使用 `RAG` 模式会返回错误：「知识库检索没有开启，请先配置 langchain4j.rag.enabled=true」。

### 2. 添加文档

```java
@Service
@RequiredArgsConstructor
public class PolicyDocService {

    private final RagService ragService;

    public void importPolicy() {
        // 公共资料：编号、正文
        ragService.addDocument("leave", "员工入职满一年后，每年有 5 天年假。");

        // 指定名称和知识库：编号、名称、正文、知识库编号
        ragService.addDocument("salary", "薪酬制度", "每月 10 日发放上月工资。", 1001L);
    }
}
```

文档编号可以是数字，也可以是文字。名称会出现在检索结果里，方便展示出处。

### 3. RAG 对话

```java
public AiChatResponse ask(String sessionId, String question) {
    ChatRequest request = new ChatRequest()
        .setSessionId(sessionId)
        .setMessage(question)
        .setMode(ChatMode.RAG);

    AiChatResponse response = chatService.chat(request);
    if (StrUtil.isNotBlank(response.getError())) {
        throw ServiceException.of(response.getError());
    }

    // 资料出处；没有查到资料时是空列表
    List<DocumentReference> references = response.getReferences();
    return response;
}
```

`chat()` 出错时不抛异常，原因写在 `error` 里，记得先判断。

流式对话的写法相同，出处随完成消息一起返回：

```java
chatService.streamChat(request, response -> {
    if (StrUtil.isNotBlank(response.getError())) {
        // 出错时 finished 也是 true，先判断 error
        return;
    }
    if (Boolean.TRUE.equals(response.getFinished())) {
        List<DocumentReference> references = response.getReferences();
    }
});
```

### 在启动或定时任务里导入

默认的内存向量库重启后是空的，通常要在启动时重新导入。这时没有登录用户，数据权限会拒绝查询，查出来是空的，要明确忽略：

```java
List<SysNoticeVo> notices = TenantHelper.ignore(() ->
    DataPermissionHelper.ignore(() -> noticeService.list(new SysNoticeBo())));
```

`TenantHelper.ignore` 会查出所有租户的数据。多租户项目导入时，要按每条数据的租户放进不同的知识库，不要都放成公共资料。单租户版没有 `TenantHelper`，只需要 `DataPermissionHelper.ignore`。

## 在聊天窗口里使用

`langchain4j.rag.enabled` 为 `true` 时，后台聊天窗口的输入框上方会出现「知识库」按钮：

- 打开后，提问按 `RAG` 模式处理，只依据查到的资料回答，这时不调用 MCP 工具
- 回答下面列出参考资料，点文档名可以看命中的原文
- 没有查到资料时会写明

框架没有自带管理资料的页面，资料由代码导入，见上面的「添加文档」。

自己写聊天页面时，用 `useAiChatStore`：

```ts
aiChatStore.sendMessage('年假有几天', { useKnowledge: true })

// 完成后读取出处；没有使用知识库时为 undefined，没有查到时是空数组
const references = aiChatStore.currentMessages.at(-1)?.references
```

## 管理文档

### 更新文档

用同一个编号再次调用 `addDocument`，旧内容会被替换，不需要先删除：

```java
ragService.addDocument("leave", "员工入职满一年后，每年有 7 天年假。");
```

「同一文档」按编号和知识库一起判断。编号相同、知识库不同，是两份互不影响的文档。

### 删除文档

```java
// 删除公共资料
ragService.removeDocument("leave");

// 删除指定知识库里的文档
ragService.removeDocument("salary", 1001L);

// 清空整个向量库，包括所有知识库
ragService.clearAll();
```

### 批量添加

```java
List<Document> documents = articles.stream()
    .map(article -> Document.from(article.getContent(), new Metadata()
        .put("id", String.valueOf(article.getId()))
        .put("name", article.getTitle())
        .put("knowledgeBaseId", "1001")))
    .toList();

ragService.addDocuments(documents);
```

元数据里 `id` 必填，`name` 和 `knowledgeBaseId` 可以不填。文档会逐篇入库，中途出错时，前面已经入库的会保留。

### 导入 PDF 等文件

`RagService` 只接收文本，文件要先自己提取文字。以 PDFBox 3 为例（需要自己引入依赖）：

```java
public void importPdf(String documentId, File file) throws IOException {
    try (PDDocument pdf = Loader.loadPDF(file)) {
        String content = new PDFTextStripper().getText(pdf);
        ragService.addDocument(documentId, file.getName(), content, null);
    }
}
```

扫描件提取不出文字，需要先做文字识别。

## 知识库隔离

### 检索范围

| 请求里的 `knowledgeBaseIds` | 检索范围 |
|------|------|
| 不传或为空 | 只查公共资料 |
| `[1001]` | 只查 1001 |
| `[1001, 0]` | 1001 和公共资料，`0` 就是 `RagService.PUBLIC_KNOWLEDGE_BASE_ID` |

```java
ChatRequest request = new ChatRequest()
    .setMessage(question)
    .setMode(ChatMode.RAG)
    .setKnowledgeBaseIds(List.of(1001L, RagService.PUBLIC_KNOWLEDGE_BASE_ID));
```

### 权限由调用方判断

框架只按传入的编号过滤，不判断当前用户有没有权限。`ChatRequest` 里的 `knowledgeBaseIds` 不接收前端传来的值，只能由后端设置。让用户自己选知识库时，用单独的参数接收，先和用户能看的知识库取交集：

```java
public AiChatResponse ask(String question, List<Long> requestedIds) {
    // 查询当前用户能看的知识库，按自己的业务实现
    Set<Long> allowedIds = knowledgeBaseService.listAllowedIds(LoginHelper.getUserId());

    List<Long> ids = requestedIds.stream().filter(allowedIds::contains).toList();
    if (ids.isEmpty()) {
        throw ServiceException.of("没有可以查询的知识库");
    }

    return chatService.chat(new ChatRequest()
        .setMessage(question)
        .setMode(ChatMode.RAG)
        .setKnowledgeBaseIds(ids));
}
```

<div class="vp-callout vp-callout-warning"><p class="vp-callout-title">公共资料所有登录用户都能查到</p>

包括移动端用户和其他租户的用户，框架没有按租户自动隔离。公共资料里只放可以公开的内容；多租户项目给每个租户用不同的知识库编号，再在上面这段代码里判断。

</div>

### 自带的聊天窗口和接口

后台聊天窗口（WebSocket）和 `/common/ai/chat` 下的接口都不接收知识库编号，只查公共资料。需要按知识库查询时，请自己写接口调用 `ChatService`。

## 配置说明

### 向量模型

```yaml
langchain4j:
  embedding:
    # 厂商：openai（含兼容 OpenAI 协议的服务）、qianwen、ollama；不填沿用 default-provider
    provider: openai
    # 密钥；不填沿用同厂商聊天模型的密钥
    api-key: ${EMBEDDING_API_KEY:}
    # 地址；不填沿用同厂商的地址。填了地址就必须同时填密钥（ollama 除外）
    base-url: https://your-embedding-service/v1
    model-name: your-embedding-model
    # 每次请求最多带几段
    batch-size: 100
```

| 厂商 | 说明 |
|------|------|
| `openai` | OpenAI 和兼容它的服务，用 `base-url` 指定地址 |
| `qianwen` | 通义千问，如 `text-embedding-v4`。问题和资料会按通义的要求用不同的类型生成向量 |
| `ollama` | 本地运行，不需要密钥，如 `qwen3-embedding:0.6b` |
| `deepseek` | 没有向量接口，会使用 `openai` 的配置 |
| `claude` | 没有向量接口，需要用 `embedding.provider` 另外指定一家 |

- 单独填了 `base-url` 却没有填 `api-key` 时会报错，避免把聊天模型的密钥发给另一家服务
- `dimension` 不会传给模型，只供自己接向量库建表时使用，要和模型实际输出的维度一致

### 检索和切分

```yaml
langchain4j:
  rag:
    enabled: true
    max-results: 5
    min-score: 0.7
    chunk-size: 500
    chunk-overlap: 50
    vector-store-type: memory
```

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | Boolean | `false` | 是否开启 RAG |
| `max-results` | Integer | `5` | 每次最多取几段资料 |
| `min-score` | Double | `0.7` | 最低得分，低于它的片段不返回 |
| `chunk-size` | Integer | `500` | 每段最多多少个字符 |
| `chunk-overlap` | Integer | `50` | 相邻两段最多重叠多少个字符，必须小于 `chunk-size` |
| `vector-store-type` | String | `memory` | 只支持 `memory`；填其他值又没有注册自己的向量库时，启动会失败 |

### 得分怎么理解

得分不等于余弦相似度，换算关系是 `得分 = (余弦相似度 + 1) / 2`：

| 得分 | 余弦相似度 |
|------|------|
| 0.5 | 0 |
| 0.7 | 0.4 |
| 0.8 | 0.6 |
| 0.9 | 0.8 |

默认的 0.7 并不严格。每个向量模型的得分分布也不一样，换模型后建议用实际问题重新试一遍：查出来的内容不够相关就调高，经常查不到就调低。

## 文档切分

`SentenceDocumentSplitter` 先把文档拆成句子，再把连续的句子装进一段，直到装不下为止：

- 中文按「。！？；…」和换行断句，英文标点后面有空白才算句末，不会切开 `3.14` 和网址
- 相邻两段重叠若干个完整的句子；最后一句比 `chunk-overlap` 还长时，这两段不重叠
- 单个句子超过 `chunk-size` 时，优先在逗号、空格处断开

| 场景 | chunk-size | chunk-overlap |
|------|------------|---------------|
| 短问答 | 200-300 | 20-50 |
| 制度、技术文档 | 400-600 | 50-100 |
| 长文章 | 800-1200 | 100-150 |

以上是调试的起点，不是固定标准。修改这两个参数后，已入库的文档不会自动重新切分，需要重新入库。

## API 说明

### RagService

```java
// 入库；编号相同的旧内容会被替换
void addDocument(String documentId, String content)
void addDocument(String documentId, String documentName, String content, Long knowledgeBaseId)
void addDocuments(List<Document> documents)

// 检索；不传知识库编号时只查公共资料
List<DocumentReference> retrieve(String query, int maxResults)
List<DocumentReference> retrieve(String query, int maxResults, List<Long> knowledgeBaseIds)
// 检索追问；previousQuery 是上一个问题
List<DocumentReference> retrieve(String query, String previousQuery, int maxResults, List<Long> knowledgeBaseIds)

// 把资料和问题拼成提示词
String buildRagPrompt(String query, List<DocumentReference> references)

// 删除
void removeDocument(String documentId)
void removeDocument(String documentId, Long knowledgeBaseId)
void clearAll()
```

### DocumentReference

```java
@Data
public class DocumentReference implements Serializable {

    /** 文档编号，入库时传入的原值，数字或文字都可能 */
    private String documentId;

    /** 文档名称，入库时没有传则为空 */
    private String documentName;

    /** 命中的片段原文 */
    private String content;

    /** 相似度得分，0 到 1 */
    private Double score;
}
```

同一篇文档可能命中多段，展示出处时可以按 `documentId` 去重。

### 只检索，不对话

需要自己写提示词，或者只做语义搜索时，直接调用 `RagService`：

```java
public String answer(String question) {
    List<DocumentReference> references = ragService.retrieve(question, 5);
    if (references.isEmpty()) {
        return "没有查到相关资料";
    }

    AiChatResponse response = chatService.chat(new ChatRequest()
        .setMessage(ragService.buildRagPrompt(question, references))
        .setMode(ChatMode.SINGLE)
        .setTemperature(0.3));
    if (StrUtil.isNotBlank(response.getError())) {
        throw ServiceException.of(response.getError());
    }
    return response.getContent();
}
```

自己拼好的提示词要用 `SINGLE` 模式发送。用 `CONTINUOUS` 会把整段资料存进会话历史，用 `RAG` 会再检索一次。

## 常见问题

### 启动失败，提示没有内置向量库

`vector-store-type` 填了 `milvus` 或 `pgvector`，但项目里没有注册对应的向量库。改回 `memory`，或者按「向量存储」一页接入。

### 提示没有配置向量模型的密钥

默认的聊天模型是 DeepSeek，它没有向量接口，会去找 `openai` 的密钥。用 `langchain4j.embedding` 单独指定厂商和密钥即可。

### 明明有资料，却回答没有查到

依次检查：

1. 文档是否入库成功，日志里有「文档已入库」
2. 使用内存向量库时，入库后有没有重启过，请求是不是落到了另一台机器
3. 文档在哪个知识库，请求里有没有带上它的编号
4. 把 `min-score` 临时调到 0.5 再试，确认是不是被最低得分挡住了

### 更换向量模型以后查不准

不同模型的向量不能混用。更换模型后先调用 `clearAll()`，再把文档全部重新入库。维度也变了的话，向量库要按新维度重新建表。

### 向量接口报错，提示一次提交的段数太多

有些服务限制每次请求的文本数量，把 `embedding.batch-size` 调小到服务允许的范围。

### 多台机器同时更新文档

`RagService` 的更新锁只在单个进程内有效。多台机器部署时，同一篇文档不要在两台机器上同时更新，可以用分布式锁，或者把入库任务固定在一台机器上执行。
