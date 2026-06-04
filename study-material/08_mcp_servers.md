# 🔌 Deep Dive: MCP Servers — Making LLMs Control Real-World Tools

> **The Problem**: You have tools — Playwright, Nmap, Burp Suite, a database, a Kubernetes cluster. You have an LLM. How does the LLM discover, decide to use, and actually command these tools? **MCP (Model Context Protocol)** is the universal answer.

---

## What MCP Actually Is

MCP is a **standardized protocol** (created by Anthropic, now open standard) that lets any LLM-powered application connect to any tool server. Think of it as **USB for AI** — before USB, every device needed its own cable. Before MCP, every tool integration needed custom code.

```mermaid
graph LR
    subgraph BEFORE["Before MCP"]
        LLM1["LLM App"] -->|"Custom code"| T1["Playwright"]
        LLM1 -->|"Different custom code"| T2["Nmap"]
        LLM1 -->|"Yet another integration"| T3["Burp Suite"]
        LLM1 -->|"Another adapter"| T4["Database"]
    end
    
    subgraph AFTER["After MCP"]
        LLM2["LLM App (Host)"] -->|"MCP Protocol"| S1["Playwright MCP Server"]
        LLM2 -->|"MCP Protocol"| S2["Nmap MCP Server"]
        LLM2 -->|"MCP Protocol"| S3["Burp Suite MCP Server"]
        LLM2 -->|"MCP Protocol"| S4["Database MCP Server"]
    end
    
    style BEFORE fill:#1a1a2e,stroke:#e94560,color:#fff
    style AFTER fill:#0f3460,stroke:#0f9b58,color:#fff
```

**Without MCP**: You write glue code for every tool × every LLM app = exponential integrations.  
**With MCP**: You write ONE server per tool, ONE client per LLM app = linear integrations.

---

## The Architecture: Host → Client → Server

MCP uses a **three-layer architecture**:

```mermaid
flowchart TB
    subgraph HOST["🏠 Host - AI Application"]
        APP["Claude Desktop / IDE / Your Agent"]
        CLIENT1["MCP Client 1"]
        CLIENT2["MCP Client 2"]
        CLIENT3["MCP Client 3"]
        APP --> CLIENT1
        APP --> CLIENT2
        APP --> CLIENT3
    end
    
    subgraph SERVERS["🔧 MCP Servers - Separate Processes"]
        SERVER1["Playwright Server"]
        SERVER2["Nmap Server"]
        SERVER3["Burp Suite Server"]
    end
    
    CLIENT1 <-->|"JSON-RPC 2.0\nover STDIO"| SERVER1
    CLIENT2 <-->|"JSON-RPC 2.0\nover HTTP/SSE"| SERVER2
    CLIENT3 <-->|"JSON-RPC 2.0\nover HTTP/SSE"| SERVER3
    
    style HOST fill:#1a1a2e,stroke:#e94560,color:#fff
    style SERVERS fill:#0f3460,stroke:#4285f4,color:#fff
```

| Role | What It Is | Example |
|---|---|---|
| **Host** | The AI application that the user interacts with | Claude Desktop, VS Code + Copilot, your custom agent |
| **Client** | A component inside the Host that manages ONE server connection | Each Host creates one Client per connected Server |
| **Server** | A standalone program that wraps a tool and exposes it via MCP | Your Playwright wrapper, Nmap wrapper, etc. |

> [!IMPORTANT]
> **Servers are separate processes.** They run as their own programs. The Host launches them (or connects to them remotely) and communicates via JSON-RPC. This is critical — it means your tool code is completely isolated from the LLM.

---

## The Protocol: JSON-RPC 2.0

All MCP communication uses **JSON-RPC 2.0** — a simple request/response protocol over JSON:

```json
// Client → Server: "What tools do you have?"
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
}

// Server → Client: "Here are my tools"
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "name": "run_port_scan",
                "description": "Scan ports on a target host using Nmap",
                "inputSchema": {
                    "type": "object",
                    "properties": {
                        "target": { "type": "string", "description": "Target IP or hostname" },
                        "ports": { "type": "string", "description": "Port range e.g. 1-1024" }
                    },
                    "required": ["target"]
                }
            }
        ]
    }
}
```

---

## Transport Layers: How Data Actually Moves

MCP supports two transport mechanisms:

### 1. STDIO (Local Servers)
The Host launches the Server as a child process and communicates through standard input/output pipes:

```
Host (Parent Process)
    ├── stdin  → Server reads JSON-RPC requests
    └── stdout ← Server writes JSON-RPC responses
    
    (stderr is used for logging — NEVER print() to stdout!)
```

**When to use**: Local tools, development, tools that need filesystem access.

### 2. Streamable HTTP (Remote Servers)
The Client sends HTTP POST requests; the Server can respond with SSE for streaming:

