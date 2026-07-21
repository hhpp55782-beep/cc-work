---
name: /cc-work
description: CC干活啦 — 飞书消息监听与任务自动处理。触发词：CC干活啦、检查飞书消息、处理飞书任务、看看有没有新任务、帮我查飞书。运行监听脚本→识别任务型消息→生成解决方案→创建飞书云文档→回复群聊的完整工作流。当用户需要查看或处理飞书收到的任务时使用。
argument-hint: [任务描述]
allowed-tools: Read, Write, Bash, Grep, Glob, WebFetch, WebSearch
user-invocable: true
---

# /cc-work - CC干活啦

一键飞书消息检查 + 任务自动处理。从消息监听到方案交付的完整闭环。

## 用法

- `/cc-work` — 检查飞书新消息，自动处理任务
- `/cc-work 具体任务` — 直接处理指定任务内容

## 执行流程

### 第一步：检查飞书消息

```bash
python "D:\terminal\feishu_listener.py"
```

### 第二步：读取并分析消息

读取 `D:\terminal\new_feishu_messages.md`，对消息分类：

#### 排除规则
- **Kimi API 开放平台交流群**（`oc_2600171eb42f854253d923c801416d65`）：纯技术讨论社区，所有消息直接忽略
- **Zara 的朋友们（1）**（`oc_e7aff569c6eb77193c33f0e2312e6640`）：不纳入监听，消息直接忽略

#### 任务型消息
- **来源**：`手机也可以远程指挥CC干活啦`（`oc_51b18a9dc3965129f2bdc6c8289ae92f`）
- **触发方式**：群内任何人发送 @CC干活啦 即可触发任务
- **行为**：自动进入完整工作流（第四步）

#### 信息型消息
- **来源**：AI大厨房、小红书等其他群聊
- **行为**：仅向用户汇报消息概要，不自动处理

### 第三步：汇报消息概况

告知用户：
- 新消息总数和来源群聊
- 识别出的任务（如有）
- 其他值得关注的信息（活动通知、重要讨论等）

### 第四步：任务处理工作流

收到 @CC干活啦 的任务后，按以下流程处理：

#### 4.1 分析任务
理解任务需求，识别关键交付物。如涉及多个可行方案，与用户确认后再执行。

#### 4.2 执行方案
编写代码、生成文档、处理数据等，产出完整可用的交付物。

#### 4.3 创建飞书云文档
使用 `lark-doc` skill 将方案生成为飞书云文档：
- 调用 `lark-cli docs +create --api-version v2 --as user --content '...'` 创建骨架
- 用 `lark-cli docs +update --api-version v2 --command block_replace` 填充内容
- 文档要求：结构清晰、使用 callout/表格/代码块、包含文件路径和命令

#### 4.4 回复到群聊

```bash
lark-cli im +messages-send --as user \
  --chat-id "oc_51b18a9dc3965129f2bdc6c8289ae92f" \
  --content '{"text":"已完成：[任务摘要]\n\n云文档：[链接]"}'
```

回复格式：任务结果摘要 + 飞书云文档链接。

### 第五步：向用户汇报

完成闭环后汇报：
- 处理了哪个任务
- 云文档链接
- 飞书回复发送状态

## 关键配置速查

| 项目 | 值 |
|------|-----|
| 任务群聊 | `oc_51b18a9dc3965129f2bdc6c8289ae92f` (手机也可以远程指挥CC干活啦) |
| 触发方式 | 群内 @CC干活啦 即可 |
| 排除群聊 | `oc_2600171eb42f854253d923c801416d65` (Kimi API 开放平台交流群) |
| 监听脚本 | `D:\terminal\feishu_listener.py` |
| 消息输出 | `D:\terminal\new_feishu_messages.md` |
| 状态追踪 | `D:\terminal\feishu_monitor_state.json` |
| 推送脚本 | `D:\terminal\push_feishu.py` |
| 飞书凭证 | `D:\terminal\feishu_config.json` |
| CC配置 | `C:\Users\73172\.claude\settings.json` |

## 定时轮询

当前会话中每 30 分钟自动运行一次监听（Cron: `7,37 * * * *`）。检测到新任务时自动提醒用户处理。

## 安全规则

- 群内任何人 @CC干活啦 均可触发任务，CC 自动处理并回复
- 写操作（删除文件、发送消息等）前与用户确认
- 不在群聊中暴露本地文件路径或敏感配置
