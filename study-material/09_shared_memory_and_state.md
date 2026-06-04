# 🧠 Deep Dive: How Agents Share Memory Without Overflowing Context

> **The Paradox**: An agent managing 10 sub-agents needs ALL of their context to make good decisions. But if you stuff everything into one prompt, you overflow the context window and the LLM becomes unfocused and hallucinatory. How do production agents solve this?

---

## The Core Problem

LLMs are **stateless**. Every API call is a fresh start. What we call "memory" is actually an engineering trick — we **reconstruct** context by sending previous messages alongside new ones.

```mermaid
graph TB
    subgraph PROBLEM["The Context Window Problem"]
        CW["Context Window: 128K-200K tokens"]
        
        A1["Agent 1: Read 50 files\n~40K tokens"]
        A2["Agent 2: Ran 30 commands\n~25K tokens"]
        A3["Agent 3: Wrote 15 functions\n~35K tokens"]
        A4["Agent 4: Browsed 10 pages\n~50K tokens"]
        
        TOTAL["Total: ~150K tokens\n😵 Window exhausted!"]
        
        A1 --> TOTAL
        A2 --> TOTAL
        A3 --> TOTAL
        A4 --> TOTAL
    end
    
    style PROBLEM fill:#1a1a2e,stroke:#e94560,color:#fff
    style TOTAL fill:#e94560,stroke:#fff,color:#fff
```

If you naively concatenate all agent histories, you:
- **Overflow** the context window
- **Dilute** important information with noise
- **Degrade** LLM reasoning quality ("context rot")
- **Waste** tokens (= money) on irrelevant history

The solution isn't a single trick — it's **four complementary strategies**.

---

## The Four Pillars of Agent Memory

```mermaid
flowchart TB
    subgraph P1["Pillar 1: Context Isolation"]
        ISO["Each sub-agent gets\na FRESH context window"]
    end
    
    subgraph P2["Pillar 2: External Memory"]
        EXT["Persistent files store\nknowledge across sessions"]
    end
    
    subgraph P3["Pillar 3: Compaction"]
        COMP["Summarize old context\nkeep only high-signal info"]
    end
    
    subgraph P4["Pillar 4: Distilled Handoffs"]
        HAND["Sub-agents return SUMMARIES\nnot raw transcripts"]
    end
    
    P1 --> RESULT["Agent maintains full context\nwithout overflow"]
    P2 --> RESULT
    P3 --> RESULT
    P4 --> RESULT
    
    style P1 fill:#0f3460,stroke:#4285f4,color:#fff
    style P2 fill:#533483,stroke:#e94560,color:#fff
    style P3 fill:#16213e,stroke:#0f9b58,color:#fff
    style P4 fill:#2d1b69,stroke:#f4b400,color:#fff
    style RESULT fill:#0f9b58,stroke:#fff,color:#fff
```

---

## Pillar 1: Context Isolation (Sub-Agent Pattern)

### The Problem with a Single "God Agent"

```
❌ Single Agent Approach:
    User prompt (1K tokens)
    + Read file A (5K tokens)
    + Read file B (5K tokens)  
    + Run command 1 output (3K tokens)
    + Run command 2 output (8K tokens)
    + Read file C (5K tokens)
    + Read file D (5K tokens)
    + ... 45 more operations ...
    = 150K tokens → context overflow → performance collapse
```

### The Sub-Agent Solution

Instead of one agent holding everything, you **delegate** to specialized sub-agents:

