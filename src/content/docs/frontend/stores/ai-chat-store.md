---
title: "useAiChatStore AI 对话状态管理"
description: "useAiChatStore 管理 PC 端 AI 聊天的会话和消息，通过 WebSocket 提问并接收流式回答，支持停止生成、重新生成、修改后重发。"
---
# useAiChatStore AI 对话状态管理

## 介绍

`useAiChatStore` 管理 PC 端 AI 聊天的会话和消息，顶部导航栏的 AI 助手就是用它做的。

- **多会话** - 创建、切换、删除会话，标题自动取第一个问题
- **流式回答** - 通过 WebSocket 接收，边生成边显示
- **停止、重新生成、修改后重发** - 页面和后端的历史保持一致
- **断线处理** - 连接断开时结束等待，不会一直停在「生成中」

<div class="vp-callout vp-callout-warning"><p class="vp-callout-title">注意</p>

会话只存在内存里，刷新页面或退出登录就没有了。需要长期保存时自己建表。

</div>

## 基础用法

```vue
<template>
  <div v-for="msg in aiChatStore.currentMessages" :key="msg.id">
    <div>{{ msg.content }}</div>
    <div v-if="msg.stopped">已停止生成</div>
    <div v-if="msg.status === 'error'">{{ msg.error }}</div>
  </div>

  <el-input v-model="inputMessage" type="textarea" :disabled="aiChatStore.isGenerating" />
  <el-button v-if="aiChatStore.isGenerating" @click="aiChatStore.stopGenerating()">停止</el-button>
  <el-button v-else type="primary" @click="handleSend">发送</el-button>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { useAiChatStore } from '@/stores/modules/aiChat'

const aiChatStore = useAiChatStore()
const inputMessage = ref('')

const handleSend = () => {
  // 返回 false 表示没发出去：内容为空、正在回答上一个问题，或者连接断了
  if (aiChatStore.sendMessage(inputMessage.value)) {
    inputMessage.value = ''
  }
}
</script>
```

- 没有会话时，`sendMessage` 会自动创建一个
- 流式内容直接追加在消息的 `content` 上，不用自己监听 WebSocket
- WebSocket 回调由 `useWS` 里的 `AiChatStreamHandler` 调用，业务代码不用写

## 停止、重新生成、修改后重发

```typescript
// 停止正在进行的回答，已经生成的部分会保留
aiChatStore.stopGenerating()

// 重新生成最后一条回答。选项要和提问时一样传，不传就用后端默认值
aiChatStore.regenerateLastMessage({ temperature: 0.7, maxTokens: 2048 })

// 修改某条提问后重发，它之后的消息会去掉，后端历史同步去掉
aiChatStore.resendMessage(messageId, '改过的问题', { temperature: 0.7 })
```

<div class="vp-callout vp-callout-tip"><p class="vp-callout-title">提示</p>

停止后，DeepSeek、OpenAI、Claude、Ollama 会断开和模型的连接；通义千问的依赖库不支持断开，页面会立即停止，但模型那边仍会生成完并计费。

</div>

## API

### State

| 状态 | 类型 | 说明 |
|------|------|------|
| sessions | `Ref<Map<string, AiChatSession>>` | 所有会话 |
| currentSessionId | `Ref<string \| null>` | 当前会话 ID |
| streamingSessionId | `Ref<string \| null>` | 正在生成回答的会话 ID，同一时间只有一个 |

### Getters

| 计算属性 | 类型 | 说明 |
|----------|------|------|
| currentSession | `ComputedRef<AiChatSession \| null>` | 当前会话 |
| currentMessages | `ComputedRef<AiChatMessage[]>` | 当前会话的消息 |
| isGenerating | `ComputedRef<boolean>` | 是否正在生成 |
| sessionList | `ComputedRef<AiChatSession[]>` | 所有会话，按更新时间倒序 |

### Actions

| 方法 | 说明 |
|------|------|
| `createSession(options?)` | 创建会话，返回会话 ID。可传 `title`、`provider`、`modelName`，厂商和模型不传就用后端默认的 |
| `switchSession(sessionId)` | 切换会话 |
| `deleteSession(sessionId)` | 删除会话，正在回答时先停止 |
| `clearAllSessions()` | 清空所有会话，退出登录时会自动调用 |
| `updateSessionTitle(sessionId, title)` | 改标题，改过以后不再自动取第一个问题 |
| `sendMessage(content, options?)` | 提问，返回是否发出 |
| `stopGenerating()` | 停止正在进行的回答 |
| `regenerateLastMessage(options?)` | 重新生成最后一条回答 |
| `resendMessage(messageId, content, options?)` | 修改提问后重发 |
| `onDisconnected()` | WebSocket 断开时结束等待，`useWS` 已经调用 |

`options` 可以传 `provider`、`modelName`、`systemPrompt`、`temperature`、`maxTokens`、`thinkingEnabled`、`thinkingBudgetTokens`、`useKnowledge`（依据知识库回答，要先在后端开启 `langchain4j.rag.enabled`），都可以不传；`sendMessage` 还可以传 `sessionId`。

### 类型定义

```typescript
interface AiChatMessage {
  /** 前端生成，一开始就有，可以当 key */
  id: string
  /** 后端给这条回答的 ID，收到开始消息后才有 */
  serverId?: string
  role: 'user' | 'assistant' | 'system'
  content: string
  /** 思考过程 */
  reasoningContent?: string
  /** 调用过的 MCP 工具名 */
  toolCalls?: string[]
  timestamp: number
  tokenUsage?: { promptTokens: number; completionTokens: number; totalTokens: number }
  /** 知识库里查到的资料；没有使用知识库时为空，没有查到时是空数组 */
  references?: { documentId: string; documentName?: string; content: string; score: number }[]
  status?: 'sending' | 'streaming' | 'complete' | 'error'
  /** 被用户停止 */
  stopped?: boolean
  error?: string
}

interface AiChatSession {
  id: string
  title: string
  messages: AiChatMessage[]
  createdAt: number
  updatedAt: number
  provider?: string
  modelName?: string
}
```

## 常见问题

### 点发送没有反应

`sendMessage` 返回 `false` 时不会发出。先看 `webSocket.isConnected` 是否为 `true`，再看 `isGenerating` 是否还在回答上一个问题。

### 提示「上一个问题还在回答」

同一个会话一次只能答一个问题。在另一个窗口用同一个会话提问时会出现，等它答完或停止即可。
