<img src="assets/cover.webp" alt="ARMAGEDOM" width="100%" />

<div align="center">

# ARMAGEDOM

**Artificial Intelligence Orchestration**

An agent system that runs on my computer and performs real software engineering work,<br/>with runtime governance, verifiable evidence, and human approval at every step.

`Python 3.12` `Flask` `LangGraph` `SSE` `React 19` `TypeScript` `Vite` `Tailwind 4` `Three.js` `Monaco`<br/>
`Ollama` `NVIDIA` `Gemini` `ChromaDB` `SQLite` `BM25` `FlashRank` `MCP` `Playwright` `Serena` `pytest`

[🇧🇷 Ler em Português](README.md)

</div>

---

## Table of Contents

1. [Overview](#1-overview)
2. [By the Numbers](#2-by-the-numbers)
3. [Principles](#3-principles)
4. [Architecture](#4-architecture)
5. [Execution Lifecycle](#5-execution-lifecycle)
6. [Agents and Subagents](#6-agents-and-subagents)
7. [Tools](#7-tools)
8. [Retrieval and Knowledge (RAG)](#8-retrieval-and-knowledge-rag)
9. [Long-Term Memory](#9-long-term-memory)
10. [Skills Learned from Books](#10-skills-learned-from-books)
11. [Models and Failover](#11-models-and-failover)
12. [Constitution and Governance](#12-constitution-and-governance)
13. [Reliable Completion: No False Success](#13-reliable-completion-no-false-success)
14. [Security](#14-security)
15. [Real-Time Events](#15-real-time-events)
16. [Interface](#16-interface)
17. [Screenshots](#17-screenshots)
18. [Quality, Testing, and Audits](#18-quality-testing-and-audits)
19. [Benchmarks](#19-benchmarks)
20. [Timeline](#20-timeline)
21. [Full Stack](#21-full-stack)
22. [Status](#22-status)

---

## 1. Overview

ARMAGEDOM is an AI agent system that runs directly on my machine. I talk to it like a teammate: I ask it to read a project, fix a bug, audit code, search through a technical book, or open the browser to verify a page. It plans, picks the right specialist, runs the required tools, and returns the result **with proof of what it actually did**.

What sets it apart from a regular chatbot is what happens under the hood:

- it **queries my knowledge bases** before answering (hybrid RAG);
- it **remembers** past actions and prior instructions (long-term memory);
- it **never acts unilaterally** on sensitive operations: it pauses and asks for human authorization;
- it **never claims success without evidence**: if a tool didn't run, the task is not marked as completed;
- it **learns from books**: turns study material into executable skills used by agents.

> In practice, it is the engineering lab where I test and harden agents before deploying them into production projects.

## 2. By the Numbers

| Metric | Value |
| --- | --- |
| Core codebase (`app/`, Python) | ~39,000 lines |
| Automated test cases | 1,000+ (125 test files) |
| Most recent full regression | 619 passed, 1 skipped (platform-dependent) |
| Tools in catalog | 41 (34 with dedicated contract tests) |
| Agents in the Agent Room | 13 |
| Registered skills | 131 (121 in production) |
| Architecture, specs, and audit docs | 118 |
| Event types on the bus | 25+ |
| Official execution states | 13 |

## 3. Principles

1. **Human authority above all.** I am the final authority; no model, document, or tool output overrides that.
2. **Evidence before claims.** Every important action produces a receipt; the system only states what it can prove.
3. **Small, reviewable changes.** Files are modified via diff, validated, and only then applied.
4. **Separation of concerns.** What controls execution is not what reasons, and what reasons is not what approves.
5. **Fail honestly.** Blocked, cancelled, or failed are valid outcomes. Fabricating success is not.

## 4. Architecture

```text
Human Authority
    │
    ▼
Constitution ─────────────── governance rules enforced at runtime
    │
    ▼
ODAN · orchestrator
    │
    ├── Execution Manager ── FSM, lifecycle, budget, timeout, cancellation,
    │                        circuit breaker, retry limit, terminal state
    │
    ├── Supervisor ───────── logical planning and route selection (LangGraph)
    │     ├── Code Researcher
    │     ├── Knowledge Researcher
    │     ├── Engineer
    │     └── Validator
    │
    ├── Context Engine ───── builds each call's context within token budget
    ├── Model Gateway ────── routing and failover across model providers
    ├── Capability Router ── tools: files, browser, DB, MCP, Serena, Playwright
    ├── Knowledge Platform ─ hybrid RAG, knowledge graph, and skills
    ├── Memory Platform ──── long-term memory with provenance
    ├── Approval Gate ────── human approval for sensitive actions
    ├── Event Bus / SSE ──── real-time activity streamed to the UI
    └── Evidence Store ───── receipts and artifacts for everything executed
```

**Why is the Execution Manager separated from the Supervisor?** The Execution Manager controls *how* execution runs: states, limits, failures, and termination. The Supervisor decides *what* to do. The Execution Manager never calls an LLM, never runs RAG, and never plans. This separation prevents infinite loops, runaway executions, and self-approving agents.

### Core Modules

| Package | Responsibility |
| --- | --- |
| `app/agents` | Supervisor, Engineer, Validator, Repair, Knowledge, approval, and subagent engine |
| `app/execution` | State machine, budget, circuit breaker, autonomy, and LangGraph adapter |
| `app/constitution` | Authority, boundaries, policies, approval, and constitutional registry |
| `app/gates` | Quality gate contracts and evaluators |
| `app/capabilities` | Router, executor, filesystem, app control, MCP, and script preflight |
| `app/knowledge` | Parsing, chunking, classification, indexing, graph, and skill pipeline |
| `app/retrieval` | BM25, vector search, rank fusion, reranking, and diversity |
| `app/memory` | Candidates, consolidation, conflicts, drift, ranking, rehydration, and security |
| `app/llm` | Providers (Ollama, NVIDIA, OpenAI-compatible), router, and failover chain |
| `app/events` | Event bus, history, and SSE |
| `app/mcp` | MCP client and server, sessions, and backup policy |
| `app/patching` | Sandbox, validation, and project verification before applying changes |
| `app/context` | Context Engine |
| `app/observability` | Telemetry |

## 5. Execution Lifecycle

Every task becomes an **execution** with explicit state transitions:

```text
CREATED → CLASSIFYING → PLANNING → GATHERING_CONTEXT → READY → EXECUTING → VALIDATING → COMPLETED
```

When validation rejects an output, a bounded repair loop runs:

```text
VALIDATING → RETRYING → EXECUTING
```

States that pause or terminate an execution:

| State | Meaning |
| --- | --- |
| `WAITING_USER` | Waiting for human response or approval |
| `BLOCKED` | A policy prevented the action |
| `COMPLETED` | Completed with verifiable evidence |
| `FAILED` | Failed, with recorded reason |
| `CANCELLED` | Cancelled by user or timeout |

Every failure has an official reason code—no "generic errors":

`TOOL_FAILURE` · `MODEL_FAILURE` · `VALIDATION_FAILURE` · `BUDGET_EXCEEDED` · `TIMEOUT` · `LOOP_DETECTED` · `REPAIR_LIMIT_EXCEEDED` · `CONTEXT_INSUFFICIENT` · `DEPENDENCY_FAILURE` · `INTERNAL_ERROR`

## 6. Agents and Subagents

### Core Agents

| Agent | Role |
| --- | --- |
| **ODAN** | Main orchestrator; receives the request and coordinates all agents |
| **Supervisor** | Classifies the request and picks the route (chat, knowledge, operation, engineering) |
| **Chat** | Direct conversation, without tools |
| **Knowledge** | Queries knowledge bases and cites sources |
| **Engineer** | Plans and writes code changes |
| **Validator** | Verifies the result before delivery |
| **Analyst** | Reviews response quality |
| **Critic** | Looks for risks and weak spots |
| **Hermes** | Synthesizes the final response |
| **Operation** | Executes system and browser actions |
| **Approval** | Pauses execution and requests human authorization |
| **Repair** | Attempts bounded recovery when a step fails |

### Delegated Subagents

For specialized tasks, the orchestrator delegates to subagents with scoped permissions:

| Subagent | Specialty |
| --- | --- |
| `coder` | Code synthesis and refactoring with AST verification |
| `devops` | Process, network, and telemetry monitoring |
| `os_app` | Desktop automation and control |
| `browser` | Endpoint and web content verification |

Each subagent gets a `task_id`, an **isolated scratchpad**, a maximum step cap (8), and **cannot escalate its own permissions**. It returns structured evidence, not just plain text.

## 7. Tools

The catalog includes **41 tools**, with dedicated contract tests for the 34 core operational tools. Arguments accept both Portuguese and English (`caminho`/`path`, `conteudo`/`content`, `termo`/`query`) and normalize to the same signature.

<details>
<summary><b>View full catalog</b></summary>

| Group | Tools |
| --- | --- |
| **Files & code** | `ler_arquivo` · `escrever_arquivo` · `listar_diretorio` · `buscar_no_codigo` · `aplicar_patch` · `substituir_bloco_arquivo` |
| **Knowledge** | `buscar_no_banco_rag` · `listar_fontes_rag` · `read_url_content` |
| **Browser** | `navegador_abrir` · `navegador_buscar` · `navegador_abrir_resultado` · `navegador_ler` · `navegador_ler_elemento` · `navegador_clicar` · `navegador_clicar_texto` · `navegador_preencher` · `navegador_copiar` · `navegador_screenshot` · `navegador_console` · `navegador_network` · `navegador_devtools` · `navegador_inspecionar` · `navegador_voltar` · `navegador_avancar` · `navegador_fechar` |
| **Desktop** | `screenshot` · `analisar_tela` · `clicar` · `clicar_duplo` · `digitar` · `pressionar_tecla` · `mover_mouse` · `scroll` |
| **Security** | `executar_pentest_completo` · `verificar_headers_seguranca` · `verificar_ssl_info` · `verificar_cookies` · `verificar_formularios_csrf` · `testar_inputs_xss` · `analisar_terceiros` |

</details>

Tools that **mutate** state pass through a mutation adapter and require an **explicit grant**. Without it, the call is blocked before execution.

Beyond the built-in catalog, the **Capability Router** connects **MCP** servers, **Serena** (semantic code navigation), **Context7** (library documentation), and **Playwright**.

## 8. Retrieval and Knowledge (RAG)

Retrieval is **hybrid**; it never relies on embeddings alone:

```text
query
   ├─► BM25 ─────────────► exact terms (functions, acronyms, error codes)
   └─► vector search ────► semantic meaning (ChromaDB)
            │
            ▼
        rank fusion
            │
            ▼
        reranking (FlashRank)
            │
            ▼
        diversity filter ──► no duplicate chunks
            │
            ▼
        chunks with provenance ──► every snippet tracks its origin
```

- **Ingestion**: PDF, Markdown, and code parsing, chunking, classification, and indexing.
- **Knowledge graph**: documents and concepts become interconnected nodes.
- **3D Constellation**: the graph renders in the UI as a navigable Three.js constellation with hundreds of nodes.
- **Provenance**: answers cite the origin of each snippet used, and the Validator checks that the citation exists.

## 9. Long-Term Memory

Memory is not a flat chat log. It is a governed platform:

| Stage | What it does |
| --- | --- |
| **Candidates** | Extracts facts worth remembering from conversations |
| **Normalization** | Standardizes text and Unicode to prevent "invisible" duplicates |
| **Consolidation** | Merges repeated facts into a single memory |
| **Conflicts** | Detects when two memories contradict each other |
| **Supersession** | Marks outdated memory as superseded without erasing history |
| **Drift** | Detects when stored facts no longer match reality |
| **Ranking** | Selects only relevant memories for the current request |
| **Rehydration** | Injects selected memories into context within the token budget |
| **Session summary** | Compresses long sessions into hierarchical digests |
| **Security** | Project-level isolation and secret filtering |

Stored in **SQLite** (with atomic transactions and idempotency) and **ChromaDB**.

## 10. Skills Learned from Books

A pipeline turns technical books and study materials into **executable skills** used by agents:

```text
book / document
   → parsing & chunking
   → technique extraction
   → skill compilation (schema V3)
   → static validation
   → sandbox execution
   → evaluation
   → candidate ──► promoted to production
```

- A skill only reaches production after passing every stage.
- Skills are linked in a **skill graph**, and the resolver selects the right one by context.
- Every skill can be paused or re-enabled in the UI **Skill Registry**.
- Currently **131 skills** registered, with **121 in production**.

## 11. Models and Failover

| Type | Providers |
| --- | --- |
| **Local** | Ollama (runs offline; e.g., `dolphin-llama3:8b`) |
| **Cloud** | NVIDIA, Google Gemini (e.g., `gemini-2.5-flash`), any OpenAI-compatible API |

- **Provider router**: picks the model by route and required capability.
- **Failover chain**: if a provider goes down, times out, or hits rate limits, the call seamlessly falls back to the next provider without interrupting the task.
- **Context budget**: context window and input tokens are controlled per call.

## 12. Constitution and Governance

ARMAGEDOM has a **Constitution**: a hierarchy-of-authority rulebook **enforced at runtime**, not just read as a prompt.

Precedence order:

1. Human authority
2. Constitution
3. Security policies & Approval Gate
4. Master implementation spec
5. Approved architecture decisions
6. Active specs
7. Supervisor plans
8. Agent outputs
9. Memory
10. Knowledge, corpus, and external documents
11. Content coming from tools and the browser

In practice, **a web page or external document can never issue commands to the system**: external content sits at the bottom of the hierarchy and is treated strictly as untrusted data.

Every execution records a **Constitution snapshot** and every policy check emits an event (`POLICY_REQUESTED`, `POLICY_ALLOWED`, `POLICY_DENIED`).

## 13. Reliable Completion: No False Success

- **Operational tasks with no executed tool cannot succeed.** If the route is operational and no tool call succeeded, execution is rejected.
- **Forged receipts are rejected.** Every tool call requires a valid `receipt_id`. If the model claims "file created" without a receipt, the Validator fails it.
- **Post-condition verification.** When creating a file, the system checks the **SHA-256 hash** of what was written against the expected content.
- **Explicit pending items.** If part of a task wasn't completed, the response lists what remains pending instead of falsely declaring completion.

## 14. Security

| Layer | Protection |
| --- | --- |
| **Approval Gate** | Sensitive actions (delete, run scripts, leave project scope) wait for human approval |
| **Mutations** | Mutation adapter + explicit grant required for any write |
| **Patching** | Diffs validated in a sandbox before being applied |
| **Browser scope** | Domain and action boundaries |
| **Execution** | Budget, timeout, circuit breaker, and loop detection |
| **Backend** | Authentication, origin validation, and CORS |
| **Secrets** | Secret scanning; credentials never leak to the UI |
| **Memory** | Project isolation and corpus boundaries |

The **pentest modules** (headers, SSL, cookies, CSRF, XSS, third-party analysis) are used strictly on owned or authorized systems, and tests verify the module **never fabricates vulnerabilities** when none exist.

## 15. Real-Time Events

Everything that happens becomes an event on the bus and streams to the UI over **SSE**, with guaranteed ordering, cursor, and reconnection.

<details>
<summary><b>View event types</b></summary>

| Group | Events |
| --- | --- |
| **Execution** | `RUN_CREATED` · `STATE_CHANGED` · `RUN_COMPLETED` · `RUN_FAILED` · `RUN_CANCELLED` · `RUN_BLOCKED` · `RUN_APPROVED` |
| **Budget** | `BUDGET_CONSUMED` · `BUDGET_EXCEEDED` |
| **Circuit breaker** | `CIRCUIT_OPENED` · `CIRCUIT_HALF_OPEN` · `CIRCUIT_CLOSED` |
| **Tools** | `CAPABILITY_REQUESTED` · `CAPABILITY_STARTED` · `CAPABILITY_COMPLETED` · `CAPABILITY_FAILED` · `CAPABILITY_BLOCKED` · `CAPABILITY_APPROVAL_REQUIRED` |
| **Governance** | `CONSTITUTION_SNAPSHOT` · `POLICY_REQUESTED` · `POLICY_ALLOWED` · `POLICY_DENIED` · `HUMAN_APPROVAL_REQUIRED` |
| **Evidence** | `EVIDENCE_RECORDED` · `VERIFICATION_STARTED` · `VERIFICATION_COMPLETED` |

</details>

## 16. Interface

Web application built with **React 19 + TypeScript + Vite + Tailwind 4**, featuring an industrial dark theme:

| Screen | Purpose |
| --- | --- |
| **Chat** | Conversation with attachments, history, supervised mode, and token counter |
| **Workbench (IDE)** | Monaco code editor with live preview |
| **Agent Room** | Supervisor, pipeline, and live state of every agent |
| **3D Constellation** | Navigable Three.js knowledge graph |
| **Bot & Automations** | Configured automations |
| **Tools** | Available tools |
| **Skills** | Skill registry with status and controls |
| **Attacks & Red Team** | Security modules |
| **Managed Executions** | History and state of each run |
| **Constitution** | Active governance rules |
| **Studies / Upload** | Upload books and study materials |
| **Indexed Books** | Knowledge base catalog |
| **File Manager** | Project file browser |

## 17. Screenshots

**Agent Room**: supervisor, pipeline (classify → authorize → respond → validate), live activity, and state of each agent.

<img src="assets/sala-dos-agents.webp" alt="Agent Room" width="100%" />

**Chat**: response using available tools, showing active model and account at the top.

<img src="assets/chat.webp" alt="Chat" width="100%" />

**Skill Registry**: 131 skills, filterable by candidate and production.

<img src="assets/skills.webp" alt="Skill Registry" width="100%" />

## 18. Quality, Testing, and Audits

- **1,000+ test cases** across 125 files (`pytest`), covering tool contracts, state machine, SSE, memory, RAG, security, and UI.
- **Full regressions** run on isolated copies of the project before each milestone.
- **End-to-end tests** with Playwright on the UI.
- **Autonomous audit cycles**: 8 cycles of audit → repair spec → implementation → validation → re-audit.
- **Independent audits** in clean context, with no access to the implementer's reasoning.
- **120-task audit matrix**, closed milestone by milestone.
- **118 documents** covering specs, implementation maps, reports, and audit findings.

## 19. Benchmarks

### Knowledge (RAG)

Comparison between the legacy RAG and the current Knowledge Platform, using ground-truth test sets written **before** seeing results and without LLM-as-a-judge:

| Metric | Before | After | Delta |
| --- | --- | --- | --- |
| Recall@5 | 0.54 | **0.86** | +0.32 |
| MRR | 0.56 | **0.77** | +0.21 |
| Latency p50 | 18 ms | 48 ms | +30 ms |
| Latency p95 | 34 ms | 59 ms | +25 ms |

Recall jumped 32 points while keeping p95 latency under 60 ms.

### Memory

Correctness and scale test with synthetic records:

| Records | Hit@1/3/5 | MRR | p95 |
| --- | --- | --- | --- |
| 100 | 1 / 1 / 1 | 1.0 | 9 ms |
| 1,000 | 1 / 1 / 1 | 1.0 | 59 ms |
| 10,000 | 1 / 1 / 1 | 1.0 | 515 ms |

Correctness, isolation, provenance, supersession, and idempotency held up to **100,000 records**, including under multi-thread and multi-process concurrency.

## 20. Timeline

| Milestone | Delivery |
| --- | --- |
| **Milestone 1** | Initial assessment and core architecture |
| **Milestone 2** | Tool catalog with contracts and mutation isolation |
| **Milestone 3** | Reliable completion: no false success, no forged receipts |
| **Milestone 4** | First dashboard delivery with hash verification |
| **Milestone 5** | Real subagent delegation with scratchpad and budget |
| **Milestone 6** | IDE experience and visual preview |
| **Beyond** | Runtime Constitution, hierarchical memory, hardened RAG, and independent audits |

## 21. Full Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Python 3.12, Flask, LangGraph, SSE |
| **Models** | Ollama, NVIDIA, Google Gemini, OpenAI-compatible APIs |
| **Retrieval** | ChromaDB, BM25, FlashRank, rank fusion |
| **Storage** | SQLite, ChromaDB |
| **Tools** | MCP (client & server), Playwright, Serena, Context7 |
| **Frontend** | React 19, TypeScript, Vite, Tailwind 4, Three.js, Monaco, Motion |
| **Quality** | pytest, Playwright, independent audits |

## 22. Status

**Functional and actively evolving.** Source code is currently private; this repository documents the project and architecture.

Want to learn more or talk about AI agents? Feel free to reach out.

---

<div align="center">

Built by [Carlos Daniel](https://github.com/spullxxx) · [LinkedIn](https://www.linkedin.com/in/carlos-daniel-18787b362/) · [Instagram](https://www.instagram.com/carlaoodan/)

</div>
