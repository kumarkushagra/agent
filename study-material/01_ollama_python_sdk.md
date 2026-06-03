# 📦 Deep Dive: The Ollama Python SDK

> This is the **foundation layer** — the SDK that lets your Python code talk to any Ollama-compatible LLM server. Understanding this SDK is understanding the "steering wheel and pedals" of LLM interaction.

---

## Architecture Overview

```mermaid
classDiagram
    class BaseClient {
        -_client: httpx.Client|AsyncClient
        +__init__(client, host, follow_redirects, timeout, headers)
        +__exit__()
        +__aexit__()
    }
    
    class Client {
        +close()
        +_request_raw()
        +_request(cls, stream)
        +generate()
        +chat()
        +embed()
        +pull()
        +push()
        +create()
        +list()
        +delete()
        +copy()
        +show()
        +ps()
        +web_search()
        +web_fetch()
    }
    
    class AsyncClient {
        +close()
        +_request_raw()
        +_request(cls, stream)
        +generate()
        +chat()
        +embed()
        ..async versions of all Client methods..
    }
    
    BaseClient <|-- Client
    BaseClient <|-- AsyncClient
```

---

## 1. The Client Hierarchy

### BaseClient — The Foundation

The `BaseClient` class ([_client.py:79-125](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L79-L125)) does three critical things:

1. **Parses the host URL** via `_parse_host()` — defaults to `http://127.0.0.1:11434`
2. **Sets up headers** — Content-Type, Accept, User-Agent, and optionally an API key from `OLLAMA_API_KEY`
3. **Creates the underlying HTTP client** — either `httpx.Client` (sync) or `httpx.AsyncClient` (async)

```python
class BaseClient(contextlib.AbstractContextManager, contextlib.AbstractAsyncContextManager):
    def __init__(self, client, host=None, *, follow_redirects=True, timeout=None, headers=None, **kwargs):
        headers = {
            'Content-Type': 'application/json',
            'Accept': 'application/json',
            'User-Agent': f'ollama-python/{__version__} ...',
        }
        api_key = os.getenv('OLLAMA_API_KEY', None)
        if not headers.get('authorization') and api_key:
            headers['authorization'] = f'Bearer {api_key}'
        
        self._client = client(
            base_url=_parse_host(host or os.getenv('OLLAMA_HOST')),
            ...
        )
```

> [!IMPORTANT]
> The `BaseClient` accepts either `httpx.Client` or `httpx.AsyncClient` as its `client` parameter. This is a **Strategy Pattern** — the same base class works for both sync and async without code duplication.

### Client — The Sync Implementation

[Client](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L130-L721) wraps `httpx.Client` and provides synchronous methods. The core is `_request()`:

```python
def _request(self, cls, *args, stream=False, **kwargs):
    if stream:
        def inner():
            with self._client.stream(*args, **kwargs) as r:
                r.raise_for_status()
                for line in r.iter_lines():
                    part = json.loads(line)
                    yield cls(**part)           # ← Yield Pydantic model per line
        return inner()                          # ← Returns a generator
    
    return cls(**self._request_raw(*args, **kwargs).json())  # ← Single Pydantic model
```

> [!NOTE]
> The `_request` method uses **Python generator functions** for streaming. When `stream=True`, it returns a generator that yields one Pydantic model per JSON line from the server. When `stream=False`, it returns a single parsed model.

### AsyncClient — The Async Mirror

[AsyncClient](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L723-L1314) mirrors every method from `Client` but uses `async/await` and `async for`:

```python
async def _request(self, cls, *args, stream=False, **kwargs):
    if stream:
        async def inner():
            async with self._client.stream(*args, **kwargs) as r:
                async for line in r.aiter_lines():
                    yield cls(**part)
        return inner()
    return cls(**(await self._request_raw(*args, **kwargs)).json())
```

---

## 2. The Type System (Pydantic Models)

