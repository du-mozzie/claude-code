# Claude Code — 系统设计文档

> **来源说明**：本文档基于 2026-03-31 npm source map 泄露的源代码快照分析，项目路径 `Claude code/Claude code/claude-code/src/`，约 1900 个 TypeScript 文件。

---

## 目录

1. [整体架构](#1-整体架构)
2. [核心模块详解](#2-核心模块详解)
3. [数据流路径](#3-数据流路径)
4. [工具系统](#4-工具系统)
5. [MCP 集成](#5-mcp-集成)
6. [状态管理](#6-状态管理)
7. [上下文压缩](#7-上下文压缩)
8. [Bridge 系统](#8-bridge-系统)
9. [关键设计模式](#9-关键设计模式)
10. [Feature Flag 系统](#10-feature-flag-系统)
11. [安全与权限](#11-安全与权限)
12. [性能优化设计](#12-性能优化设计)

---

## 1. 整体架构

### 1.1 四层架构

```
┌─────────────────────────────────────────────────────────┐
│                    入口层 (Entry Layer)                   │
│  main.tsx · replLauncher.tsx · QueryEngine.ts · init.ts  │
├─────────────────────────────────────────────────────────┤
│                    核心层 (Core Layer)                    │
│  query.ts · toolOrchestration.ts · Tool.ts               │
│  commands.ts · tools.ts · context.ts                    │
├─────────────────────────────────────────────────────────┤
│                   服务层 (Service Layer)                  │
│  claude.ts · MCP Client · Compact · Coordinator · Bridge │
├─────────────────────────────────────────────────────────┤
│                基础设施层 (Infra Layer)                   │
│  AppState · bootstrap/state · Permissions · Telemetry   │
└─────────────────────────────────────────────────────────┘
```

### 1.2 运行模式

Claude Code 支持 4 种互斥的运行模式：

| 模式 | 入口 | 特点 |
|------|------|------|
| **REPL 交互模式** | `launchRepl()` | React/Ink 终端 UI，用户交互 |
| **SDK 无头模式** | `QueryEngine.submitMessage()` | 程序化调用，AsyncGenerator 接口 |
| **Coordinator 多 Agent 模式** | `CLAUDE_CODE_COORDINATOR_MODE=1` | 多 Agent 编排，4 阶段工作流 |
| **Bridge Remote Control 模式** | `bridgeMain.ts` | claude.ai web UI 远程控制本地 CLI |

### 1.3 技术栈

- **运行时**：Bun（不是 Node.js）
- **语言**：TypeScript，严格模式
- **终端 UI**：React + Ink（终端版 React）
- **LLM API**：Anthropic SDK（`@anthropic-ai/sdk`）
- **构建**：Bun bundler + Dead Code Elimination（`bun:bundle`）
- **测试**：Bun test

---

## 2. 核心模块详解

### 2.1 main.tsx — 程序入口

**文件**：`src/main.tsx` · 4684 行 · 789KB

程序唯一入口，职责：

1. **CLI 参数解析**：Commander.js，支持 `--print`（单次执行）、`--output-format`（json/text）、`--resume`（恢复会话）等选项
2. **启动优化**：并行执行预取任务（详见 §12）
3. **模式路由**：根据参数和环境变量分发到对应模式

```
main.tsx
├── profileCheckpoint()          ← 性能基准点
├── startMdmRawRead()            ← 并行预取 MDM 策略
├── startKeychainPrefetch()      ← 并行预取 Keychain
├── init()                       ← 配置/证书/遥测初始化
├── getTools()                   ← 加载工具注册表
├── getCommands()                ← 加载命令注册表
├── getMcpToolsCommandsAndResources() ← MCP 工具加载
└── launchRepl() / submitMessage() / bridgeMain() / coordinatorMode()
```

### 2.2 query.ts — Agent Loop 核心

**文件**：`src/query.ts` · 1730 行 · 69KB

**这是整个项目最核心的文件**，实现了 Agent Loop：

```typescript
// 简化示意
async function* query(params: QueryParams): AsyncGenerator<StreamEvent | Message | Terminal> {
  yield* queryLoop(params);
}

async function* queryLoop(params: QueryParams) {
  let state: State = initState(params);
  
  while (true) {
    // 1. 流式调用 LLM
    const events = streamQuery(state.messages, state.tools);
    for await (const event of events) {
      yield event;
      state = updateState(state, event);
    }
    
    // 2. 执行工具调用
    if (state.toolCalls.length > 0) {
      const results = await runTools(state.toolCalls, params.toolUseContext);
      state.messages.push(...toolResultMessages(results));
    }
    
    // 3. 检查停止条件
    if (shouldStop(state, params)) {
      yield Terminal;
      return;
    }
  }
}
```

**停止条件**（按优先级）：
1. `stop_reason === 'end_turn'` 且无工具调用
2. `maxTurns` 达到上限
3. `taskBudget.totalCostUSD` 超额
4. 接收到 `AbortSignal`

### 2.3 QueryEngine.ts — SDK 接口

**文件**：`src/QueryEngine.ts` · 1296 行 · 47KB

SDK 模式的会话管理器，持有完整会话状态：

```typescript
interface QueryEngineConfig {
  cwd: string;
  tools: Tool[];
  commands: Command[];
  mcpClients: McpClient[];
  agents: Agent[];
  canUseTool: CanUseToolFn;
  maxTurns: number;
  maxBudgetUsd: number;
  taskBudget: TaskBudget;
  jsonSchema: JSONSchema | undefined;
}

class QueryEngine {
  async *submitMessage(userMessage: string): AsyncGenerator<SDKMessage> {
    // 包装 query() 并管理会话历史
    // 追踪工具拒绝次数
    // yield SDKMessage 给调用方
  }
}
```

### 2.4 Tool.ts — 类型系统中枢

**文件**：`src/Tool.ts` · 793 行 · 30KB

定义了工具系统的所有核心类型：

```typescript
// 传递给每个工具调用的上下文对象（精简版）
interface ToolUseContext {
  options: ClaudeOptions;           // 全局选项
  abortController: AbortController; // 取消控制
  readFileState: ReadFileState;     // 读文件状态追踪
  getAppState: () => AppState;      // React 状态读取
  setAppState: (s) => void;         // React 状态写入
  setToolJSX: (jsx) => void;        // 工具 UI 渲染
  agentId: string;                  // 当前 Agent ID
  queryTracking: QueryChainTracking; // 递归追踪
  messages: MessageParam[];         // 当前消息历史（只读）
  toolPermissionContext: ToolPermissionContext;
  // ... 20+ 更多字段
}

// 递归 Agent 追踪
interface QueryChainTracking {
  chainId: string;  // 顶层会话唯一 ID，递归中保持不变
  depth: number;    // AgentTool 每次递归 +1
}
```

### 2.5 toolOrchestration.ts — 工具编排引擎

**文件**：`src/services/tools/toolOrchestration.ts` · 189 行

```
输入: toolCalls[] = [Read, Read, Write, Read, Read, Write]

partitionToolCalls() 分批:
  批次1: [Read, Read]     ← 并发执行
  批次2: [Write]          ← 串行执行
  批次3: [Read, Read]     ← 并发执行
  批次4: [Write]          ← 串行执行

runTools() 按批次执行:
  Promise.all(批次1, maxConcurrency=10)
  await 批次2
  Promise.all(批次3, maxConcurrency=10)
  await 批次4
```

**关键规则**：
- `tool.readOnly === true` → 可并发
- `tool.readOnly === false`（写工具） → 强制串行，独占一批
- 环境变量 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`（默认 10）限制并发上限

---

## 3. 数据流路径

### 3.1 REPL 交互模式

```
用户键入命令
    │
    ▼
main.tsx: launchRepl()
    │
    ▼
replLauncher.tsx: <App><REPL /></App>  ← React/Ink 渲染
    │
    ▼
REPL Component: 捕获用户输入
    │
    ▼
query.ts: queryLoop()  ← while(true) Agent Loop 启动
    │
    ├──► claude.ts: streamQuery()  ← Anthropic SDK 流式调用
    │         │
    │         └──► 流式 yield StreamEvent 给 UI
    │
    ├──► toolOrchestration.ts: runTools()  ← 工具执行
    │         │
    │         ├──► BashTool / FileEditTool / ...（写，串行）
    │         └──► GlobTool / GrepTool / ...（读，并发）
    │
    └──► Terminal event  ← 完成，等待下一轮用户输入
```

### 3.2 SDK 无头模式

```
调用方代码
    │
    ▼
QueryEngine.submitMessage(userMessage)  ← AsyncGenerator
    │
    ├── 追加消息到 this.messages[]
    │
    ▼
query.ts: query(params)  ← 相同的 query loop
    │
    ├── canUseTool 包装：追踪拒绝次数
    │
    └── yield SDKMessage  ← 格式化结果返回调用方
              │
              ├── SDKAssistantMessage（LLM 回复）
              ├── SDKToolUseMessage（工具调用）
              ├── SDKToolResultMessage（工具结果）
              └── SDKResultMessage（最终结果 + usage + denials）
```

### 3.3 Coordinator 多 Agent 模式

```
环境变量: CLAUDE_CODE_COORDINATOR_MODE=1
    │
    ▼
main.tsx: 路由到 coordinatorMode
    │
    ▼
coordinatorMode.ts: getCoordinatorSystemPrompt()
    │  ← 4阶段 prompt: Research → Synthesis → Implementation → Verification
    │
    ▼
query.ts (Coordinator Loop)
    │
    ├──► 调用 AgentTool → 递归调用 query.ts（depth+1）
    │         │
    │         ├── Worker 独立消息历史（与 Coordinator 隔离）
    │         │
    │         └── Worker 执行完毕 → 结果以 XML 注入 Coordinator
    │               <task-notification>
    │                 <result>...</result>
    │               </task-notification>
    │
    └──► Coordinator 汇总所有 Worker 结果 → 进入 Verification 阶段
```

### 3.4 Bridge Remote Control 模式

```
claude.ai Web UI
    │
    │  (WebSocket / REST API)
    ▼
bridgeMain.ts: 多会话管理器
    │
    ├── 轮询后端 API（指数退避：2s → 120s → 600s 放弃）
    │
    ├── 收到 WorkData → spawn 本地会话（3种模式）
    │     ├── single-session：单进程
    │     ├── worktree：git worktree 隔离
    │     └── same-dir：共用目录
    │
    ▼
sessionRunner.ts: 本地 CLI 进程
    │
    ▼
replBridge.ts: WebSocket 双向通道
    │
    ├──► 本地执行 query loop（同 REPL 模式）
    │
    ├──► Web UI 发送 server control request（权限决策）
    │
    └──► 本地 CLI 响应，结果通过 WebSocket 回传 claude.ai
```

---

## 4. 工具系统

### 4.1 工具分类

| 类别 | 工具 | 读/写 | 并发 |
|------|------|-------|------|
| 文件系统 | FileReadTool, GlobTool, GrepTool, LSTool | 只读 | ✅ |
| 文件系统 | FileEditTool, FileWriteTool | 写入 | ❌ |
| Shell | BashTool | 写入 | ❌ |
| 网络 | WebFetchTool, WebSearchTool | 只读 | ✅ |
| Agent | AgentTool, SkillTool, MCPTool | 取决于子工具 | 受限 |
| 任务管理 | TaskCreateTool, TaskUpdateTool, TaskListTool | 写入/只读 | 混合 |
| 团队协作 | TeamCreateTool, TeamDeleteTool, SendMessageTool | 写入 | ❌ |
| 开发辅助 | LSPTool, NotebookReadTool, NotebookEditTool | 读/写 | 混合 |

### 4.2 AgentTool — 递归 Agent

AgentTool 是工具中最特殊的一个：它递归调用 `query.ts`，创建独立的子 Agent。

```
AgentTool.call(input, toolUseContext)
    │
    ├── 创建新的 messages[]（独立，不继承父历史）
    ├── depth = toolUseContext.queryTracking.depth + 1
    │
    ▼
query.ts queryLoop()（depth=1, 2, 3...）
    │
    └── 子 Agent 完成 → 返回结果给父 AgentTool
```

**深度限制**：防止无限递归，最大嵌套深度通过 `QueryChainTracking.depth` 追踪。

### 4.3 SkillTool — 技能执行

内置技能（~10 个）通过 `SkillTool` 执行。技能注册：

```typescript
// src/skills/bundled/index.ts
export function initBundledSkills() {
  registerSkill('updateConfig', updateConfigSkill);
  registerSkill('keybindings', keybindingsSkill);
  registerSkill('verify', verifySkill);
  registerSkill('debug', debugSkill);
  registerSkill('remember', rememberSkill);
  registerSkill('simplify', simplifySkill);
  // ... feature-gated skills
  if (feature('KAIROS')) registerSkill('dream', dreamSkill);
  if (feature('AGENT_TRIGGERS')) registerSkill('loop', loopSkill);
}
```

---

## 5. MCP 集成

### 5.1 传输协议

```
MCP Server
    │
    ├── stdio transport    ← 子进程，最常见
    ├── SSE transport      ← Server-Sent Events，远程
    ├── sse-ide transport  ← IDE 特有 SSE 变体
    ├── HTTP transport     ← 无状态 REST
    ├── WS transport       ← WebSocket，低延迟
    └── SDK transport      ← 进程内，零延迟
```

### 5.2 工具适配流程

```
MCP Server 声明 tools/list
    │
    ▼
client.ts: 读取 JSON Schema
    │
    ▼
MCPTool 包装（适配 Tool 接口）
    │
    ▼
getMcpToolsCommandsAndResources()
    │
    ▼
tools.ts getTools() 合并到工具注册表
    │
    ▼
query loop 可以调用外部 MCP 工具
```

### 5.3 配置作用域（优先级从高到低）

| 作用域 | 配置文件 | 说明 |
|--------|----------|------|
| managed | 企业管理下发 | 最高优先级，不可被覆盖 |
| enterprise | 企业配置 | 企业级策略 |
| claudeai | claude.ai 注入 | Bridge 模式下注入 |
| user | `~/.config/claude/...` | 用户级配置 |
| project | `.mcp.json` | 项目级，team 共享 |
| local | 临时配置 | 本次会话有效 |
| dynamic | 运行时注入 | 程序动态添加 |

---

## 6. 状态管理

### 6.1 双层状态设计

Claude Code 有意识地分离了两类状态：

| 类型 | 文件 | 特点 | 生命周期 |
|------|------|------|---------|
| **React UI 状态** | `AppState.tsx` + `AppStateStore.ts` | React Context，可订阅 | 组件挂载期间 |
| **进程全局状态** | `bootstrap/state.ts` | 普通全局变量，非 React | 整个进程生命周期 |

这种设计**防止了 React 生命周期与非 UI 逻辑的耦合**。工具执行代码不需要 React Hook，直接读写 `bootstrap/state.ts`。

### 6.2 AppState（React UI 状态）

```typescript
interface AppState {
  settings: Settings;
  mainLoopModel: string;
  toolPermissionContext: ToolPermissionContext;
  kairosEnabled: boolean;
  speculationState: SpeculationState;      // 预测执行
  coordinatorTaskIndex: number;
  expandedView: boolean;
  completionBoundary: CompletionBoundary;  // 完成边界追踪
  // ...
}

// Provider 结构
<AppStoreContext.Provider>    ← 主状态
  <MailboxProvider>           ← 团队消息
    <VoiceProvider>           ← 语音（feature-gated）
      {children}
    </VoiceProvider>
  </MailboxProvider>
</AppStoreContext.Provider>
```

### 6.3 bootstrap/state.ts（进程全局状态）

```typescript
// 全局单例（非 React）
let originalCwd: string;
let totalCostUSD: number;
let sessionId: string;
let modelUsage: Map<string, ModelUsage>;

// Turn-scoped metrics（每轮重置）
let turnToolDurationMs: number;
let turnHookDurationMs: number;
let turnClassifierDurationMs: number;

// OpenTelemetry providers
let traceProvider: TracerProvider;
let meterProvider: MeterProvider;
```

---

## 7. 上下文压缩

### 7.1 五种压缩策略

```
Token 使用量监控
    │
    ▼
autoCompact.ts: 每轮检查 token 数
    │
    ├── 未超阈值 → 继续 query loop
    │
    └── 超过阈值 → 选择压缩策略
              │
              ├── compact.ts         ← 默认主策略（LLM 生成摘要）
              ├── microCompact.ts    ← 轻量，仅精简工具输出
              ├── snipCompact.ts     ← 语义截断（feature-gated）
              └── reactiveCompact.ts ← 事件驱动（feature-gated）
```

### 7.2 compact.ts 主逻辑

主压缩策略使用 LLM 本身来生成摘要：

1. 构建 "请总结这段对话历史" 的 prompt
2. 调用 LLM（同一个模型）生成压缩后的历史
3. 用压缩历史替换 `messages[]`
4. 继续 query loop

**保留策略**：最近 N 轮对话不压缩（避免截断当前任务上下文）。

---

## 8. Bridge 系统

### 8.1 架构概览

```
claude.ai Web UI
       │
       │  WebSocket（ingress）
       ▼
bridgeMain.ts（本地 Claude Code 进程）
       │
       ├── 轮询 backend API
       │     backoff: 2s → (2x) → 120s max → 600s give-up
       │
       ├── 收到任务 → spawn 本地会话
       │
       ▼
replBridge.ts（WebSocket 代理）
       │
       ├── 本地 query loop（与 REPL 模式相同）
       │
       ├── UI 权限决策 ←→ server control request
       │
       └── 结果流 →→→ claude.ai Web UI
```

### 8.2 WorkSecret 协议

Bridge 模式通过 `WorkSecret` 类型传递认证信息：

```typescript
interface WorkSecret {
  session_ingress_token: string;  // WebSocket 认证
  api_base_url: string;           // API 地址
  sources: Source[];              // 数据源
  auth: AuthConfig;               // 认证配置
  mcp_config: McpConfig;          // MCP 配置注入
}
```

### 8.3 三种 Spawn 模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| `single-session` | 单进程会话 | 默认，简单场景 |
| `worktree` | git worktree 隔离 | 并发多任务 |
| `same-dir` | 共用工作目录 | 协作场景 |

---

## 9. 关键设计模式

### 9.1 AsyncGenerator 模式

整个数据流用 `AsyncGenerator` 贯穿，好处：

- **背压控制**：消费者控制消费速度，LLM token 流不会内存溢出
- **可取消**：通过 `AbortController` 从外部取消
- **可组合**：`yield*` 链式组合多个生成器

```typescript
async function* query(): AsyncGenerator<StreamEvent | Message | Terminal> {
  yield* queryLoop();  // 委托给子生成器
}
```

### 9.2 Dead Code Elimination（DCE）

```typescript
import { feature } from 'bun:bundle';

// 编译时决策（不是运行时 if）
if (feature('COORDINATOR_MODE')) {
  tools.push(coordinatorTool);
}
```

Bun bundler 在构建时求值 `feature()` 调用，将整个 `if` 块从产物中移除（如果 flag 为 false）。**结果**：不同构建产物包含不同功能集，无需运行时判断。

已知 Feature Flags（部分）：

| Flag | 功能 |
|------|------|
| `COORDINATOR_MODE` | 多 Agent 编排 |
| `BRIDGE_MODE` | Remote Control |
| `KAIROS` | 未知高级功能 |
| `KAIROS_DREAM` | KAIROS 子功能 |
| `VOICE_MODE` | 语音输入 |
| `AGENT_TRIGGERS` | 自动化触发 |
| `AGENT_TRIGGERS_REMOTE` | 远程 Agent 触发 |
| `SPECULATION` | 预测执行 |
| `ULTRAPLAN` | 超级计划模式 |
| `PROACTIVE` | 主动建议 |
| `REVIEW_ARTIFACT` | 代码审查产物 |

### 9.3 双模式共享核心（REPL/SDK 共用 query.ts）

REPL 模式和 SDK 模式使用完全相同的 `query.ts`，通过 `ToolUseContext` 中的回调函数区分行为：

```
REPL: toolUseContext.setToolJSX = (jsx) => renderToTerminal(jsx)
SDK:  toolUseContext.setToolJSX = (jsx) => collectForSDKOutput(jsx)

REPL: toolUseContext.canUseTool = askUserInTerminal
SDK:  toolUseContext.canUseTool = checkPermissionRules
```

这确保了两种模式下 **Agent Loop 逻辑完全一致**，行为差异仅在边界处（UI 展示和权限决策）注入。

### 9.4 Memoize + 缓存失效

`context.ts` 和 `commands.ts` 都使用 memoize 缓存：

- `context.ts`：git context 和 CLAUDE.md 内容 memoized，仅在 system prompt 注入内容变化时清除
- `commands.ts`：COMMANDS 列表 memoized，读取配置后缓存

### 9.5 预测执行（Speculation）

`SpeculationState` 支持在用户输入完成前提前执行只读操作：

```typescript
interface SpeculationState {
  status: 'idle' | 'active';
  abort: AbortController | null;
  messagesRef: Ref<MessageParam[]>;    // 推测用消息
  writtenPathsRef: Ref<Set<string>>;   // 已写入路径追踪
}
```

当用户还在打字时，系统预测可能需要的文件读取，提前执行以减少感知延迟。如果预测错误（用户改变了意图），通过 `AbortController` 取消。

---

## 10. Feature Flag 系统

### 10.1 编译时 DCE

```typescript
// bun:bundle 提供的编译时函数
import { feature } from 'bun:bundle';

// ✅ 编译时求值，false 分支被完全移除
if (feature('VOICE_MODE')) {
  // 这段代码在 VOICE_MODE=false 的构建中不存在
  import('./voiceTools').then(registerVoiceTools);
}
```

### 10.2 工具级 Flag

```typescript
// tools.ts
export function getAllBaseTools(): Tool[] {
  return [
    new BashTool(),
    new FileReadTool(),
    // ...
    ...(feature('VOICE_MODE') ? [new VoiceTool()] : []),
    ...(feature('KAIROS') ? [new KairosTool()] : []),
    ...(feature('AGENT_TRIGGERS') ? [new ScheduleCronTool()] : []),
  ];
}
```

### 10.3 命令级 Flag

```typescript
// commands.ts
const COMMANDS: Command[] = [
  helpCommand,
  clearCommand,
  // ...
  ...(feature('BRIDGE_MODE') ? [bridgeCommand] : []),
  ...(feature('VOICE_MODE') ? [voiceCommand] : []),
  ...(feature('ULTRAPLAN') ? [ultraplanCommand] : []),
];
```

---

## 11. 安全与权限

### 11.1 四种权限模式

| 模式 | 行为 | 使用场景 |
|------|------|---------|
| `default` | 敏感操作询问用户 | 日常交互 |
| `bypass` | 跳过所有权限检查 | CI/CD 自动化 |
| `plan` | 只展示计划，不执行 | 代码审查 |
| `auto` | 根据规则自动决策 | 配置了 allow 规则 |

### 11.2 规则系统

```typescript
interface ToolPermissionContext {
  mode: 'default' | 'bypass' | 'plan' | 'auto';
  alwaysAllowRules: PermissionRule[];  // 永远允许
  alwaysDenyRules: PermissionRule[];   // 永远拒绝
  alwaysAskRules: PermissionRule[];    // 永远询问
}
```

规则匹配到工具级别，例如：
- 允许 `FileReadTool` 读取 `src/**`
- 拒绝 `BashTool` 执行 `rm -rf`
- 询问任何 `FileWriteTool` 操作

### 11.3 Bridge 模式特殊权限

Bridge 模式下，权限决策可以由 claude.ai Web UI 远程控制：
- 本地 CLI 遇到需要确认的操作 → 发 `server_control_request` 给 claude.ai
- claude.ai 用户确认/拒绝 → 发回 `server_control_response`
- 本地 CLI 继续或中止操作

---

## 12. 性能优化设计

### 12.1 启动并行预取

`main.tsx` 在加载重量级模块前，并行启动多个 I/O 任务：

```typescript
// 并行启动，不 await（fire and forget）
const mdmReadPromise = startMdmRawRead();        // MDM 策略文件
const keychainPromise = startKeychainPrefetch();  // Keychain 读取
const growthbookPromise = initGrowthBook();       // Feature flags

// 执行 CPU 密集的模块加载
const { init } = await import('./entrypoints/init.ts');
await init();

// 此时 I/O 任务通常已完成，await 几乎无等待
await mdmReadPromise;
await keychainPromise;
```

### 12.2 OpenTelemetry 懒加载

OpenTelemetry 约 400KB，如果在启动时同步加载会增加明显延迟。解决方案：

```typescript
// init.ts
// ❌ 不这样做
import { trace, metrics } from '@opentelemetry/api'; // 400KB 同步加载

// ✅ 懒加载
const telemetry = await import('./telemetry.ts'); // 仅在需要时加载
```

### 12.3 提示缓存（Prompt Caching）

`claude.ts` 实现了 Anthropic 的 prompt caching API：
- 系统 prompt 标记为可缓存（`cache_control: "ephemeral"`）
- 重复调用复用缓存 token（费用约 1/10）
- `PROMPT_CACHING_SCOPE` beta 头控制缓存范围

### 12.4 工具并发执行

只读工具批量并发，实测显著降低多文件操作延迟。典型场景：

```
# 单轮 Agent Loop 中读取 10 个文件
串行: 10 × 50ms = 500ms
并发: max(50ms × N/10) = ~50ms （10 个并发批）
```

---

## 附录：文件速查

| 文件路径 | 大小 | 核心职责 |
|---------|------|---------|
| `src/main.tsx` | 789KB / 4684L | 程序入口，模式路由 |
| `src/query.ts` | 69KB / 1730L | **Agent Loop 核心** |
| `src/QueryEngine.ts` | 47KB / 1296L | SDK 会话管理 |
| `src/Tool.ts` | 30KB / 793L | 工具类型系统 |
| `src/tools.ts` | 17KB / 390L | 工具注册表 |
| `src/commands.ts` | 25KB / 755L | Slash 命令注册 |
| `src/context.ts` | 6KB / 190L | System/User 上下文构建 |
| `src/services/api/claude.ts` | 126KB / 3420L | Anthropic SDK 封装 |
| `src/services/tools/toolOrchestration.ts` | - / 189L | 工具编排引擎 |
| `src/services/mcp/client.ts` | 120KB / 3349L | MCP 客户端 |
| `src/services/compact/compact.ts` | 61KB | 主压缩逻辑 |
| `src/coordinator/coordinatorMode.ts` | 19KB / 370L | Coordinator 多 Agent |
| `src/bridge/bridgeMain.ts` | 116KB / 3000L | Bridge 多会话管理 |
| `src/bridge/replBridge.ts` | 101KB / 2407L | Bridge WebSocket 层 |
| `src/state/AppStateStore.ts` | 22KB / 570L | React UI 状态 |
| `src/bootstrap/state.ts` | 57KB / 1759L | 进程全局状态 |
| `src/entrypoints/init.ts` | 14KB / 341L | 初始化 |
| `src/skills/bundled/index.ts` | 3KB / 80L | 内置技能注册 |
| `src/plugins/bundled/index.ts` | 1KB / 24L | Plugin Scaffold |

---

*文档生成时间：2026-03-31 | 分析基于 npm source map 泄露快照*
