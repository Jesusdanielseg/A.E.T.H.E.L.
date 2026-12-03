# A.E.T.H.E.L. Architecture

**Version:** 0.3.0 | **Status:** Phase 04, conversational core

## 1. Scope

This document describes the architecture **implemented** in Phase 04.
Components from later phases are listed at the end as planned, without
presenting them as available functionality.

The current goal is a console assistant with a configurable personality,
conversational memory, and a swappable AI provider. It still does not execute
system tools, has no voice, and does not have long-term memory.

## 2. Current flow

```mermaid
graph TD
    U([User]) --> CLI[interfaces/cli.py]
    CLI --> CTRL[core/controller.py]
    CTRL --> CTX[context/manager.py]
    CTX --> STORE[context/store.py]
    STORE --> DB[(SQLite)]
    CTX --> PROMPT[context/prompt_builder.py]
    PROMPT --> PERSONA[prompts/persona.yaml]
    CTRL --> ROUTER[llm/router.py]
    ROUTER --> OLLAMA[llm/ollama_provider.py]
    ROUTER --> GEMINI[llm/gemini_provider.py]
    ROUTER --> OFFLINE[llm/offline_provider.py]
    OLLAMA --> OLLAMA_SVC((Local Ollama))
    GEMINI --> GEMINI_API((Gemini API))
    CTRL --> BUDGET[core/llm.py]
    CTRL --> LOG[core/logger.py]
    MAIN[main.py] --> CTRL
    MAIN --> LIFECYCLE[core/lifecycle.py]
    MAIN --> HEALTH[core/health.py]
```

## 3. Current components

### Input and orchestration

- `src/interfaces/cli.py`: reads messages, processes commands (`/modelo`,
  `/estado`, `/memoria`, `/limpiar`), and displays the response with its
  `request_id`.
- `src/core/controller.py`: validates input, resolves `ping` locally, checks
  the budget, builds the prompt, calls the router, and stores the turns.
- `src/core/llm.py`: `ProveedorLLM` contract, structured response, and
  `GestorPresupuesto`.

### Context and personality

- `src/context/manager.py`: in-RAM message window with SQLite backup,
  compaction, and summary.
- `src/context/store.py`: SQLite schema, sessions, messages, retention, and
  optional Fernet encryption.
- `src/context/prompt_builder.py`: loads and validates `prompts/persona.yaml`.
- `src/context/sanitizer.py`: removes secrets, emails, and private paths before
  persisting or sending context.

### Providers

- `src/llm/router.py`: tries providers in the configured order and keeps the
  last provider, model, and latency.
- `src/llm/ollama_provider.py`: local adapter with `think=false` by default,
  context and output limits, and `keep_alive`.
- `src/llm/gemini_provider.py` and `src/infrastructure/gemini_client.py`:
  cloud adapter with retries and model fallback.
- `src/llm/offline_provider.py`: deterministic last resort without network.

### Startup and operation

- `src/main.py`: composition root. Validates configuration, checks health,
  builds the router, budget, context, and CLI.
- `src/core/lifecycle.py`: instance lock, signals, and graceful shutdown.
- `src/core/health.py`: checks storage, logs, and the AI key.
- `src/core/logger.py`: logging with `request_id` and basic redaction.

## 4. Current persistence

```text
conversation_sessions
├── id TEXT PRIMARY KEY
├── started_at TEXT
├── last_activity_at TEXT
├── summary TEXT
└── archived INTEGER

conversation_messages
├── id INTEGER PRIMARY KEY
├── session_id TEXT REFERENCES conversation_sessions(id)
├── role TEXT
├── content TEXT
└── created_at TEXT
```

Retention first deletes messages from archived sessions and then the sessions
themselves. New databases include `ON DELETE CASCADE`; old ones keep working
through explicit cleanup.

## 5. Planned components

The following modules exist as placeholders and are **not implemented**:

- `src/core/dispatcher.py`: event dispatcher.
- `src/ai/engine.py`, `src/ai/prompts.py`: AI engine and templates.
- `src/memory/manager.py`, `src/memory/models.py`: long-term memory and
  personal journal.
- `src/tools/executor.py`, `src/tools/registry.py`: tools with permissions and
  auditing.
- `src/security/` and `src/automation/`: they do not exist yet.

Phase 05 must design the users table and its relationship with sessions before
implementing the journal. That phase has not started in this repository.
