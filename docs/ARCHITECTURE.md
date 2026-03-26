# Jarvis Local 架构设计

这份文档用于定义 `Jarvis Local` 的整体架构、模块边界、扩展方式和后续演进原则。

目标不是只支撑当前的本地聊天 demo，而是支撑未来这些能力：

- 长期记忆
- 工具调用
- 本地知识检索
- 多渠道接入
- 插件系统
- 可持续演进成“电脑里的 Jarvis”

## 一、架构目标

整体架构必须满足以下要求：

- 本地优先
- 模块边界清晰
- 能力可替换
- 支持插件扩展
- 支持多消息入口
- 安全可控
- 日志与行为可追踪

## 二、总体分层

建议采用以下分层：

```text
User / External Chat
        ↓
UI / Channel Layer
        ↓
Conversation Router
        ↓
Orchestrator
        ↓
Capability Layer
        ↓
Storage / OS / External Providers
```

更细化后的模块结构：

```text
Core
├── Config
├── Session
├── Events
├── Permissions
├── Plugin Manager
└── Logger

Channels
├── Web Chat
├── Feishu
├── Telegram
└── Other connectors

Orchestrator
├── Context Builder
├── Prompt Builder
├── Tool Loop
├── Response Controller
└── Post-turn Pipeline

Capabilities
├── Models
├── Memory
├── Tools
├── Knowledge
└── Reflection

Storage
├── SQLite
├── Local files
└── Plugin data
```

## 三、核心模块

### 1. Core

职责：

- 配置管理
- 会话管理
- 事件总线
- 权限管理
- 插件生命周期管理
- 日志系统

### 2. Channels

职责：

- 接收消息
- 验签或校验来源
- 解析平台原始格式
- 转成统一内部消息结构
- 把回复适配回各个平台

### 3. Conversation Router

职责：

- 识别这条消息归属哪个内部会话
- 处理用户、群组、项目上下文之间的映射关系

### 4. Orchestrator

职责：

1. 接收标准化消息
2. 读取当前 session
3. 读取记忆
4. 检索知识
5. 决定是否调用工具
6. 构建上下文与 prompt
7. 调用模型
8. 处理工具 loop
9. 生成最终响应
10. 写回记忆与日志

### 5. Capability Layer

能力层建议全部接口化：

- `Model Provider`
- `Memory Provider`
- `Tool Provider`
- `Knowledge Provider`
- `Reflection Provider`

## 四、插件系统架构

### 1. 插件分类

#### Capability Plugins

负责提供能力：

- memory provider
- tool provider
- model provider
- knowledge provider

#### Channel Plugins

负责提供通信入口：

- web
- feishu
- telegram
- discord

### 2. 插件组成

每个插件应包含：

- `manifest`
- `entry`
- `permissions`
- `hooks`
- `configSchema`

### 3. Hook 机制

推荐支持以下生命周期 hook：

- `on_app_start`
- `on_session_created`
- `before_context_build`
- `after_context_build`
- `before_model_call`
- `after_model_call`
- `before_tool_execute`
- `after_tool_execute`
- `before_response_send`
- `after_response_send`
- `after_turn_complete`

## 五、事件驱动架构

推荐事件：

- `session.created`
- `message.received`
- `context.built`
- `model.called`
- `tool.called`
- `tool.completed`
- `response.completed`
- `memory.updated`
- `plugin.loaded`

## 六、权限系统架构

建议权限维度同时考虑：

- 插件
- 渠道
- 用户
- 会话作用域
- 工具风险等级

示例权限：

- `files.read`
- `files.write`
- `memory.read`
- `memory.write`
- `tools.execute.safe`
- `tools.execute.dangerous`
- `shell.exec`
- `channel.send`
- `knowledge.index`

## 七、多渠道架构

不同渠道消息必须先转换成统一内部结构。

建议统一消息对象包含：

- `channel`
- `chatId`
- `userId`
- `messageId`
- `text`
- `attachments`
- `timestamp`
- `meta`

## 八、飞书接入设计

飞书应作为 `Channel Plugin` 接入。

第一阶段建议支持：

- 飞书私聊
- 飞书群聊
- 群聊只在 `@Jarvis` 时响应
- 群与项目上下文绑定

## 九、存储架构

推荐本地优先存储方案：

- SQLite：结构化数据
- JSON / JSONL：稳定配置与事件流
- 本地目录：知识文件、插件数据

建议目录：

```text
data/
  db/
  memory/
  sessions/
  knowledge/
  plugins/
  logs/
```

## 十、推荐目录结构

```text
jarvis-local/
  src/
    core/
      config/
      events/
      permissions/
      plugins/
      sessions/
      identities/
      logger/
    orchestrator/
      chat/
      context/
      prompt/
      tools/
      post-turn/
    capabilities/
      memory/
      tools/
      knowledge/
      models/
      reflection/
    channels/
      contracts/
      router/
      plugins/
        web/
        feishu/
        telegram/
    api/
      routes/
      controllers/
    ui/
      components/
      pages/
      stores/
  data/
    db/
    memory/
    sessions/
    knowledge/
    plugins/
    logs/
  docs/
```

## 十一、演进原则

1. 先稳定内核，再开放插件
2. 先做 Web，再做飞书等渠道
3. 先做 provider 接口，再做多实现
4. 先做低风险工具，再做高风险能力
5. 先做可读可调试，再做复杂智能
