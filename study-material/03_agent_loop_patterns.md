# 🔄 Deep Dive: Agent Loop Patterns — From Simple to Multi-Turn

> **The agent loop is what transforms an LLM from a chatbot into an autonomous system.** This artifact traces the evolution from a simple tool-call loop to a full production agent with turn limits, budget enforcement, and session persistence.

---

## Pattern 1: The Minimal Loop (ollama-python)

From [examples/tools.py](file:///home/vector/project/agent/ollama-python/examples/tools.py):

```python
# SIMPLEST POSSIBLE AGENT:
# 1. Send prompt with tools
response = chat('llama3.1', messages=messages, tools=[add, subtract])

# 2. Execute tool calls if any
if response.message.tool_calls:
    for tool in response.message.tool_calls:
        output = available_functions[tool.function.name](**tool.function.arguments)
    
    # 3. Feed results back
    messages.append(response.message)
    messages.append({'role': 'tool', 'content': str(output)})
    
    # 4. Get final response
    final_response = chat('llama3.1', messages=messages)
```

**Limitations**: Only handles ONE round of tool calls. If the LLM needs to chain tools (search → read → analyze), this breaks.

---

## Pattern 2: The While Loop (ollama-python web-search)

From [examples/web-search.py](file:///home/vector/project/agent/ollama-python/examples/web-search.py):

```python
while True:
    response = chat(model='qwen3', messages=messages, 
                    tools=[web_search, web_fetch], think=True)
    
    messages.append(response.message)
    
    if response.message.tool_calls:
        for tool_call in response.message.tool_calls:
            result = available_tools[tool_call.function.name](**tool_call.function.arguments)
            messages.append({
                'role': 'tool', 
                'content': result[:2000*4],
                'tool_name': tool_call.function.name
            })
    else:
        break  # ← LLM decided it's done
```

**This is a real agent.** The LLM:
1. Searches the web
2. Reads the results
3. Decides it needs more info → searches again
4. Fetches a specific URL
5. Finally has enough info → outputs the answer

**Limitations**: No turn limit (could loop forever), no budget tracking, no session persistence.

---

## Pattern 3: The Production Agent Loop (claw-code)

claw-code implements a full production-grade agent loop across several modules:

### The Runtime: `PortRuntime`

[runtime.py](file:///home/vector/project/agent/claw-code/src/runtime.py#L89-L219) orchestrates the entire agent:

```mermaid
flowchart TB
    PROMPT["User Prompt"] --> ROUTE["route_prompt()"]
    ROUTE --> MATCH["Match Commands & Tools"]
    MATCH --> BOOT["bootstrap_session()"]
    
    subgraph BOOTSTRAP["Bootstrap Phase"]
        BOOT --> CTX["Build Context"]
        CTX --> SETUP["Run Setup"]
        SETUP --> INIT["System Init"]
        INIT --> REGISTRY["Build Execution Registry"]
    end
    
    REGISTRY --> EXEC["Execute Matched Commands/Tools"]
    EXEC --> ENGINE["QueryEngine.submit_message()"]
    ENGINE --> STREAM["stream_submit_message()"]
    STREAM --> PERSIST["Persist Session"]
    
    subgraph TURNLOOP["Turn Loop"]
        LOOP_START["Turn 0: Original Prompt"]
        LOOP_SUBMIT["submit_message()"]
        LOOP_CHECK{"stop_reason == 'completed'?"}
        LOOP_NEXT["Turn N+1: Augmented Prompt"]
        LOOP_END["Return Results"]
        
        LOOP_START --> LOOP_SUBMIT
        LOOP_SUBMIT --> LOOP_CHECK
        LOOP_CHECK -->|"Yes & turns < max"| LOOP_NEXT
        LOOP_NEXT --> LOOP_SUBMIT
        LOOP_CHECK -->|"No or max turns"| LOOP_END
    end
```

### Routing: How the Agent Chooses What to Do

[PortRuntime.route_prompt()](file:///home/vector/project/agent/claw-code/src/runtime.py#L90-L118):

```python
def route_prompt(self, prompt: str, limit: int = 5) -> list[RoutedMatch]:
    # 1. Check for explicit command ("/help" → help command)
    explicit_command = self._explicit_command_match(prompt)
    
    # 2. Tokenize the prompt
    tokens = {token.lower() for token in prompt.split() if token}
    
    # 3. Score every command and tool against the tokens
    by_kind = {
        'command': self._collect_matches(tokens, PORTED_COMMANDS, 'command'),
        'tool': self._collect_matches(tokens, PORTED_TOOLS, 'tool'),
    }
    
    # 4. Select the best matches (commands first, then tools)
    selected = []
    if explicit_command:
        selected.append(explicit_command)  # Score 100
    # ... fill remaining slots from sorted matches
    return selected[:limit]
```

The scoring is simple but effective ([_score()](file:///home/vector/project/agent/claw-code/src/runtime.py#L212-L219)):
```python
def _score(tokens, module):
    haystacks = [module.name.lower(), module.source_hint.lower(), module.responsibility.lower()]
    score = 0
    for token in tokens:
        if any(token in haystack for haystack in haystacks):
            score += 1
    return score
```

### The Turn Loop

[PortRuntime.run_turn_loop()](file:///home/vector/project/agent/claw-code/src/runtime.py#L181-L194):

```python
def run_turn_loop(self, prompt, limit=5, max_turns=3, structured_output=False):
    engine = QueryEnginePort.from_workspace()
    engine.config = QueryEngineConfig(max_turns=max_turns, structured_output=structured_output)
    
    matches = self.route_prompt(prompt, limit=limit)
    results = []
    
    for turn in range(max_turns):
        turn_prompt = prompt if turn == 0 else f'{prompt} [turn {turn + 1}]'
        result = engine.submit_message(turn_prompt, command_names, tool_names, ())
        results.append(result)
        
        if result.stop_reason != 'completed':
            break  # Budget exceeded or max turns reached
    
    return results
```

> [!IMPORTANT]
> **Two stopping conditions**: The loop stops when either:
> 1. `max_turns` is reached → `stop_reason = 'max_turns_reached'`
> 2. Token budget is exceeded → `stop_reason = 'max_budget_reached'`
> 
> This prevents runaway agents.

### The Query Engine

[QueryEnginePort](file:///home/vector/project/agent/claw-code/src/query_engine.py#L36-L201) manages the entire conversation:

```python
class QueryEnginePort:
    manifest: PortManifest
    config: QueryEngineConfig          # max_turns=8, max_budget_tokens=2000
    session_id: str                     # UUID hex
    mutable_messages: list[str]         # Conversation history
    permission_denials: list            # Tracked denials
    total_usage: UsageSummary           # Token accounting
    transcript_store: TranscriptStore   # Persistent transcript
```

#### submit_message() — The Core Loop Step

```python
def submit_message(self, prompt, matched_commands=(), matched_tools=(), denied_tools=()):
    # 1. Check turn limit
    if len(self.mutable_messages) >= self.config.max_turns:
        return TurnResult(stop_reason='max_turns_reached', ...)
    
    # 2. Build output summary
    output = format_output([
        f'Prompt: {prompt}',
        f'Matched commands: {matched_commands}',
        f'Matched tools: {matched_tools}',
        f'Permission denials: {len(denied_tools)}',
    ])
    
    # 3. Check budget
    projected_usage = self.total_usage.add_turn(prompt, output)
    stop_reason = 'completed'
    if projected_usage.total > self.config.max_budget_tokens:
        stop_reason = 'max_budget_reached'
    
    # 4. Update state
    self.mutable_messages.append(prompt)
    self.transcript_store.append(prompt)
    self.total_usage = projected_usage
    self.compact_messages_if_needed()
    
    return TurnResult(stop_reason=stop_reason, usage=projected_usage, ...)
```

#### Compaction — Preventing Context Overflow

```python
def compact_messages_if_needed(self):
    if len(self.mutable_messages) > self.config.compact_after_turns:  # Default: 12
        self.mutable_messages[:] = self.mutable_messages[-12:]
```

When the conversation gets too long, old messages are dropped. This prevents the context window from overflowing while keeping the most recent context.

---

## Pattern 4: The Streaming Agent Loop (claude-code-router)

[index.ts](file:///home/vector/project/agent/claude-code-router/packages/server/src/index.ts#L247-L421) implements an SSE-based streaming agent loop:

```
Request → preHandler hooks → LLM API → SSE stream → onSend hook → response
                                              ↓
                                    [Agent tool call detected]
                                              ↓
                                    Execute tool handler
                                              ↓
                                    Build new LLM request with tool results
                                              ↓
                                    Stream NEW LLM response back
```

This is powerful because the agent handles tool calls **mid-stream** — the user sees real-time updates as the agent thinks and acts.

---

## The Complete Agent Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant R as Runtime
    participant QE as QueryEngine
    participant EX as ExecutionRegistry
    participant SS as SessionStore
    
    U->>R: prompt
    R->>R: route_prompt() → match commands & tools
    R->>R: build_port_context() → workspace info
    R->>R: run_setup() → platform, prefetch
    R->>EX: execute matched commands
    R->>EX: execute matched tools
    R->>R: infer permission denials
    
    loop Turn Loop (max 3 turns)
        R->>QE: submit_message(prompt, matches, denials)
        QE->>QE: check turn limit
        QE->>QE: format output
        QE->>QE: check budget
        QE->>QE: append to transcript
        QE->>QE: compact if needed
        QE-->>R: TurnResult(stop_reason)
        
        alt stop_reason != 'completed'
            R->>R: break loop
        end
    end
    
    R->>QE: persist_session()
    QE->>SS: save_session(StoredSession)
    SS-->>QE: file path
    R-->>U: RuntimeSession with all results
```

---

## Key Design Decisions Across All Patterns

| Decision | Simple (ollama) | Production (claw-code) |
|---|---|---|
| Turn limit | None (infinite loop possible) | `max_turns=3` (configurable) |
| Budget | None | `max_budget_tokens=2000` |
| History management | Append forever | Compact after 12 turns |
| Session persistence | None | JSON files in `.port_sessions/` |
| Permission checks | None | `ToolPermissionContext` with deny lists |
| Routing | User chooses model | Token-based scoring matches tools/commands |
| Error recovery | Crash | Graceful degradation with stop reasons |
| Structured output | Optional Pydantic | JSON with retry limit (2 attempts) |

---

## The Token Budget System

[UsageSummary](file:///home/vector/project/agent/claw-code/src/models.py#L29-L38) tracks approximate token usage:

```python
@dataclass(frozen=True)
class UsageSummary:
    input_tokens: int = 0
    output_tokens: int = 0
    
    def add_turn(self, prompt: str, output: str) -> 'UsageSummary':
        return UsageSummary(
            input_tokens=self.input_tokens + len(prompt.split()),   # Word-count approximation
            output_tokens=self.output_tokens + len(output.split()),
        )
```

> [!NOTE]
> The token counting here uses **word count** as an approximation (not actual tokenization). This is intentional — it's fast and good enough for budget enforcement. The claude-code-router uses `tiktoken` for accurate counting because it needs precise routing decisions.

---

## Bootstrap vs Turn Loop

claw-code separates two phases:

### Bootstrap (`bootstrap_session`)
A **single comprehensive pass** that:
1. Builds workspace context
2. Runs setup and prefetch
3. Routes the prompt
4. Executes all matched commands and tools
5. Streams events
6. Persists the session

Use this for: One-shot tasks, initial setup.

### Turn Loop (`run_turn_loop`)
A **multi-turn iterative loop** that:
1. Routes once
2. Submits the prompt repeatedly (up to `max_turns`)
3. Each turn gets the same prompt but with `[turn N]` suffix
4. Stops on budget exhaustion or max turns

Use this for: Complex tasks requiring iterative refinement.