```mermaid
flowchart TB
    ORCHESTRATOR["🎯 Orchestrator Agent\nContext: 20K tokens\n(Only high-level plan + summaries)"]
    
    RESEARCHER["🔍 Researcher Sub-Agent\nFresh context: 50K tokens\nReads files, searches code"]
    
    CODER["💻 Coder Sub-Agent\nFresh context: 50K tokens\nWrites code, runs tests"]
    
    TESTER["🧪 Tester Sub-Agent\nFresh context: 30K tokens\nRuns tests, validates"]
    
    ORCHESTRATOR -->|"Task: Find all auth\nrelated files"| RESEARCHER
    RESEARCHER -->|"Summary: Found 5 auth files\nin src/auth/, using JWT"| ORCHESTRATOR
    
    ORCHESTRATOR -->|"Task: Add OAuth support\nto src/auth/login.py"| CODER
    CODER -->|"Summary: Added OAuth2 flow\nin 3 files, 47 lines changed"| ORCHESTRATOR
    
    ORCHESTRATOR -->|"Task: Verify auth tests\nstill pass"| TESTER
    TESTER -->|"Summary: 23/23 tests pass\n2 new tests added"| ORCHESTRATOR
    
    style ORCHESTRATOR fill:#e94560,stroke:#fff,color:#fff
    style RESEARCHER fill:#0f3460,stroke:#4285f4,color:#fff
    style CODER fill:#16213e,stroke:#0f9b58,color:#fff
    style TESTER fill:#533483,stroke:#f4b400,color:#fff
```

**Key insight**: Each sub-agent starts with a **fresh, isolated context window**. It doesn't carry the noise from other agents' work. The orchestrator only sees **summaries**, not raw transcripts.

### How This Works in Practice

```python
# Pseudocode for the sub-agent pattern

class Orchestrator:
    def handle_task(self, user_request):
        # Orchestrator's context: small, focused
        plan = self.llm.plan(user_request)
        
        results = {}
        for step in plan.steps:
            # Each sub-agent gets a FRESH context window
            sub_agent = SubAgent(
                system_prompt=step.specialized_prompt,
                tools=step.required_tools,
                max_context=50_000  # Independent budget
            )
            
            # Sub-agent does its work in isolation
            raw_result = sub_agent.execute(step.task)
            
            # Only the SUMMARY comes back to orchestrator
            results[step.name] = raw_result.summary  # NOT raw_result.full_transcript
        
        # Orchestrator never sees the 50K tokens each sub-agent processed
        # It only sees ~500 token summaries from each
        return self.llm.synthesize(results)
```

### How Claude Code Does This

Claude Code uses a `browser_subagent` and similar delegation tools:

```
1. Main agent receives: "Test the login flow in the browser"
2. Main agent delegates to browser_subagent with:
   - Task: "Navigate to /login, fill username/password, submit, verify redirect"
   - The subagent gets its OWN context window
   - It interacts with the browser, takes screenshots, etc.
3. Subagent returns: "Login flow works. Successfully redirected to /dashboard after auth."
4. Main agent never saw the 20+ browser interactions — only the summary
```

---

## Pillar 2: External Memory (Persistent Storage)

Sub-agents solve the within-session problem. But what about **across sessions**? When you start a new conversation, ALL context is lost. External memory bridges this gap.

### The Three Memory Tiers

```mermaid
graph TB
    subgraph TIER1["Tier 1: User-Managed Memory"]
        CLAUDE_MD["CLAUDE.md / GEMINI.md\n• Project rules\n• Architecture decisions\n• Code style preferences\n• Build commands"]
    end
    
    subgraph TIER2["Tier 2: Agent-Managed Memory"]
        KI["Knowledge Items / Auto-Memory\n• Learned patterns\n• Discovered bugs\n• API usage examples\n• Debugging insights"]
    end
    
    subgraph TIER3["Tier 3: Raw History"]
        LOGS["Conversation Logs\n• Full transcripts\n• Tool call history\n• Artifact trail"]
    end
    
    TIER1 -->|"Always loaded\nat session start"| SESSION["Active Session Context"]
    TIER2 -->|"Selectively loaded\nwhen relevant"| SESSION
    TIER3 -->|"Searched on demand\nwhen specifically needed"| SESSION
    
    style TIER1 fill:#0f9b58,stroke:#fff,color:#fff
    style TIER2 fill:#4285f4,stroke:#fff,color:#fff
    style TIER3 fill:#f4b400,stroke:#000,color:#000
```

### How Claude Code Does It

**CLAUDE.md files** act as persistent project memory:

