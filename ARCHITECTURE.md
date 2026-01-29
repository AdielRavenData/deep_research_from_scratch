# Deep Research System Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DEEP RESEARCH SYSTEM                                 │
│                    (End-to-End Research Workflow)                           │
└─────────────────────────────────────────────────────────────────────────────┘

User Input: "Research McDonald's competitors, pricing, and worker culture"
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 1: SCOPE (research_agent_scope.py)                                   │
│  Purpose: Clarify requirements and generate research brief                   │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐         ┌────────────────────┐                       │
│  │ clarify_with_    │  ──────▶│ write_research_    │                       │
│  │ user             │         │ brief              │                       │
│  │ (GPT-4.1)        │         │ (GPT-4.1)          │                       │
│  └──────────────────┘         └────────────────────┘                       │
│         │                              │                                     │
│         │ Need                         │ Ready                              │
│         │ clarification?               │                                     │
│         ▼                              ▼                                     │
│  Ask user question           Generate detailed research_brief               │
└─────────────────────────────────────────────────────────────────────────────┘
    │
    │ research_brief: "I need comprehensive research on McDonald's across
    │                  three dimensions: competitors, pricing/quality, worker
    │                  culture..."
    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 2: RESEARCH (multi_agent_supervisor.py)                              │
│  Purpose: Coordinate parallel research across multiple specialized agents    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │                    SUPERVISOR NODE                              │        │
│  │              (Claude Sonnet 4 - Strategic Coordination)         │        │
│  │                                                                  │        │
│  │  Tools: [ConductResearch, ResearchComplete, think_tool]        │        │
│  │  Max: 3 concurrent agents, 6 total iterations                  │        │
│  │                                                                  │        │
│  │  Analyzes research_brief → Identifies sub-topics →             │        │
│  │  Launches parallel agents                                       │        │
│  └────────────────────────────────────────────────────────────────┘        │
│                          │                                                   │
│                          │ Delegates via ConductResearch                    │
│                          ▼                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │              SUPERVISOR_TOOLS NODE                               │       │
│  │              (Parallel Agent Execution)                          │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│       │                           │                        │                │
│       │ Spawn                     │ Spawn                  │ Spawn          │
│       │ Agent 1                   │ Agent 2                │ Agent 3        │
│       ▼                           ▼                        ▼                │
│  ┌──────────────┐         ┌──────────────┐        ┌──────────────┐        │
│  │   AGENT 1    │         │   AGENT 2    │        │   AGENT 3    │        │
│  │  Competitors │         │ Price/Quality│        │ Worker       │        │
│  │              │         │              │        │ Culture      │        │
│  │ (Isolated    │         │ (Isolated    │        │ (Isolated    │        │
│  │  Context)    │         │  Context)    │        │  Context)    │        │
│  └──────────────┘         └──────────────┘        └──────────────┘        │
│       │                           │                        │                │
│       │ Returns                   │ Returns                │ Returns        │
│       │ compressed                │ compressed             │ compressed     │
│       │ research                  │ research               │ research       │
│       ▼                           ▼                        ▼                │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │              AGGREGATION (supervisor_tools)                      │       │
│  │  Collects all compressed findings → ResearchComplete()          │       │
│  └─────────────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────────┘
    │
    │ Output: {notes: [agent1_findings, agent2_findings, agent3_findings]}
    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  PHASE 3: WRITE (research_agent_full.py)                                    │
│  Purpose: Synthesize all research into comprehensive final report           │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │         REPORT GENERATION NODE                                  │        │
│  │         (Claude Sonnet 4)                                       │        │
│  │                                                                  │        │
│  │  Input: research_brief + all compressed findings               │        │
│  │  Output: Comprehensive markdown report with:                   │        │
│  │    - Structured sections                                        │        │
│  │    - Inline citations [1][2][3]                                │        │
│  │    - Sources section                                            │        │
│  └────────────────────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────────────────────┘
    │
    ▼
