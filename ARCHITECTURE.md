# RooCode 架构文档

> 版本：0.2.0  
> 文档生成日期：2026-06-24

---

## 1. 项目概述

**RooCode** 是一款运行在终端中的 AI 编程助手，对标 Claude Code / Cursor Agent 类产品。它通过 Textual 构建 TUI 界面，连接 Anthropic / OpenAI 兼容 API，并内置文件操作、Shell 执行、子 Agent 协作、Git Worktree 隔离、MCP 扩展等能力。

### 1.1 核心能力

| 能力 | 说明 |
|------|------|
| 交互式 TUI | 流式对话、工具调用可视化、权限确认、Plan 模式审批 |
| 非交互模式 | `roocode -p "prompt"` 单次执行并输出到 stdout |
| 工具调用 | Read/Write/Edit/Glob/Grep/Bash 及扩展工具 |
| 权限控制 | 五层权限决策 + 四种运行模式 |
| 上下文管理 | Token 追踪、自动压缩、工具结果裁剪 |
| 持久化 | Session JSONL、长期记忆、文件历史 |
| 多 Agent | 子 Agent、Fork、团队协调、后台任务 |
| 扩展 | Skills、Hooks、MCP Server |

### 1.2 技术栈

| 类别 | 技术 |
|------|------|
| 语言 | Python ≥ 3.11 |
| TUI | [Textual](https://textual.textualize.io/) ≥ 2.1 |
| LLM SDK | anthropic ≥ 0.42、openai ≥ 1.60 |
| 协议扩展 | MCP ≥ 1.12 |
| 数据校验 | Pydantic ≥ 2.0 |
| 配置 | PyYAML |
| HTTP | httpx |
| 构建 | Hatchling |
| 测试 | pytest、pytest-asyncio |

---

## 2. 系统架构总览

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         表现层 (Presentation)                            │
│  RooCodeApp (Textual)  │  ChatInput  │  Dialogs  │  TeammateTree        │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ AgentEvent 流 / UIController 协议
┌───────────────────────────────────▼─────────────────────────────────────┐
│                         应用层 (Application)                             │
│  Agent (主循环)  │  CommandRegistry  │  SkillExecutor                    │
└───────┬───────────────┬───────────────┬───────────────┬─────────────────┘
        │               │               │               │
┌───────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
│ ToolRegistry │ │ Permission  │ │  Context    │ │  Memory     │
│ + MCP Tools  │ │ Checker     │ │  Manager    │ │  Manager    │
└───────┬──────┘ └─────────────┘ └─────────────┘ └─────────────┘
        │
┌───────▼──────────────────────────────────────────────────────────────┐
│                         领域服务层 (Domain Services)                    │
│  Agents/Teams  │  Worktree  │  Skills  │  Hooks  │  FileHistory        │
└───────┬────────────────────────────────────────────────────────────────┘
        │
┌───────▼────────────────────────────────────────────────────────────────┐
│                         基础设施层 (Infrastructure)                       │
│  LLMClient (Anthropic/OpenAI)  │  Serialization  │  Config Loader    │
│  ConversationManager           │  SessionManager │  MCPManager         │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.1 设计原则

1. **事件驱动 UI**：`Agent.run()` 通过 `AsyncIterator[AgentEvent]` 向 UI 推送流式文本、工具调用、权限请求等事件，UI 与 Agent 逻辑解耦。
2. **工具即插件**：所有能力通过 `Tool` 抽象 + `ToolRegistry` 注册，MCP 工具动态注入。
3. **分层权限**：从 Plan 模式例外 → 安全命令 → 危险命令 → 路径沙箱 → 规则引擎 → 模式兜底 → HITL，逐层决策。
4. **配置分层合并**：`~/.RooCode/config.yaml` → 项目 `.RooCode/config.yaml` → `.RooCode/config.local.yaml` 逐层覆盖。
5. **尽力而为的容错**：Context Window 四层 fallback、MCP 连接失败不阻塞启动、Memory recall 超时降级。

---

## 3. 启动与入口

### 3.1 CLI 入口

入口点定义于 `pyproject.toml`：

```toml
[project.scripts]
roocode = "RooCode.__main__:main"
```

`RooCode/__main__.py` 负责：

1. 创建 `.RooCode/` 目录并初始化日志（`.RooCode/debug.log`）
2. 解析 CLI 参数（`--mode`、`-p`）
3. 加载配置与 Hooks
4. 分支：
   - **交互模式**：启动 `RooCodeApp`（Textual TUI）
   - **非交互模式**：`asyncio.run(_run_prompt(...))` 直接执行 Agent

### 3.2 配置加载

`RooCode/config.py` 中的 `load_config()` 按优先级合并：

```
~/.RooCode/config.yaml
    ↓ merge
./.RooCode/config.yaml
    ↓ merge
./.RooCode/config.local.yaml
```

核心配置结构 `AppConfig`：

| 字段 | 说明 |
|------|------|
| `providers` | LLM 提供商列表（protocol、base_url、model、api_key 等） |
| `permission_mode` | 默认权限模式 |
| `mcp_servers` | MCP Server 配置（stdio 或 HTTP） |
| `raw_hooks` | Hook 定义 |
| `enable_fork` | 是否允许 Fork 当前对话 |
| `enable_verification_agent` | 是否启用 Verification 内置 Agent |
| `worktree` | Git Worktree 配置 |
| `teammate_mode` | 队友后端（in-process / tmux / iterm2） |
| `enable_coordinator_mode` | 协调者模式 |

`ProviderConfig.get_context_window()` 四层 fallback：

1. 配置文件显式 `context_window`
2. 运行时从 API `/v1/models` 拉取（Anthropic）
3. 内置模型名 → 窗口映射表
4. 默认值（Claude → 200K，其他 → 128K）

---

## 4. 核心 Agent 循环

`RooCode/agent.py` 中的 `Agent` 类是整个系统的核心编排器。

### 4.1 主循环流程

```
run(conversation)
  │
  ├─ inject_environment()      # 工作目录、Skill/Agent 目录
  ├─ inject_long_term_memory() # AGENTS.md / MEMORY 等指令
  ├─ run_hooks("session_start")
  │
  └─ while True:  (max_iterations=50)
       │
       ├─ drain notifications   # 后台任务 / 队友消息
       ├─ check auto_compact    # 接近 context window 时自动压缩
       ├─ apply_tool_result_budget()  # 裁剪过大的工具输出
       │
       ├─ build_system_prompt()
       ├─ client.stream(conversation, system, tools)
       │     └─ StreamCollector → AgentEvent 流
       │
       ├─ 若有 tool_calls:
       │     ├─ partition_tool_calls()  # 并发安全工具批量执行
       │     ├─ permission_checker.check() → allow/deny/ask
       │     ├─ run_pre_tool_hooks()
       │     ├─ tool.execute()
       │     └─ run_post_tool_hooks()
       │
       ├─ stop_reason == "end_turn" → TurnComplete
       └─ 无 tool_calls → LoopComplete → 退出
```

### 4.2 AgentEvent 类型

UI 层通过以下事件类型渲染界面：

| 事件 | 用途 |
|------|------|
| `StreamText` | LLM 流式文本 |
| `ThinkingText` | Extended thinking 内容 |
| `ToolUseEvent` | 工具调用开始 |
| `ToolResultEvent` | 工具执行结果 |
| `PermissionRequest` | 需用户确认的权限请求 |
| `TurnComplete` | 单轮对话结束 |
| `LoopComplete` | 整个 Agent 循环结束 |
| `CompactNotification` | 上下文压缩通知 |
| `HookEvent` | Hook 执行结果 |
| `RetryEvent` | API 重试 |
| `ErrorEvent` | 错误 |

### 4.3 流式工具执行

`StreamingExecutor` 在 LLM 流式返回 tool call 参数时即可并行提交工具执行任务，减少端到端延迟。`partition_tool_calls()` 将标记为 `is_concurrency_safe=True` 的连续工具调用合并为并发批次（如 Glob、Grep、ReadFile）。

### 4.4 System Prompt 构建

`RooCode/prompts.py` 使用 `PromptBuilder` 按优先级（0–95）组装分段：

- Identity、System、DoingTasks、ToolUse、PlanMode 等
- 环境上下文（OS、工作目录、日期）
- 激活的 Skill 正文
- Skill / Sub-Agent 目录

---

## 5. LLM 客户端层

`RooCode/client.py` 抽象 LLM 交互：

```
LLMClient (ABC)
  ├── AnthropicClient    # Messages API + Prompt Caching
  └── OpenAIClient       # Chat Completions / Responses API
```

### 5.1 协议适配

- **Anthropic**：`build_anthropic_messages()`，支持 `cache_control: ephemeral` 标记最后 user block 和 tool schema
- **OpenAI / openai-compat**：`build_chat_completion_messages()` 或 `build_openai_input()`

### 5.2 流式事件

统一抽象为 `StreamEvent`：

```
TextDelta | ThinkingDelta | ThinkingComplete |
ToolCallStart | ToolCallDelta | ToolCallComplete | StreamEnd
```

### 5.3 错误处理

| 异常 | 场景 |
|------|------|
| `AuthenticationError` | API Key 缺失或无效 |
| `RateLimitError` | 限流（含 retry_after） |
| `NetworkError` | 网络故障 |
| `LLMError` | 通用 LLM 错误 |

Agent 内置指数退避重试与 `max_output_tokens` 自动升级恢复。

---

## 6. 对话与序列化

### 6.1 ConversationManager

`RooCode/conversation.py` 维护内存中的对话历史：

```python
@dataclass
class Message:
    role: str                    # "user" | "assistant"
    content: str
    tool_uses: list[ToolUseBlock]
    tool_results: list[ToolResultBlock]
    thinking_blocks: list[ThinkingBlock]
```

**Token 估算策略**：

- `record_usage_anchor()`：API 返回真实 token 后建立锚点
- `current_tokens()`：锚点 baseline + 锚点之后消息的字符估算（3.5 chars/token）

### 6.2 Serialization

`RooCode/serialization.py` 负责将 `ConversationManager` 转换为各 API 所需的消息格式，处理 tool_use / tool_result 交错、thinking block 等复杂结构。

---

## 7. 工具系统

### 7.1 Tool 抽象

```python
class Tool(ABC):
    name: str
    description: str
    params_model: type[BaseModel]   # Pydantic 参数校验
    category: ToolCategory           # "read" | "write" | "command"
    is_concurrency_safe: bool
    should_defer: bool               # 延迟加载（ToolSearch）
```

### 7.2 内置工具

| 工具 | 类别 | 说明 |
|------|------|------|
| `ReadFile` | read | 读取文件（含 FileCache） |
| `WriteFile` | write | 写入文件（含 FileHistory 快照） |
| `EditFile` | write | 字符串替换编辑 |
| `Bash` | command | Shell 命令执行 |
| `Glob` | read | 文件模式匹配 |
| `Grep` | read | 内容搜索 |
| `ToolSearch` | read | 延迟工具发现 |
| `LoadSkill` | read | 激活 Skill |
| `AskUserQuestion` | read | 向用户提问（HITL） |
| `ExitPlanMode` | read | 退出 Plan 模式 |
| `Agent` | command | 启动子 Agent |
| `TeamCreate` / `TeamDelete` | command | 团队管理 |
| `EnterWorktree` / `ExitWorktree` | command | Worktree 切换 |
| `SendMessage` | command | 队友消息（团队模式） |
| `SyntheticOutput` | read | 协调者模式合成输出 |
| Task* 工具 | — | 任务看板 CRUD |

### 7.3 ToolRegistry

- `register()` / `get()` / `list_tools()`
- `get_all_schemas(protocol)`：按协议生成 tool schema
- `get_deferred_tool_names()` / `search_deferred()`：ToolSearch 延迟加载机制
- MCP 工具以 `mcp__{server}__{tool}` 命名注册

### 7.4 MCP 集成

```
MCPManager
  ├── load_configs()
  ├── register_all_tools(registry)  → MCPToolWrapper
  └── shutdown()
```

`MCPClient` 支持 stdio 和 HTTP 两种传输，`MCPToolWrapper` 将 MCP tool 适配为内部 `Tool` 接口。

---

## 8. 权限系统

`RooCode/permissions/` 实现五层决策链：

```
Layer 0: Plan 模式例外（仅允许 Agent/ToolSearch/AskUser/ExitPlanMode/Plan 文件写入）
Layer 1: 安全只读命令自动放行（is_safe_command）
Layer 1b: 危险命令黑名单（DangerousCommandDetector）
Layer 2: 路径沙箱（PathSandbox，限制在工作目录内）
Layer 3: 规则引擎（RuleEngine，YAML 规则匹配）
Layer 4: 权限模式兜底（mode_decide）
Layer 5: HITL 人工确认（PermissionRequest → InlinePermissionWidget）
```

### 8.1 权限模式

| 模式 | 行为 |
|------|------|
| `default` | 读操作放行，写/命令需确认 |
| `accept-edits` | 写操作自动放行 |
| `plan` | 仅规划，限制工具集 |
| `bypass` (YOLO) | 全部放行 |

规则文件路径（优先级递增）：

- `~/.RooCode/permissions.yaml`
- `./.RooCode/permissions.yaml`
- `./.RooCode/permissions.local.yaml`

---

## 9. 上下文管理

`RooCode/context/manager.py` 负责长对话的 token 预算管理。

### 9.1 自动压缩 (auto_compact)

触发条件：对话 token 接近 `context_window - AUTO_COMPACT_SAFETY_MARGIN`

压缩流程：

1. 保留尾部近期消息（`KEEP_RECENT_TOKENS` / `MIN_KEEP_MESSAGES`）
2. 对前缀调用 LLM 生成摘要
3. 产出 `CompactBoundary(summary, keep)` 结构化结果
4. 重写 `conversation.history` 为 `[摘要消息] + [保留尾部]`

### 9.2 工具结果预算

| 机制 | 限制 |
|------|------|
| 单条结果 | `SINGLE_RESULT_CHAR_LIMIT = 50,000` |
| 聚合 | `AGGREGATE_CHAR_LIMIT = 200,000` |
| 旧结果裁剪 | 保留 `OLD_RESULT_SNIP_CHARS` + `<snipped>` 标记 |
| 持久化大结果 | 写入 `.RooCode/session/tool-results/` |

### 9.3 内容替换状态 (Design B)

`ContentReplacementState` 记录 tool result 的替换映射，在序列化时应用，避免原地修改历史消息。

### 9.4 恢复状态 (RecoveryState)

压缩前记录最近 ReadFile / Skill 调用，压缩后注入恢复上下文，防止 Agent 丢失关键文件认知。

---

## 10. 记忆与 Session

### 10.1 长期记忆

```
MemoryManager
  ├── user_mem_dir:   ~/.RooCode/memory/
  └── project_mem_dir: ./.RooCode/memory/
```

- `load_instructions(work_dir)`：加载 `AGENTS.md`、项目/用户指令
- `find_relevant_memories()`：发送消息前异步 recall（8s 超时）
- `_extract_memories()`：退出时自动提取记忆写入 markdown

### 10.2 Session 持久化

```
.RooCode/sessions/
  ├── session_{timestamp}_{id}.jsonl    # 对话记录
  └── session_{timestamp}_{id}.meta     # 元数据（摘要、token 统计）
```

记录类型 `RecordType`：

- `system_prompt` / `user` / `assistant` / `tool_result`
- `compression` / `compact_boundary`

Session 支持 resume、rewind（`/rewind` 命令）、过期清理（默认 30 天）。

### 10.3 文件历史

`RooCode/filehistory/history.py` 在 Write/Edit 前保存文件快照，支持 undo 操作。

---

## 11. Skills 系统

### 11.1 加载优先级

```
项目 .RooCode/skills/  →  用户 ~/.RooCode/skills/  →  内置 RooCode/skills/builtins/
```

同名 Skill 以先扫描到的为准（项目 > 用户 > 内置）。

### 11.2 Skill 格式

Markdown frontmatter + 正文，支持：

- 单文件 `.md`
- 目录 + `SKILL.md`

### 11.3 激活流程

1. System prompt 注入 Skill 目录
2. LLM 调用 `LoadSkill` 工具
3. `Agent.activate_skill()` 将 Skill 正文加入 active_skills
4. 后续 system prompt 包含激活 Skill 内容

### 11.4 SkillExecutor

`/skill` 命令可直接执行 Skill 定义的 workflow（独立 Agent 运行）。

---

## 12. 子 Agent 与团队

### 12.1 Agent 定义

```
.RooCode/agents/*.md   +   ~/.RooCode/agents/*.md   +   内置 builtins/
```

AgentDef 包含：`agent_type`、`when_to_use`、`system_prompt`、`tools`、`permission_mode`、`max_turns` 等。

### 12.2 AgentTool

通过 `Agent` 工具启动子 Agent：

| 模式 | 说明 |
|------|------|
| 指定 subagent_type | 使用预定义 Agent 定义 |
| 空 subagent_type + enable_fork | Fork 当前对话历史 |
| team_name 参数 | 作为队友加入团队 |

### 12.3 TaskManager

后台任务管理：

- `launch()` → 返回 task_id，异步执行
- `poll_completed()` → UI 轮询（2s 间隔）获取完成通知
- 完成后通过 `inject_task_notifications()` 注入 system-reminder

### 12.4 TeamManager

```
.RooCode/teams/{team-slug}/
  ├── config.json
  ├── tasks.json          # SharedTaskStore
  └── mailbox/            # 队友间消息
```

后端检测（`detect_backend`）：

- `in-process`：同进程 asyncio 协程
- `tmux`：独立 tmux pane
- `iterm2`：macOS iTerm2 分屏

协调者模式（`enable_coordinator_mode`）：Lead Agent 通过 `SyntheticOutput` 合成队友结果。

---

## 13. Git Worktree 隔离

`RooCode/worktree/` 提供 Agent 级别的代码隔离：

```
.RooCode/worktrees/{slug}/
  └── (git worktree checkout)
```

核心组件：

| 组件 | 职责 |
|------|------|
| `WorktreeManager` | 创建/切换/删除 worktree |
| `perform_post_creation_setup` | symlink node_modules/.venv 等 |
| `start_stale_cleanup_task` | 定期清理过期 worktree |
| `EnterWorktreeTool` / `ExitWorktreeTool` | Agent 工具接口 |

Worktree session 持久化到 `.RooCode/worktree-session.json`，应用重启后可恢复。

---

## 14. Hooks 系统

`RooCode/hooks/` 实现事件驱动的扩展点：

### 14.1 支持的事件

- `startup` / `shutdown`
- `session_start`
- `pre_tool_use` / `post_tool_use`（可 reject）

### 14.2 Hook 结构

```yaml
- id: my-hook
  event: pre_tool_use
  condition: ...        # 条件表达式
  action:
    type: shell | prompt
    command: ...
  reject: true          # pre_tool_use 时可拒绝工具
  async: true           # 异步执行
```

### 14.3 HookEngine

- `run_hooks(event, ctx)`：匹配并执行
- `run_pre_tool_hooks()`：返回 `ToolRejectedError` 阻止工具
- `drain_notifications()`：UI 展示 Hook 执行结果

---

## 15. 命令系统

`RooCode/commands/` 实现 Slash 命令：

| 命令 | 功能 |
|------|------|
| `/help` | 帮助 |
| `/compact` | 手动压缩上下文 |
| `/clear` | 清空对话 |
| `/plan` | 进入 Plan 模式 |
| `/session` | Session 管理（列表/resume/new） |
| `/mcp` | MCP 状态 |
| `/memory` | 记忆管理 |
| `/permission` | 权限模式切换 |
| `/rewind` | 回退对话 |
| `/status` | 状态信息 |
| `/skill` | Skill 执行 |
| `/worktree` | Worktree 管理 |
| `/tasks` | 后台任务列表 |
| `/trace` | Agent trace 查看 |

命令通过 `CommandRegistry` 注册，`ChatInput` 支持 Tab 补全和 `/` 前缀菜单。

---

## 16. TUI 应用层

`RooCode/app.py` 中的 `RooCodeApp` 是 Textual 应用主类。

### 16.1 布局

```
┌─ title-bar (Banner + Model + WorkDir) ─────────────────────┐
├─ chat-area (VerticalScroll) ───────────────────────────────┤
│   user-row / ai-row / tool-block / subagent-block          │
├─ input-area ───────────────────────────────────────────────┤
│   ChatInput                                                │
│   status-bar: [mode] [teammates] [model]                   │
│   CompletionPopup                                          │
└────────────────────────────────────────────────────────────┘
```

### 16.2 快捷键

| 按键 | 功能 |
|------|------|
| Enter | 提交消息 |
| Shift+Enter / Ctrl+J | 换行 |
| Tab | 命令补全 |
| Shift+Tab | 循环权限模式 |
| Ctrl+O | 展开/折叠工具块 |
| Escape | 取消 / 关闭弹窗 |
| Ctrl+C | 中断 / 退出 |

### 16.3 特殊交互

- `@filename`：文件引用自动展开内容
- `InlinePermissionWidget`：权限确认
- `InlinePlanWidget`：Plan 审批（YOLO / Manual / Feedback）
- `InlineAskUserWidget`：Agent 提问
- `TeammateTree`：队友进度实时展示

### 16.4 初始化顺序

Provider 选择 → PermissionChecker → Session/Memory → Agent → Skills → Worktree → Sub-Agents → Teams → MCP（异步）→ 通知轮询

---

## 17. 数据存储结构

```
.RooCode/
├── config.yaml              # 项目配置
├── config.local.yaml        # 本地覆盖（gitignore）
├── permissions.yaml         # 项目权限规则
├── permissions.local.yaml
├── debug.log                # 运行日志
├── history                  # 输入历史
├── AGENTS.md                # 项目 Agent 指令
├── memory/                  # 项目长期记忆
├── skills/                  # 项目 Skills
├── agents/                  # 项目 Agent 定义
├── plans/                   # Plan 模式产出
├── sessions/                # Session JSONL
│   ├── session_*.jsonl
│   └── session_*.meta
├── session/tool-results/    # 持久化的大工具输出
├── worktrees/               # Git worktree
├── teams/                   # 团队数据
└── worktree-session.json    # Worktree 会话状态

~/.RooCode/
├── config.yaml              # 全局配置
├── permissions.yaml         # 全局权限规则
├── memory/                  # 用户级记忆
├── skills/                  # 用户级 Skills
└── agents/                  # 用户级 Agent 定义
```

---

## 18. 模块依赖关系

```mermaid
graph TD
    Main["__main__.py"] --> App["app.py"]
    Main --> Agent["agent.py"]
    App --> Agent
    App --> Client["client.py"]
    App --> Commands["commands/"]
    App --> MCP["mcp/"]
    App --> Memory["memory/"]
    App --> Skills["skills/"]
    App --> Agents["agents/"]
    App --> Teams["teams/"]
    App --> Worktree["worktree/"]
    App --> Hooks["hooks/"]
    App --> Permissions["permissions/"]
    
    Agent --> Client
    Agent --> Tools["tools/"]
    Agent --> Context["context/"]
    Agent --> Conversation["conversation.py"]
    Agent --> Prompts["prompts.py"]
    Agent --> Permissions
    Agent --> Hooks
    
    Client --> Serialization["serialization.py"]
    Client --> Conversation
    
    Tools --> Permissions
    MCP --> Tools
    
    Commands --> Memory
    Commands --> Skills
```

---

## 19. 测试架构

测试位于 `tests/` 目录，使用 pytest + pytest-asyncio：

| 测试文件 | 覆盖模块 |
|----------|----------|
| `test_agent.py` | Agent 主循环 |
| `test_context.py` | 上下文压缩 |
| `test_permissions.py` | 权限决策 |
| `test_skills.py` | Skill 加载 |
| `test_teams.py` | 团队系统 |
| `test_worktree.py` | Worktree |
| `test_mcp.py` | MCP 集成 |
| `test_hooks.py` | Hooks |
| `test_memory.py` | 记忆系统 |
| `test_commands.py` | 命令系统 |
| `test_serialization.py` | 消息序列化 |
| `test_tool_search.py` | 延迟工具发现 |
| `test_subagent.py` | 子 Agent |
| `test_context_window.py` | Context Window 解析 |
| `test_replacement_state.py` | 内容替换 |
| `test_recovery.py` | 压缩恢复 |

---

## 20. 扩展指南

### 20.1 添加新工具

1. 在 `RooCode/tools/` 创建工具类，继承 `Tool`
2. 定义 Pydantic `params_model`
3. 实现 `async def execute(self, params) -> ToolResult`
4. 在 `create_default_registry()` 或 `RooCodeApp._select_provider()` 中注册

### 20.2 添加新命令

1. 在 `RooCode/commands/handlers/` 创建 handler
2. 定义 `Command` 对象（name、aliases、handler、description）
3. 加入 `ALL_COMMANDS` 列表

### 20.3 添加 Skill

在项目或用户目录创建：

```
.RooCode/skills/my-skill/SKILL.md
```

或单文件 `.RooCode/skills/my-skill.md`，使用 YAML frontmatter。

### 20.4 添加子 Agent

```
.RooCode/agents/explore.md
```

Frontmatter 指定 name、description、tools、permissionMode 等。

### 20.5 集成 MCP Server

在 `config.yaml` 添加：

```yaml
mcp_servers:
  - name: my-server
    command: npx
    args: ["-y", "my-mcp-package"]
```

或 HTTP 模式：

```yaml
mcp_servers:
  - name: remote-server
    url: https://example.com/mcp
    headers:
      Authorization: "Bearer ${MY_TOKEN}"
```

---

## 21. 已知限制与注意事项

1. **Windows 兼容性**：Teammate 后端的 tmux/iterm2 在 Windows 上不可用，默认降级为 in-process。
2. **Alt Screen**：使用 `NoAltScreenDriver` 避免部分终端的 alt screen 问题。
3. **API Key 安全**：配置文件中的 API Key 应通过环境变量 `${VAR}` 引用，避免提交到版本控制。
4. **并发限制**：仅 `is_concurrency_safe=True` 的工具可并行执行；Write/Edit/Bash 串行。
5. **Context Window 估算**：压缩阈值基于字符估算 + API 锚点，非精确 token 计数。

---

## 22. 术语表

| 术语 | 含义 |
|------|------|
| Agent | 核心 LLM 编排循环 |
| Tool | LLM 可调用的功能单元 |
| Skill | 可激活的专业能力包（Markdown） |
| Sub-Agent | 独立上下文的后台 Agent 实例 |
| Team | 多 Agent 协作单元 |
| Worktree | Git 隔离工作副本 |
| Hook | 事件触发的扩展脚本 |
| MCP | Model Context Protocol，外部工具协议 |
| HITL | Human-In-The-Loop，人工确认 |
| Compact | 上下文自动/手动压缩 |
| Fork | 复制当前对话历史到新 Agent |

---

*本文档基于 RooCode v0.2.0 源码分析生成，反映当前实现的架构设计。*
