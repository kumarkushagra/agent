# 🧠 The Complete Guide: From LLM Server to AI Agent

> **The Big Picture**: You have an LLM server running. This document explains exactly how the three repositories in your workspace transform a simple "chat with an LLM" into a full-blown autonomous coding agent.

---

## The Three Repositories — What They Are

| Repository | Language | Role | Analogy |
|---|---|---|---|
| **ollama-python** | Python | The **SDK / Foundation Layer** — How to talk to an LLM programmatically | The steering wheel and pedals |
| **claude-code-router** | TypeScript | The **Infrastructure Layer** — How to route, transform, and orchestrate LLM requests across providers | The engine and transmission |
| **claw-code** | Python + Rust | The **Agent Layer** — A full autonomous coding agent with tools, permissions, sessions, and turn loops | The complete self-driving car |

---

## The Journey: 5 Levels from Chat to Agent

```mermaid
graph TD
    L1["Level 1: Raw LLM Chat"] --> L2["Level 2: Tool Calling"]
    L2 --> L3["Level 3: Agent Loop"]
    L3 --> L4["Level 4: Infrastructure (Routing, Transforms, Multi-Provider)"]
    L4 --> L5["Level 5: Full Autonomous Agent (Permissions, Sessions, Turn Loops)"]
    
    style L1 fill:#1a1a2e,stroke:#e94560,color:#fff
    style L2 fill:#16213e,stroke:#e94560,color:#fff
    style L3 fill:#0f3460,stroke:#e94560,color:#fff
    style L4 fill:#533483,stroke:#e94560,color:#fff
    style L5 fill:#e94560,stroke:#fff,color:#fff
```

### Level 1: Raw LLM Chat (ollama-python basics)
You send a message, you get a response. That's it. No memory, no tools, no agency.

```python
import ollama
response = ollama.chat(model='llama3.1', messages=[
    {'role': 'user', 'content': 'Hello, world!'}
])
print(response.message.content)
```

### Level 2: Tool Calling (ollama-python tool system)
The LLM can now REQUEST actions in the real world. It doesn't execute them — your code does. The LLM outputs structured JSON saying "call this function with these arguments."

```python
def search_files(query: str) -> str:
    """Search for files matching a query"""
    # YOUR code runs the actual search
    return results

response = ollama.chat(model='llama3.1', 
    messages=[{'role': 'user', 'content': 'Find all Python files'}],
    tools=[search_files]  # Tell the LLM this tool exists
)
# LLM returns: tool_calls=[{name: "search_files", args: {query: "*.py"}}]
```

### Level 3: The Agent Loop (The critical leap)
Instead of one request → one response, you create a **loop**: 
1. User sends a prompt
2. LLM responds (possibly requesting tool calls)  
3. Your code executes the tools
4. You feed results back to the LLM
5. LLM decides: need more tools? → go to step 2. Done? → return final answer.

**This loop IS the agent.** Everything else is optimization.

### Level 4: Infrastructure (claude-code-router)
When you're running agents in production, you need:
- **Routing**: Send simple tasks to cheap/fast models, complex tasks to expensive/smart ones
- **Transformers**: Different providers have different APIs — translate between them
- **Token Counting**: Know how much context you're using
- **Streaming**: Real-time responses via SSE

### Level 5: Full Autonomous Agent (claw-code)
A complete agent system with:
- **Permission System**: The agent can't just `rm -rf /`
- **Session Management**: Conversations persist and can resume
- **Turn Budgets**: Don't let the agent run forever
- **Command/Tool Registry**: A full inventory of capabilities
- **Workspace Scoping**: The agent only operates within safe boundaries

---

## The Universal Agent Architecture

Every agent, across all three repos, follows this fundamental architecture:

```mermaid
flowchart TB
    subgraph INPUT["📥 Input Layer"]
        USER["User Prompt"]
        SYSTEM["System Prompt"]
        HISTORY["Conversation History"]
    end
    
    subgraph BRAIN["🧠 Brain (LLM)"]
        REASON["Reasoning"]
        DECIDE["Decision: Talk or Act?"]
    end
    
    subgraph TOOLS["🔧 Tool Layer"]
        REGISTRY["Tool Registry"]
        EXEC["Tool Execution"]
        PERMS["Permission Check"]
    end
    
    subgraph LOOP["🔄 Agent Loop"]
        ROUTE["Route Request"]
        SEND["Send to LLM"]
        PARSE["Parse Response"]
        CHECK["Tool Calls?"]
        RESULT["Return Result"]
    end
    
    subgraph STATE["💾 State Layer"]
        SESSION["Session Store"]
        TRANSCRIPT["Transcript"]
        BUDGET["Token Budget"]
    end
    
    USER --> ROUTE
    SYSTEM --> SEND
    HISTORY --> SEND
    ROUTE --> SEND
    SEND --> BRAIN
    BRAIN --> PARSE
    PARSE --> CHECK
    CHECK -->|"Yes"| PERMS
    PERMS -->|"Allowed"| EXEC
    EXEC --> SEND
    CHECK -->|"No"| RESULT
    RESULT --> SESSION
    SESSION --> TRANSCRIPT
    
    style INPUT fill:#1a1a2e,stroke:#e94560,color:#fff
    style BRAIN fill:#16213e,stroke:#0f9b58,color:#fff
    style TOOLS fill:#0f3460,stroke:#f4b400,color:#fff
    style LOOP fill:#533483,stroke:#e94560,color:#fff
    style STATE fill:#2d1b69,stroke:#4285f4,color:#fff
```