Final Report (Markdown)
```

---

## Individual Research Agent Architecture (Deep Dive)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  RESEARCH AGENT (research_agent.py)                                         │
│  Used by: Supervisor for each delegated research topic                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Input State:                                                                │
│  ┌───────────────────────────────────────────────────┐                     │
│  │ ResearcherState:                                   │                     │
│  │   - researcher_messages: []  ← Cumulative context │                     │
│  │   - research_topic: "McDonald's competitors..."   │                     │
│  └───────────────────────────────────────────────────┘                     │
│                        │                                                     │
│                        ▼                                                     │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │                    LLM_CALL NODE                                │        │
│  │              (Claude Sonnet 4 with Tools)                       │        │
│  │                                                                  │        │
│  │  Sees: System prompt + ALL researcher_messages history         │        │
│  │  Decides: What to search next? Do I have enough data?          │        │
│  │  Tools: [tavily_search, think_tool]                            │        │
│  └────────────────────────────────────────────────────────────────┘        │
│                        │                                                     │
│                        │ tool_calls?                                         │
│                        ▼                                                     │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │                  SHOULD_CONTINUE                                │        │
│  │                  (Routing Logic)                                │        │
│  └────────────────────────────────────────────────────────────────┘        │
│           │                                  │                              │
│           │ Has tool_calls                   │ No tool_calls                │
│           ▼                                  ▼                              │
│  ┌─────────────────┐              ┌─────────────────────┐                 │
│  │   TOOL_NODE     │              │ COMPRESS_RESEARCH   │                 │
│  │                 │              │   (GPT-4.1)         │                 │
│  │ Execute:        │              │                     │                 │
│  │  tavily_search  │              │ Input: ALL messages │                 │
│  │  think_tool     │              │ Output: Compressed  │                 │
│  └─────────────────┘              │         findings    │                 │
│           │                        └─────────────────────┘                 │
│           │ Loop back                        │                              │
│           │ to LLM_CALL                      │ END                          │
│           └──────────┐                       │                              │
│                      │                       ▼                              │
│  ┌─────────────────────────────────────────────────────┐                   │
│  │  Message History Growth (Cumulative):                │                   │
│  │  1. HumanMessage("Research competitors...")          │                   │
│  │  2. AIMessage(tool_calls=[tavily_search])           │                   │
│  │  3. ToolMessage("Burger King: ..., KFC: ...")       │                   │
│  │  4. AIMessage(tool_calls=[think_tool])              │                   │
│  │  5. ToolMessage("Reflection recorded...")            │                   │
│  │  6. AIMessage(tool_calls=[tavily_search])           │                   │
│  │  7. ToolMessage("Market share: BK 15%, KFC 8%...")  │                   │
│  │  ...all context accumulates...                       │                   │
│  └─────────────────────────────────────────────────────┘                   │
│                                                                              │
│  Output State:                                                               │
│  ┌───────────────────────────────────────────────────┐                     │
│  │ ResearcherOutputState:                             │                     │
│  │   - compressed_research: "Detailed findings..."   │                     │
│  │   - raw_notes: [all tool messages]                │                     │
│  └───────────────────────────────────────────────────┘                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## State Management and Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         STATE HIERARCHY                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │  SUPERVISOR STATE (SupervisorState)                            │        │
│  │  File: state_multi_agent_supervisor.py                         │        │
│  ├────────────────────────────────────────────────────────────────┤        │
│  │  supervisor_messages: [                                        │        │
│  │    HumanMessage("Research brief..."),                          │        │
│  │    AIMessage(tool_calls=[ConductResearch(...)]),              │        │
│  │    ToolMessage(content="Agent 1 findings"),  ← From Agent 1    │        │
│  │    ToolMessage(content="Agent 2 findings"),  ← From Agent 2    │        │
│  │    ToolMessage(content="Agent 3 findings"),  ← From Agent 3    │        │
│  │  ]                                                              │        │
│  │  research_brief: "I need comprehensive research..."           │        │
│  │  research_iterations: 2                                        │        │
│  │  notes: ["Agent 1 findings", "Agent 2 findings", ...]         │        │
│  │  raw_notes: [detailed raw data from agents]                   │        │
│  └────────────────────────────────────────────────────────────────┘        │
│                │                    │                    │                   │
│                │ Spawns             │ Spawns             │ Spawns            │
│                ▼                    ▼                    ▼                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │ RESEARCHER STATE │  │ RESEARCHER STATE │  │ RESEARCHER STATE │         │
│  │ (Agent 1)        │  │ (Agent 2)        │  │ (Agent 3)        │         │
│  │ ISOLATED         │  │ ISOLATED         │  │ ISOLATED         │         │
│  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤         │
│  │ researcher_      │  │ researcher_      │  │ researcher_      │         │
│  │ messages: [      │  │ messages: [      │  │ messages: [      │         │
│  │   HumanMessage,  │  │   HumanMessage,  │  │   HumanMessage,  │         │
│  │   AIMessage,     │  │   AIMessage,     │  │   AIMessage,     │         │
│  │   ToolMessage,   │  │   ToolMessage,   │  │   ToolMessage,   │         │
│  │   ...cumulative  │  │   ...cumulative  │  │   ...cumulative  │         │
│  │ ]                │  │ ]                │  │ ]                │         │
│  │                  │  │                  │  │                  │         │
│  │ research_topic   │  │ research_topic   │  │ research_topic   │         │
│  │ compressed_      │  │ compressed_      │  │ compressed_      │         │
│  │ research         │  │ research         │  │ research         │         │
│  │ raw_notes        │  │ raw_notes        │  │ raw_notes        │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│         │                      │                      │                     │
│         │ Returns              │ Returns              │ Returns             │
│         ▼                      ▼                      ▼                     │
│    Compressed              Compressed              Compressed              │
│    findings                findings                findings                │
│    (ToolMessage)           (ToolMessage)           (ToolMessage)           │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LLM Usage Matrix

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LLM SELECTION BY COMPONENT                              │
├──────────────────────┬──────────────────────────┬───────────────────────────┤
│ Component            │ Model                    │ Why                       │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Scoping:             │ GPT-4.1                  │ - Structured output       │
│  clarify_with_user   │ (temp=0.0)               │ - Deterministic decisions │
│  write_research_brief│                          │ - Cost-effective          │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Supervisor:          │ Claude Sonnet 4          │ - Strategic planning      │
│  coordination        │                          │ - Tool use expertise      │
│                      │                          │ - Task decomposition      │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Research Agent:      │ Claude Sonnet 4          │ - Complex reasoning       │
│  llm_call            │                          │ - Multi-turn research     │
│                      │                          │ - Tool orchestration      │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Compression:         │ GPT-4.1                  │ - Large context (32k)     │
│  compress_research   │ (max_tokens=32000)       │ - Fast summarization      │
│                      │                          │ - Cost-effective          │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Web Summarization:   │ GPT-4.1-mini             │ - High throughput         │
│  summarize_webpage   │                          │ - Simple task             │
│                      │                          │ - Very cost-effective     │
├──────────────────────┼──────────────────────────┼───────────────────────────┤
│ Final Report:        │ Claude Sonnet 4          │ - High-quality writing    │
│  report_generation   │                          │ - Citation management     │
│                      │                          │ - Synthesis capability    │
└──────────────────────┴──────────────────────────┴───────────────────────────┘
```

