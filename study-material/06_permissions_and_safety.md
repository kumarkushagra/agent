# 🛡️ Deep Dive: Permissions, Path Scoping, and Safety Systems

> **An agent without permissions is a loaded gun.** This artifact covers how claw-code prevents agents from executing destructive operations, escaping workspace boundaries, or accessing forbidden tools.

---

## Why Permissions Matter

An autonomous coding agent can:
- Execute arbitrary shell commands (`rm -rf /`)
- Read sensitive files (`~/.ssh/id_rsa`)
- Write to system directories (`/etc/passwd`)
- Escape the workspace via symlinks or `..` paths
- Run indefinitely, consuming unlimited resources

The permission system is the **guard rail** between autonomous operation and chaos.

---

## The Permission Architecture

```mermaid
flowchart TB
    TOOL_CALL["Tool Call Request"] --> PERM_CHECK{"ToolPermissionContext"}
    
    PERM_CHECK --> NAME_CHECK{"Tool name blocked?"}
    NAME_CHECK -->|"In deny_names"| DENY1["❌ DENIED\n'Permission denied for tool'"]
    NAME_CHECK -->|"Matches deny_prefix"| DENY2["❌ DENIED\n'Permission denied for tool'"]
    NAME_CHECK -->|"Not blocked"| SCOPE_CHECK{"Needs path validation?"}
    
    SCOPE_CHECK -->|"Tool has bash/shell/file"| PATH_CHECK{"WorkspacePathScope"}
    SCOPE_CHECK -->|"Other tool"| ALLOW["✅ ALLOWED"]
    
    PATH_CHECK --> EXTRACT["Extract path candidates\nfrom payload"]
    EXTRACT --> RESOLVE["Resolve each path\n(expanduser, expandvars, resolve)"]
    RESOLVE --> GLOB["Expand globs"]
    GLOB --> BOUNDARY{"Inside workspace\nroot(s)?"}
    
    BOUNDARY -->|"Yes"| ALLOW
    BOUNDARY -->|"No"| DENY3["❌ DENIED\n'Path outside workspace scope'"]
    
    style DENY1 fill:#e94560,stroke:#fff,color:#fff
    style DENY2 fill:#e94560,stroke:#fff,color:#fff
    style DENY3 fill:#e94560,stroke:#fff,color:#fff
    style ALLOW fill:#0f9b58,stroke:#fff,color:#fff
```

---

## 1. ToolPermissionContext

