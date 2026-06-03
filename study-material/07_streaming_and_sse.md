# ⚡ Deep Dive: Streaming, SSE, and Real-Time Agent Communication

> **Streaming is what makes agents feel alive.** Without streaming, you send a request and wait 30 seconds for a response. With streaming, you see the agent think, decide, act, and respond in real-time.

---

## Three Streaming Approaches

```mermaid
graph TB
    subgraph OLLAMA["ollama-python\nGenerator-Based"]
        OG["Python Generator\nyield ChatResponse()"]
    end
    
    subgraph CCR["claude-code-router\nTransformStream Pipeline"]
        SSE_P["SSEParserTransform"]
        REWRITE["rewriteStream"]
        SSE_S["SSESerializerTransform"]
        SSE_P --> REWRITE --> SSE_S
    end
    
    subgraph CLAW["claw-code\nEvent Protocol"]
        EV["yield dict events\nmessage_start → delta → stop"]
    end
    
    style OLLAMA fill:#1a1a2e,stroke:#e94560,color:#fff
    style CCR fill:#0f3460,stroke:#4285f4,color:#fff
    style CLAW fill:#533483,stroke:#0f9b58,color:#fff
```

---

## 1. ollama-python: Generator-Based Streaming

### Sync Streaming

[_client.py:174-197](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L174-L197):

```python
def _request(self, cls, *args, stream=False, **kwargs):
    if stream:
        def inner():
            with self._client.stream(*args, **kwargs) as r:
                r.raise_for_status()
                for line in r.iter_lines():      # ← Line-by-line from HTTP stream
                    part = json.loads(line)       # ← Each line is JSON
                    if err := part.get('error'):
                        raise ResponseError(err)
                    yield cls(**part)             # ← Yield Pydantic model
        return inner()                            # ← Returns generator
    
    return cls(**self._request_raw(*args, **kwargs).json())
```

**Usage:**
```python
for chunk in ollama.chat('llama3.1', messages=messages, stream=True):
    if chunk.message.content:
        print(chunk.message.content, end='', flush=True)
    if chunk.message.thinking:
        print(chunk.message.thinking, end='', flush=True)
```

### Async Streaming

```python
async def _request(self, cls, *args, stream=False, **kwargs):
    if stream:
        async def inner():
            async with self._client.stream(*args, **kwargs) as r:
                async for line in r.aiter_lines():
                    part = json.loads(line)
                    yield cls(**part)
        return inner()
```

**Usage:**
```python
async for chunk in await ollama.AsyncClient().chat('llama3.1', messages=messages, stream=True):
    print(chunk.message.content, end='')
```

### How the Ollama Server Streams

The Ollama server sends NDJSON (Newline-Delimited JSON) — each line is a complete JSON object:

```
{"model":"llama3.1","message":{"role":"assistant","content":"The"},"done":false}
{"model":"llama3.1","message":{"role":"assistant","content":" sky"},"done":false}
{"model":"llama3.1","message":{"role":"assistant","content":" is"},"done":false}
{"model":"llama3.1","message":{"role":"assistant","content":" blue."},"done":true,"total_duration":1234567}
```

Each line becomes a `ChatResponse` Pydantic model. The `done` field indicates the final response, which includes timing metadata.

### Streaming with Tool Calls

