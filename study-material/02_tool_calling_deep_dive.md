# 🔧 Deep Dive: Tool Calling — The Bridge Between LLM and Real World

> **Tool calling is the single most important concept in agent development.** Without it, an LLM is just a chatbot. With it, an LLM becomes an agent that can read files, search the web, execute code, and interact with APIs.

---

## What Tool Calling Actually Is

Tool calling is NOT the LLM running code. It's a **structured communication protocol**:

1. **You** tell the LLM: "These functions exist and here's what they do" (JSON schema)
2. **The LLM** responds: "I want to call function X with arguments Y" (structured JSON in the response)
3. **Your code** executes the actual function and gets the result
4. **You** send the result back to the LLM as a `tool` message
5. **The LLM** uses the result to formulate its final answer

```mermaid
sequenceDiagram
    participant You as Your Code
    participant LLM as LLM Server
    
    You->>LLM: "Find Python files" + [tool schemas]
    LLM->>You: tool_call: search_files(query="*.py")
    Note over You: Execute search_files("*.py")
    You->>LLM: tool_result: ["main.py", "utils.py"]
    LLM->>You: "I found 2 Python files: main.py and utils.py"
```

---

## The Complete Tool Calling Lifecycle

### Phase 1: Tool Definition

There are two ways to define tools in ollama-python:

#### Method A: Python Functions (Automatic Schema)

