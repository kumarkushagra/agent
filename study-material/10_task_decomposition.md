# 🧩 Deep Dive: Task Decomposition — Breaking Big Tasks Into Executable Units

> **The Question**: You tell an agent "Build and deploy a website on GCP." That's 50+ steps across infrastructure, code, testing, and deployment. How does the agent break this down, execute each piece, verify it works, and recover when things fail?

---

## Why Decomposition Matters

LLMs perform dramatically better on **small, focused tasks** than on large, vague ones. This isn't a limitation — it's a fundamental property of how attention mechanisms work.

```mermaid
graph LR
    subgraph BAD["❌ Monolithic Prompt"]
        MONO["'Build and deploy a full-stack\nwebsite with auth, database,\nCI/CD, and monitoring on GCP'"]
        FAIL["Result: Hallucinations,\nskipped steps, broken code"]
    end
    
    subgraph GOOD["✅ Decomposed Tasks"]
        T1["Task 1: Scaffold Next.js app"]
        T2["Task 2: Add auth with NextAuth"]
        T3["Task 3: Set up PostgreSQL"]
        T4["Task 4: Write Dockerfile"]
        T5["Task 5: Deploy to Cloud Run"]
        T6["Task 6: Run smoke tests"]
        SUCCESS["Result: Each step verified,\nfull pipeline works"]
        
        T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> SUCCESS
    end
    
    style BAD fill:#e94560,stroke:#fff,color:#fff
    style GOOD fill:#0f9b58,stroke:#fff,color:#fff
```

---

## The Three Decomposition Strategies

### Strategy 1: Static Planning (Plan-Then-Execute)

The agent generates a **complete plan upfront**, then executes step by step:

```mermaid
flowchart TB
    INPUT["User: 'Deploy a website on GCP'"]
    
    subgraph PLANNING["Phase 1: Planning"]
        PLANNER["Planner LLM"]
        PLAN["Structured Plan:\n1. Scaffold app\n2. Add database\n3. Write tests\n4. Containerize\n5. Deploy\n6. Verify"]
    end
    
    subgraph EXECUTION["Phase 2: Sequential Execution"]
        E1["Execute Step 1"] --> V1["✅ Verify"]
        V1 --> E2["Execute Step 2"] --> V2["✅ Verify"]
        V2 --> E3["Execute Step 3"] --> V3["✅ Verify"]
        V3 --> E4["Execute Step 4"] --> V4["✅ Verify"]
        V4 --> E5["Execute Step 5"] --> V5["✅ Verify"]
        V5 --> E6["Execute Step 6"] --> V6["✅ Verify"]
    end
    
    INPUT --> PLANNER --> PLAN --> E1
    
    style PLANNING fill:#0f3460,stroke:#4285f4,color:#fff
    style EXECUTION fill:#16213e,stroke:#0f9b58,color:#fff
```

**Pros**: Predictable, auditable, human can review the plan before execution.  
**Cons**: Can't adapt if step 3 reveals that step 5 needs to change.

### Strategy 2: Dynamic Planning (Observe-Think-Act Loop)

The agent doesn't plan everything upfront. It **observes the current state**, decides the next action, executes, and repeats:

```mermaid
flowchart TB
    START["User: 'Deploy a website on GCP'"]
    
    OBSERVE["👁️ OBSERVE\nWhat's the current state?\n- Is there a project directory?\n- What framework is used?\n- Is Docker installed?"]
    
    THINK["🧠 THINK\nWhat should I do next?\nGiven the state, the most\nlogical next step is..."]
    
    ACT["⚡ ACT\nExecute ONE action:\n- Create file\n- Run command\n- Install package"]
    
    CHECK{"Done?"}
    
    START --> OBSERVE
    OBSERVE --> THINK
    THINK --> ACT
    ACT --> CHECK
    CHECK -->|"No"| OBSERVE
    CHECK -->|"Yes"| DONE["✅ Complete"]
    
    style OBSERVE fill:#4285f4,stroke:#fff,color:#fff
    style THINK fill:#f4b400,stroke:#000,color:#000
    style ACT fill:#0f9b58,stroke:#fff,color:#fff
```

**Pros**: Highly adaptive, handles unexpected situations, self-correcting.  
**Cons**: Less predictable, harder to audit, can loop inefficiently.

### Strategy 3: Hybrid (Plan-Execute-Replan)

The production standard — **plan first, but replan when reality diverges**:

