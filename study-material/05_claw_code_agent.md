# 🦀 Deep Dive: Claw Code — The Full Autonomous Agent Architecture

> **Claw Code** is a public demonstration of autonomous software development. It's a complete coding agent implemented in Rust (primary) and Python (port), with tools, permissions, sessions, and multi-agent coordination. This artifact dissects its architecture.

---

## What Claw Code Actually Is

Claw Code is **three products** sharing a common API layer:

```mermaid
graph TB
    subgraph PRODUCTS["Three Products"]
        CLAW["🦀 claw\nFull CLI Agent\n(REPL, tools, plugins, MCP)"]
        ANALOG["⚡ claw-analog\nMinimal Agent\n(read/search/write only)"]
        RAG["🔍 claw-rag-service\nRAG Service\n(index, embed, query)"]
    end
    
    subgraph SHARED["Shared API Layer"]
        API["api crate\nProvider clients, streaming, types"]
        RUNTIME["runtime crate\nSessions, config, permissions"]
        TOOLS_C["tools crate\nBuilt-in tool implementations"]
    end
    
    CLAW --> API
    CLAW --> RUNTIME
    CLAW --> TOOLS_C
    ANALOG --> API
    RAG --> API
    
    style CLAW fill:#e94560,stroke:#fff,color:#fff
    style ANALOG fill:#f4b400,stroke:#fff,color:#000
    style RAG fill:#4285f4,stroke:#fff,color:#fff
```

### The Python Port (What's in `/src`)

The Python `src/` directory is a **port/mirror** of the Rust agent's architecture. It replicates the same patterns in Python for study and experimentation. Key insight: the Python port doesn't actually call LLMs — it mirrors the **structure and control flow** (routing, tool registry, session management, permissions) without the LLM integration.

---

## Core Architecture (Python Port)

### The Module Map

```mermaid
graph LR
    MAIN["main.py\n(CLI entrypoint)"]
    
    RUNTIME["runtime.py\n(PortRuntime)"]
    QE["query_engine.py\n(QueryEnginePort)"]
    TOOLS["tools.py\n(Tool Registry)"]
    CMDS["commands.py\n(Command Registry)"]
    PERMS["permissions.py\n(Permission System)"]
    MODELS["models.py\n(Data Models)"]
    CTX["context.py\n(Workspace Context)"]
    SETUP["setup.py\n(Environment Setup)"]
    EXEC["execution_registry.py\n(Execution Layer)"]
    SESSION["session_store.py\n(Persistence)"]
    TRANSCRIPT["transcript.py\n(Conversation Log)"]
    HISTORY["history.py\n(Event Log)"]
    PATH["path_scope.py\n(Path Safety)"]
    
    MAIN --> RUNTIME
    MAIN --> QE
    MAIN --> TOOLS
    MAIN --> CMDS
    RUNTIME --> QE
    RUNTIME --> TOOLS
    RUNTIME --> CMDS
    RUNTIME --> CTX
    RUNTIME --> SETUP
    RUNTIME --> EXEC
    RUNTIME --> HISTORY
    QE --> SESSION
    QE --> TRANSCRIPT
    QE --> MODELS
    TOOLS --> PERMS
    PERMS --> PATH
    
    style MAIN fill:#e94560,stroke:#fff,color:#fff
    style RUNTIME fill:#0f9b58,stroke:#fff,color:#fff
    style QE fill:#4285f4,stroke:#fff,color:#fff
```

---

## 1. The Command & Tool Registry

### Commands vs Tools

| Aspect | Commands | Tools |
|---|---|---|
| Trigger | Explicit `/command` prefix | Matched by token scoring |
| Source | `commands_snapshot.json` | `tools_snapshot.json` |
| Examples | `/help`, `/config`, `/plugin` | BashTool, FileReadTool, FileEditTool |
| Aliases | `plugins` → `plugin`, `marketplace` → `plugin` | No aliases |
| Execution | `execute_command(name, prompt)` | `execute_tool(name, payload)` |

### How Tools Are Loaded

