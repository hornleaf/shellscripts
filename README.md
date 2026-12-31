# Shell Scripts

我写的一些 Shell 脚本项目合集 —— 以 Bash 为主，大多走**单文件、零构建、拿来即用**的路线，适合 Linux / WSL。

## 项目一览

| 项目 | 简介 | 亮点 |
| --- | --- | --- |
| [bai](https://github.com/hornleaf/bai) | 单文件、零构建的 Bash 终端 AI 助手（Bash 5.3+） | 对接任意 OpenAI 兼容端点；流式/非流式输出、思维链、函数工具与并行调用、MCP、会话保存与续聊、LaTeX 渲染、权限确认 |
| [dstools](https://github.com/hornleaf/dstools) | DeepSeek 网络工具 API 命令行封装 | 支持网页搜索、以文搜图、以图搜图、抓取网页正文；结果按相关度排序，可选返回正文与原始 JSON；仅需 `bash`、`curl`、`jq` |
| [mcp-sh](https://github.com/hornleaf/mcp-sh) | 用 Bash 5.3 编写的本地 MCP 服务器 | 纯 Bash 实现协议与工具逻辑；stdio / Streamable HTTP 双传输；内置 5 个工具，支持通过 JSON 定义自定义工具与工具名单过滤 |
| [cmt](https://github.com/hornleaf/cmt) | 交互式 Git 提交辅助工具 | 遵循 Conventional Commits；基于 `gum` 的终端菜单；支持选择暂存范围、type/scope/subject/body/页脚、提交前校验、提交后可选推送；可作 `commit-msg` hook |
| [upm-shell](https://github.com/hornleaf/upm-shell) | 通用包管理器封装 | 一套子命令统一 `apt`、`dnf`、`pacman`、`zypper`、`brew`、`winget`、`apk`；自动检测包管理器、选项映射；零依赖（Bash 4.0+）；中/英/日三语 |
| [brainfuck-shell](https://github.com/hornleaf/brainfuck-shell) | 纯 Bash 的 Brainfuck 解释器与代码生成器 | 完整兼容原始语义（8 位回绕单元、双向无界磁带）；ASCII 字符串转 BF 代码生成器；交互式 REPL |
| [ponder](https://github.com/hornleaf/ponder) | 恶趣味的 man 手册查看脚本 | 按住 `W` 开始思索的 man page 查看方式 |

## 说明

- 每个项目都是独立仓库，点击项目名称可查看各自的 README、截图、依赖与安装方式。
- 多数项目提供中文 / 英文（部分含日文）文档，具体以各仓库为准。
- 问题反馈与建议请在对应仓库的 Issues 中提出。
