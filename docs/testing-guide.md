# A.E.T.H.E.L. Testing Guide

This guide validates the application from the terminal without exposing the
API key. Run the commands from the repository root.

## 1. Prepare the environment

Linux/macOS:

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

Windows PowerShell:

```powershell
py --version
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

## 2. Configure the key

1. Copy `.env.example` as `.env`.
2. Edit `.env` and configure the provider you want to use.
3. Do not use additional quotes and do not share the file.

Linux/macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Minimal configuration:

```dotenv
ENVIRONMENT=development
LLM_PROVIDER_ORDER=ollama,gemini,offline
OLLAMA_URL=http://127.0.0.1:11434
OLLAMA_MODEL=gemma3:4b
OLLAMA_THINK=false
OLLAMA_NUM_CTX=8192
OLLAMA_NUM_PREDICT=512
OLLAMA_KEEP_ALIVE=30m
AI_API_KEY=your_key_without_quotes
AI_MODEL=gemini-3.8-flash
AI_FALLBACK_MODELS=gemini-3.5-flash-lite,gemini-3.1-flash-lite
LLM_BUDGET_USD=0.50
```

The key is only necessary if `gemini` appears in `LLM_PROVIDER_ORDER`.
For a fully local test, use `LLM_PROVIDER_ORDER=ollama,offline` and check with
`ollama list` that the indicated model is already installed. It is not
necessary to download another model to run the tests.

If the shell exports `OLLAMA_MODEL`, that value takes priority over `.env`.
To test the model from the file, run `env -u OLLAMA_MODEL python -m
src.main` or `OLLAMA_MODEL=gemma3:4b python -m src.main`.

## 3. Run automated tests

These tests do not call Google and do not consume quota:

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check src tests
.venv/bin/python -m mypy src tests
.venv/bin/python -m pytest -q tests/test_main.py
```

On Windows PowerShell, replace `.venv/bin/python` with
`.venv\Scripts\python.exe`.

Current expected result:

```text
125 passed
```

## 4. Test the application without consuming API

Run:

```bash
.venv/bin/python -m src.main
```

Type:

```text
ping
```

Expected result:

```text
pong (núcleo operativo)
```

`ping` does not query any provider or record usage. Then type `salir` to close
the CLI.

## 5. Test a real query

Start the application again and type a brief request, for example:

```text
Explícame en dos líneas qué es una cláusula de guarda en Python
```

Check that:

- you receive a response from the model;
- a `request_id` appears;
- the logs show the model, tokens, and estimated cost;
- if the primary model fails in a recoverable way, a fallback is attempted.

With `ollama,gemini,offline`, the first response will normally be local and
will not consume Gemini quota. `/modelo` shows the provider, the model, and
the latency; `/estado` adds tokens and accumulated cost.

The default model is `gemma3:4b`. On the reference hardware it uses about
2.9 GB of VRAM and responds in ~0.6-2.2 s when warm for simple questions; a
5-step diagnosis takes ~6-10 s. The first load takes ~9-14 s.
`OLLAMA_NUM_CTX` and `OLLAMA_NUM_PREDICT` bound context and output;
`OLLAMA_NUM_PREDICT=512` keeps latency under control. If you use a Qwen3
model, keep `OLLAMA_THINK=false`. The 4B Qwen3 models tested with this version
of Ollama may still show internal reasoning; verify the output before adopting
them.

To check the configurable personality, temporarily change the mode in `.env`
and restart:

```dotenv
PERSONALITY_MODE=codigo
```

The profile is loaded from `prompts/persona.yaml`. An invalid or incomplete
YAML produces an explicit startup error; no silent fallback profile is used.

The budget is configured with `LLM_BUDGET_USD` (default `$0.50`). It is a
local accumulated limit for the run, not a guarantee of free provider billing.

## 6. Review logs

Records are written to:

```text
logs/aethel.log
```

Linux/macOS:

```bash
tail -f logs/aethel.log
```

Windows PowerShell:

```powershell
Get-Content logs\aethel.log -Wait
```

Never paste the contents of `.env` or an API key into a report.

## Persistent memory and optional encryption

To encrypt messages and summaries in SQLite, generate a key once:

```bash
.venv/bin/python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Store it as `CONTEXT_ENCRYPTION_KEY` in `.env`, without publishing it or losing
it. When opening an existing database for the first time with a key, the
application migrates its plaintext texts to encrypted format. If another key is
used, or the key is removed after encrypting, startup stops to avoid corrupting
or misinterpreting the history.
You can also adjust:

```dotenv
CONTEXT_RETENTION_DAYS=30
```

During the session:

```text
/modelo
/estado
/memoria
/limpiar
```

`/limpiar` deletes the active session's memory from SQLite.

## 7. Troubleshooting

### Missing key

Verify that `.env` exists at the root, that `AI_API_KEY` is not empty, and
that you have not written the name as `API_KEY`.

### Error 401 or 403

The credential is not valid or does not have permissions. Revoke it if it was
exposed, create a new one, and update `.env`.

### Error 404, 503, or 504

The model may not be enabled or may be saturated. Keep the fallback models
configured and try again later.

### Budget exhausted

The application blocks new messages when accumulated spending reaches the
local limit. Restarting the application resets the current accumulator. To
change the limit, adjust `LLM_BUDGET_USD` in `.env`.

## 8. Safe shutdown

Type `salir`, `exit`, or `quit`. You can also use Ctrl+C or Ctrl+D. The
application releases the instance lock and restores the signal handlers before
terminating.

## 9. Initial evaluation 04.5

The full protocol is in [`evaluation-04.md`](./evaluation-04.md). To measure
latency and cost, use `/estado` after each response. Deterministic cases live
in `tests/test_evaluation_04.py`; tests with real models are recorded in the
results table of the evaluation document.

Before closing the phase, run:

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check src tests
.venv/bin/python -m mypy src tests
```

And check that the number of tests matches the documented number.