---

## File Structure and Responsibilities

```
deep_research_from_scratch/
│
├── notebooks/                          ← SOURCE OF TRUTH
│   ├── 1_scoping.ipynb                ← Generates research_agent_scope.py
│   ├── 2_research_agent.ipynb         ← Generates research_agent.py
│   ├── 3_research_agent_mcp.ipynb     ← Generates research_agent_mcp.py
│   ├── 4_research_supervisor.ipynb    ← Generates multi_agent_supervisor.py
│   └── 5_full_agent.ipynb             ← Integrates all components
│
├── src/deep_research_from_scratch/    ← GENERATED CODE (DO NOT EDIT)
│   │
│   ├── research_agent_scope.py        ← PHASE 1: Scoping
│   │   └─ Nodes: clarify_with_user, write_research_brief
│   │
│   ├── multi_agent_supervisor.py      ← PHASE 2: Supervisor
│   │   └─ Nodes: supervisor, supervisor_tools
│   │
│   ├── research_agent.py              ← PHASE 2: Individual Agent
│   │   └─ Nodes: llm_call, tool_node, compress_research
│   │
│   ├── research_agent_mcp.py          ← Alternative: MCP file access
│   │   └─ Same pattern as research_agent.py but with MCP tools
│   │
│   ├── prompts.py                     ← All prompt templates
│   │   ├─ clarify_with_user_instructions
│   │   ├─ transform_messages_into_research_topic_prompt
│   │   ├─ research_agent_prompt
│   │   ├─ lead_researcher_prompt
│   │   ├─ compress_research_system_prompt
│   │   └─ final_report_generation_prompt
│   │
│   ├── state_scope.py                 ← State definitions for scoping
│   ├── state_multi_agent_supervisor.py ← State for supervisor
│   ├── state_research.py              ← State for research agents
│   │
│   └── utils.py                       ← Tools and utilities
│       ├─ tavily_search (tool)
│       ├─ think_tool (tool)
│       ├─ summarize_webpage_content
│       └─ get_today_str
│
└── files/                             ← Research documents for MCP
    └── coffee_shops_sf.md
```