From [examples/multi-tool.py](file:///home/vector/project/agent/ollama-python/examples/multi-tool.py#L51-L68):

```python
response = client.chat(model, stream=True, messages=messages, 
                        tools=[get_temperature, get_conditions], think=True)

for chunk in response:
    if chunk.message.thinking:
        print(chunk.message.thinking, end='', flush=True)  # Thinking tokens
    if chunk.message.content:
        print(chunk.message.content, end='', flush=True)     # Content tokens
    if chunk.message.tool_calls:
        # Tool calls arrive as a single chunk, not streamed
        for tool in chunk.message.tool_calls:
            output = available_functions[tool.function.name](**tool.function.arguments)
```

> [!IMPORTANT]
> In ollama-python streaming, **tool calls come as a complete chunk**, not token-by-token. This is different from the Anthropic API where tool calls stream incrementally.

---

## 2. claude-code-router: SSE Transform Pipeline

The Anthropic Messages API uses **Server-Sent Events (SSE)**, which is more structured than NDJSON.

### SSE Format
```
event: message_start
data: {"type":"message_start","message":{"id":"msg_01","type":"message","role":"assistant"}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"The sky"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":15}}

event: message_stop
data: {"type":"message_stop"}
```

### SSEParserTransform

Converts raw SSE text into structured objects:

```typescript
class SSEParserTransform extends TransformStream {
    transform(chunk, controller) {
        const text = new TextDecoder().decode(chunk);
        const lines = text.split('\n');
        
        for (const line of lines) {
            if (line.startsWith('event: ')) {
                currentEvent = line.slice(7);
            } else if (line.startsWith('data: ')) {
                const data = JSON.parse(line.slice(6));
                controller.enqueue({ event: currentEvent, data });
            }
        }
    }
}
```

### SSESerializerTransform

Converts structured objects back to SSE text:

```typescript
class SSESerializerTransform extends TransformStream {
    transform(chunk, controller) {
        const text = `event: ${chunk.event}\ndata: ${JSON.stringify(chunk.data)}\n\n`;
        controller.enqueue(new TextEncoder().encode(text));
    }
}
```

### rewriteStream — The Key Innovation

[rewriteStream](file:///home/vector/project/agent/claude-code-router/packages/server/src/utils/rewriteStream.ts) allows middleware to **intercept, modify, or suppress** individual SSE events:

```typescript
const rewriteStream = (inputStream, handler) => {
    return new TransformStream({
        async transform(chunk, controller) {
            const result = await handler(chunk, controller);
            if (result !== undefined) {
                controller.enqueue(result);  // Forward modified event
            }
            // result === undefined → event is suppressed
        }
    });
};
```

### The Agent Tool Call Interception

The most powerful use of `rewriteStream` is in [index.ts:261-374](file:///home/vector/project/agent/claude-code-router/packages/server/src/index.ts#L261-L374):

```mermaid
sequenceDiagram
    participant LLM as LLM Provider
    participant SSE as SSE Parser
    participant RW as rewriteStream
    participant AGENT as Agent Tool Handler
    participant LLM2 as LLM Provider (2nd call)
    participant CLIENT as Client
    
    LLM->>SSE: event: content_block_start (tool)
    SSE->>RW: {event, data}
    RW->>RW: Detect agent tool → SUPPRESS
    
    LLM->>SSE: event: content_block_delta (arguments)
    SSE->>RW: {event, data}
    RW->>RW: Collect JSON args → SUPPRESS
    
    LLM->>SSE: event: content_block_stop
    SSE->>RW: {event, data}
    RW->>AGENT: Execute tool with collected args
    AGENT-->>RW: Tool result
    
    LLM->>SSE: event: message_delta (stop)
    SSE->>RW: {event, data}
    RW->>RW: Inject tool results into messages
    RW->>LLM2: New request with tool results
    LLM2-->>RW: New SSE stream
    RW->>CLIENT: Forward new stream events
```

**What's happening:**
1. The LLM starts calling an agent tool (like `analyzeImage`)
2. `rewriteStream` **intercepts and suppresses** these events (returns `undefined`)
3. It collects the tool arguments from `input_json_delta` events
4. When the tool call completes (`content_block_stop`), it executes the actual tool handler
5. It then makes a **new LLM request** with the tool results appended to the messages
6. The new response streams through to the client, completely transparently

> [!TIP]
> **This is invisible to the client.** From the client's perspective, it sent one request and got one streamed response. The agent tool interception happened entirely server-side.

---

## 3. claw-code: Event Protocol Streaming

[query_engine.py:107-134](file:///home/vector/project/agent/claw-code/src/query_engine.py#L107-L134):

```python
def stream_submit_message(self, prompt, matched_commands=(), matched_tools=(), denied_tools=()):
    # Event 1: Session starts
    yield {
        'type': 'message_start', 
        'session_id': self.session_id, 
        'prompt': prompt
    }
    
    # Event 2: Command matches (if any)
    if matched_commands:
        yield {'type': 'command_match', 'commands': matched_commands}
    
    # Event 3: Tool matches (if any)
    if matched_tools:
        yield {'type': 'tool_match', 'tools': matched_tools}
    
    # Event 4: Permission denials (if any)
    if denied_tools:
        yield {
            'type': 'permission_denial',
            'denials': [
                {'tool_name': d.tool_name, 'reason': d.reason, 'status': d.status}
                for d in denied_tools
            ],
        }
    
    # Event 5: The actual response
    result = self.submit_message(prompt, matched_commands, matched_tools, denied_tools)
    yield {'type': 'message_delta', 'text': result.output}
    
    # Event 6: Session ends with metadata
    yield {
        'type': 'message_stop',
        'usage': {
            'input_tokens': result.usage.input_tokens, 
            'output_tokens': result.usage.output_tokens
        },
        'stop_reason': result.stop_reason,
        'transcript_size': len(self.transcript_store.entries),
    }
```

### The Event Protocol

| Event Type | When | Contains |
|---|---|---|
| `message_start` | Session begins | `session_id`, `prompt` |
| `command_match` | Commands matched | List of command names |
| `tool_match` | Tools matched | List of tool names |
| `permission_denial` | Tool blocked | List of denials with reasons |
| `message_delta` | Response generated | The output text |
| `message_stop` | Session ends | Usage stats, stop reason, transcript size |

---

## Session Usage Caching (claude-code-router)

CCR tracks token usage per session for routing decisions:

```typescript
// In onSend hook
const [originalStream, clonedStream] = payload.tee();

// Background reader extracts usage from cloned stream
const read = async (stream) => {
    const reader = stream.getReader();
    while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        const dataStr = new TextDecoder().decode(value);
        if (dataStr.startsWith("event: message_delta")) {
            const message = JSON.parse(str);
            sessionUsageCache.put(req.sessionId, message.usage);
        }
    }
};

read(clonedStream);          // Background processing
return done(null, originalStream); // Client gets original stream
```

> [!NOTE]
> The stream is **tee'd** (split into two identical streams). The original goes to the client; the clone is read in the background to extract usage data. This is zero-copy from the client's perspective.

---

## Comparison Table

| Feature | ollama-python | claude-code-router | claw-code |
|---|---|---|---|
| Format | NDJSON | SSE | Python generator (dict events) |
| Protocol | HTTP stream | HTTP SSE | In-process |
| Tool calls | Complete in one chunk | Streamed incrementally | N/A (structural) |
| Interception | Not supported | rewriteStream | N/A |
| Back-pressure | Python generator (natural) | Web Streams API | Python generator (natural) |
| Error handling | `ResponseError` exception | `ERR_STREAM_PREMATURE_CLOSE` | `stop_reason` field |
| Usage tracking | In final `done=true` chunk | `message_delta` event | `UsageSummary` dataclass |