---

## How Each Repository Maps to This Architecture

### ollama-python → The Foundation

| Component | Implementation |
|---|---|
| Send to LLM | `Client._request()` → HTTP POST to `/api/chat` |
| Parse Response | Pydantic models (`ChatResponse`, `Message`, `Tool`) |
| Tool Definition | `convert_function_to_tool()` — auto-converts Python functions to JSON schema |
| Streaming | `Iterator[ChatResponse]` / `AsyncIterator[ChatResponse]` via SSE line parsing |
| Agent Loop | **Not built-in** — you write it yourself (see `examples/tools.py`) |

### claude-code-router → The Infrastructure

| Component | Implementation |
|---|---|
| Routing | `router.ts` — scenario-based model selection (background, think, longContext, webSearch) |
| Transform | `TransformerService` — adapts requests/responses between API formats |
| Agent System | `IAgent` interface with `shouldHandle()`, `reqHandler()`, and tools |
| Streaming | Custom `SSEParserTransform` / `SSESerializerTransform` + `rewriteStream` |
| Token Counting | `tiktoken` (cl100k_base) + configurable `TokenizerService` |

### claw-code → The Full Agent

| Component | Implementation |
|---|---|
| Tool Registry | `PORTED_TOOLS` — loaded from `tools_snapshot.json` (BashTool, FileReadTool, etc.) |
| Command Registry | `PORTED_COMMANDS` — loaded from `commands_snapshot.json` |
| Permission System | `ToolPermissionContext` with deny lists + `WorkspacePathScope` |
| Agent Loop | `PortRuntime.run_turn_loop()` — multi-turn with budget enforcement |
| Session Persistence | `SessionStore` — JSON files in `.port_sessions/` |
| Turn Budget | `QueryEngineConfig.max_turns` + `max_budget_tokens` |
| Routing | `PortRuntime.route_prompt()` — token-based scoring of commands/tools |

---

## The 5 Critical Concepts You Must Understand

### 1. Messages Are Everything
Every LLM interaction is a list of messages. The message format is universal:

```
[system] → Instructions for the LLM
[user]   → Human input
[assistant] → LLM output (including tool call requests)
[tool]   → Results of tool executions
```

The **entire conversation history** is sent with every request. This is how "memory" works — it's not magic, it's just appending to a list.

### 2. Tools Are JSON Schemas, Not Code
When you tell an LLM about tools, you're sending a **description** — a JSON schema with the function name, parameter types, and descriptions. The LLM never sees your code. It just outputs: "I want to call function X with arguments Y."

### 3. The Agent Loop Is Just a While Loop
```
while not done:
    response = llm.chat(messages)
    if response.has_tool_calls:
        for tool_call in response.tool_calls:
            result = execute_tool(tool_call)
            messages.append(tool_result)
    else:
        done = True
```

### 4. Routing Is Model Selection
A router looks at the incoming request and decides WHICH model should handle it. Cheap model for simple tasks, expensive model for complex ones. This is purely an optimization — it doesn't change the agent architecture.

### 5. Permissions Are Pre-Execution Gates
Before a tool runs, a permission system checks: "Is this tool allowed? Is the path within the workspace? Is this a destructive operation?" If denied, the tool returns an error message to the LLM, which must try another approach.

---

## What You Need to Build Your Own Agent

Given that you have an LLM server running, here's the minimum you need:

1. **An HTTP client** that can call your LLM's chat API (ollama-python shows this)
2. **Tool definitions** — Python functions with type hints and docstrings
3. **A tool execution loop** — the `while` loop that processes tool calls
4. **Message history management** — appending messages correctly
5. **A stopping condition** — max turns, budget, or LLM says "done"

Everything else (routing, permissions, sessions, streaming) is **progressive enhancement**.

---

> [!TIP]
> **Read the component deep-dives next.** Each artifact below dissects one specific system in detail with actual code analysis.

| Artifact | Topic |
|---|---|
| `01_ollama_python_sdk.md` | The Ollama Python SDK — Client, Types, Tool Conversion |
| `02_tool_calling_deep_dive.md` | Tool Calling — The Bridge Between LLM and Real World |
| `03_agent_loop_patterns.md` | Agent Loop Patterns — From Simple to Multi-Turn |
| `04_claude_code_router.md` | Claude Code Router — Routing, Transforms, and Agents |
| `05_claw_code_agent.md` | Claw Code — The Full Autonomous Agent Architecture |
| `06_permissions_and_safety.md` | Permissions, Path Scoping, and Safety Systems |
| `07_streaming_and_sse.md` | Streaming, SSE, and Real-Time Agent Communication |
