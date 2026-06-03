# 🌐 Deep Dive: Claude Code Router — Routing, Transforms, and Agents

> **Claude Code Router (CCR)** is the infrastructure layer that sits between your agent and multiple LLM providers. It decides WHICH model handles each request, TRANSFORMS the request/response to match each provider's API, and enables pluggable AGENTS that can intercept and enhance requests.

---

## Architecture

```mermaid
graph LR
    subgraph CLIENT["Agent / Claude Code"]
        REQ["HTTP Request"]
    end
    
    subgraph CCR["Claude Code Router"]
        AUTH["Auth Middleware"]
        ROUTER["Router"]
        AGENTS["Agent System"]
        TRANSFORM["Transformer"]
        SSE["SSE Stream Processor"]
    end
    
    subgraph PROVIDERS["LLM Providers"]
        ANTH["Anthropic"]
        OAI["OpenAI"]
        GEM["Gemini"]
        DS["DeepSeek"]
        GROQ["Groq"]
    end
    
    REQ --> AUTH
    AUTH --> ROUTER
    ROUTER --> AGENTS
    AGENTS --> TRANSFORM
    TRANSFORM --> ANTH
    TRANSFORM --> OAI
    TRANSFORM --> GEM
    TRANSFORM --> DS
    TRANSFORM --> GROQ
    
    style CCR fill:#1a1a2e,stroke:#e94560,color:#fff
    style PROVIDERS fill:#0f3460,stroke:#4285f4,color:#fff
```

---

## The Monorepo Structure

```
claude-code-router/
├── packages/
│   ├── core/          → @musistudio/llms — The engine (Fastify server, routing, transforms)
│   ├── server/        → @CCR/server — Business logic (agents, presets, logging)
│   ├── shared/        → @CCR/shared — Constants, utilities, preset management
│   ├── cli/           → CLI tool (`ccr start/stop/restart`)
│   └── ui/            → React web management interface
```

**Dependency chain**: `cli → server → core ← shared`

---

## 1. The Routing System