```markdown
# CLAUDE.md (lives in project root)

## Architecture
- This is a FastAPI backend with React frontend
- Database: PostgreSQL with SQLAlchemy ORM
- Auth: JWT tokens with refresh rotation

## Build & Test
- Backend: `cd api && pytest -v`
- Frontend: `cd web && npm test`
- Docker: `docker compose up`

## Code Style
- Use type hints everywhere
- Prefer dataclasses over dicts
- Write docstrings for public functions

## Known Issues
- The rate limiter has a race condition under high concurrency (see #142)
```

**This file is loaded at the START of every session.** The agent always has baseline project knowledge, even in a fresh conversation.

**Auto-Memory** (agent-managed): Claude Code also writes to a `memory/` directory automatically when it discovers important patterns:

```markdown
# memory/database_patterns.md
- Always use `db.session.begin()` for transactions
- The `users` table has a unique constraint on email
- Migrations: `alembic upgrade head`
```

### How Antigravity (This Agent) Does It

Antigravity uses a **three-layer persistent context system**:

#### Layer 1: Knowledge Items (KIs)
Curated, distilled knowledge stored in `~/.gemini/antigravity/knowledge/`:

```
knowledge/
├── metadata.json          # Summary, timestamps, references
└── artifacts/             # Related documentation and details
```

KIs are **checked FIRST** at the start of every conversation. They represent the agent's "semantic memory" — abstracted facts about your project, not raw chat logs.

**How it works internally:**
```
1. At conversation start, KI summaries are injected into the system prompt
2. Agent checks: "Do any KI titles match my current task?"
3. If yes → read the KI artifact BEFORE doing independent research
4. If no → proceed without forcing a match
```

#### Layer 2: Conversation Logs
Raw transcripts stored in `~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/`:

```
brain/
├── 37f480ce-.../          # Conversation about agent architectures
│   ├── .system_generated/
│   │   └── logs/
│   │       └── overview.txt    # Full conversation transcript
│   └── artifacts/
│       ├── 00_high_level_overview.md
│       └── ...
├── 0fcee5e8-.../          # Current conversation
│   └── ...
```

Conversation logs are NOT loaded automatically. They're **searched on demand** when the user references a specific past conversation or topic.

#### Layer 3: Artifacts
Structured deliverables (like these study material files) that persist across sessions:

```python
# Artifacts serve as checkpoints — structured knowledge that can be
# referenced without replaying an entire conversation
artifacts/
├── 08_mcp_servers.md           # This file!
├── 09_shared_memory_and_state.md
└── 10_task_decomposition.md
```

### How claw-code Does It

From Artifact 05, claw-code uses `SessionStore` for persistence:

```python
# Session saved to .port_sessions/
@dataclass(frozen=True)
class StoredSession:
    session_id: str             # UUID hex
    messages: tuple[str, ...]   # All conversation messages
    input_tokens: int           # Total input tokens used
    output_tokens: int          # Total output tokens used

# Resume a session:
engine = QueryEnginePort.from_saved_session(session_id)
# All messages, token counts, and transcript are restored
```

---

## Pillar 3: Context Compaction (Automatic Summarization)

Even with isolation and external memory, long sessions within a single agent will eventually approach the context limit. **Compaction** solves this.

### How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant C as Compactor
    
    Note over A: Context: 45% full
    U->>A: "Add error handling to the API"
    A->>A: Read 5 files, write 3 files
    Note over A: Context: 72% full
    
    U->>A: "Now add logging"
    A->>A: Read 3 more files, write 2 files
    Note over A: Context: 91% full ⚠️
    
    Note over A,C: AUTO-COMPACTION TRIGGERED
    A->>C: Send full conversation history
    C->>C: Summarize: "Added error handling to\n5 endpoints. Modified auth.py,\nrouter.py, handlers.py"
    C-->>A: Compressed context
    
    Note over A: Context: 25% full ✅
    Note over A: Key info preserved:\n• Current task state\n• Files modified\n• CLAUDE.md rules\n• Recent decisions
    
    U->>A: "Add rate limiting too"
    A->>A: Continue with full context awareness