```
Client                              Remote Server
  |--- POST /mcp (JSON-RPC) -------->|
  |<-- HTTP Response or SSE stream --|
```

**When to use**: Cloud-hosted tools, shared team tools, SaaS integrations.

> [!WARNING]
> **Critical STDIO Rule**: If you're building a STDIO server, NEVER use `print()` or `console.log()`. These write to stdout, which is the JSON-RPC channel. Any stray output corrupts the protocol. Always use `sys.stderr` or a file-based logger.

---

## The Complete Lifecycle

Here's what happens from the moment a Host connects to a Server:

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host (Claude Desktop)
    participant C as MCP Client
    participant S as MCP Server (Nmap)
    participant T as Tool (Nmap Binary)
    
    Note over H,S: Phase 1: Initialization
    H->>S: Launch process or connect via HTTP
    C->>S: initialize with protocolVersion and capabilities
    S-->>C: Respond with capabilities and serverInfo
    C->>S: notifications/initialized
    
    Note over H,S: Phase 2: Tool Discovery
    C->>S: tools/list
    S-->>C: List of tools with schemas
    H->>H: Register tools in LLM available tools list
    
    Note over U,T: Phase 3: User Interaction
    U->>H: "Scan ports on 192.168.1.1"
    H->>H: LLM sees tool schemas and decides to call run_port_scan
    
    Note over H,T: Phase 4: Tool Execution
    C->>S: tools/call with name and arguments
    S->>T: Execute actual Nmap scan
    T-->>S: Scan results
    S-->>C: Content with text results
    
    Note over U,H: Phase 5: Result Integration
    H->>H: Feed tool result back to LLM as context
    H->>U: Formatted response with scan findings
```

---

## The Three MCP Primitives

MCP servers can expose three types of capabilities:

### 1. Tools (Functions the LLM Can Call)
The most important primitive. Tools are **actions** — things the LLM can DO.

```python
@mcp.tool()
async def run_port_scan(target: str, ports: str = "1-1024") -> str:
    """Scan ports on a target host using Nmap."""
    nm = nmap.PortScanner()
    nm.scan(target, ports)
    return format_scan_results(nm)
```

The LLM sees: *"I have a tool called `run_port_scan` that takes a `target` and `ports`. I'll use it when the user asks about network security."*

### 2. Resources (Data the LLM Can Read)
Resources are **read-only data sources** — like GET endpoints.

```python
@mcp.resource("config://nmap/profiles")
async def get_scan_profiles() -> str:
    """Available Nmap scan profiles."""
    return json.dumps({
        "quick": "-T4 -F",
        "intense": "-T4 -A -v",
        "stealth": "-sS -T2"
    })
```

### 3. Prompts (Reusable Interaction Templates)
Prompts are **pre-built templates** for common workflows.

```python
@mcp.prompt()
async def security_audit(target: str) -> str:
    """Run a comprehensive security audit on a target."""
    return f"""Perform a complete security audit on {target}:
    1. Run a port scan to identify open ports
    2. Check for common vulnerabilities on each open port
    3. Summarize findings with severity ratings"""
```

---

## Building Real MCP Servers: Three Examples

### Example 1: Playwright MCP Server (Browser Automation)

```python
from fastmcp import FastMCP
from playwright.sync_api import sync_playwright

mcp = FastMCP("BrowserAutomation")

@mcp.tool()
def navigate_and_screenshot(url: str) -> str:
    """Navigate to a URL, take a screenshot, and return the page title.
    
    Args:
        url: The URL to navigate to
    """
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()
        page.goto(url, wait_until="networkidle")
        title = page.title()
        page.screenshot(path=f"/tmp/screenshot.png")
        browser.close()
        return f"Page title: {title}\nScreenshot saved to /tmp/screenshot.png"

@mcp.tool()
def click_element(url: str, selector: str) -> str:
    """Navigate to a URL and click an element matching the CSS selector.
    
    Args:
        url: The URL to navigate to
        selector: CSS selector of the element to click
    """
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()
        page.goto(url)
        page.click(selector)
        result_title = page.title()
        browser.close()
        return f"Clicked '{selector}'. New page title: {result_title}"

@mcp.tool()
def fill_form(url: str, selector: str, value: str) -> str:
    """Fill a form field on a web page.
    
    Args:
        url: The URL containing the form
        selector: CSS selector of the input field
        value: Value to type into the field
    """
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()
        page.goto(url)
        page.fill(selector, value)
        browser.close()
        return f"Filled '{selector}' with '{value}'"

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

### Example 2: Nmap MCP Server (Network Scanning)