[permissions.py](file:///home/vector/project/agent/claw-code/src/permissions.py#L10-L50):

```python
@dataclass(frozen=True)
class ToolPermissionContext:
    deny_names: frozenset[str] = frozenset()      # Exact tool names to block
    deny_prefixes: tuple[str, ...] = ()            # Name prefixes to block
    workspace_scope: WorkspacePathScope | None = None  # Path boundary enforcement
    cwd: Path | None = None                        # Current working directory
```

### Creating a Permission Context

```python
# Block specific tools and prefixes
context = ToolPermissionContext.from_iterables(
    deny_names=['BashTool', 'ShellTool'],
    deny_prefixes=['mcp_', 'plugin_'],
    workspace_root='/home/user/project',
    cwd='/home/user/project/src',
)
```

### Name-Based Blocking

```python
def blocks(self, tool_name: str) -> bool:
    lowered = tool_name.lower()
    return (
        lowered in self.deny_names or 
        any(lowered.startswith(prefix) for prefix in self.deny_prefixes)
    )
```

**Examples:**
- `blocks('BashTool')` → `True` (in deny_names)
- `blocks('mcp_filesystem')` → `True` (matches prefix `mcp_`)
- `blocks('FileReadTool')` → `False` (not blocked)

### Scope-Checked Tools

Not all tools need path validation. Only filesystem and shell tools:

```python
def _scope_checked_tool(tool_name: str) -> bool:
    lowered = tool_name.lower()
    return any(marker in lowered for marker in 
        ('bash', 'shell', 'powershell', 'fileread', 'filewrite', 'fileedit'))
```

---

## 2. WorkspacePathScope

[path_scope.py](file:///home/vector/project/agent/claw-code/src/path_scope.py#L25-L107) — The sophisticated path boundary enforcement system.

### Core Principle

> Every file path the agent touches MUST resolve to a location INSIDE the configured workspace root(s). Paths that escape via `..`, symlinks, globs, or absolute paths are **denied**.

### Creating a Scope

```python
scope = WorkspacePathScope.from_root('/home/user/project')
# or multiple roots:
scope = WorkspacePathScope.from_roots(['/home/user/project', '/home/user/shared'])
```

### Validating a Path

```python
def validate_path(self, candidate, cwd=None) -> PathScopeDecision:
    # 1. Expand environment variables and user home
    raw = os.path.expandvars(os.path.expanduser(str(candidate)))
    
    # 2. Handle Windows absolute paths
    if _is_windows_absolute(raw):
        return self._validate_windows_path(raw)
    
    # 3. Resolve relative paths against cwd
    path = Path(raw)
    if not path.is_absolute():
        path = base / path
    
    # 4. Expand globs (*.py, **/*.js)
    expanded = self._expand_glob(path)
    
    # 5. Check each expanded path
    for expanded_path in expanded:
        resolved = expanded_path.resolve(strict=False)  # ← Follows symlinks!
        if not any(_is_relative_to(resolved, root) for root in self.roots):
            return PathScopeDecision(
                False, 'path resolves outside workspace scope',
                str(candidate), str(resolved)
            )
    
    return PathScopeDecision(True, 'path is inside workspace scope')
```

### Glob Handling

```python
def _expand_glob(self, path):
    path_text = str(path)
    if any(char in path_text for char in '*?['):
        matches = tuple(Path(match) for match in glob.glob(path_text, recursive=True))
        if matches:
            return matches
        # For unmatched globs, validate the stable non-glob parent
        stable_parts = []
        for part in path.parts:
            if any(char in part for char in '*?['):
                break
            stable_parts.append(part)
        if stable_parts:
            return (Path(*stable_parts),)
    return (path,)
```

**Example:**
- `src/*.py` → expands to `src/main.py`, `src/utils.py` → each checked individually
- `../../etc/passwd` → resolves outside workspace → **DENIED**
- `~/../../etc/shadow` → expands `~`, resolves → **DENIED**

### Validating Shell Payloads

For shell tools, the entire command string is analyzed:

```python
def validate_payload(self, payload, cwd=None):
    # 1. Validate CWD itself
    cwd_decision = self.validate_path(cwd_path)
    if not cwd_decision.allowed:
        return PathScopeDecision(False, f'cwd outside workspace scope')
    
    # 2. Extract all path-like candidates from the payload
    for candidate in extract_path_candidates(payload):
        decision = self.validate_path(candidate, cwd_path)
        if not decision.allowed:
            return decision  # ← First violation stops the check
    
    return PathScopeDecision(True, 'all path candidates are inside workspace scope')
```

---

## 3. Path Candidate Extraction

[extract_path_candidates()](file:///home/vector/project/agent/claw-code/src/path_scope.py#L109-L126) parses shell commands to find file paths:

```python
def extract_path_candidates(payload: str) -> tuple[str, ...]:
    # Try shell-aware splitting first
    try:
        tokens = shlex.split(payload, posix=True)
    except ValueError:
        tokens = payload.split()
    
    raw_tokens = payload.split()
    candidates = []
    
    for token in (*tokens, *raw_tokens):
        # Skip flags and env assignments
        if not token or token.startswith('-') or re.match(r'^[A-Za-z_]=', token):
            continue
        
        expanded = os.path.expandvars(os.path.expanduser(token))
        if _looks_like_path(token) or _looks_like_path(expanded):
            candidates.append(expanded)
    
    return tuple(candidates)
```

### What Looks Like a Path?

```python
def _looks_like_path(token):
    return (
        token in {'.', '..'}
        or token.startswith(('./', '../', '/', '~/', '~/'))
        or '..' in token.split('/')
        or '/' in token
        or '\\' in token
        or any(char in token for char in '*?[')
        or _is_windows_absolute(token)
    )
```

**Examples:**
```
"cat /etc/passwd"           → candidate: /etc/passwd
"ls -la ./src"              → candidate: ./src
"rm -rf ../../../"          → candidate: ../../../
"grep pattern file.txt"     → NOT a path (no path markers)
"VAR=value ./script.sh"     → candidate: ./script.sh (VAR=value skipped)
"cat src/*.py"              → candidate: src/*.py (glob detected)
```

---

## 4. Permission Denials in the Agent Loop

When a tool is denied, it doesn't crash — it returns an error message that becomes part of the conversation:

```python
def execute_tool(name, payload, permission_context=None):
    module = get_tool(name)
    
    # Check 1: Tool name blocked?
    if permission_context and permission_context.blocks(module.name):
        return ToolExecution(
            handled=False,
            message=f"Permission denied for mirrored tool '{module.name}'."
        )
    
    # Check 2: Payload scope valid?
    if permission_context:
        scope_decision = permission_context.validate_payload_scope(module.name, payload)
        if not scope_decision.allowed:
            return ToolExecution(
                handled=False,
                message=f"Permission denied: {scope_decision.reason} "
                        f"(candidate={scope_decision.candidate!r})"
            )
    
    # All checks passed
    return ToolExecution(handled=True, message=f"Tool '{module.name}' handled payload.")
```

In the runtime, permission denials are tracked and reported:

```python
def _infer_permission_denials(self, matches):
    denials = []
    for match in matches:
        if match.kind == 'tool' and 'bash' in match.name.lower():
            denials.append(PermissionDenial(
                tool_name=match.name,
                reason='destructive shell execution remains gated'
            ))
    return denials
```

---

## 5. The PathScopeDecision Model

Every path validation returns a detailed decision:

```python
@dataclass(frozen=True)
class PathScopeDecision:
    allowed: bool               # True/False
    reason: str                 # Human-readable explanation
    candidate: str | None = None  # The original path string
    resolved: str | None = None   # The resolved absolute path
```

**Example decisions:**
```
PathScopeDecision(True, 'path is inside workspace scope', './src/main.py', '/home/user/project/src/main.py')
PathScopeDecision(False, 'path resolves outside workspace scope', '../../etc/passwd', '/etc/passwd')
PathScopeDecision(False, 'cwd outside workspace scope: /tmp', '/tmp', '/tmp')
```

---

## Security Design Principles

| Principle | Implementation |
|---|---|
| **Default deny** | Bash-like tools auto-generate denials |
| **Explicit allow** | Only configured workspace roots are allowed |
| **Symlink-safe** | `Path.resolve()` follows symlinks before checking boundaries |
| **Glob-aware** | Globs are expanded; each result is checked individually |
| **Cross-platform** | Windows drive letters and UNC paths handled |
| **Defense in depth** | Name check → Prefix check → Scope check → Path check |

> [!CAUTION]
> **The Python port's permission system is structural only** — it demonstrates the architecture but doesn't block real execution (since the port doesn't execute real tools). In the Rust implementation, these checks are enforced BEFORE actual tool execution.