The router ([core/src/utils/router.ts](file:///home/vector/project/agent/claude-code-router/packages/core/src/utils/router.ts)) is the brain of CCR. It decides which model handles each request.

### Routing Decision Tree

```mermaid
flowchart TD
    REQ["Incoming Request"] --> EXPLICIT{"Explicit provider,model\nin request body?"}
    EXPLICIT -->|Yes| USE_EXPLICIT["Use specified model"]
    EXPLICIT -->|No| SUBAGENT{"CCR-SUBAGENT-MODEL\ntag in system prompt?"}
    SUBAGENT -->|Yes| USE_SUB["Use subagent model"]
    SUBAGENT -->|No| HAIKU{"Model contains\n'claude' + 'haiku'?"}
    HAIKU -->|Yes| BACKGROUND["Router.background model"]
    HAIKU -->|No| WEBSEARCH{"Has web_search tools?"}
    WEBSEARCH -->|Yes| WEB["Router.webSearch model"]
    WEBSEARCH -->|No| THINK{"Has thinking enabled?"}
    THINK -->|Yes| THINK_MODEL["Router.think model"]
    THINK -->|No| LONG{"Token count >\nlongContextThreshold?"}
    LONG -->|Yes| LONG_MODEL["Router.longContext model"]
    LONG -->|No| DEFAULT["Router.default model"]
    
    style REQ fill:#e94560,stroke:#fff,color:#fff
    style DEFAULT fill:#0f9b58,stroke:#fff,color:#fff
```

### Scenario Types

| Scenario | Trigger | Typical Model | Use Case |
|---|---|---|---|
| `default` | No special conditions | GPT-4o, Claude Sonnet | Standard requests |
| `background` | Model name contains "claude" + "haiku" | Cheap/fast model | Background tasks, summaries |
| `think` | `req.body.thinking` is set | Deep reasoning model | Plan Mode, complex analysis |
| `longContext` | Tokens > `longContextThreshold` (60k) | Large-context model | Big codebases, long files |
| `webSearch` | Tools include `web_search` type | Web-capable model | Research, current events |

### Token Counting

```typescript
const enc = get_encoding("cl100k_base");  // tiktoken encoder

const calculateTokenCount = (messages, system, tools) => {
    let tokenCount = 0;
    
    // Count message content tokens
    messages.forEach(message => {
        if (typeof message.content === 'string') {
            tokenCount += enc.encode(message.content).length;
        } else if (Array.isArray(message.content)) {
            // Handle tool_use, tool_result, text blocks
        }
    });
    
    // Count system prompt tokens
    // Count tool schema tokens
    
    return tokenCount;
};
```

### Custom Routing

CCR supports pluggable custom routers via `CUSTOM_ROUTER_PATH`:

```javascript
// custom-router.example.js
module.exports = async (req, config, context) => {
    // Return "provider,model" string or undefined for default routing
    return "openai,gpt-4o";
};
```

---

## 2. The Server Class

[core/src/server.ts](file:///home/vector/project/agent/claude-code-router/packages/core/src/server.ts#L69-L261) — Built on **Fastify** with four core services:

```typescript
class Server {
    private app: FastifyInstance;
    configService: ConfigService;        // Configuration management
    providerService: ProviderService;    // LLM provider connections
    transformerService: TransformerService; // Request/response transformation
    tokenizerService: TokenizerService;  // Token counting
}
```

### The Request Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Fastify
    participant PH as preHandler Hooks
    participant R as Router
    participant A as Agents
    participant T as Transformer
    participant P as Provider (LLM)
    participant OS as onSend Hooks
    
    C->>F: POST /v1/messages
    F->>PH: 1. Log request body
    PH->>PH: 2. apiKeyAuth check
    PH->>PH: 3. Parse pathname & preset
    PH->>PH: 4. Agent detection (shouldHandle)
    PH->>PH: 5. Inject agent tools into request
    PH->>R: 6. Router: select model
    R->>R: Calculate tokens, check scenarios
    R->>PH: 7. Set req.body.model
    PH->>PH: 8. Parse "provider,model" format
    F->>T: 9. Transform request for provider
    T->>P: 10. Forward to LLM API
    P-->>OS: 11. SSE stream response
    OS->>OS: 12. Intercept agent tool calls
    OS->>OS: 13. Execute tool, re-request
    OS-->>C: 14. Stream final response
```

### Namespace System

CCR supports **multiple configurations** via namespaces, primarily for presets:

```typescript
// Main namespace
await this.registerNamespace('/');

// Preset namespaces  
await serverInstance.registerNamespace('/preset/openai', presetConfig);
await serverInstance.registerNamespace('/preset/deepseek', presetConfig);
```

Each namespace gets its own `ConfigService`, `TransformerService`, `ProviderService`, and `TokenizerService`. This means presets are completely isolated — each can have different providers, routing rules, and transformers.

---

## 3. The Agent System

The agent system ([server/src/agents/](file:///home/vector/project/agent/claude-code-router/packages/server/src/agents)) is a plugin architecture for extending LLM capabilities.

### Agent Interface

```typescript
interface IAgent {
    name: string;
    tools: Map<string, ITool>;                       // Named tool handlers
    shouldHandle: (req: any, config: any) => boolean; // Detection
    reqHandler: (req: any, config: any) => void;      // Request modification
    resHandler?: (payload: any, config: any) => void; // Response modification
}

interface ITool {
    name: string;
    description: string;
    input_schema: any;
    handler: (args: any, context: any) => Promise<string>; // Actual execution
}
```

### Agent Manager

```typescript
class AgentsManager {
    private agents: Map<string, IAgent> = new Map();
    registerAgent(agent: IAgent): void { ... }
    getAgent(name: string): IAgent | undefined { ... }
    getAllAgents(): IAgent[] { ... }
}

const agentsManager = new AgentsManager();
agentsManager.registerAgent(imageAgent);  // Built-in agent
```

### Case Study: Image Agent

The [imageAgent](file:///home/vector/project/agent/claude-code-router/packages/server/src/agents/image.agent.ts) is a perfect example of how agents work:

**Problem**: Not all LLM providers support image inputs. If a text-only model receives an image request, it fails.

**Solution**: The Image Agent intercepts image requests, strips images from the main request, caches them, adds a tool (`analyzeImage`) that a vision-capable model can use, and routes image analysis to the right model.

```mermaid
flowchart TB
    subgraph DETECTION["shouldHandle()"]
        CHECK["Does request contain images?"]
        CONFIG["Is Router.image configured?"]
        DIRECT["Image in last message?\n→ Route directly to image model"]
        AGENT["Image in history?\n→ Use agent + tool"]
    end
    
    subgraph TRANSFORM["reqHandler()"]
        STRIP["Strip images from messages"]
        CACHE["Cache images with IDs"]
        INJECT["Inject system prompt:\n'You cannot see images,\nuse analyzeImage tool'"]
        REPLACE["Replace images with\n[Image #ID] placeholder"]
    end
    
    subgraph EXECUTE["analyzeImage tool handler"]
        LOOKUP["Retrieve cached images by ID"]
        BUILD["Build new request with images"]
        SEND["Send to Router.image model"]
        RETURN["Return text analysis result"]
    end
    
    CHECK --> CONFIG
    CONFIG --> DIRECT
    CONFIG --> AGENT
    AGENT --> STRIP
    STRIP --> CACHE
    CACHE --> INJECT
    INJECT --> REPLACE
    REPLACE --> LOOKUP
    LOOKUP --> BUILD
    BUILD --> SEND
    SEND --> RETURN
```

**The flow in detail:**

1. **Detection**: `shouldHandle()` checks if messages contain `type: "image"` blocks
2. **Transform**: `reqHandler()` replaces all images with `[Image #1]` placeholders and caches the actual image data
3. **System Prompt**: Injects instructions telling the text model to use `analyzeImage` when it sees image references
4. **Tool Execution**: When the text model calls `analyzeImage(imageId, task)`, the handler retrieves cached images and sends them to the vision-capable model (`Router.image`)
5. **Result**: The vision model's text analysis is returned as the tool result

> [!TIP]
> **This is the agent pattern in microcosm**: One model orchestrates, another executes. The text model decides WHAT to analyze; the vision model does the actual analysis. The Image Agent bridges them transparently.

---

## 4. SSE Stream Processing

CCR implements custom Transform streams for SSE (Server-Sent Events):

### SSEParserTransform
Converts raw SSE text (`data: {...}\n\n`) into structured objects:
```
Input:  "event: content_block_start\ndata: {\"index\":0}\n\n"
Output: { event: "content_block_start", data: { index: 0 } }
```

### SSESerializerTransform
Reverse of parser — converts objects back to SSE text.

### rewriteStream
The key innovation — allows middleware to **intercept and modify** individual SSE events:

```typescript
const rewriteStream = (eventStream, async (data, controller) => {
    // Detect agent tool call
    if (data.event === 'content_block_start' && data.data.content_block.name) {
        // Intercept: don't forward this event
        return undefined;
    }
    
    // Collect tool arguments
    if (data.data.delta?.type === 'input_json_delta') {
        currentToolArgs += data.data.delta.partial_json;
        return undefined;
    }
    
    // Tool call complete: execute and re-request
    if (data.data.type === 'content_block_stop') {
        const result = await agent.tools.get(name).handler(args);
        // Send new request with tool results
        const response = await fetch('/v1/messages', { ... });
        // Stream new response through controller
        return undefined;
    }
    
    // Normal event: pass through
    return data;
});
```

---

## 5. Configuration Management

Config lives at `~/.claude-code-router/config.json`:

```json
{
    "PORT": 3456,
    "HOST": "127.0.0.1",
    "APIKEY": "your-api-key",
    "Providers": [
        {
            "name": "openai",
            "apiKey": "$OPENAI_API_KEY",     // ← Environment variable interpolation
            "baseURL": "https://api.openai.com/v1",
            "models": ["gpt-4o", "gpt-4o-mini"]
        }
    ],
    "Router": {
        "default": "openai,gpt-4o",
        "background": "openai,gpt-4o-mini",
        "think": "anthropic,claude-sonnet-4-20250514",
        "longContext": "gemini,gemini-2.5-pro",
        "webSearch": "openai,gpt-4o",
        "longContextThreshold": 60000
    }
}
```

### Key Features:
- **Environment variable interpolation**: `$VAR` or `${VAR}` in config values
- **JSON5 format**: Comments are supported
- **Automatic backups**: Last 3 configs saved
- **Preset system**: Save/share/install configurations

---

## 6. The Preset System

Presets are shareable, installable configuration packages:

```
~/.claude-code-router/presets/
├── openai-production/
│   └── manifest.json
├── deepseek-dev/
│   └── manifest.json
└── gemini-free/
    └── manifest.json
```

### Manifest Structure:
```json
{
    "name": "openai-production",
    "version": "1.0.0",
    "description": "Production setup with OpenAI",
    "Providers": [...],
    "Router": {...},
    "schema": [
        {
            "id": "apiKey",
            "type": "password",
            "label": "OpenAI API Key",
            "prompt": "Enter your OpenAI API key"
        }
    ]
}
```

### Sensitive Field Handling:
- API keys are automatically detected and replaced with `{{field}}` placeholders on export
- During installation, the user is prompted to fill in sensitive fields
- Values are stored separately in `userValues` (not in the shared manifest)

---

## How This Connects to Your LLM Server

If you're running an Ollama server locally, CCR can route to it:

```json
{
    "Providers": [
        {
            "name": "local",
            "baseURL": "http://localhost:11434/v1",
            "models": ["llama3.1", "codellama"]
        }
    ],
    "Router": {
        "default": "local,llama3.1"
    }
}
```

CCR's transformer system handles the API format differences between Anthropic's Messages API (what Claude Code expects) and Ollama's OpenAI-compatible API.