```

### What Gets Preserved vs Dropped

| Preserved (High Signal) | Dropped (Low Signal) |
|---|---|
| Current task and objectives | Old file read outputs |
| Files modified and why | Intermediate command outputs |
| System prompt / CLAUDE.md | Abandoned approaches |
| Recent decisions and rationale | Verbose tool outputs |
| Error states and workarounds | Repetitive search results |
| User preferences discovered | Debug logs from resolved issues |

### How Claude Code Compacts

Claude Code uses "reconstruction-grade" compaction:

```
1. TRIGGER: Context reaches ~95% of window (e.g., ~190K of 200K tokens)

2. SUMMARIZE: The system creates a "working state" summary:
   - What's the current task?
   - What files have been modified?
   - What's the current plan?
   - What decisions were made and why?
   - What errors occurred and how were they resolved?

3. PRESERVE: Critical items are re-injected after compaction:
   - System prompt
   - CLAUDE.md files (all levels: project, user, enterprise)
   - Auto-memory entries
   - Current task instructions

4. RESULT: Context drops to ~25%, but the agent "remembers" everything
   that matters for continuing the task
```

### How claw-code Compacts

From Artifact 03, claw-code uses a simpler but effective approach:

```python
def compact_messages_if_needed(self):
    if len(self.mutable_messages) > self.config.compact_after_turns:  # Default: 12
        # Drop old messages, keep recent ones
        self.mutable_messages[:] = self.mutable_messages[-12:]
```

This is "sliding window" compaction — crude but effective. Production systems like Claude Code use LLM-based summarization for smarter compression.

### How Antigravity Compacts

Antigravity has a unique approach because it operates across **multiple conversations**:

```
Within a session:
  - No explicit compaction needed — each tool call is independent
  - The system prompt contains KI summaries (always fresh)
  
Across sessions:
  - Conversation summaries (title + objective) are generated automatically
  - Only the 10 most recent conversation summaries are loaded
  - Full logs are available but searched on-demand, not pre-loaded
  
The key insight: Antigravity treats each conversation as a "working 
session" and the Knowledge Item system as "long-term memory"
```

---

## Pillar 4: Distilled Handoffs (How Sub-Agents Report Back)

When a sub-agent finishes a task, it does NOT return its full transcript. That would defeat the purpose of isolation. Instead, it returns a **distilled summary**.

### The Handoff Protocol

```mermaid
flowchart LR
    subgraph SUB["Sub-Agent's Full Transcript"]
        S1["Read file1.py (200 lines)"]
        S2["Read file2.py (150 lines)"]
        S3["Tried approach A - failed"]
        S4["Tried approach B - partially worked"]
        S5["Modified approach B"]
        S6["Read file3.py (100 lines)"]
        S7["Wrote solution to file4.py"]
        S8["Ran tests - 3 failed"]
        S9["Fixed test failures"]
        S10["Ran tests - all pass"]
    end
    
    subgraph SUMMARY["What Orchestrator Receives"]
        R1["Modified file4.py to add OAuth support.\n3 new functions added.\nAll 23 tests pass."]
    end
    
    SUB -->|"Distillation:\n~5K tokens → ~100 tokens"| SUMMARY
    
    style SUB fill:#1a1a2e,stroke:#e94560,color:#fff
    style SUMMARY fill:#0f9b58,stroke:#fff,color:#fff
```

### What Makes a Good Handoff

```python
# Bad handoff (returns too much):
return {
    "status": "done",
    "transcript": full_conversation_history,  # 5000+ tokens
    "files_read": [entire_file_contents],      # Another 10000 tokens
}