The entire type system lives in [_types.py](file:///home/vector/project/agent/ollama-python/ollama/_types.py) and uses **Pydantic** for validation and serialization.

### Key Design: SubscriptableBaseModel

Every model inherits from `SubscriptableBaseModel` which adds dict-like access:

```python
class SubscriptableBaseModel(BaseModel):
    def __getitem__(self, key): ...   # msg['role']
    def __setitem__(self, key, v): ... # msg['role'] = 'user'
    def __contains__(self, key): ...   # 'role' in msg
    def get(self, key, default=None): ... # msg.get('role')
```

This lets you treat Pydantic models like dictionaries — critical for compatibility with code that passes plain dicts.

### The Message Model

```python
class Message(SubscriptableBaseModel):
    role: str                           # 'user', 'assistant', 'system', 'tool'
    content: Optional[str] = None       # The text content
    thinking: Optional[str] = None      # Chain-of-thought (for thinking models)
    images: Optional[Sequence[Image]] = None  # Multimodal images
    tool_name: Optional[str] = None     # For tool results
    tool_calls: Optional[Sequence[ToolCall]] = None  # Tool call requests
    
    class ToolCall(SubscriptableBaseModel):
        class Function(SubscriptableBaseModel):
            name: str                   # Function name to call
            arguments: Mapping[str, Any]  # Arguments as key-value pairs
        function: Function
```

### The Tool Model

```python
class Tool(SubscriptableBaseModel):
    type: Optional[str] = 'function'
    
    class Function(SubscriptableBaseModel):
        name: Optional[str] = None
        description: Optional[str] = None
        
        class Parameters(SubscriptableBaseModel):
            type: Optional[Literal['object']] = 'object'
            required: Optional[Sequence[str]] = None
            
            class Property(SubscriptableBaseModel):
                type: Optional[Union[str, Sequence[str]]] = None
                description: Optional[str] = None
                enum: Optional[Sequence[Any]] = None
            
            properties: Optional[Mapping[str, Property]] = None
        
        parameters: Optional[Parameters] = None
    
    function: Optional[Function] = None
```

> [!TIP]
> This nested structure exactly mirrors the **OpenAI function calling schema** — which has become the de facto standard for tool definitions across all LLM providers.

### Request/Response Hierarchy

```mermaid
classDiagram
    class BaseRequest {
        model: str
    }
    class BaseStreamableRequest {
        stream: bool
    }
    class BaseGenerateRequest {
        options: Options
        format: str|JsonSchema
        keep_alive: float|str
    }
    class GenerateRequest {
        prompt: str
        system: str
        images: Sequence[Image]
        think: bool
    }
    class ChatRequest {
        messages: Sequence[Message]
        tools: Sequence[Tool]
        think: bool
    }
    
    BaseRequest <|-- BaseStreamableRequest
    BaseStreamableRequest <|-- BaseGenerateRequest
    BaseGenerateRequest <|-- GenerateRequest
    BaseGenerateRequest <|-- ChatRequest
```

---

## 3. The Auto Tool Conversion System

The most magical part of the SDK: [_utils.py](file:///home/vector/project/agent/ollama-python/ollama/_utils.py) — `convert_function_to_tool()`.

This function takes a **regular Python function** and converts it into an Ollama `Tool` schema. Here's how:

### Step 1: Parse the Docstring
```python
def _parse_docstring(doc_string):
    # Google-style docstrings:
    # "Description text"
    # Args:
    #   param_name: Description
    # Returns:
    #   type: Description
```
It separates the description from parameter docs.

### Step 2: Generate JSON Schema via Pydantic
```python
schema = type(
    func.__name__,
    (pydantic.BaseModel,),
    {
        '__annotations__': {k: v.annotation for k, v in inspect.signature(func).parameters.items()},
        '__signature__': inspect.signature(func),
        '__doc__': parsed_docstring[doc_string_hash],
    },
).model_json_schema()
```

It **dynamically creates a Pydantic model class** from the function's type hints, then calls `.model_json_schema()` to get the JSON schema.

### Step 3: Enrich with Docstring Descriptions
```python
for k, v in schema.get('properties', {}).items():
    schema['properties'][k] = {
        'description': parsed_docstring[k],  # ← from docstring Args section
        'type': ', '.join(types),
    }
```

### What This Means
You write:
```python
def add_numbers(a: int, b: int) -> int:
    """Add two numbers together.
    Args:
        a: First number
        b: Second number
    """
    return a + b
```

And the SDK automatically produces:
```json
{
    "type": "function",
    "function": {
        "name": "add_numbers",
        "description": "Add two numbers together.",
        "parameters": {
            "type": "object",
            "properties": {
                "a": {"type": "integer", "description": "First number"},
                "b": {"type": "integer", "description": "Second number"}
            },
            "required": ["a", "b"]
        }
    }
}
```

---

## 4. API Endpoints

The SDK maps to these Ollama server endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `generate()` | `POST /api/generate` | Raw text generation (prompt → response) |
| `chat()` | `POST /api/chat` | Chat completion (messages → response) |
| `embed()` | `POST /api/embed` | Text embeddings |
| `pull()` | `POST /api/pull` | Download a model |
| `push()` | `POST /api/push` | Upload a model |
| `create()` | `POST /api/create` | Create a custom model |
| `list()` | `GET /api/tags` | List available models |
| `show()` | `POST /api/show` | Show model details |
| `ps()` | `GET /api/ps` | Show running models |
| `delete()` | `DELETE /api/delete` | Delete a model |
| `copy()` | `POST /api/copy` | Copy a model |
| `web_search()` | `POST ollama.com/api/web_search` | Web search (requires API key) |
| `web_fetch()` | `POST ollama.com/api/web_fetch` | Fetch web page content |

---

## 5. The Module-Level Convenience Layer

[__init__.py](file:///home/vector/project/agent/ollama-python/ollama/__init__.py) creates a **module-level default client** so you can call functions directly:

```python
_client = Client()          # Default client (localhost:11434)

generate = _client.generate  # ollama.generate(...)
chat = _client.chat          # ollama.chat(...)
embed = _client.embed        # ollama.embed(...)
# ... etc
```

This is why you can do `import ollama; ollama.chat(...)` without explicitly creating a client.

---

## 6. Host URL Parsing

The `_parse_host()` function ([_client.py:1343-1431](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L1343-L1431)) is surprisingly sophisticated. It handles:

- `None` → `http://127.0.0.1:11434`
- `1.2.3.4` → `http://1.2.3.4:11434`
- `https://example.com` → `https://example.com:443`
- `[::1]:8080` → `http://[::1]:8080`
- IPv6, paths, trailing slashes, custom ports — all handled correctly

> [!NOTE]
> **Key insight**: The default port `11434` is only used when no scheme is specified. If you use `http://`, port 80 is assumed. If `https://`, port 443. This mirrors standard URL conventions.
