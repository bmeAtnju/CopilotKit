# SCK-FEAction 设计 vs. CopilotKit 实现机制 — 全面对比分析

> 本文基于 CopilotKit 仓库（Nx monorepo）的**实际源码**，与内部《SCK-FEAction 设计》文档逐项对照。
> 所有代码引用均来自 `packages/core`、`packages/runtime`、`packages/react-core` 并已逐处核验。
> 约定：`file:line` 表示文件与行号；FEAction 引用对应原设计文档章节。

---

## 目录

1. [两套方案的定位](#一两套方案的定位)
2. [CopilotKit 实现机制详解](#二copilotkit-实现机制详解)
3. [字段级迁移映射表](#三字段级迁移映射表interface-action--frontendtool)
4. [三类 Action 的源码级实现路径](#四三类-action-的源码级实现路径)
5. [执行闭环行级走读](#五执行闭环行级走读copilotkit)
6. [Runtime 侧：LLM 流 → AG-UI 事件映射](#六runtime-侧llm-流--ag-ui-事件映射行级)
7. [HITL 后端恢复：三实现 vs 两模式](#七hitl-后端恢复copilotkit-三实现-vs-feaction-两模式)
8. [错误 / 取消 / 边界语义对比](#八错误--取消--边界语义对比)
9. [v1 useCopilotAction 路由决策树](#九v1-usecopilotaction-路由决策树源码)
10. [深层根因分析](#十深层根因为什么时序耦合会不同)
11. [对 PDF「对比总结」的技术校验](#十一对-pdf对比总结的技术校验)
12. [FEAction → CopilotKit 迁移指南](#十二feaction--copilotkit-完整迁移指南)
13. [结论与选型建议](#十三结论与选型建议)

---

## 一、两套方案的定位

| | **SCK-FEAction**（设计文档） | **CopilotKit**（本仓库） |
|---|---|---|
| 性质 | 华泰内部 SCK 的「前端 Action」**设计规范** | 开源的端到端 **Agent 框架 + 协议实现** |
| 核心目标 | 把前端交互能力「工具化」，让后端 Agent 能驱动 UI | 同样：让 LLM 调用前端能力，并新增「生成式 UI」 |
| 边界 | 只定义**前端 Action 契约 + SSE 触发指令格式**，回传通道交给宿主 App | 定义并实现**完整协议（AG-UI）**：前端 SDK + Runtime + Agent 全链路 |
| 关键词 | 松耦合、协议无关、可适配任意后端 | 协议驱动（AG-UI over SSE）、开箱即用、生成式 UI |

两者**设计思想高度同构**（FEAction 文档结尾也承认），核心差异在**耦合度**与**完成度**。

---

## 二、CopilotKit 实现机制详解

### 2.1 三层架构

```
前端 (React/Vue/Angular)                  Runtime (Hono/Express)              Agent
─────────────────────────                ──────────────────────             ─────────────
CopilotKitCore                            CopilotRuntime                     BuiltInAgent
  └─ RunHandler  ──POST RunAgentInput──▶  createCopilotEndpoint    ──▶       (Vercel AI SDK)
       (tools/context)                      AgentRunner.run()                LangGraph / CrewAI
  ◀── SSE: AG-UI events ──────────────      └─ SSE 流 (text/event-stream)    / 自定义 Agent
```

- 前端核心 `CopilotKitCore` / `RunHandler`：`packages/core/src/core/run-handler.ts`
- Runtime：`packages/runtime/src/v2/runtime/`（`createCopilotEndpoint` = Hono handler）
- 内置 Agent：`packages/runtime/src/agent/index.ts`（`BuiltInAgent`，基于 Vercel AI SDK `streamText`）
- 传输协议：**AG-UI**，事件枚举 `EventType` 来自 `@ag-ui/core`

### 2.2 Tool（即 FEAction 的 Action）数据结构

核心类型 `FrontendTool`（`packages/core/src/types.ts:32`）：

```ts
export type FrontendTool<T> = {
  name: string;                 // ≈ FEAction.id
  description?: string;         // ≈ FEAction.description（给 LLM 理解）
  parameters?: StandardSchemaV1<any, T>;  // ≈ FEAction.parameters，但用 Standard Schema(Zod/Valibot)
  handler?: (args, ctx) => Promise<unknown>;  // ≈ FEAction.handler
  followUp?: boolean;           // 是否在 handler 后再触发一轮 LLM
  agentId?: string;
  available?: boolean;          // 是否对 LLM 可见
};
```

React 层再扩展一个 `render`（生成式 UI，FEAction 无对应）：
`ReactFrontendTool = FrontendTool & { render? }`（`packages/react-core/src/v2/types/frontend-tool.ts:4`）。

> **关键差异**：CopilotKit 把「执行（handler）」与「渲染（render）」解耦——`addTool()` 注册给 LLM，`addHookRenderToolCall()` 注册 UI 渲染器，二者独立。FEAction 只有 handler，没有内建渲染层。

### 2.3 注册机制

通过 React Hook 在组件挂载时注册（`packages/react-core/src/v2/hooks/use-frontend-tool.tsx`）：

```ts
copilotkit.addTool(tool);                    // 进入 RunHandler._tools[]
if (tool.render) copilotkit.addHookRenderToolCall({...});  // 进入渲染注册表
```

对应 FEAction 的「宿主 App 向 SCK 注册 Action 列表」。

### 2.4 端到端闭环（最关键）

每次发起对话，`RunHandler.runAgent` 把工具表随请求发出（`run-handler.ts:342`）：

```ts
await agent.runAgent({
  forwardedProps,
  tools: this.buildFrontendTools(agent.agentId),  // {name, description, parameters(JSONSchema)}
  context: ...,                                    // useCopilotReadable 的可读上下文
});
```

`buildFrontendTools` **只发 schema，不发 handler**（`run-handler.ts:887`）。Runtime 端把 `input.tools`
转成 Vercel AI SDK 的 tool，**且不挂 execute**（`packages/runtime/src/agent/index.ts:588`）——这正是
「前端工具」与「服务端工具」的唯一区分：前端工具在 LLM 侧无 `execute`，服务端 `defineTool` 的工具才有 `execute`。

当 LLM 决定调用：Runtime 在 SSE 流中发 `TOOL_CALL_START → TOOL_CALL_ARGS(增量) → TOOL_CALL_END`
（≈ FEAction 的「Action 触发指令」）。客户端 `@ag-ui/client` 把这些事件累积进 `agent.messages` 的
`toolCalls[]`。`RUN_FINISHED` 后，`processAgentResult` 匹配并执行 handler（`run-handler.ts:380`），把结果
作为 `role:"tool"` 消息插入，再按 `followUp` 决定是否**递归发起新一轮 runAgent**。

```ts
const result = await tool.handler(parsedArgs, { toolCall, agent, signal });   // 执行
agent.messages.splice(idx+1, 0, { role:"tool", toolCallId, content });        // 回传=插消息
if (!error && tool.followUp !== false) return true;  // 触发下一轮 LLM
```

> **重点**：前端工具的结果**不走 `TOOL_CALL_RESULT` SSE 事件回传**，而是作为 tool 消息塞进下一次 POST 的
> `messages` 里——这是与 FEAction 回传机制对比的核心。

### 2.5 流式生成式 UI

无独立「流式 handler」。机制是：args 字符串随 `TOOL_CALL_ARGS` 增长 → `partialJSONParse`
（`packages/shared/src/utils/index.ts`）解析半成品 JSON → `render({args, status})` 重渲染。
三态 `ToolCallStatus`（`packages/core/src/types.ts:12`）：
`inProgress`(参数还在流) / `executing`(handler 运行中) / `complete`(已有 tool 结果)。

### 2.6 HITL 的两条独立路径

| | 前端 HITL `useHumanInTheLoop` | 后端中断 `useInterrupt`(LangGraph) |
|---|---|---|
| 暂停点 | **客户端** handler 的 Promise 卡住 | **服务端** 图节点 `interrupt()` + checkpoint |
| 恢复 | `respond(r)` resolve Promise → tool 消息 → 新一轮 runAgent | 新 runAgent，`forwardedProps.command.resume` |
| 持久化 | 客户端内存持有挂起的 tool call | LangGraph `MemorySaver`/外部 checkpointer |

`useHumanInTheLoop` 的实现本质就是「`useFrontendTool` + 一个永不自动 resolve 的 Promise handler」
（`use-human-in-the-loop.tsx:22`）——**这与 FEAction 的 ToolAction（handler 返回 Promise，resolve 值回传）
几乎是同一个设计**。

---

## 三、字段级迁移映射表（`interface Action` → `FrontendTool`）

FEAction 的 `ActionBase` + 联合类型（FEAction 第 2 节）逐字段对照 CopilotKit：

| FEAction 字段 | 类型/取值 | CopilotKit 对应 | 位置/说明 |
|---|---|---|---|
| `id` | `string` | `name` | `types.ts:35`。name 既做标识又做 LLM 函数名 |
| `description` | `string` | `description?` | `types.ts:36`，同样「至关重要、喂给 LLM」 |
| `parameters` | JSON Schema | `parameters?: StandardSchemaV1` | `types.ts:37`。FEAction 直接写 JSON Schema；CopilotKit 写 Standard Schema（Zod 等），运行时由 `createToolSchema` 转 JSON Schema 下发（`run-handler.ts:976`） |
| `handler` | 三种签名 | `handler?: (args, ctx) => Promise<unknown>` | `types.ts:38`。CopilotKit 只有**一种**统一签名 |
| `needReturnResult:true`（ToolAction） | 阻塞等结果 | `useHumanInTheLoop`（合成 Promise handler） | `use-human-in-the-loop.tsx:22` |
| `repeatRunWhenStream:true`（流式） | 每 chunk 调 handler | **无一等对应**（render 重渲染 / `onToolCallArgsEvent`） | 见第四节 |
| `needReturnResult:false`（CommandAction） | 触发即忘 | `followUp:false` 的 `FrontendTool` 或纯 `render` 工具 | `types.ts:39` |
| handler 第二参 `payload:StreamPayload` | 流式 chunk 数据 | 无（第二参是 `{toolCall, agent, signal}`） | `types.ts:24-30` |
| `onReturnActionResult`（宿主回调） | 结果回传通道 | **无**——回传固定为 `role:"tool"` 消息进下一轮 POST | `run-handler.ts:609-615` |
| —（无） | — | `followUp?: boolean` | CopilotKit 独有：控制 handler 后是否再发一轮 LLM |
| —（无） | — | `agentId?` / `available?` | CopilotKit 独有：多 Agent 约束、动态隐藏 |
| —（无） | — | `render?`（生成式 UI） | `ReactFrontendTool`，FEAction 完全没有 |

> CopilotKit 的设计取舍：**把 FEAction 用三种 handler 签名表达的「类型」，压缩成「一种 handler + 若干布尔位 + 独立 render 注册」**。

---

## 四、三类 Action 的源码级实现路径

### 4.1 CommandAction（触发即忘）

**FEAction**：`needReturnResult:false` → Agent 下发触发指令后**不等待**，在同一条 SSE 里继续吐文本，
前端 handler 与文本渲染并行（FEAction 3.1-i）。

**CopilotKit 写法 A** — 带 handler、`followUp:false`：

```tsx
useFrontendTool({
  name: "highlightElement",
  description: "高亮页面元素",
  parameters: z.object({ selector: z.string() }),
  followUp: false,            // 关键：执行后不再发起 LLM 轮次
  handler: async ({ selector }) => {
    document.querySelector(selector)?.classList.add("highlight");
    // 返回 undefined → toolCallResult = ""（run-handler.ts:521）
  },
});
```

源码路径：LLM 发 `TOOL_CALL_*` → `RUN_FINISHED` → `processAgentResult`（`run-handler.ts:380`）
→ `executeSpecificTool`（:570）→ `executeToolHandler`（:459）执行 handler → 插 `role:"tool"` 空消息（:609）
→ 因 `followUp===false`，返回 `false` → `needsFollowUp` 保持 false → **不递归**（:440）。

**写法 B** — 纯 render：用 `available:"disabled"` 或 `useRenderTool`，LLM 看不到该工具，仅当后端工具触发时画卡片。

**与 FEAction 的本质时序差**（务必注意）：

| | FEAction CommandAction | CopilotKit 写法 A |
|---|---|---|
| 触发 + 最终文本回复 | **同一条 SSE 流**完成（1 次往返） | 若想动作后再有文本：需 `followUp:true` → **第 2 次 LLM 往返**；`followUp:false` 则动作后无文本 |
| handler 执行时机 | 收到触发指令即异步执行，与文本流**并行** | 必须等 `RUN_FINISHED` 后**串行**执行 |
| 根因 | FEAction 自定义触发指令，不受 function-calling 约束 | CopilotKit 严守 OpenAI function-calling 语义 |

### 4.2 实时流处理 CommandAction（每 chunk 调 handler）

**FEAction**：`repeatRunWhenStream:true`，handler 签名 `(params, payload:StreamPayload)=>void`，
每来一个 chunk 调一次，结束时 `isLastChunk:true`（FEAction 3.1-ii，典型：划词翻译）。

**CopilotKit 没有这个一等公民**。前端工具 handler **只在 `RUN_FINISHED` 后执行一次**。要模拟「逐 chunk 更新 UI」，只有两条路：

- **渲染驱动**（推荐）：注册 `render`，参数随 `TOOL_CALL_ARGS` 累积，`partialJSONParse` 解析半成品 JSON 后重渲染
  （`use-render-tool-call.tsx:42`、`packages/shared/src/utils/index.ts`）。这是「args 增长→组件重画」，不是「调用回调」。
- **底层订阅**：`agent.subscribe({ onToolCallArgsEvent })`，每个 args delta 回调一次。目前框架内部仅用于
  PredictState（`packages/react-core/src/components/CopilotListeners.tsx`），未作为前端工具 API 暴露。

> 结论：FEAction 的「per-chunk handler」语义更细；CopilotKit 用「累积 + 重渲染」覆盖同类场景，
> 但拿不到「每个 chunk 一次副作用回调」的精确控制。

### 4.3 ToolAction（HITL 阻塞等结果）

**FEAction**：`needReturnResult:true`，handler 返回 Promise，resolve 值经 `onReturnActionResult` 回传，
Agent 阻塞至收到结果（FEAction 3.2）。

**CopilotKit `useHumanInTheLoop`** 实现（`use-human-in-the-loop.tsx`，已核验全文）：

```ts
const resolvePromiseRef = useRef(null);
const respond = useCallback(async (r) => {            // 用户点按钮时调用
  resolvePromiseRef.current?.(r);                     // → resolve 下面的 Promise
  resolvePromiseRef.current = null;
}, []);
const handler = useCallback(async () =>               // 合成的"永不自动 resolve"handler
  new Promise((resolve) => { resolvePromiseRef.current = resolve; }), []);
// render 包装：仅 status==="executing" 时把 respond 注入组件（:41-48）
useFrontendTool({ ...tool, handler, render: RenderComponent });
```

执行路径：`executeToolHandler`（`run-handler.ts:516`）`await tool.handler(...)` 时**卡在这个 Promise**
→ UI 因 `onToolExecutionStart`（:502）进入 `Executing` 态、`respond` 可用（`use-render-tool-call.tsx:60`）
→ 用户点按钮 `respond(r)` → Promise resolve → handler 返回 → 结果 `JSON.stringify` 后插 `role:"tool"` 消息（:609）
→ `followUp!==false` → **递归新一轮 runAgent**（:440-446）把含 tool 结果的完整 messages 重新 POST。

| | FEAction | CopilotKit |
|---|---|---|
| 阻塞点 | handler Promise | handler Promise（`executeToolHandler` await） |
| 解锁 | Promise resolve | `respond(r)` → resolve |
| 回传通道 | `onReturnActionResult`（宿主自选 WS/HTTP） | **固定**：tool 消息进下一轮 `/agent/{id}/run` POST |
| 后端恢复 | 模式一 checkpoint / 模式二 WS 注入 | 见第七节三种 runner |

---

## 五、执行闭环行级走读（CopilotKit）

把一次「用户发消息 → LLM 调前端工具 → 执行 → 续答」完整拆开（全部已核验）：

```
runAgent(run-handler.ts:286)
 ├─ 295 若 HttpAgent：同步 headers
 ├─ 315 await agent.detachActiveRun()   // 拆掉上一条 SSE 管道
 ├─ 322 isTopLevel = _runDepth===0
 ├─ 325 顶层才建 _runAbortController；拦截 agent.abortRun 使其同时 abort 工具与续答
 ├─ 339 _runDepth++
 ├─ 342 await agent.runAgent({ forwardedProps, tools: buildFrontendTools(), context }, errorSubscriber)
 │        └─ @ag-ui/client 负责 POST + 解析 SSE，把事件 apply 进 agent.messages，返回 {newMessages}
 ├─ 353 return processAgentResult({ runAgentResult, agent })
 │        ├─ 393 遍历 newMessages
 │        ├─ 395 对每个 assistant.toolCalls
 │        ├─ 396 若该 toolCall 在 newMessages 里"已有 role:tool 结果"→ 跳过（服务端工具已带结果）
 │        ├─ 401 getTool({toolName, agentId})  // 精确匹配，先 agent 专属再全局（:185）
 │        ├─ 406 命中 → executeSpecificTool(...)
 │        │        ├─ 578 agentId 约束不符 → return false
 │        │        ├─ 589 有 handler → executeToolHandler(:459)
 │        │        │        ├─ 482 parseToolArguments（""→{}，非对象抛错→TOOL_ARGUMENT_PARSE_FAILED）
 │        │        │        ├─ 502 notify onToolExecutionStart  // UI 转 Executing
 │        │        │        ├─ 516 await handler(args,{toolCall,agent,signal})  // HITL 在此阻塞
 │        │        │        ├─ 521 result→string：undefined/null→""，string 原样，其它 JSON.stringify
 │        │        │        ├─ 528 handler 抛错→TOOL_HANDLER_FAILED，result="Error: …"
 │        │        │        └─ 551 notify onToolExecutionEnd
 │        │        ├─ 609 插 {role:"tool", toolCallId, content} 到 assistant 消息后一位
 │        │        └─ 617 若 !error && followUp!==false → return true（需续答）
 │        ├─ 416 未命中 → 找 "*" 通配工具 → executeWildcardTool（args 包成 {toolName,args}，:674）
 │        ├─ 440 needsFollowUp && !aborted →
 │        ├─ 445 await waitForPendingFrameworkUpdates()  // 让 React useEffect 把最新 context 写入
 │        └─ 446 return runAgent({agent})  // 递归，复用同一 _runAbortController（非顶层不新建）
 └─ 367 finally：_runDepth--；顶层恢复原始 abortRun
```

> 要点：**递归 runAgent 复用同一个 abort 控制器**（:322 仅顶层新建），所以 `stopAgent()` 能一并中止
> 「工具执行 + 后续所有续答轮次」（:440 的 `!aborted` 守卫）。

---

## 六、Runtime 侧：LLM 流 → AG-UI 事件映射（行级）

`BuiltInAgent` 把 Vercel AI SDK `fullStream` 的 part 映射为 AG-UI 事件
（`packages/runtime/src/agent/index.ts`，已核验）：

| AI SDK part | → AG-UI 事件 | 行号 |
|---|---|---|
| `tool-input-start` | `TOOL_CALL_START`{toolCallId, toolCallName, parentMessageId} | 1324-1338 |
| `tool-input-delta` | `TOOL_CALL_ARGS`{toolCallId, delta}（增量 JSON 串） | 1341-1352 |
| `tool-input-end` | 无（由后续 tool-call 收尾） | 1354 |
| `tool-call` | 补发 START（若没发过）/ ARGS（若有 input 且无 delta）/ `TOOL_CALL_END` | 1388-1440 |
| `tool-result`（仅服务端工具） | `TOOL_CALL_RESULT`；若 `AGUISendStateSnapshot/Delta` 额外发 `STATE_SNAPSHOT/DELTA` | 1442-1497 |
| `text-delta` | `TEXT_MESSAGE_CHUNK`{role:"assistant", delta} | 1374-1386 |
| `reasoning-start/delta` | `REASONING_MESSAGE_START/CONTENT` | 1300-1318 |
| `finish` | `RUN_FINISHED`{threadId, runId} | 1499-1507 |

> **关键证据**：前端工具不会产生 `tool-result` part（因为转换器给它的 Vercel tool **不挂 `execute`**），
> 所以流里**只有 `TOOL_CALL_START/ARGS/END`，没有 `TOOL_CALL_RESULT`** → 客户端据此知道「这是前端工具，
> 得我自己执行」（`processAgentResult` 第 396 行的「无 tool 结果」判断正是利用这点）。服务端工具反之，会在流里直接带 `TOOL_CALL_RESULT`。

**SSE 线格式**（`@ag-ui/encoder`）：每个事件一行 `data: {JSON}\n\n`，响应头 `Content-Type: text/event-stream`、
`Cache-Control: no-cache`、`Connection: keep-alive`（`packages/runtime/src/v2/runtime/handlers/shared/sse-response.ts:184`）。
这对应 FEAction 的「SSE 流嵌入 Action 触发指令」，只是 CopilotKit 把指令标准化成了带类型的 AG-UI 事件。

---

## 七、HITL 后端恢复：CopilotKit 三实现 vs FEAction 两模式

FEAction 给了两种工业级 HITL 实现；CopilotKit 实际有三种后端形态：

| FEAction | CopilotKit 对应 | 状态位置 | 跨进程/重启 |
|---|---|---|---|
| 模式一 checkpoint（无状态后端 + Redis/DB） | LangGraph `interrupt()` + `MemorySaver`/外部 checkpointer（`examples/v2/interrupts-langgraph/apps/agent/src/agent.ts:920`）；恢复用 `forwardedProps.command.resume`（`use-interrupt.tsx:221`） | 图状态在 checkpointer | ✅（外部 checkpointer 时） |
| 模式二 WebSocket（有状态长连） | Intelligence 模式：Phoenix WebSocket + `lastSeenEventId` 游标（`packages/core/src/intelligence-agent.ts`） | 平台侧 | ✅ |
| —（FEAction 未列） | **默认 SSE + `InMemoryAgentRunner`**：每 thread 在内存里存事件、`connect()` 时重放（`packages/runtime/src/v2/runtime/runner/in-memory.ts`） | 进程内存 | ❌（重启丢） |
| —（FEAction 未列） | `SqliteAgentRunner`：事件落 SQLite（`packages/sqlite-runner`） | 磁盘 | ✅ |

> 注意 CopilotKit 默认 HITL（`useHumanInTheLoop`）走的是**最朴素的第三种**：挂起的 tool call 由**客户端内存**持有，
> `respond` 后把结果塞进下一轮 POST——后端甚至无需为 HITL 做特殊 checkpoint，因为完整 messages 每轮都重发。
> 这与 FEAction 模式一「后端序列化状态存 Redis」的思路相反：**CopilotKit 把待恢复状态放在客户端的 messages 里**，
> 后端（InMemory/Sqlite）只是事件日志。

---

## 八、错误 / 取消 / 边界语义对比

| 场景 | FEAction（文档表述） | CopilotKit（源码实证） |
|---|---|---|
| 参数解析失败 | 未明确 | `parseToolArguments` 抛错 → `TOOL_ARGUMENT_PARSE_FAILED`，`content="Error: …"`，**不续答**（`run-handler.ts:482/547/617`） |
| handler 抛异常 | 未明确 | `TOOL_HANDLER_FAILED`，`content="Error: …"`，**不续答**（:528/617） |
| 工具未注册 | 未明确 | 找 `"*"` 通配工具；都没有则**跳过、不插任何 tool 消息**（:416） |
| 取消/中止 | 未明确 | `stopAgent()`→`_runAbortController.abort()`；handler 收 `signal`（`types.ts:27`）；续答被 `!aborted` 守卫拦截（:440） |
| 线程切换中途 | 未明确 | 执行完发现父消息已不在 `agent.messages` → 不插结果、不续答（:603/742） |
| 空返回值 | 未明确 | `undefined/null→""`（:521） |
| 续答控制 | CommandAction 永不续答；ToolAction 必续答 | 统一由 `followUp` 控制；`runTool` 还支持 `"generate"`/自定义文本（追加 user 消息再跑，:858-873） |
| LLM 鉴权失败（如缺 OPENAI_API_KEY） | 未涉及 | Runtime 发 `RUN_ERROR` → 客户端 `onRunErrorEvent` → `AGENT_RUN_ERROR_EVENT`（:932） |

---

## 九、v1 `useCopilotAction` 路由决策树（源码）

CopilotKit 用一个 facade 把「老的单一 API」分流到三种 v2 hook（`use-copilot-action.ts:151-201`，已核验）：

```
getActionConfig(action):
  name === "*"                                   → render   (useRenderToolCall)
  "renderAndWaitForResponse"/"renderAndWait" 存在 → hitl     (useHumanInTheLoop)   ← FEAction ToolAction
  available === "enabled"|"remote"               → frontend (useFrontendTool)      ← FEAction CommandAction(进 LLM)
  available === "frontend"|"disabled"            → render   (useRenderToolCall)    ← 纯渲染，LLM 不可见
  "handler" 存在                                  → frontend (useFrontendTool)
  否则                                            → 抛错
```

并且**配置类型不可在重渲染间切换**（:231 `if (initialActionConfig.type !== currentActionConfig.type) throw`）
——这是为遵守 React Hooks 规则做的硬约束，FEAction 无此限制（它不依赖 React）。

---

## 十、深层根因：为什么时序/耦合会不同

1. **协议语义**：CopilotKit 绑定 OpenAI 式 function-calling（tool call 必须配 tool result 才能续），导致
   「动作 + 文本回复」天然两轮；FEAction 自定义触发指令，可单轮并行。
2. **回传归属**：CopilotKit 把回传焊进 AG-UI（tool 消息进 messages，每轮全量重发）；FEAction 把回传留白给
   宿主 `onReturnActionResult` → 能复用公司既有 WS/HTTP 链路 → 更易嵌入「纷繁的内部 Agent 交付模式」。
3. **状态归属**：CopilotKit 默认把「待恢复状态」放客户端 messages，后端只当事件日志（InMemory/Sqlite）；
   FEAction 模式一把状态放后端 Redis。两种范式各有扩展性权衡。
4. **渲染层**：CopilotKit 把 render 作为协议外的客户端能力（`render` 永不过网，`run-handler.ts` 只发 schema），
   并提供流式三态；FEAction 不含渲染层。

---

## 十一、对 FEAction「对比总结」的技术校验

1. **「SCK 松耦合 / 协议无关，CopilotKit 基于 ag-ui 深度整合、需逐个适配」** — **基本属实**。
   CopilotKit 确实要求后端「说 AG-UI」：要么用 `BuiltInAgent`，要么实现 `AbstractAgent`/接 LangGraph/CrewAI 适配器，
   再不行用 `ProxiedAgent` 代理。回传通道也被 AG-UI 焊死，无法像 FEAction 那样把「结果回传」完全委托给宿主既有链路。
   - **需修正一点**：CopilotKit 并非只能「逐个硬适配」——它有 `AbstractAgent` 抽象和多框架适配层，本身有相当扩展性；
     只是协议边界（事件类型、SSE 形态）固定，灵活性体现在「实现协议」而非「自由选通道」。

2. **「WebMCP 是独立协议层、对内部场景参考意义不大」** — 与本仓库无关；CopilotKit 走 SDK 库集成路线
   （与 SCK 同类），不是浏览器插件式协议层，这点对比成立。

**补充两条 FEAction 文档未点出的实质差异**：

- **CommandAction 单轮时序优势**：FEAction 允许「触发指令 + 最终文本」同流返回，CopilotKit 受 function-calling
  语义限制需两轮。对高频、低时延的纯 UI 指令，FEAction 设计更优。
- **生成式 UI 是 CopilotKit 的差异化强项**：`render` + 流式三态是 FEAction 完全没有覆盖的维度。

---

## 十二、FEAction → CopilotKit 完整迁移指南

| FEAction 写法 | CopilotKit 迁移 |
|---|---|
| `CommandAction`（无返回 UI 指令，要动作后还说话） | `useFrontendTool` + `handler` + `followUp:true`（接受两轮往返） |
| `CommandAction`（纯触发即忘，动作后不说话） | `useFrontendTool` + `handler` + `followUp:false` |
| 实时流处理 `CommandAction`（划词翻译） | `useRenderTool` 注册 `render`，靠 `partialJSONParse` 累积重渲染；或 `agent.subscribe({onToolCallArgsEvent})` 自管 per-chunk 副作用 |
| `ToolAction`（HITL 确认/表单） | `useHumanInTheLoop`（去掉 handler，写 `render`，按钮里调 `respond(结果)`） |
| `onReturnActionResult` 自定义回传 | 无需——结果自动成 tool 消息进下一轮；若要 checkpoint 式，改用 LangGraph + `useInterrupt` |
| `parameters` JSON Schema | 改写为 `z.object({...})`（Zod），运行时自动转回 JSON Schema |
| HITL 模式一 checkpoint | LangGraph `interrupt()` + checkpointer + `useInterrupt`/`forwardedProps.command.resume` |
| HITL 模式二 WebSocket | Intelligence 模式（Phoenix WS） |

**反向（CopilotKit 可借鉴 FEAction）**：补一个 `repeatRunWhenStream` 式的 per-chunk handler API；
为纯 CommandAction 引入「单轮触发 + 同流文本」以降时延。
**FEAction 可借鉴 CopilotKit**：引入 handler/render 解耦 + 流式三态生成式 UI。

---

## 十三、结论与选型建议

1. **设计同源**：两者在「Action 定义 / 注册 / 随请求下发 / LLM 决策 / SSE 触发 / 前端执行 / 结果回传闭环」上
   几乎一一对应，FEAction 的 ToolAction 与 CopilotKit 的 `useHumanInTheLoop` 实现思路一致。
2. **本质分歧在耦合度**：FEAction 仅标准化「前端契约 + 触发指令」，把回传通道留白给宿主 → 适配任意后端；
   CopilotKit 用 AG-UI 全量标准化 → 开箱即用但要求后端遵从协议。FEAction 的核心论断成立。
3. **FEAction 更细的地方**：`repeatRunWhenStream`（每-chunk handler）、CommandAction 的单轮低时延。
4. **CopilotKit 更强的地方**：生成式 UI（`render`+流式三态）、可读上下文、多 Agent/状态同步、
   已落地的多框架实现与持久化 runner（InMemory/Sqlite/Intelligence）。

**给 SCK 的可借鉴点**：参考 CopilotKit 把「执行 handler」与「渲染 render」解耦的设计，以及 `partialJSONParse`
流式渲染三态，补齐 FEAction 在「生成式 UI」维度的空白——同时保留 FEAction `onReturnActionResult` 的松耦合回传优势。

---

## 关键源码索引

| 主题 | 路径 |
|---|---|
| 前端工具类型 | `packages/core/src/types.ts` |
| 工具执行 + 续答闭环 | `packages/core/src/core/run-handler.ts` |
| Core 门面 | `packages/core/src/core/core.ts` |
| HTTP/WS Agent 传输 | `packages/core/src/agent.ts`、`packages/core/src/intelligence-agent.ts` |
| 注册 hook（v2） | `packages/react-core/src/v2/hooks/use-frontend-tool.tsx` |
| HITL hook | `packages/react-core/src/v2/hooks/use-human-in-the-loop.tsx` |
| 渲染 + 三态 | `packages/react-core/src/v2/hooks/use-render-tool-call.tsx` |
| 中断 hook | `packages/react-core/src/v2/hooks/use-interrupt.tsx` |
| v1 路由 facade | `packages/react-core/src/hooks/use-copilot-action.ts` |
| 内置 Agent（流→事件） | `packages/runtime/src/agent/index.ts` |
| Runtime / 端点 | `packages/runtime/src/v2/runtime/` |
| SSE 响应 | `packages/runtime/src/v2/runtime/handlers/shared/sse-response.ts` |
| In-memory runner | `packages/runtime/src/v2/runtime/runner/in-memory.ts` |
| Sqlite runner | `packages/sqlite-runner/src/sqlite-runner.ts` |
| LangGraph 中断示例 | `examples/v2/interrupts-langgraph/` |
| partialJSONParse | `packages/shared/src/utils/index.ts` |
