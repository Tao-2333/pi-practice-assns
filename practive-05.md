# 实践课 05 · Pi Agent 工具调用与会话恢复

实验使用小组仓库本地构建的 Pi v1.5.2，在同一个独立工作目录运行，三次请求都使用 `deepseek/deepseek-v4-pro`。A 用 JSON 输出记录工具事件，B 用 `-c` 重启 Pi 并用 RPC 验证历史。RPC 的 `new_session` 和交互模式的 `/new` 都调用 `runtimeHost.newSession()`。下文的截图来自本次实测的事件和终端日志。

## A. 一次提问，先读文件再作答

在工作目录创建 `handoff.txt`，用本次实验标识 `reed-582` 区分启动命令。

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile reed-582
```

给 Pi 的输入只包含文件名和读取要求。

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

实际发生了 **1 次用户交互、2 次模型调用、1 次工具执行**。首个模型响应请求读取 `handoff.txt`，本地 `read` 成功返回两行内容。Agent 将结果加入上下文，第二次请求模型，最终回复为“待办：补充 README 的启动说明”和“启动命令：`npm run demo -- --profile reed-582`”。命令是实验用的交接内容，本次操作仅要求读出它。

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

![A 的实测输入、工具结果和回复](assets/05-Pi-Agent-source-reading/A-tool-call.png)

### 图 1 · 单轮工具调用的代码级时序

```mermaid
sequenceDiagram
    actor U as 用户
    participant C as 交互与会话层
    participant A as Agent 执行层
    participant M as 模型请求层
    participant R as read 工具
    U->>C: 编辑器 onSubmit 提交输入
    C->>C: interactive-mode.ts 调用 AgentSession.prompt(text)
    C->>A: AgentSession 调用 Agent.prompt(messages)
    A->>A: agent.ts 通过 runPromptMessages 进入 runAgentLoop
    A->>M: streamAssistantResponse 调用 streamFunction（第一次）
    M->>M: ModelRuntime.streamSimple 调用适配器的 streamSimple
    Note over M: openai-completions.ts 调用 client.chat.completions.create 发送请求到 DeepSeek，并接收响应流
    M-->>A: assistant 消息包含 read 工具调用
    A->>R: executeToolCalls 校验参数后调用 tool.execute
    R->>R: resolveReadPathAsync 和 ops.access 定位并检查文件
    R->>R: readLocalFileChunks 调用 fsOpen 和 handle.createReadStream
    R-->>A: 返回两行文本，包装为 toolResult
    A->>A: currentContext.messages.push(result)
    A->>M: streamAssistantResponse 带上工具结果再次调用 streamFunction
    M->>M: 适配器向 DeepSeek 发送新上下文，并接收文本流
    M-->>A: 返回最终文本
    A-->>C: session.subscribe 收到 message_update 和 message_end
    C->>C: handleEvent 更新 streamingComponent 并请求渲染
    C-->>U: 终端显示回复
```

模型生成的工具参数带有 `offset: null` 和 `limit: null`。`validateToolArguments()` 使用的参数转换会移除可选的空值，交给文本读取分支的是默认范围。`read.ts` 中的 `isStreamableRange()` 对该范围返回真，于是 `selectLinesFromStream()` 消费 `ops.createReadStream()`。默认本地实现 `readLocalFileChunks()` 用 `fsOpen()` 打开文件，再通过 `handle.createReadStream()` 分块读取。

如果要调整交互显示，入口在 `packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `onSubmit` 和 `handleEvent()`。要调整工具执行与上下文更新，可以查看 `packages/agent/src/agent-loop.ts`。读取范围和截断则由 `packages/coding-agent/src/core/tools/read.ts` 处理。

## B. 恢复旧会话与新建会话

A 结束后，我在同一目录重新启动本地 CLI，加上 `-c --mode rpc`，并保留相同的 `--session-dir`、模型和工具设置。第一次追问前，`get_messages` 返回了 A 中的 **4 条聊天消息**：用户提问、助手发出的工具调用、包含命令的工具结果和助手最终回复。随后用 `new_session` 切到新会话，再次查询得到 **0 条聊天消息**。

两次使用完全相同的输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

| 会话 | 提问前的聊天历史 | 实际回复 | 模型调用 | 工具执行 |
| --- | --- | --- | --- | --- |
| B1 · `-c` 恢复旧会话 | 恢复 A 的 4 条消息 | 起草了 README 启动段落，给出 `npm run demo -- --profile reed-582` | 1 次 | 0 次 |
| B2 · `new_session` 新建会话 | 0 条 | 说明会话中缺少启动命令和 README 信息，请求补充内容 | 1 次 | 0 次 |

B 阶段的两条 `[P4] Agent 即将请求模型` 分别对应两次追问，事件记录中没有 `tool_execution_start`。B1 能写出完整命令，且没有再次读文件，说明已恢复的聊天历史为这次回答提供了交接信息。B2 的聊天历史中没有 A 的内容，同一句追问也没有提供命令，因此 Pi 说明了信息缺失。

![B1 恢复会话的消息和实际回复](assets/05-Pi-Agent-source-reading/B1-continue.png)

![B2 新建会话后的消息和实际回复](assets/05-Pi-Agent-source-reading/B2-new-session.png)

### 图 2 · 两种会话如何准备模型请求

```mermaid
flowchart TD
    A["A 已结束：Pi 已读到并回答完整启动命令"]
    A --> L1["退出并加 -c 重启"]
    A --> R1["交互模式 /new 或 RPC new_session"]
    L1 --> L2["main.ts 调用 SessionManager.continueRecent"]
    L2 --> L3["打开 A 的 JSONL 会话文件"]
    L3 --> L4["SDK 用 buildSessionContext 恢复历史并初始化 Agent"]
    L4 --> L5["输入相同的 README 追问"]
    L5 --> L6["请求包含 A 的聊天历史和本次追问"]
    R1 --> R2["runtimeHost.newSession 调用 SessionManager.create"]
    R2 --> R3["初始化新会话，聊天历史为空"]
    R3 --> R4["输入相同的 README 追问"]
    R4 --> R5["请求的聊天消息只有本次追问"]
```

`AgentSession` 会将可持久化的消息通过 `SessionManager.appendMessage()` 写入会话。恢复时，`core/sdk.ts` 将 `buildSessionContext()` 得到的消息设为 Agent 的 `initialState.messages`。两条路径仍会使用各自的系统提示与工具配置，差异在于是否带入 A 的聊天历史。交互模式恢复后由 `renderInitialMessages()` 呈现历史，本次实测通过 RPC 的 `get_messages` 检查同一份会话状态。
