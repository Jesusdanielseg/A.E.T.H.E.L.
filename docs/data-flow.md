# A.E.T.H.E.L. Data Flow

**Version:** 0.3.0 | **Phase:** 04

## 1. Actual flow of a request

```mermaid
sequenceDiagram
    participant U as User
    participant I as CLI
    participant C as Controller
    participant P as Budget
    participant M as ContextManager
    participant S as SQLite
    participant R as LLMRouter
    participant O as Ollama
    participant G as Gemini
    participant F as Offline

    U->>I: Message
    I->>C: MensajeEntrada(contenido, origen)
    C->>C: Validate text and resolve ping
    alt ping
        C-->>I: local pong
    else normal message
        C->>P: verificar_disponibilidad()
        C->>M: build_prompt(texto)
        M->>M: system prompt + summary + window
        C->>M: add_message("user", texto)
        M->>S: persist sanitized turn
        C->>R: generar_respuesta(prompt)
        alt Ollama available
            R->>O: POST /api/generate (think=false)
            O-->>R: text + tokens
        else Ollama fails
            R->>G: generar_respuesta(prompt)
            G-->>R: text + tokens + cost
        else no providers
            R->>F: deterministic response
            F-->>R: text
        end
        R-->>C: RespuestaLLM
        C->>P: registrar_uso(respuesta)
        C->>M: add_message("assistant", texto)
        M->>M: compact if needed
        M->>S: persist summary and turn
        C-->>I: RespuestaSalida(request_id, texto)
        I-->>U: Display response
    end
```

## 2. Provider order

The order is controlled by `LLM_PROVIDER_ORDER`. The default value is:

```dotenv
LLM_PROVIDER_ORDER=ollama,gemini,offline
```

- `ollama`: primary local provider. It does not require an API key or send data
  to the cloud. `OLLAMA_THINK=false` is recommended for Qwen3 models.
- `gemini`: cloud fallback if `AI_API_KEY` is present and the provider is in
  the order.
- `offline`: deterministic last resort, without network.

## 3. Budget, latency, and cost

`GestorPresupuesto` accumulates tokens and cost during the run. The limit is
read from `LLM_BUDGET_USD` and checked before each request. Ollama records
tokens and zero cost; Gemini calculates the estimated cost according to its
rates.

`LLMRouter` keeps the last provider, model, and latency. The CLI exposes them
with `/modelo` and `/estado`. These data are the basis for measuring evaluation
04.5.

## 4. Context and retention

The active window is kept in RAM and persisted in SQLite. When it exceeds the
limit, part of it is summarized and the summary is kept along with recent
messages. Retention deletes old archived sessions and their messages.

## 5. Future flow (not implemented)

Tool integration, permission validation, local execution, voice, long-term
memory, and token streaming belong to later phases. They must not be assumed
available based on this document.