```python
import nmap
from fastmcp import FastMCP

mcp = FastMCP("NetworkScanner")

@mcp.tool()
def quick_scan(target: str) -> str:
    """Run a quick port scan on a target host.
    
    Args:
        target: IP address or hostname to scan
    """
    nm = nmap.PortScanner()
    nm.scan(target, arguments="-T4 -F")
    
    results = []
    for host in nm.all_hosts():
        results.append(f"Host: {host} ({nm[host].hostname()})")
        results.append(f"State: {nm[host].state()}")
        for proto in nm[host].all_protocols():
            ports = nm[host][proto].keys()
            for port in sorted(ports):
                state = nm[host][proto][port]['state']
                service = nm[host][proto][port].get('name', 'unknown')
                results.append(f"  Port {port}/{proto}: {state} ({service})")
    
    return "\n".join(results) if results else "No hosts found"

@mcp.tool()
def vulnerability_scan(target: str, port: int) -> str:
    """Run a vulnerability scan on a specific port.
    
    Args:
        target: IP address or hostname
        port: Port number to scan for vulnerabilities
    """
    nm = nmap.PortScanner()
    nm.scan(target, str(port), arguments="--script vuln")
    
    output = []
    for host in nm.all_hosts():
        for proto in nm[host].all_protocols():
            if port in nm[host][proto]:
                port_info = nm[host][proto][port]
                output.append(f"Port {port}: {port_info.get('state', 'unknown')}")
                if 'script' in port_info:
                    for script_name, script_output in port_info['script'].items():
                        output.append(f"\n[{script_name}]\n{script_output}")
    
    return "\n".join(output) if output else "No vulnerability data found"

@mcp.resource("config://scanner/profiles")
def get_profiles() -> str:
    """Available scan profiles with their Nmap arguments."""
    return """
    quick:    -T4 -F             (Fast scan, top 100 ports)
    full:     -p-                (All 65535 ports)
    stealth:  -sS -T2            (SYN scan, slow timing)
    intense:  -T4 -A -v          (OS detection, version, scripts)
    udp:      -sU --top-ports 20 (Top 20 UDP ports)
    """

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

### Example 3: Burp Suite MCP Server (Security Testing)

```python
import requests
from fastmcp import FastMCP

mcp = FastMCP("BurpSuite")

BURP_API = "http://127.0.0.1:1337/v0.1"

@mcp.tool()
def start_active_scan(url: str) -> str:
    """Start a Burp Suite active scan on a URL.
    
    Args:
        url: The target URL to scan for vulnerabilities
    """
    response = requests.post(f"{BURP_API}/scan", json={
        "urls": [url],
        "scope": {"include": [{"rule": url}]}
    })
    if response.ok:
        task_id = response.headers.get("Location", "unknown")
        return f"Active scan started. Task ID: {task_id}"
    return f"Failed to start scan: {response.status_code}"

@mcp.tool()
def get_scan_issues(task_id: str) -> str:
    """Get discovered issues from a Burp Suite scan.
    
    Args:
        task_id: The scan task ID returned from start_active_scan
    """
    response = requests.get(f"{BURP_API}/scan/{task_id}")
    if not response.ok:
        return f"Failed to get scan status: {response.status_code}"
    
    data = response.json()
    issues = data.get("issue_events", [])
    
    results = []
    for issue in issues:
        detail = issue.get("issue", {})
        results.append(
            f"[{detail.get('severity', 'Unknown')}] {detail.get('name', 'Unknown')}\n"
            f"  URL: {detail.get('origin', '')}{detail.get('path', '')}\n"
            f"  Confidence: {detail.get('confidence', 'Unknown')}"
        )
    
    return "\n\n".join(results) if results else "No issues found yet"

@mcp.tool()
def send_to_repeater(host: str, port: int, request_data: str, use_https: bool = True) -> str:
    """Send a custom HTTP request through Burp Suite Repeater.
    
    Args:
        host: Target hostname
        port: Target port
        request_data: Raw HTTP request string
        use_https: Whether to use HTTPS
    """
    response = requests.post(f"{BURP_API}/repeater", json={
        "request": request_data,
        "host": host,
        "port": port,
        "https": use_https
    })
    return response.text if response.ok else f"Error: {response.status_code}"

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

---

## How the LLM Decides to Use a Tool

This is the critical question: **How does the LLM know WHEN to call which tool?**

The answer is the same mechanism from Artifact 02 (Tool Calling), but now standardized:

1. **During tool discovery**, the Host collects all tool schemas from all connected MCP servers
2. **When the user sends a prompt**, the Host includes all tool schemas in the LLM request
3. **The LLM reads the tool names, descriptions, and parameter schemas** and decides which tool fits the user's request
4. **The LLM outputs a structured tool call** — it NEVER runs the tool itself
5. **The Host routes the call** to the correct MCP Client → Server → actual tool

