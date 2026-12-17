# 实践课 04：Pi Agent 模型调用与运行流程

在 Windows PowerShell 中构建小组仓库的 Pi Agent，使用 Pi v1.5.2 和同一个模型 `deepseek-v4-pro`，比较直接问答和本地文件读取的运行过程。

## 1. 源码改动

我在 `packages/agent/src/agent-loop.ts` 中添加了两处日志。每条日志对应一次进入模型调用，或一条工具结果写入上下文。

### S1 模型调用前

在 `streamAssistantResponse()` 中，紧接 `await streamFunction(...)` 之前打印日志。本地改动的日志位于第 413 行，截图中的编辑器提示框遮住了该位置，以下为本地源码中的对应差异。

```diff
+ console.error("[P4] Agent 即将请求模型"); // 新增
  const response = await streamFunction(config.model, llmContext, {
```

![S1 模型调用位置](assets/04-Pi-Agent-runtime-trace/S1.png)

### S2 工具结果写入上下文后

在 `runLoop()` 的循环内，`currentContext.messages.push(result)` 将一条工具结果写入上下文，随后第 285 行打印日志。

```diff
  currentContext.messages.push(result);
+ console.error("[P4] 工具结果已加入上下文"); // 新增
  newMessages.push(result);
```

![S2 工具结果写入上下文](assets/04-Pi-Agent-runtime-trace/S2.png)

## 2. 重新构建并启动

在小组代码仓库根目录运行 `npm run build`。S3a 记录构建开始，S3b 记录模型数据校验通过、`coding-agent` 的 bundle 生成完毕（84 个文件，9.4 MiB），并返回 PowerShell 提示符。S3b 未拍到 `$LASTEXITCODE` 的输出。

![S3a 在仓库根目录开始构建](assets/04-Pi-Agent-runtime-trace/S3a.png)

![S3b 构建生成 bundle 并返回提示符](assets/04-Pi-Agent-runtime-trace/S3b.png)

构建后运行以下命令，进入 Pi v1.5.2 的交互界面。

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4 启动 Pi 交互界面](assets/04-Pi-Agent-runtime-trace/S4.png)

## 3. 两次会话的实际记录

### S5 会话 A · 直接问答

输入：

> 请直接用一句话解释什么是 Git 分支。

截图中实际可见的日志：

```text
[P4] Agent 即将请求模型
```

Pi 最终回复：

> Git 分支是 Git 中指向某个提交 (commit) 的、可移动的轻量级指针，用来在同一个仓库里并行维护和切换不同的开发线。

本次进入 **1 轮模型调用**，没有执行工具。

![S5 会话 A 的输入、回复和日志](assets/04-Pi-Agent-runtime-trace/S5.png)

### S6 会话 B · 读取本地文件

输入：

> 请用read工具读取当前目录的practice4.txt，并告诉我文件中的实验代号。

界面显示一次 `read` 调用，目标是项目根目录下的 `practice4.txt`。截图底部实际可见的日志按顺序为：

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

Pi 最终回复：

> 文件中的实验代号是：0056

本次进入 **2 轮模型调用**。第一轮从截图中的 `read` 工具调用推断，对应的请求日志未出现在 S6 的可见区域。第二轮发生在工具结果写入上下文之后，有截图中的请求日志作为证据。

![S6 会话 B 的输入、read 调用、回复和日志](assets/04-Pi-Agent-runtime-trace/S6.png)

## 4. 运行流程与对比

`coding-agent` 接收终端输入，`agent` 组织上下文和工具循环，`ai` 负责向远程模型服务发请求并读取响应。会话 A 在第一轮获得文本后结束。会话 B 的第一轮响应包含 `read` 调用，由本地 `coding-agent` 的工具实现读取文件。`agent` 把第一轮的工具调用和对应的工具结果纳入会话上下文，第二轮请求因此带上了 `practice4.txt` 的内容 `0056`。

```mermaid
sequenceDiagram
    participant CLI as coding-agent（终端与本地工具）
    participant Agent as agent（上下文与工具循环）
    participant AI as ai（模型 API）
    participant Model as 远程模型服务
    CLI->>Agent: 用户指令
    Agent->>AI: 第一轮请求
    AI->>Model: 发送会话上下文
    Model-->>AI: 返回响应
    AI-->>Agent: 文本或工具调用
    alt 会话 A：直接回答
        Agent-->>CLI: 显示最终回复
    else 会话 B：请求读取文件
        Agent->>CLI: 执行 read(practice4.txt)
        CLI-->>Agent: 返回本地文件内容 0056
        Agent->>Agent: 把工具结果写入上下文
        Agent->>AI: 第二轮请求
        AI->>Model: 发送包含工具结果的上下文
        Model-->>AI: 返回包含实验代号的文本
        AI-->>Agent: 转交文本
        Agent-->>CLI: 显示最终回复
    end
```