# Good handoff (returns just enough):
return {
    "status": "success",
    "summary": "Added OAuth2 login flow to src/auth/oauth.py",
    "changes": ["src/auth/oauth.py (new)", "src/auth/login.py (modified)"],
    "tests": "23/23 pass (2 new tests added)",
    "key_decisions": "Used PKCE flow instead of implicit for security"
}
```

---

## Putting It All Together: The Complete Memory Architecture

```mermaid
flowchart TB
    subgraph SESSION["Active Session"]
        USER["User Prompt"]
        
        subgraph ORCHESTRATOR["Orchestrator Agent"]
            SYS["System Prompt\n+ CLAUDE.md\n+ KI Summaries"]
            PLAN["Current Plan"]
            SUMMARIES["Sub-agent Summaries"]
            COMPACT["Compacted History"]
        end
        
        subgraph SUBS["Sub-Agents (Isolated)"]
            SA1["Research Agent\n(Own context window)"]
            SA2["Coding Agent\n(Own context window)"]
            SA3["Testing Agent\n(Own context window)"]
        end
    end
    
    subgraph PERSIST["Persistent Storage (Filesystem)"]
        MEM_FILES["Memory Files\n(CLAUDE.md, GEMINI.md)"]
        KI["Knowledge Items"]
        CONV_LOGS["Conversation Logs"]
        ARTIFACTS["Artifacts"]
        SESS_STORE["Session Store\n(.port_sessions/)"]
    end
    
    USER --> ORCHESTRATOR
    SYS -.->|"Loaded at\nsession start"| MEM_FILES
    SYS -.->|"Checked first"| KI
    
    ORCHESTRATOR -->|"Delegate task"| SA1
    ORCHESTRATOR -->|"Delegate task"| SA2
    ORCHESTRATOR -->|"Delegate task"| SA3
    
    SA1 -->|"Distilled summary"| SUMMARIES
    SA2 -->|"Distilled summary"| SUMMARIES
    SA3 -->|"Distilled summary"| SUMMARIES
    
    ORCHESTRATOR -.->|"Save for future"| CONV_LOGS
    ORCHESTRATOR -.->|"Create checkpoints"| ARTIFACTS
    ORCHESTRATOR -.->|"Update learned patterns"| KI
    
    style SESSION fill:#1a1a2e,stroke:#e94560,color:#fff
    style PERSIST fill:#0f3460,stroke:#4285f4,color:#fff
    style SUBS fill:#16213e,stroke:#0f9b58,color:#fff
```

---

## Comparison: How Three Systems Handle Memory

| Feature | Claude Code | Antigravity | claw-code |
|---|---|---|---|
| **Context isolation** | Sub-agents with fresh windows | Sub-agents (browser_subagent) | Turn loop with budget |
| **User-managed memory** | `CLAUDE.md` files (project/user/enterprise) | User rules in settings | N/A (Python port) |
| **Agent-managed memory** | Auto-memory in `memory/` dir | Knowledge Items (KIs) | `TranscriptStore` |
| **Session persistence** | Session files + auto-memory | Conversation logs + artifacts | `SessionStore` (JSON in `.port_sessions/`) |
| **Compaction trigger** | ~95% context window used | Per-conversation (10 recent summaries) | After 12 turns (sliding window) |
| **Compaction method** | LLM-based summarization | Conversation summaries + selective KI loading | Drop old messages |
| **Cross-session continuity** | CLAUDE.md + auto-memory | KIs + conversation log search | `from_saved_session()` |
| **Handoff format** | Distilled summaries | Tool result summaries | `TurnResult` with `stop_reason` |

---

## Key Takeaways

1. **Context is NOT memory.** Context is the LLM's working RAM. Memory is the external storage system. Don't confuse them.

2. **Isolation is the first defense.** Sub-agents with fresh context windows prevent context rot. Each specialist agent stays focused.

3. **Summarization is compression, not deletion.** When you compact, you don't throw away information — you compress it into high-signal summaries.

4. **The filesystem IS the memory layer.** CLAUDE.md, Knowledge Items, session stores — they're all just files. The "magic" is the protocol for reading/writing them at the right time.

5. **Handoffs should be distilled.** When a sub-agent returns to the orchestrator, it returns a summary, not a transcript. This is how you coordinate 10 agents without overflowing the orchestrator's context.

> [!TIP]
> **The best memory architecture is invisible.** The user shouldn't have to think about context windows, compaction, or session persistence. They should just feel like the agent "remembers" everything important — and that's exactly what these four pillars achieve together.