### The Decision Pipeline

```
1. User sends prompt
2. Host injects all discovered tool schemas into LLM context
3. LLM reads tool names + descriptions + parameter schemas
4. LLM decides: "This task needs tool X with arguments Y"
5. LLM outputs tool_call request (structured JSON)
6. Host routes tool_call to correct MCP Client
7. Client sends tools/call to Server via JSON-RPC
8. Server executes actual tool code
9. Server returns result to Client
10. Client returns result to Host
11. Host feeds result back to LLM as a tool_result message
12. LLM formulates final response using the result
```

> [!TIP]
> **The quality of your tool description determines whether the LLM will use it correctly.** A vague description like "scan stuff" will confuse the LLM. A precise description like "Run a port scan on a target host to discover open TCP ports and their services" gives the LLM clear understanding of when to use it.

---

## Connecting Your Server to a Host

### For Claude Desktop / Claude Code

Create or edit the config file:

```json
{
    "mcpServers": {
        "network-scanner": {
            "command": "python",
            "args": ["/absolute/path/to/nmap_server.py"]
        },
        "browser": {
            "command": "python",
            "args": ["/absolute/path/to/playwright_server.py"]
        },
        "burp": {
            "command": "python",
            "args": ["/absolute/path/to/burp_server.py"]
        }
    }
}
```

When the Host launches, it:
1. Spawns each server as a child process
2. Runs the initialization handshake
3. Discovers all available tools
4. Makes them available to the LLM

### For Your Own Agent

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server_params = StdioServerParameters(
    command="python",
    args=["nmap_server.py"]
)

async with stdio_client(server_params) as (read, write):
    async with ClientSession(read, write) as session:
        # Phase 1: Initialize
        await session.initialize()
        
        # Phase 2: Discover tools
        tools = await session.list_tools()
        
        # Phase 3: Call a tool
        result = await session.call_tool(
            "quick_scan", 
            arguments={"target": "192.168.1.1"}
        )
```

---

## Advanced: Sampling (Server Asks the LLM)

A unique MCP feature: the **Server** can ask the **Host's LLM** for help:

```mermaid
sequenceDiagram
    participant S as MCP Server
    participant C as MCP Client
    participant H as Host
    participant LLM as LLM
    
    Note over S: Server needs LLM help to classify results
    S->>C: sampling/createMessage
    C->>H: Forward sampling request
    H->>LLM: Complete this message
    LLM-->>H: Response
    H-->>C: Completion result
    C-->>S: Content with classification
```

This lets servers stay **model-agnostic** — they don't need their own LLM SDK. They just ask the Host's LLM.

---

## Security Considerations

| Concern | Solution |
|---|---|
| **Arbitrary command execution** | Permission system in the Host (user must approve tool calls) |
| **Path traversal** | Workspace scoping (like claw-code's `WorkspacePathScope`) |
| **Remote server auth** | OAuth 2.0 / bearer tokens for HTTP transport |
| **Data exfiltration** | Tool results go through the Host — the Host can inspect/filter |
| **Malicious servers** | Host should only connect to trusted/verified servers |

> [!CAUTION]
> **MCP servers can execute arbitrary code.** The Nmap server literally runs port scans. The Playwright server controls a browser. Always review MCP server code before connecting it to your Host, and always use permission gates in production.

---

## The Mental Model

```
┌─────────────────────────────────────────────────┐
│ YOUR TOOL (Nmap, Playwright, Burp, etc.)        │
│ ↑ Already exists. You don't change it.          │
├─────────────────────────────────────────────────┤
│ MCP SERVER (Your wrapper code)                  │
│ ↑ @mcp.tool() decorators wrap your tool.        │
│ ↑ Speaks JSON-RPC 2.0 over STDIO or HTTP.       │
├─────────────────────────────────────────────────┤
│ MCP CLIENT (Built into the Host)                │
│ ↑ Manages connection to ONE server.             │
│ ↑ Handles initialization, discovery, execution. │
├─────────────────────────────────────────────────┤
│ HOST (Claude Desktop, your agent, etc.)         │
│ ↑ Registers tool schemas with the LLM.          │
│ ↑ Routes LLM tool calls to the right Client.    │
├─────────────────────────────────────────────────┤
│ LLM                                             │
│ ↑ Sees tool descriptions + schemas.             │
│ ↑ Decides WHEN and HOW to use each tool.        │
│ ↑ Outputs structured tool call requests.        │
└─────────────────────────────────────────────────┘
```

> [!NOTE]
> **The LLM never touches your tool directly.** It only sees names, descriptions, and parameter schemas. It outputs a structured request. Your code (the MCP server) is what actually runs the tool. This is the same principle as tool calling from Artifact 02, but now standardized and universal via the MCP protocol.
