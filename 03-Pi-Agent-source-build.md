# 实践课 3 · Pi Agent 源码安装与编译

本次复用实践课 2 下载的 Pi Agent 源码，在 Windows 上安装项目依赖、构建 CLI，并检查打包入口和源码启动入口。

## 任务一 · 准备开发环境

我使用 fnm 安装并切换到 Node.js 24，在 PowerShell 中运行 `node --version`、`npm --version` 和 `git --version`。实际版本为 Node.js `v24.22.3`、npm `11.19.1`、Git `2.50.1.windows.1`。

![S1 · PowerShell 中检查 Node.js、npm 和 Git 的版本](assets/03-Pi-Agent-source-build/image1.png)

## 任务二 · 确认源码来源

实践课 2 已完成克隆，本次复用原目录。整理报告时重新核对了本地路径、远端地址、分支和提交。

| 核对项 | 结果 |
|---|---|
| 源码目录 | `D:\桌面\doc\openSource\pi-hunnu-2026` |
| `origin` | `https://github.com/hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 完整提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |

## 任务三 · 阅读项目配置

根目录 `package.json` 的 `engines.node` 声明 Node.js 最低版本为 `22.19.0`，本机的 Node.js 24 满足该要求。项目用 npm workspaces 管理多个子包。

![S3 · 根 package.json 的 engines.node 字段](assets/03-Pi-Agent-source-build/image2.png)

在仓库根目录执行 `npm run build` 时，npm 读取根 `package.json` 的 `scripts.build`。这个脚本依次切换到多个子包，运行各自 `package.json` 定义的构建脚本。命令之间的 `&&` 表示前一步成功后才继续。

![S3 · 根 package.json 的 scripts.build 脚本](assets/03-Pi-Agent-source-build/image3.png)

## 任务四 · 安装项目依赖

在源码仓库根目录运行 `npm install --ignore-scripts`。npm 根据根 `package.json` 和 `package-lock.json` 安装依赖，把依赖放进项目的 `node_modules` 并关联工作区包。`--ignore-scripts` 跳过此次安装的生命周期脚本，后续仍可手动运行 `npm run build`。

截图显示 npm 用时 34 秒，新增 333 个包，审计了 356 个包，随后返回 PowerShell 提示符。日志同时显示两条弃用警告，以及 6 项审计发现（5 项高危、1 项严重）。

![S4 · npm 安装汇总、弃用提示和审计结果](assets/03-Pi-Agent-source-build/image4.png)

## 任务五 · 本地编译与构建产物验证

在仓库根目录运行 `npm run build`。构建日志显示 `coding-agent` 子包先进行 TypeScript 编译、复制资源，再生成 `packages\coding-agent\dist\bundle`。截图中的构建末尾显示产物包含 84 个文件，总计 9.4 MiB。

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

两条命令分别返回 `True` 和 `1.5.2`，确认打包入口存在，且能通过 Node.js 运行。现有截图未记录根构建命令的退出码。

![S5 · 构建末尾日志、CLI 入口存在及版本输出](assets/03-Pi-Agent-source-build/image5.png)

## 任务六 · 启动源码入口并检查会话

在源码仓库根目录使用 `.\pi-test.bat` 启动。该批处理通过 `pi-test.ps1` 调用 Node.js，加载源码解析器后运行 `packages/coding-agent/src/cli.ts`。源码入口适合开发时检查当前代码，`dist/bundle/cli.js` 适合验证打包后的 CLI。

![S6 · 源码仓库根目录中的 pi-test.bat 命令](assets/03-Pi-Agent-source-build/image6.png)

交互界面截图显示 `v1.5.0`。会话截图保留了上一轮回复的末尾，以及输入 `quit` 后收到的模型回复。上一轮完整提问未出现在截图中。

![S6 · Pi 交互界面显示 v1.5.0](assets/03-Pi-Agent-source-build/image7.png)

![S6 · 会话回复及 quit 输入后的模型回复](assets/03-Pi-Agent-source-build/image8.png)

## 遇到的问题与处理

- **安装日志中的警告。** 安装结束时出现两条弃用提示和 6 项审计发现。我把这些结果记录在任务四，并通过后续构建日志和 CLI 运行结果验证此次实验能继续。截图记录的是审计发现，修复情况未验证。
- **两个入口的版本显示有差异。** 打包入口明确返回 `1.5.2`，交互界面显示 `v1.5.0`。现有截图分开记录了启动命令和界面，版本差异的原因仍待核对。可在同一终端、同一源码目录运行 `.\pi-test.bat --version` 和打包入口的 `--version` 命令，记录两者的完整输出。

