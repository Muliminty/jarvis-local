# Jarvis Local

`Jarvis Local` 是一个面向本地运行场景的个人 AI 助手项目，目标不是只做一个聊天机器人，而是逐步演进成“你电脑里的 Jarvis”。

项目核心方向：

- 本地优先
- 长期记忆
- 工具调用
- 本地知识检索
- 多渠道接入
- 插件化扩展
- 越用越懂用户
- 更像长期搭档

## 项目目标

`Jarvis Local` 的长期目标是成为一个：

- 运行在本机
- 可连接本地模型
- 具备长期记忆
- 能处理任务与项目上下文
- 能调用工具执行操作
- 能接入飞书等聊天工作入口
- 能通过插件系统持续扩展

的个人 AI 助手平台。

## 当前定位

这个仓库目前用于沉淀 `Jarvis Local` 的产品设计、架构设计和后续实现规划。

当前阶段的重点不是立刻堆功能，而是先把：

- 需求
- 架构
- 记忆系统
- 实施计划

这几层基础打稳。

## 文档导航

- 需求总表：
  [`docs/REQUIREMENTS.md`](/Users/muliminty/project/jarvis-local/docs/REQUIREMENTS.md)
- 开发计划与任务拆解：
  [`docs/PLAN.md`](/Users/muliminty/project/jarvis-local/docs/PLAN.md)
- 系统架构设计：
  [`docs/ARCHITECTURE.md`](/Users/muliminty/project/jarvis-local/docs/ARCHITECTURE.md)
- 记忆结构设计：
  [`docs/MEMORY_SCHEMA.md`](/Users/muliminty/project/jarvis-local/docs/MEMORY_SCHEMA.md)

## 长期能力范围

后续 `Jarvis Local` 预期覆盖这些能力：

- 本地聊天界面
- 多轮对话与会话管理
- 长期记忆系统
- 文件 / 项目 / 系统工具调用
- 本地知识库检索
- 多渠道接入
  - Web Chat
  - 飞书
  - Telegram
  - 其他工作聊天渠道
- 插件系统
- 权限与安全控制

## 推荐技术路线

当前建议路线：

- Frontend: React + Vite + TypeScript
- Backend: Node.js + Express + TypeScript
- Database: SQLite
- Search: SQLite FTS
- Model Provider: Ollama
- Later: 向量检索 / 插件系统 / 多渠道接入 / 桌面壳

## 后续建议顺序

建议先做：

1. 聊天与会话基础
2. 记忆系统 V1
3. 工具系统 V1
4. 本地知识检索 V1
5. 插件基础设施
6. 飞书等渠道接入

## 仓库结构建议

当前先以文档和规划为主，后续建议演进为：

```text
jarvis-local/
  docs/
  src/
    core/
    orchestrator/
    capabilities/
    channels/
    api/
    ui/
  data/
    db/
    memory/
    sessions/
    knowledge/
    plugins/
    logs/
```