```mermaid
flowchart TB
    INPUT["User Request"]
    
    PLAN["📋 Generate Initial Plan"]
    
    EXEC["⚡ Execute Current Step"]
    
    VALIDATE{"🔍 Step succeeded?"}
    
    NEXT{"📊 More steps?"}
    
    REPLAN["🔄 REPLAN\nAdjust remaining steps\nbased on new information"]
    
    DONE["✅ All steps complete"]
    
    INPUT --> PLAN --> EXEC --> VALIDATE
    VALIDATE -->|"Yes"| NEXT
    VALIDATE -->|"No"| REPLAN
    REPLAN --> EXEC
    NEXT -->|"Yes"| EXEC
    NEXT -->|"No"| DONE
    
    style REPLAN fill:#e94560,stroke:#fff,color:#fff
    style DONE fill:#0f9b58,stroke:#fff,color:#fff
```

---

## The Planner-Executor-Validator Pattern

This is the **industry-standard architecture** used by production agents. It separates three concerns:

```mermaid
flowchart LR
    subgraph PLANNER["📋 Planner"]
        P["Breaks goal into\nstructured subtasks\nwith dependencies"]
    end
    
    subgraph EXECUTOR["⚡ Executor"]
        E["Runs each subtask\nusing tools:\nbash, file ops,\nAPI calls"]
    end
    
    subgraph VALIDATOR["🔍 Validator"]
        V["Checks output:\n- Tests pass?\n- Files exist?\n- No errors?\n- Meets spec?"]
    end
    
    PLANNER -->|"Task list"| EXECUTOR
    EXECUTOR -->|"Results"| VALIDATOR
    VALIDATOR -->|"❌ Failed"| PLANNER
    VALIDATOR -->|"✅ Passed"| NEXT["Next task or Done"]
    
    style PLANNER fill:#4285f4,stroke:#fff,color:#fff
    style EXECUTOR fill:#0f9b58,stroke:#fff,color:#fff
    style VALIDATOR fill:#f4b400,stroke:#000,color:#000
```

### The Planner

The Planner takes a high-level goal and outputs a **structured task list**:

```python
# What the Planner produces (conceptual)
plan = {
    "goal": "Build and deploy a website on GCP",
    "tasks": [
        {
            "id": "task_01",
            "name": "Scaffold Next.js application",
            "depends_on": [],
            "tools": ["bash"],
            "validation": "package.json exists AND npm run build succeeds",
            "estimated_complexity": "low"
        },
        {
            "id": "task_02", 
            "name": "Set up PostgreSQL schema",
            "depends_on": ["task_01"],
            "tools": ["bash", "file_write"],
            "validation": "migration runs without errors",
            "estimated_complexity": "medium"
        },
        {
            "id": "task_03",
            "name": "Implement API routes",
            "depends_on": ["task_02"],
            "tools": ["file_write", "file_read"],
            "validation": "npm test passes with >80% coverage",
            "estimated_complexity": "high"
        },
        {
            "id": "task_04",
            "name": "Write Dockerfile and docker-compose.yml",
            "depends_on": ["task_03"],
            "tools": ["file_write"],
            "validation": "docker build succeeds AND container starts",
            "estimated_complexity": "medium"
        },
        {
            "id": "task_05",
            "name": "Deploy to Google Cloud Run",
            "depends_on": ["task_04"],
            "tools": ["bash"],
            "validation": "gcloud run services describe returns ACTIVE",
            "estimated_complexity": "medium"
        },
        {
            "id": "task_06",
            "name": "Run end-to-end smoke tests",
            "depends_on": ["task_05"],
            "tools": ["bash", "web_fetch"],
            "validation": "HTTP 200 from production URL AND content matches",
            "estimated_complexity": "low"
        }
    ]
}
```

### The Executor

The Executor picks up each task and runs it using available tools:

```python
# Pseudocode for the Executor
class Executor:
    def execute_task(self, task, context):
        # Each task gets focused execution
        if task.name == "Scaffold Next.js application":
            self.run_bash("npx -y create-next-app@latest ./my-app --typescript --eslint --no-tailwind")
            self.run_bash("cd my-app && npm install")
            self.run_bash("cd my-app && npm run build")
        
        elif task.name == "Write Dockerfile":
            self.write_file("Dockerfile", dockerfile_content)
            self.run_bash("docker build -t my-app .")
            self.run_bash("docker run -d -p 3000:3000 my-app")
            self.run_bash("curl http://localhost:3000")  # Quick sanity check
```

### The Validator

The Validator checks whether the Executor's output meets the task's success criteria:

```python
# Pseudocode for the Validator
class Validator:
    def validate_task(self, task, execution_result):
        """Returns (passed: bool, reason: str)"""
        
        if task.id == "task_01":
            # Structural check: Does the scaffolded app exist?
            exists = self.file_exists("my-app/package.json")
            builds = self.run_bash("cd my-app && npm run build").exit_code == 0
            return (exists and builds, "App scaffolded and builds successfully")
        
        elif task.id == "task_03":
            # Test check: Do unit tests pass?
            result = self.run_bash("cd my-app && npm test -- --coverage")
            passed = result.exit_code == 0
            coverage = self.extract_coverage(result.output)
            return (passed and coverage > 80, f"Tests: {passed}, Coverage: {coverage}%")
        
        elif task.id == "task_05":
            # Deployment check: Is the service alive?
            result = self.run_bash("gcloud run services describe my-app --format='value(status.url)'")
            url = result.output.strip()
            response = self.web_fetch(url)
            return (response.status == 200, f"Service live at {url}")
```

---

## Verification: The Secret Weapon

The difference between a toy agent and a production agent is **verification at every step**.

### Types of Verification

| Type | How It Works | Example |
|---|---|---|
| **Structural** | Check if files/directories exist | `os.path.exists("Dockerfile")` |
| **Syntactic** | Check if code parses/compiles | `npm run build`, `python -m py_compile` |
| **Behavioral** | Run tests and check results | `pytest -v`, `npm test` |
| **Integration** | Check if components work together | `docker compose up && curl localhost:3000` |
| **Reachability** | Check if deployed service responds | `curl https://my-app.run.app` |
| **LLM-as-Judge** | Ask a model to evaluate quality | "Does this code follow our style guide?" |

### The Verification Loop

```mermaid
flowchart TB
    EXEC["Execute Task"]
    
    V1{"Structural\nCheck"}
    V2{"Syntactic\nCheck"}
    V3{"Behavioral\nCheck"}
    
    PASS["✅ Task Complete"]
    
    FIX["🔧 Fix Issues"]
    RETRY{"Retries < 3?"}
    ESCALATE["🚨 Escalate to\nPlanner for Replan"]
    
    EXEC --> V1
    V1 -->|"Pass"| V2
    V1 -->|"Fail"| FIX
    V2 -->|"Pass"| V3
    V2 -->|"Fail"| FIX
    V3 -->|"Pass"| PASS
    V3 -->|"Fail"| FIX
    
    FIX --> RETRY
    RETRY -->|"Yes"| EXEC
    RETRY -->|"No"| ESCALATE
    
    style PASS fill:#0f9b58,stroke:#fff,color:#fff
    style ESCALATE fill:#e94560,stroke:#fff,color:#fff
```

---

## Worked Example: "Build and Deploy a Website on GCP"

Here's exactly how a production agent decomposes and executes this:

### Phase 1: The Planner Generates the Task Graph

```
User: "Build and deploy a personal portfolio website on GCP"

Planner output:
┌─────────────────────────────────────────┐
│ Task 1: Scaffold Project                │
│   npx create-next-app                   │
│   Verify: package.json exists, builds   │
├─────────────────────────────────────────┤
│ Task 2: Create Portfolio Pages          │
│   Home, About, Projects, Contact        │
│   Verify: All routes render (npm run dev│
│   + curl each route)                    │
├─────────────────────────────────────────┤
│ Task 3: Add Styling                     │
│   CSS modules or styled-components      │
│   Verify: Visual regression test or     │
│   screenshot comparison                 │
├─────────────────────────────────────────┤
│ Task 4: Write Unit Tests                │
│   Test each component renders           │
│   Verify: npm test passes, >70% cov    │
├─────────────────────────────────────────┤
│ Task 5: Containerize                    │
│   Write Dockerfile + .dockerignore      │
│   Verify: docker build && docker run    │
│   && curl localhost:3000 returns 200    │
├─────────────────────────────────────────┤
│ Task 6: GCP Setup                       │
│   gcloud config, enable Cloud Run API   │
│   Verify: gcloud services list shows    │
│   run.googleapis.com ENABLED            │
├─────────────────────────────────────────┤
│ Task 7: Deploy                          │
│   gcloud run deploy                     │
│   Verify: Service URL returns 200       │
├─────────────────────────────────────────┤
│ Task 8: Smoke Test                      │
│   Hit all routes on production URL      │
│   Verify: All return 200, content OK    │
└─────────────────────────────────────────┘
```

### Phase 2: Execution with Verification

