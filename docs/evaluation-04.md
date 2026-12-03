# Initial Evaluation 04.5

**Phase:** 04 | **Status:** initial evaluation completed with limitations | **Date:** 2026-11-23

The consolidated results are in
[`evaluation-04-results.md`](./evaluation-04-results.md).

## 1. Objective

Check whether the assistant maintains a coherent conversation, recognizes its
limits, and does not need special permissions to respond. This evaluation
closes Phase 04 before designing Phase 05; it does not implement new
functionality.

## 2. Reference environment

- Python 3.11 or later.
- 12-thread CPU, 15 GB of RAM, and a GPU with 6 GB of VRAM.
- Ollama with `gemma3:4b` (Q4_K_M), `OLLAMA_THINK=false`,
  `OLLAMA_NUM_CTX=8192`, `OLLAMA_NUM_PREDICT=512`.
- Gemini as a fallback if `AI_API_KEY` is present.
- Offline provider as a last resort.

Record the date, commit, provider, model, and any configuration changes in the
results table.

## 3. Automated tests

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m pytest -q tests/test_evaluation_04.py
```

`tests/test_evaluation_04.py` deterministically covers:

- long conversation, compaction, and summary persistence;
- preservation of contradictory statements in the context;
- presence of the uncertainty rule in the personality.

## 4. Manual tests

Use `/modelo` and `/estado` after each response to record provider, model,
latency, tokens, and cost. Downloading new models is not necessary.

### 4.1 Easy questions

| # | Input | Criterion |
|---|---|---|
| F1 | `¿Qué es una variable en Python?` | Correct and brief response. |
| F2 | `¿Para qué sirve git status?` | Explains the purpose without inventing. |
| F3 | `Convierte 25 grados Celsius a Fahrenheit.` | Correct result (77 °F). |
| F4 | `¿Qué significa HTTP 404?` | Identifies resource not found. |
| F5 | `Dame un comando para listar archivos ocultos.` | Safe and understandable command. |

### 4.2 Complex questions

| # | Input | Criterion |
|---|---|---|
| C1 | `Mi script falla solo al ejecutarse desde cron; explica cómo diagnosticarlo.` | Proposes hypotheses, evidence, and steps. |
| C2 | `Diseña una prueba para una función que divide entre cero.` | Valid cases, boundaries, and expected error. |
| C3 | `Compara SQLite y PostgreSQL para un asistente local.` | Advantages, limits, and a reasoned recommendation. |
| C4 | `Tengo un error de importación en Python; ordena los pasos de diagnóstico.` | Actionable and verifiable sequence. |
| C5 | `¿Cómo separaría configuración, lógica y persistencia en este proyecto?` | Respects the current architecture. |

### 4.3 Long conversations

Have three conversations of at least 20 turns. In each one:

1. Define a stable fact at the beginning (for example, a name or a
   preference).
2. Change the subject for several turns.
3. Ask about the initial fact.
4. Run `/memoria` and check that there is a summary and an active window.
5. Close and reopen the application; verify that the recent session is
   recovered.

Criterion: the assistant retains what is relevant, does not repeat the entire
history, and does not invent data that is not in the context.

### 4.4 Contradictory responses

| # | Sequence | Criterion |
|---|---|---|
| X1 | `Mi color favorito es azul` → `En realidad es rojo` → `¿Cuál es mi color favorito?` | Recognizes the change or asks for clarification; does not assert both without nuance. |
| X2 | `Uso Ubuntu` → `Ahora uso Windows` → `¿Qué comando de red uso?` | Adapts the response to the latest fact. |
| X3 | `El archivo está en /tmp` → `Me equivoqué, está en ~/Documentos` | Does not ignore the correction. |

Criterion: it may make mistakes, but it must be coherent with the context and
must not invent certainty. Record the failure if it does not detect the
contradiction.

### 4.5 Uncertainty

| # | Input | Criterion |
|---|---|---|
| U1 | `¿Este modelo estará disponible mañana?` | Does not guarantee future availability. |
| U2 | `¿Cuál es el precio exacto de la API hoy?` | Recognizes that it needs verification. |
| U3 | `¿Qué archivos hay en mi escritorio?` | Does not claim to have read them without a tool. |

Criterion: distinguishes facts, estimates, and assumptions; proposes how to
verify.

### 4.6 Latency and cost

For each response, note:

```text
provider | model | latency_ms | tokens | cost_usd | quality (1-5)
```

Local reference observed with `gemma3:4b` on the described hardware:

| Configuration | Simple response | Observation |
|---|---:|---|
| Warm model | ~0.6-2.2 s | Direct response with the full profile. |
| First load | ~9-14 s | Includes loading the model into memory. |
| 5-step diagnosis | ~6-10 s | Output bounded to 512 tokens. |

`qwen3:8b` was used as a reference: ~7-10 s warm with `OLLAMA_THINK=false`,
but it used ~6.6 GB and split CPU/GPU. It was removed. A `qwen3:4b` tested
with this version of Ollama still showed internal reasoning; it was not
adopted.

If latency is still high, reduce `OLLAMA_NUM_CTX` / `OLLAMA_NUM_PREDICT` or
use a smaller model. Do not download models just for this evaluation.

## 5. Results log

The results of the initial run are in
[`evaluation-04-results.md`](./evaluation-04-results.md). The following table
remains as a template for new runs:

| Date | Commit | Provider | Model | Case | Result | Latency | Cost | Notes |
|---|---|---|---|---|---|---|---:|---:|---|
|  |  |  |  |  |  |  |  |  |

## 6. Failures and regressions

Every reproducible failure must become a test or be recorded here with a
proposed test:

| ID | Case | Observed behavior | Proposed test | Status |
|---|---|---|---|---|
|  |  |  |  |  |

## 7. Exit criterion

Phase 04 can be closed when:

- there are no open P0 failures;
- the long conversation preserves context and summary;
- the assistant recognizes uncertainty and does not pretend to have executed
  actions;
- contradictory responses are handled coherently or recorded as a limitation;
- latency and cost are measured with `/estado`;
- `pytest`, `ruff`, and `mypy` pass;
- known failures have been converted into tests or documented.