[tools.py](file:///home/vector/project/agent/claw-code/src/tools.py#L23-L37):
```python
SNAPSHOT_PATH = Path(__file__).parent / 'reference_data' / 'tools_snapshot.json'

@lru_cache(maxsize=1)
def load_tool_snapshot() -> tuple[PortingModule, ...]:
    raw_entries = json.loads(SNAPSHOT_PATH.read_text())
    return tuple(
        PortingModule(
            name=entry['name'],
            responsibility=entry['responsibility'],
            source_hint=entry['source_hint'],
            status='mirrored',
        )
        for entry in raw_entries
    )

PORTED_TOOLS = load_tool_snapshot()  # Loaded once at import time, cached
```

### The PortingModule Data Model

[models.py](file:///home/vector/project/agent/claw-code/src/models.py#L14-L19):
```python
@dataclass(frozen=True)
class PortingModule:
    name: str              # "BashTool", "FileReadTool", etc.
    responsibility: str    # What this tool does
    source_hint: str       # Where it came from in the TypeScript codebase
    status: str = 'planned'  # 'planned', 'mirrored', etc.
```

### Tool Filtering

The system supports multiple filtering modes:

```python
def get_tools(simple_mode=False, include_mcp=True, permission_context=None):
    tools = list(PORTED_TOOLS)
    
    if simple_mode:
        # Only essential tools
        tools = [t for t in tools if t.name in {'BashTool', 'FileReadTool', 'FileEditTool'}]
    
    if not include_mcp:
        # Exclude Model Context Protocol tools
        tools = [t for t in tools if 'mcp' not in t.name.lower()]
    
    return filter_tools_by_permission_context(tuple(tools), permission_context)
```

---

## 2. The Execution Registry

[execution_registry.py](file:///home/vector/project/agent/claw-code/src/execution_registry.py) bridges the gap between "knowing about tools" and "executing them":

```python
@dataclass(frozen=True)
class MirroredCommand:
    name: str
    source_hint: str
    
    def execute(self, prompt: str) -> str:
        return execute_command(self.name, prompt).message

@dataclass(frozen=True)
class MirroredTool:
    name: str
    source_hint: str
    
    def execute(self, payload: str) -> str:
        return execute_tool(self.name, payload).message

@dataclass(frozen=True)
class ExecutionRegistry:
    commands: tuple[MirroredCommand, ...]
    tools: tuple[MirroredTool, ...]
    
    def command(self, name: str) -> MirroredCommand | None: ...
    def tool(self, name: str) -> MirroredTool | None: ...
```

> [!NOTE]
> In the Python port, tool "execution" returns a descriptive string (`"Mirrored tool 'BashTool' would handle payload..."`). In the actual Rust implementation, this would run the real tool (bash commands, file reads, etc.).

---

## 3. The Bootstrap Pipeline

When an agent session starts, [bootstrap_session()](file:///home/vector/project/agent/claw-code/src/runtime.py#L136-L179) runs a complete initialization sequence:

```python
def bootstrap_session(self, prompt, limit=5):
    # 1. BUILD CONTEXT — What's in the workspace?
    context = build_port_context()
    
    # 2. RUN SETUP — What's the environment?
    setup_report = run_setup(trusted=True)
    
    # 3. INITIALIZE HISTORY — Start tracking events
    history = HistoryLog()
    history.add('context', f'python_files={context.python_file_count}')
    history.add('registry', f'commands={len(PORTED_COMMANDS)}, tools={len(PORTED_TOOLS)}')
    
    # 4. ROUTE PROMPT — Which tools/commands match?
    matches = self.route_prompt(prompt, limit=limit)
    
    # 5. BUILD EXECUTION REGISTRY
    registry = build_execution_registry()
    
    # 6. EXECUTE MATCHES — Run matched commands and tools
    command_execs = tuple(
        registry.command(m.name).execute(prompt) 
        for m in matches if m.kind == 'command'
    )
    tool_execs = tuple(
        registry.tool(m.name).execute(prompt) 
        for m in matches if m.kind == 'tool'
    )
    
    # 7. INFER PERMISSION DENIALS
    denials = tuple(self._infer_permission_denials(matches))
    
    # 8. STREAM EVENTS — Real-time status updates
    stream_events = tuple(engine.stream_submit_message(prompt, ...))
    
    # 9. SUBMIT TO QUERY ENGINE — Process the turn
    turn_result = engine.submit_message(prompt, ...)
    
    # 10. PERSIST SESSION — Save for later
    persisted_path = engine.persist_session()
    
    return RuntimeSession(...)
```

---

## 4. Workspace Context

[context.py](file:///home/vector/project/agent/claw-code/src/context.py) gathers information about the workspace:

```python
@dataclass(frozen=True)
class PortContext:
    source_root: Path        # src/
    tests_root: Path         # tests/
    assets_root: Path        # assets/
    archive_root: Path       # archive/claude_code_ts_snapshot/src/
    python_file_count: int   # Number of .py files in source
    test_file_count: int     # Number of test files
    asset_file_count: int    # Number of asset files
    archive_available: bool  # Is the TypeScript archive present?
```

This context is critical — the agent needs to understand what it's working with before it can make decisions.

---

## 5. Setup & Prefetch

[setup.py](file:///home/vector/project/agent/claw-code/src/setup.py) mirrors the real agent's startup sequence:

```python
@dataclass(frozen=True)
class WorkspaceSetup:
    python_version: str
    implementation: str      # 'CPython', 'PyPy', etc.
    platform_name: str       # 'Linux-5.15.0-x86_64'
    test_command: str        # 'python3 -m unittest discover -s tests -v'
    
    def startup_steps(self):
        return (
            'start top-level prefetch side effects',
            'build workspace context',
            'load mirrored command snapshot',
            'load mirrored tool snapshot',
            'prepare parity audit hooks',
            'apply trust-gated deferred init',
        )
```

The **prefetch** system runs async operations at startup to warm caches:
- **MDM raw read**: Read device management data
- **Keychain prefetch**: Warm credential store
- **Project scan**: Scan workspace for relevant files

---

## 6. Session Persistence

[session_store.py](file:///home/vector/project/agent/claw-code/src/session_store.py):

```python
@dataclass(frozen=True)
class StoredSession:
    session_id: str             # UUID hex
    messages: tuple[str, ...]   # All conversation messages
    input_tokens: int           # Total input tokens used
    output_tokens: int          # Total output tokens used

def save_session(session: StoredSession) -> Path:
    path = DEFAULT_SESSION_DIR / f'{session.session_id}.json'
    path.write_text(json.dumps(asdict(session), indent=2))
    return path

def load_session(session_id: str) -> StoredSession:
    data = json.loads((DEFAULT_SESSION_DIR / f'{session_id}.json').read_text())
    return StoredSession(**data)
```

Sessions are stored as JSON files in `.port_sessions/`. Each session captures:
- The unique session ID
- All messages exchanged
- Token usage statistics

> [!TIP]
> **Session resumption**: `QueryEnginePort.from_saved_session(session_id)` reconstructs the full engine state from a saved session, allowing conversations to resume after process restarts.

---

## 7. The Philosophy: Multi-Agent Coordination

From [PHILOSOPHY.md](file:///home/vector/project/agent/claw-code/PHILOSOPHY.md), Claw Code embodies a radical philosophy:

### The Three-Part System

| Layer | Project | Role |
|---|---|---|
| **Workflow** | OmX (oh-my-codex) | Converts short directives into structured execution plans |
| **Notification** | clawhip | Routes git commits, tmux sessions, GitHub events OUT of the agent context |
| **Coordination** | OmO (oh-my-openagent) | Handles planning, handoffs, and disagreement resolution between agents |

### The Key Insight

> "The bottleneck is no longer typing speed. When agent systems can rebuild a codebase in hours, the scarce resource becomes: architectural clarity, task decomposition, judgment, taste, conviction."

### Agent Roles in Multi-Agent Setup

| Role | Responsibility |
|---|---|
| **Architect** | System design, component boundaries, API contracts |
| **Executor** | Writes code, runs tests, implements features |
| **Reviewer** | Code review, quality gates, correctness verification |

When these agents disagree, the coordination layer (OmO) structures the resolution loop.

---

## 8. The Full CLI Interface

[main.py](file:///home/vector/project/agent/claw-code/src/main.py) exposes the complete surface area:

| Command | Purpose |
|---|---|
| `summary` | Render workspace overview |
| `manifest` | Show current porting manifest |
| `parity-audit` | Compare Python port vs TypeScript original |
| `commands` | List all mirrored commands |
| `tools` | List all mirrored tools |
| `route \<prompt\>` | Show how a prompt would be routed |
| `bootstrap \<prompt\>` | Run a full bootstrap session |
| `turn-loop \<prompt\>` | Run a multi-turn agent loop |
| `flush-transcript` | Persist conversation transcript |
| `load-session \<id\>` | Resume a saved session |
| `exec-command \<name\> \<prompt\>` | Execute a specific command |
| `exec-tool \<name\> \<payload\>` | Execute a specific tool |
| `remote-mode` / `ssh-mode` / `teleport-mode` | Simulate remote execution modes |

---

## How This Maps to Building Your Own Agent

The claw-code architecture gives you a blueprint:

1. **Define your tools** → Create a `tools_snapshot.json` or equivalent registry
2. **Build a router** → Score prompts against tool descriptions to select the right capabilities  
3. **Implement an execution layer** → Bridge between tool names and actual implementations
4. **Add permission gates** → Prevent destructive operations
5. **Create a session store** → Persist conversations for resumption
6. **Build a query engine** → Manage turn limits, budgets, and compaction
7. **Wire it all together** → The runtime bootstraps, routes, executes, and persists