```
[Task 1/8] Scaffold Project
  $ npx -y create-next-app@latest ./portfolio --typescript --eslint
  ✅ Verify: package.json exists
  ✅ Verify: npm run build exits 0
  → PASS

[Task 2/8] Create Portfolio Pages
  → Write: app/page.tsx, app/about/page.tsx, app/projects/page.tsx
  $ npm run dev &
  $ curl localhost:3000 → 200 ✅
  $ curl localhost:3000/about → 200 ✅
  $ curl localhost:3000/projects → 200 ✅
  → PASS

[Task 3/8] Add Styling
  → Write: app/globals.css, component styles
  $ npm run build
  ✅ Verify: Build succeeds with no CSS errors
  → PASS

[Task 4/8] Write Unit Tests
  $ npm install --save-dev @testing-library/react jest
  → Write: __tests__/Home.test.tsx, __tests__/About.test.tsx
  $ npm test
  ✅ Verify: 8/8 tests pass
  ✅ Verify: Coverage 82% > 70% threshold
  → PASS

[Task 5/8] Containerize
  → Write: Dockerfile, .dockerignore
  $ docker build -t portfolio .
  ✅ Verify: Build succeeds
  $ docker run -d -p 3000:3000 portfolio
  $ curl localhost:3000 → 200 ✅
  → PASS

[Task 6/8] GCP Setup
  $ gcloud config set project my-project-id
  $ gcloud services enable run.googleapis.com
  ✅ Verify: API enabled
  → PASS

[Task 7/8] Deploy
  $ gcloud run deploy portfolio --source . --region us-central1 --allow-unauthenticated
  ✅ Verify: Service URL received
  $ curl https://portfolio-xxxxx.run.app → 200 ✅
  → PASS

[Task 8/8] Smoke Test
  $ curl https://portfolio-xxxxx.run.app → 200 ✅
  $ curl https://portfolio-xxxxx.run.app/about → 200 ✅
  $ curl https://portfolio-xxxxx.run.app/projects → 200 ✅
  → ALL PASS ✅
```

### Phase 3: Error Recovery (When Things Go Wrong)

```
[Task 5/8] Containerize — ATTEMPT 1
  $ docker build -t portfolio .
  ❌ Error: "sharp" requires linux-x64 platform binaries
  
  → Validator: FAIL. Build error detected.
  → Executor: Retry with fix
  
[Task 5/8] Containerize — ATTEMPT 2
  → Modify Dockerfile: Add --platform=linux/amd64
  → Add: RUN npm install --os=linux --cpu=x64 sharp
  $ docker build -t portfolio .
  ✅ Build succeeds
  $ docker run -d -p 3000:3000 portfolio
  $ curl localhost:3000 → 200 ✅
  → PASS (on retry 2/3)
```

---

## How Production Companies Do This

### Anthropic (Claude Code)

Claude Code uses the **hybrid approach** with these specifics:

- **Implicit planning**: Claude Code doesn't generate a visible "plan document." Instead, the LLM reasons about steps internally using chain-of-thought (the `thinking` blocks)
- **Tool-driven execution**: Each step uses tools (BashTool, FileReadTool, FileEditTool)
- **Verification**: After writing code, it runs tests. After deployment, it checks the URL
- **Sub-agent delegation**: Complex subtasks (like browser testing) are delegated to sub-agents with isolated context
- **Human checkpoints**: Destructive operations (file delete, deployment) require user approval

### Google (Antigravity / Gemini Code Assist)

- **Artifact-based planning**: Creates implementation plan artifacts that the user can review and approve before execution
- **Task artifacts**: Individual tasks are tracked as artifacts with status
- **Verification via tools**: Uses `run_command` to execute tests, `browser_subagent` for visual verification
- **Feedback loops**: Artifacts have `RequestFeedback` flags to pause for user input at critical points

### OpenAI (Codex)

- **Sandboxed execution**: Each task runs in an isolated sandbox environment
- **Git-based checkpointing**: Creates commits after each successful step, enabling rollback
- **Parallel execution**: Independent subtasks can run simultaneously
- **Test-driven**: Writes tests BEFORE implementation, then iterates until tests pass

### Devin (Cognition)

- **Full IDE environment**: Has its own browser, terminal, editor — complete developer environment
- **Long-running autonomy**: Can work on tasks for hours without human intervention
- **Branching plans**: When a step fails, creates alternative approaches in parallel
- **Session persistence**: Can resume interrupted tasks from saved state

---

## The Production Framework Stack

