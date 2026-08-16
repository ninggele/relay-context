# Relay Context

[English](README.md)

Relay Context 是一个轻量的个人 Codex skill，用于把最近相关的话题段整理成精简、自包含的提示词，交给另一个 agent 或会话。

它传递的是一个聚焦任务，而不是整个会话。接收方无需安装该 skill，也无需访问原始聊天。

## 适用场景

- 把侧栏中的具体问题交给主会话处理。
- 请另一个 agent 独立分析或审查当前问题。
- 在新会话中继续某个具体任务，而不复制整段聊天。
- 把讨论结果整理成可直接执行的提示词。

## 如何选择范围

Relay Context 根据语义相关性选择内容，不使用固定轮数：

1. 优先使用用户明确指定的话题或范围。
2. 否则选择最新且连贯、尚未解决的话题段。
3. 向前追溯该话题所依赖的决定、约束、证据和背景。
4. 遇到无关、已解决、已被取代、重复或接收方可以自行重建的内容时停止。
5. 如果当前话题依赖较早的信息，即使不在上一轮也会保留。

目标是让接收方获得完成下一步所需的充分上下文，而不是无损复制聊天记录。

## 使用方式

日常调用无需参数：

```text
$relay-context
```

也可以使用 Codex 快捷参数：

```text
$relay-context main
$relay-context side
```

还支持自然语言触发：

```text
把上面的讨论整理成提示词，交给执行 agent。
把这个问题整理成只读审查提示词，交给另一个会话。
从迁移方案的决策点开始整理并交接。
```

## 输出行为

该 skill 会：

- 根据用户意图生成执行、分析或审查提示词。
- 区分用户已确认的决定与助手尚未获确认的建议。
- 假设接收方看不到原始会话。
- 携带接收方无法自行重建的意图、决定、约束、证据及其他必要上下文。
- 对接收方可以从工作区恢复的内容，只引用已知产物而不复制全部内容。
- 只有在能够避免接收方重复重大错误时，才保留失败方案及原因。
- 删除密钥、凭证、令牌及不必要的个人信息。
- 最终只输出一个可复制的 fenced code block。
- 不读取 transcript，不检查文件或仓库，不执行任务、不调用工具、不操作剪贴板，也不创建 handoff 文件。

## Relay Context 与 Handoff

Relay Context 用于把一个聚焦话题转换成提示词。若新 agent 需要接续长会话的整体状态，包括多个话题的完整进度，应使用完整会话 handoff 工作流。

## 安装

克隆或下载仓库后，只将运行时文件复制到个人 Codex skills 目录：

```bash
target="${CODEX_HOME:-$HOME/.codex}/skills/relay-context"
mkdir -p "$target/agents"
cp SKILL.md "$target/SKILL.md"
cp agents/openai.yaml "$target/agents/openai.yaml"
```

如果 skill 没有立即出现，请重启 Codex 或新建会话。

## 运行时文件

```text
relay-context/
├── SKILL.md
└── agents/
    └── openai.yaml
```

仓库文档无需复制到已安装的 skill 目录。
