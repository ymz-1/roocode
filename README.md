# RooCode

终端里的 AI 编程助手。在命令行中与 LLM 对话，读写代码、执行 Shell、管理 Git Worktree，并支持子 Agent、团队协作、Skills 与 MCP 扩展。

```
  / \__/ \    RooCode v0.2.0
 ( o . o )   your-model
  / > < \    /path/to/project
```

## 特性

- **交互式 TUI** — 基于 [Textual](https://textual.textualize.io/)，流式输出、工具调用可视化、权限确认
- **多模型支持** — Anthropic Messages API、OpenAI Chat Completions、OpenAI 兼容端点
- **内置工具** — 读/写/编辑文件、Glob、Grep、Bash，以及 ToolSearch 延迟工具发现
- **权限系统** — 多层决策（沙箱、规则、危险命令检测）+ `default` / `acceptEdits` / `plan` / `bypassPermissions` 等模式
- **上下文管理** — Token 追踪、自动压缩、大工具结果裁剪与持久化
- **Session 与记忆** — 对话持久化、长期记忆、文件历史与 `/rewind` 回退
- **子 Agent** — 预定义 Agent 类型（Explore、Plan 等）、对话 Fork、后台任务
- **团队协作** — TeamCreate、队友消息、共享任务、协调者模式
- **Git Worktree** — Agent 级代码隔离，自动 symlink `node_modules` / `.venv`
- **Skills & Hooks** — 可扩展 Skill 包、事件 Hook（pre/post tool use 等）
- **MCP** — 接入 [Model Context Protocol](https://modelcontextprotocol.io/) 外部工具

## 要求

- Python **3.11+**
- Git（Worktree 功能需要）
- 任选 LLM API Key（Anthropic 或 OpenAI 兼容）

## 快速开始

### 1. 创建配置

复制仓库中的示例配置并填入 API Key：

```bash
mkdir -p .RooCode
cp config.example.yaml .RooCode/config.yaml
```

也可放在用户主目录 **`~/.RooCode/config.yaml`**（全局）；项目级 **`./.RooCode/config.yaml`** 会覆盖全局配置。

```yaml
providers:
  - name: anthropic-official
    protocol: anthropic          # anthropic | openai
    base_url: https://your-api-provide.com/api/anthropic
    api_key: "your-api-key-here"
    model: claude-sonnet-4-20250514
    thinking: true                # 是否启用 extended thinking

# MCP 服务器（可选）
mcp_servers:
  - name: context7
    command: npx
    args: ["-y", "@upstash/context7-mcp"]
```

### 2. 启动

环境要求：Python 3.11+、uv

```bash
# 安装依赖
uv sync

# 运行
uv run roocode

# 测试
# uv run pytest（windows下可能解析pytest.exe失败）
uv run --group dev python -m pytest
```

多 provider 时启动会先列出列表供选择；仅一个 provider 时直接进入对话。

### 3. 非交互模式（脚本 / CI）

```bash
roocode -p "列出当前目录下的 Python 文件并简要说明结构"
```

### 4. 指定权限模式

```bash
roocode --mode acceptEdits
roocode --mode plan
```

## 快捷键

| 按键                       | 功能          |
| ------------------------ | ----------- |
| `Enter`                  | 发送消息        |
| `Shift+Enter` / `Ctrl+J` | 换行          |
| `Tab`                    | 命令补全        |
| `Shift+Tab`              | 循环权限模式      |
| `Ctrl+O`                 | 展开 / 折叠工具输出 |
| `Escape`                 | 关闭弹窗 / 取消   |
| `Ctrl+C`                 | 中断回复；连按两次退出 |

## Slash 命令

| 命令            | 说明                  |
| ------------- | ------------------- |
| `/help`       | 查看所有命令              |
| `/clear`      | 清空当前对话              |
| `/compact`    | 手动压缩上下文             |
| `/plan`       | 进入 Plan 模式          |
| `/session`    | 管理 Session（新建 / 恢复） |
| `/rewind`     | 回退对话                |
| `/memory`     | 长期记忆管理              |
| `/permission` | 权限模式                |
| `/skill`      | 执行 Skill            |
| `/worktree`   | Git Worktree 管理     |
| `/tasks`      | 后台任务列表              |
| `/status`     | 状态信息                |
| `/mcp`        | MCP 连接状态            |

输入 `@文件名` 可引用并内联文件内容（Tab 补全路径）。

## 配置说明

配置按以下顺序**合并**（后者覆盖前者）：

1. `~/.RooCode/config.yaml`
2. `./.RooCode/config.yaml`
3. `./.RooCode/config.local.yaml`

常用可选字段：

```yaml
permission_mode: default       # default | acceptEdits | plan | bypassPermissions | dontAsk | custom
enable_fork: false             # 允许 Fork 当前对话到子 Agent
enable_verification_agent: false
enable_coordinator_mode: false
teammate_mode: ""              # 队友后端，目前支持 in-process

worktree:
  symlink_directories: [node_modules, .venv, vendor]
  stale_cleanup_interval: 3600
  stale_cutoff_hours: 24

hooks:
  - id: example
    event: pre_tool_use
    action:
      type: shell
      command: echo "tool={{tool_name}}"
```

权限规则（可选）：

- `~/.RooCode/permissions.yaml`
- `./.RooCode/permissions.yaml`
- `./.RooCode/permissions.local.yaml`

## 扩展

### Skills

将 Skill 放在以下目录（优先级：项目 > 用户 > 内置）：

```
.RooCode/skills/my-skill/SKILL.md
~/.RooCode/skills/
```

内置 Skill 包括：`commit`、`review`、`test` 等。

### 子 Agent

```
.RooCode/agents/explore.md
~/.RooCode/agents/
```

内置类型：`explore`、`plan`、`general-purpose`、`verification`（需 `enable_verification_agent: true`）。

### 项目指令

在项目根目录创建 `AGENTS.md` 或 `.RooCode/AGENTS.md`，内容会注入系统提示。

### MCP

在 `config.yaml` 的 `mcp_servers` 中配置 stdio 或 HTTP 服务；启动后工具以 `mcp__{server}__{tool}` 注册。

## 项目结构

```
roocode/
├── RooCode/              # 主包
│   ├── agent.py          # Agent 主循环
│   ├── app.py            # Textual TUI
│   ├── client.py         # LLM 客户端
│   ├── tools/            # 内置工具
│   ├── permissions/      # 权限系统
│   ├── context/          # 上下文压缩
│   ├── memory/           # 记忆与 Session
│   ├── skills/           # Skill 加载与内置
│   ├── agents/           # 子 Agent 定义
│   ├── teams/            # 团队协作
│   ├── worktree/         # Git Worktree
│   ├── mcp/              # MCP 集成
│   ├── hooks/            # Hook 引擎
│   └── commands/         # Slash 命令
├── tests/
├── config.example.yaml   # 配置模板（复制到 .RooCode/config.yaml）
├── pyproject.toml
├── ARCHITECTURE.md       # 详细架构文档
└── README.md
```

运行时数据写入 `.RooCode/`（sessions、memory、worktrees、plans 等），默认不纳入版本控制。

## 架构文档

更完整的设计说明见 [ARCHITECTURE.md](./ARCHITECTURE.md)，包括模块划分、Agent 循环、权限链、上下文压缩与数据目录等。

## 致谢

灵感与能力对齐终端 AI 编程助手生态（如 Claude Code）；UI 与部分设计参考同类 Go 实现。