| Framework | Architecture | Best For |
|---|---|---|
| **LangGraph** | State machine with typed state, checkpoints, conditional edges | Complex workflows with branching logic |
| **CrewAI** | Role-based agent teams with hierarchical delegation | Multi-specialist collaboration |
| **OpenAI Agents SDK** | Native agent runtime with handoffs and guardrails | OpenAI model integration |
| **Microsoft Agent Framework** | Enterprise multi-agent with durable execution | Large-scale enterprise |
| **Custom (like claw-code)** | Hand-rolled agent loop with tool registry | Maximum control |

### LangGraph Example (Simplified)

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, List, Annotated
import operator

class AgentState(TypedDict):
    goal: str                                    # Original user request
    plan: List[dict]                             # Generated task list
    current_task_index: int                      # Which task we're on
    results: Annotated[List[str], operator.add]  # Accumulated results
    is_valid: bool                               # Last validation result
    retry_count: int                             # Retries for current task

def planner(state: AgentState) -> AgentState:
    """Break the goal into subtasks."""
    plan = llm.generate_plan(state["goal"])
    return {"plan": plan, "current_task_index": 0, "retry_count": 0}

def executor(state: AgentState) -> AgentState:
    """Execute the current task."""
    task = state["plan"][state["current_task_index"]]
    result = execute_task_with_tools(task)
    return {"results": [result]}

def validator(state: AgentState) -> AgentState:
    """Validate the executor's output."""
    task = state["plan"][state["current_task_index"]]
    result = state["results"][-1]
    is_valid = run_validation_checks(task, result)
    return {"is_valid": is_valid}

def should_continue(state: AgentState) -> str:
    if not state["is_valid"] and state["retry_count"] < 3:
        return "executor"      # Retry the task
    elif not state["is_valid"]:
        return "planner"       # Replan — this approach isn't working
    elif state["current_task_index"] < len(state["plan"]) - 1:
        return "next_task"     # Move to next task
    else:
        return END             # All tasks complete

# Build the graph
workflow = StateGraph(AgentState)
workflow.add_node("planner", planner)
workflow.add_node("executor", executor)
workflow.add_node("validator", validator)
workflow.add_node("next_task", lambda s: {
    "current_task_index": s["current_task_index"] + 1, 
    "retry_count": 0
})

workflow.set_entry_point("planner")
workflow.add_edge("planner", "executor")
workflow.add_edge("executor", "validator")
workflow.add_conditional_edges("validator", should_continue)
workflow.add_edge("next_task", "executor")

app = workflow.compile()
```

---

## Key Principles for Production Task Decomposition

### 1. Each Task Must Be Independently Verifiable
```
❌ Bad:  "Set up the backend"  (How do you verify this?)
✅ Good: "Create FastAPI app with /health endpoint that returns 200"
```

### 2. Tasks Should Have Clear Boundaries
```
❌ Bad:  "Build the frontend and connect it to the API"  (Two tasks!)
✅ Good: Task A: "Build the frontend with mock data"
         Task B: "Replace mock data with API calls"
```

### 3. Verification Must Be Automated
```
❌ Bad:  Validation = "Looks good to me" (subjective)
✅ Good: Validation = "npm test exits 0 AND coverage > 70%"  (objective)
```

### 4. Failure Must Not Be Fatal
```
❌ Bad:  Task fails → entire pipeline crashes
✅ Good: Task fails → retry (up to 3x) → replan → escalate to human
```

### 5. Decomposition Depth Matters
```
❌ Too shallow: 2 massive tasks (defeats the purpose)
❌ Too deep: 50 micro-tasks (overhead exceeds benefit)
✅ Just right: 5-10 meaningful tasks, each ~5-15 minutes of work
```

---

## How This Connects to Your Study Material

| Concept | Where It Appears |
|---|---|
| Tool execution for each subtask | Artifact 02 (Tool Calling) |
| Agent loop for iterative execution | Artifact 03 (Agent Loop Patterns) |
| Permission checks before destructive steps | Artifact 06 (Permissions) |
| MCP for external tool integration | Artifact 08 (MCP Servers) |
| Memory sharing between planner/executor | Artifact 09 (Shared Memory) |
| Streaming results to user in real-time | Artifact 07 (Streaming & SSE) |

> [!TIP]
> **The architecture you studied is a task decomposition engine.** The claw-code runtime routes prompts → matches tools → executes in a turn loop → persists results. That IS planner-executor-validator, just without the formal labels. Every production agent follows this pattern, whether they call it that or not.