---

## Parallel Execution Flow (Example)

```
Time →
─────────────────────────────────────────────────────────────────────────────

T0: User submits: "Research McDonald's competitors, pricing, worker culture"

T1: ┌─────────────────┐
    │ Scoping Phase   │  (Sequential)
    │ GPT-4.1         │
    └─────────────────┘
    Research brief generated

T2: ┌─────────────────┐
    │ Supervisor      │  (Claude Sonnet 4)
    │ Analyzes brief  │
    └─────────────────┘
    Decides: Launch 3 parallel agents

T3: ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │  Agent 1    │  │  Agent 2    │  │  Agent 3    │  (Parallel)
    │ Competitors │  │ Price/      │  │ Worker      │
    │             │  │ Quality     │  │ Culture     │
    └─────────────┘  └─────────────┘  └─────────────┘
         ║                 ║                 ║
    ┌────▼────┐       ┌────▼────┐       ┌────▼────┐
    │tavily   │       │tavily   │       │tavily   │
    │search 1 │       │search 1 │       │search 1 │
    └────┬────┘       └────┬────┘       └────┬────┘
         ║                 ║                 ║
    ┌────▼────┐       ┌────▼────┐       ┌────▼────┐
    │think    │       │think    │       │think    │
    └────┬────┘       └────┬────┘       └────┬────┘
         ║                 ║                 ║
    ┌────▼────┐       ┌────▼────┐       ┌────▼────┐
    │tavily   │       │tavily   │       │tavily   │
    │search 2 │       │search 2 │       │search 2 │
    └────┬────┘       └────┬────┘       └────┬────┘
         ║                 ║                 ║
    ┌────▼────┐       ┌────▼────┐       ┌────▼────┐
    │compress │       │compress │       │compress │
    │GPT-4.1  │       │GPT-4.1  │       │GPT-4.1  │
    └────┬────┘       └────┬────┘       └────┬────┘
         ║                 ║                 ║
         └─────────────────┴─────────────────┘
                           │
T4:                 ┌──────▼──────┐
                    │ Supervisor  │  (Sequential)
                    │ Aggregates  │
                    └──────┬──────┘
                           │
T5:                 ┌──────▼──────┐
                    │ Final       │  (Sequential)
                    │ Report      │
                    │ Claude      │
                    │ Sonnet 4    │
                    └──────┬──────┘
                           │
                       Final Report

Timeline: ~2-5 minutes total (depending on search complexity)
```

---

## Key Architectural Patterns

### 1. Hierarchical Multi-Agent System
- **Supervisor** delegates to specialized **Worker Agents**
- Each worker has isolated context for focused research
- Supervisor aggregates and coordinates

### 2. State Reducers
- `add_messages`: Appends to conversation history (cumulative context)
- `operator.add`: Concatenates lists (notes, raw_notes)

### 3. Tool-Based Coordination
- `ConductResearch`: Supervisor → Agent delegation
- `ResearchComplete`: Signal workflow completion
- `think_tool`: Strategic reflection checkpoints

### 4. Async Parallel Execution
- `asyncio.gather()`: Launch multiple agents simultaneously
- `await`: Wait for all to complete before aggregating

### 5. Compression Strategy
- Raw research → Compressed findings at agent level
- Prevents context overflow in supervisor
- Efficient final report generation

### 6. Notebook-Driven Development
- Notebooks are source of truth (%%writefile magic)
- Generated .py files for production deployment
- Interactive development with immediate testing