From [examples/tools.py](file:///home/vector/project/agent/ollama-python/examples/tools.py#L4-L18):
```python
def add_two_numbers(a: int, b: int) -> int:
    """
    Add two numbers

    Args:
        a (int): The first number
        b (int): The second number

    Returns:
        int: The sum of the two numbers
    """
    return int(a) + int(b)
```

The SDK's `convert_function_to_tool()` automatically converts this to a JSON schema. **Requirements:**
- Type hints on all parameters
- Google-style docstring with `Args:` section
- Description in the docstring body

#### Method B: Manual JSON Schema

From [examples/tools.py](file:///home/vector/project/agent/ollama-python/examples/tools.py#L31-L45):
```python
subtract_two_numbers_tool = {
    'type': 'function',
    'function': {
        'name': 'subtract_two_numbers',
        'description': 'Subtract two numbers',
        'parameters': {
            'type': 'object',
            'required': ['a', 'b'],
            'properties': {
                'a': {'type': 'integer', 'description': 'The first number'},
                'b': {'type': 'integer', 'description': 'The second number'},
            },
        },
    },
}
```

> [!TIP]
> **Both methods can be mixed in the same call**: `tools=[add_two_numbers, subtract_two_numbers_tool]`. The SDK detects callables and converts them; dicts are passed through.

### Phase 2: Sending to the LLM

```python
response = chat(
    'llama3.1',
    messages=messages,
    tools=[add_two_numbers, subtract_two_numbers_tool],
)
```

Under the hood ([_client.py:387-404](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L387-L404)):
```python
def chat(self, model, messages, *, tools=None, stream=False, ...):
    return self._request(
        ChatResponse, 'POST', '/api/chat',
        json=ChatRequest(
            model=model,
            messages=list(_copy_messages(messages)),
            tools=list(_copy_tools(tools)),    # ← Tools converted here
            ...
        ).model_dump(exclude_none=True),
    )
```

The `_copy_tools` function ([_client.py:1328-1330](file:///home/vector/project/agent/ollama-python/ollama/_client.py#L1328-L1330)):
```python
def _copy_tools(tools=None):
    for unprocessed_tool in tools or []:
        yield convert_function_to_tool(unprocessed_tool) if callable(unprocessed_tool) \
            else Tool.model_validate(unprocessed_tool)
```

### Phase 3: The LLM's Response

The LLM returns a `ChatResponse` with a `Message` that may contain `tool_calls`:

```python
# The response structure
response.message.role       # 'assistant'
response.message.content    # None (when making tool calls)
response.message.tool_calls # [ToolCall(function=Function(name='add_two_numbers', arguments={'a': 3, 'b': 1}))]
```

### Phase 4: Executing Tools

From [examples/tools.py](file:///home/vector/project/agent/ollama-python/examples/tools.py#L50-L71):
```python
available_functions = {
    'add_two_numbers': add_two_numbers,
    'subtract_two_numbers': subtract_two_numbers,
}

if response.message.tool_calls:
    for tool in response.message.tool_calls:
        if function_to_call := available_functions.get(tool.function.name):
            output = function_to_call(**tool.function.arguments)
```

> [!WARNING]
> **Critical detail**: The `available_functions` dictionary is YOUR code's lookup table. The LLM only knows function names — YOUR code resolves names to actual callable functions and executes them. The LLM NEVER runs code directly.

### Phase 5: Feeding Results Back

From [examples/tools.py](file:///home/vector/project/agent/ollama-python/examples/tools.py#L73-L81):
```python
if response.message.tool_calls:
    messages.append(response.message)          # The assistant's tool call request
    messages.append({
        'role': 'tool',                         # ← Special role for tool results
        'content': str(output),                 # ← The actual result
        'tool_name': tool.function.name         # ← Which tool produced this
    })
    
    final_response = chat('llama3.1', messages=messages)
    print('Final response:', final_response.message.content)
```

---

## Multi-Tool Calling

From [examples/multi-tool.py](file:///home/vector/project/agent/ollama-python/examples/multi-tool.py) — the LLM can call multiple tools in a single response:

```python
# The LLM can call BOTH get_temperature AND get_conditions in one response
response = client.chat(
    model, stream=True, 
    messages=messages, 
    tools=[get_temperature, get_conditions], 
    think=True  # ← Enable chain-of-thought reasoning
)
```

With streaming, tool calls come as chunks:
```python
for chunk in response:
    if chunk.message.thinking:
        print(chunk.message.thinking)      # The LLM's reasoning process
    if chunk.message.content:
        print(chunk.message.content)       # Text content
    if chunk.message.tool_calls:
        for tool in chunk.message.tool_calls:
            output = function_to_call(**tool.function.arguments)
            messages.append(chunk.message)
            messages.append({'role': 'tool', 'content': str(output), 'tool_name': tool.function.name})
```

---

## Web Search as Tool Calling

From [examples/web-search.py](file:///home/vector/project/agent/ollama-python/examples/web-search.py) — `web_search` and `web_fetch` are built-in tools:

```python
available_tools = {'web_search': web_search, 'web_fetch': web_fetch}

while True:
    response = chat(model='qwen3', messages=messages, tools=[web_search, web_fetch], think=True)
    
    if response.message.tool_calls:
        for tool_call in response.message.tool_calls:
            function_to_call = available_tools.get(tool_call.function.name)
            result = function_to_call(**tool_call.function.arguments)
            formatted = format_tool_results(result, user_search=user_search)
            messages.append({
                'role': 'tool', 
                'content': formatted[:2000*4],  # ← Cap at ~2000 tokens
                'tool_name': tool_call.function.name
            })
    else:
        break  # No more tool calls needed
```

> [!IMPORTANT]
> **This is already an agent loop!** The `while True` + `break when no tool calls` pattern is the simplest possible agent. The LLM keeps calling tools until it has enough information to answer.

---

## Structured Outputs (Forced JSON Schema)

From [examples/structured-outputs.py](file:///home/vector/project/agent/ollama-python/examples/structured-outputs.py) — you can force the LLM to output a specific JSON structure:

```python
class FriendInfo(BaseModel):
    name: str
    age: int
    is_available: bool

class FriendList(BaseModel):
    friends: list[FriendInfo]

response = chat(
    model='llama3.1:8b',
    messages=[{'role': 'user', 'content': '...'}],
    format=FriendList.model_json_schema(),  # ← Force this exact JSON structure
    options={'temperature': 0},              # ← Deterministic output
)

friends = FriendList.model_validate_json(response.message.content)
```

> [!NOTE]
> **Structured outputs vs tool calling**: They serve different purposes. Tool calling is "LLM requests an action." Structured outputs is "LLM must respond in this exact format." You can use both together — structured outputs for the final answer format, tool calling for intermediate actions.

---

## The Tool Type Hierarchy

```mermaid
classDiagram
    class Tool {
        type: "function"
        function: Function
    }
    class Function {
        name: str
        description: str
        parameters: Parameters
    }
    class Parameters {
        type: "object"
        required: list[str]
        properties: dict[str, Property]
    }
    class Property {
        type: str
        description: str
        enum: list[Any]
    }
    
    Tool --> Function
    Function --> Parameters
    Parameters --> Property
```

---

## Key Gotchas

1. **Type casting is YOUR responsibility**: Tool arguments from the LLM don't always match the schema exactly. The `add_two_numbers` example explicitly does `int(a) + int(b)` because the LLM might return string numbers.

2. **Tool results must be strings**: The `content` field in tool messages is always a string. Serialize complex objects with `str()` or `json.dumps()`.

3. **Message ordering matters**: Tool results MUST follow the assistant message that requested them. The order is: `[assistant with tool_calls] → [tool result] → [tool result] → ...`

4. **Token budget for tool results**: Web search caps results at `2000 * 4` characters (~2000 tokens). Always consider how much context tool results consume.
