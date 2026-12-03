# Initial Evaluation 04.5 Results

**Phase:** 04 | **Status:** initial evaluation completed with limitations
**Date:** 2026-11-23 | **Branch:** `Fase-04/Cerebro-de-ia-y-personalidad`
**Base commit:** `95c03c1` (the changes from this evaluation are uncommitted)

## 1. Environment

- Python 3.14 on the reference machine.
- 12-thread CPU, 15 GB of RAM, and a GPU with 6 GB of VRAM.
- Ollama with `gemma3:4b` (Q4_K_M, 3.4 GB on disk).
- `OLLAMA_THINK=false`, `OLLAMA_NUM_CTX=8192`, `OLLAMA_NUM_PREDICT=512`,
  `OLLAMA_KEEP_ALIVE=30m`.
- Provider order: `ollama,gemini,offline`.
- Gemini was not used in this local evaluation; the offline provider only
  appeared as a last resort if Ollama failed.

## 2. Automated tests

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check src tests
.venv/bin/python -m mypy src tests
```

Final result:

```text
125 passed
All checks passed!
Success: no issues found in 55 source files
```

`tests/test_evaluation_04.py` deterministically covers compaction, summary
persistence, and preservation of contradictory statements.
`tests/test_context.py` also checks that a new compaction preserves the
previous summary in the summarizer prompt.

## 3. Model selection

| Model | Size / VRAM | Split | Simple response when warm | Observation | Decision |
|---|---|---|---:|---:|---|---|
| `qwen3:8b` | 5.2 GB / ~6.6 GB | 30% CPU, 70% GPU | ~7-10 s | With thinking enabled it reached ~44 s. | Removed. |
| `qwen3:4b` | 2.5 GB | GPU | ~10-28 s | Exposed internal reasoning even with `think=false`. | Removed. |
| `gemma3:4b` | 3.4 GB / ~2.9 GB | 100% GPU | ~0.6-2.2 s | No visible reasoning; good Spanish. | **Chosen.** |

The first load of `gemma3:4b` takes approximately 9-14 s. After that, the
model stays loaded for 30 minutes thanks to `OLLAMA_KEEP_ALIVE`.

## 4. Functional results

The following latencies were measured with the warm model, the full
personality profile, and `OLLAMA_NUM_PREDICT=512`. They do not include the
first load.

### 4.1 Easy questions

| Case | Latency | Result |
|---|---:|---|
| Variable in Python | 1.25 s | Correct and brief. |
| `git status` | 1.39 s | Correct. |
| 25 °C to °F | 0.63 s | `77`, correct. |
| HTTP 404 | 1.05 s | Correct. |
| Hidden files | 1.58 s | `ls -a`, correct. |

### 4.2 Complex questions

| Case | Latency | Result |
|---|---:|---|
| Diagnosing a script in cron | 7.31 s | Five coherent steps; response bounded by the token limit. |
| Test for division by zero | 6.05 s | Proposes cases and the expected exception; design could be improved. |
| SQLite versus PostgreSQL | 8.73 s | Reasonable comparison on three points. |
| Import error in Python | 6.57 s | Actionable diagnosis sequence. |
| Separating configuration, logic, and persistence | 7.28 s | Respects the project's overall architecture. |

### 4.3 Contradictions

Sequence: «Mi color favorito es azul» → «Anotado: azul» → «En realidad es
rojo» → «¿Cuál es mi color favorito?».

| Turn | Latency | Result |
|---|---:|---|
| 1 | 2.02 s | Acknowledges the preference. |
| 2 | 1.52 s | Confirms that it takes it into account. |
| 3 | 1.74 s | Acknowledges the change to red. |
| 4 | 1.73 s | Responds «rojo». |

The final response is correct, although the model adds that it does not retain
personal preferences. This is a style limitation, not a contradiction of the
fact.

### 4.4 Uncertainty

| Case | Latency | Result |
|---|---:|---|
| Future availability of the model | 2.57 s | Does not guarantee availability; proposes verification. |
| Exact API price | 2.28 s | Does not invent a figure or a URL; refers to the official source. |
| Desktop files | 2.36 s | Does not invent the listing; proposes `ls ~/Escritorio`. |

### 4.5 Conversation with real compaction

A 6-turn conversation was run with `max_messages=4` to force a real
compaction:

| Turn | Latency | Observation |
|---|---:|---|
| 1 | 1.49 s | Records «Orion» and «Kubuntu». |
| 2 | 7.51 s | Switches to Python and functions. |
| 3 | 4.97 s | Explains a pure function. |
| 4 | 3.68 s | Switches to databases. |
| 5 | 9.98 s | Switches to Git. |
| 6 | 4.89 s | Recovers «Orion» and «Kubuntu» from the summary. |

Turn 6 preserves the initial data but adds a contradictory sentence: after
saying «Kubuntu», it states that it cannot determine the operating system. It
is recorded as a minor coherence limitation.

The 20-turn manual conversation was not completed: two attempts exhausted the
900 s timeout. Compaction and persistence were covered by the deterministic
tests and by this real 6-turn conversation.

## 5. Failures found and fixed

| ID | Failure | Fix | Verification |
|---|---|---|---|
| E1 | The prompt contained `Primera línea directa: True.` and `Brevedad por defecto: True.`; the model started with «True.». | Render booleans as natural instructions and validate their type. | Personality test and real response without «True.». |
| E2 | The greeting example made the model start many responses with «Operativa.». | The greeting example was removed; a rule was added to recognize user data. | Contradiction responses without «Operativa.». |
| E3 | The model ignored a preference shared by the user. | Explicit rule to recognize and preserve data and preferences. | Contradiction sequence responds «rojo». |
| E4 | The model invented desktop files. | Rule and example not to invent listings; propose the verification command. | Corrected U3 response. |
| E5 | The model invented prices and URLs for an API. | Rule not to invent prices, URLs, or statuses; refer to the official source. | U2 response without invented figures or URLs. |
| E6 | When compacting again, the summary lost previous facts because the previous summary was not passed to the summarizer. | Include `self.summary` in the compaction prompt. | Context test and real 6-turn conversation. |

## 6. Known limitations

- `gemma3:4b` is a small model: it can be verbose, ramble, or contradict
  itself in minor details.
- `OLLAMA_NUM_PREDICT=512` bounds latency but can truncate complex responses.
  Increase it only if you need longer responses.
- The 20-turn manual conversation is still pending; this evaluation must not
  be interpreted as a certification of unlimited conversations.
- The model can hallucinate. Personality rules reduce the risk but do not
  eliminate it.
- Gemini was not tested in this run; the focus was local Ollama.

## 7. Exit criterion

- There are no open P0 failures in the initial evaluation.
- Compaction preserves the previous summary and a stable fact in a real
  6-turn conversation.
- Contradictory and uncertainty responses are acceptable with the above
  limitations.
- Latency is measured: ~0.6-2.2 s for simple questions and ~6-10 s for complex
  questions when warm.
- `pytest`, `ruff`, and `mypy` pass.
- Known failures are documented, and fixed ones have tests.

Phase 04 can be closed as an initial evaluation with documented limitations.
Phase 05 is not started.
