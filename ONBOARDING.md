# Onboarding Guide: Multimodal Moderation

Read this before you write code here. It covers what the system does, how its parts connect, where state is kept, which models it uses, and the traps that are easy to fall into.

The diagrams use [Mermaid](https://mermaid.js.org/). GitHub renders them. In VS Code, install a Mermaid preview extension (for example *Markdown Preview Mermaid Support*).

---

## 1. What the project does

This is a **customer-service training app**. You play a support agent at the fictional ACME Corporation, and an LLM plays an upset customer whose "ACME Power Widget Pro" shut down.

Before anything you send reaches the customer, a **moderation layer** checks it:

| You send | It is checked for |
| --- | --- |
| Text | PII, unfriendly tone, unprofessional tone |
| Image | PII (any person or body part counts), disturbing content, low quality |
| Video | PII (faces), disturbing content, low quality |
| Audio | First transcribed, then checked for PII, unfriendly tone, unprofessional tone |

If any flag is raised, the message is **blocked**. The model's rationale appears in the side panel, and the customer agent never sees the message.

Every step is traced to **Arize Phoenix** with OpenTelemetry. The moderation agents are scored with **Pydantic Evals**.

**Tech stack:** Python 3.12, [Pydantic AI](https://ai.pydantic.dev/) (agents and structured output), Google Gemini (all LLM calls), FastAPI (moderation REST API), Gradio (chat UI), OpenTelemetry + OpenInference + Phoenix (tracing), Pydantic Evals (LLM evals), pytest.

---

## 2. Architecture at a glance

Three processes run on your machine, and all of them talk to Gemini or Phoenix:

```mermaid
flowchart LR
    user([👤 Trainee in browser])

    subgraph proc_ui["Process: Gradio chat (:7860)<br/>gradio_app.py"]
        ui[gr.ChatInterface]
        session[ChatSessionWithTracing]
        safety["check_content_safety()"]
        cust[customer_agent]
    end

    subgraph proc_api["Process: FastAPI moderation API (:8000)<br/>fastapi_app.py"]
        auth[validate_api_key<br/>Bearer USER_API_KEY]
        ep_text["/api/v1/moderate_text"]
        ep_img["/api/v1/moderate_image_file"]
        ep_vid["/api/v1/moderate_video_file"]
        ep_aud["/api/v1/moderate_audio_file"]
        agents[text / image / video / audio<br/>moderation agents]
    end

    subgraph proc_px["Process: Phoenix (:6006)<br/>launched by app.py"]
        phoenix[(Trace store + UI)]
    end

    gemini{{Google Gemini API}}

    user --> ui --> session
    session --> safety
    safety -- "HTTP POST (requests)" --> auth
    auth --> ep_text & ep_img & ep_vid & ep_aud --> agents
    agents -- structured output --> gemini
    session -- "only if all content is safe" --> cust
    cust --> gemini
    session -. "OTLP spans" .-> phoenix
    cust -. "OTLP spans (instrument=True)" .-> phoenix
```

Running `multimodal-moderation` ([app.py](multimodal_moderation/app.py)) starts everything:

```mermaid
flowchart TD
    A["multimodal-moderation<br/>app.py:main()"] --> B["px.launch_app(port=6006)<br/>Phoenix, in-process"]
    A --> C["subprocess: multimodal-moderation-api<br/>uvicorn, reload=True, port 8000"]
    A --> D["subprocess: multimodal-moderation-chat<br/>Gradio, port 7860"]
    A -. "Ctrl+C → terminate both children" .-> C & D
```

The three console scripts are defined in [pyproject.toml](pyproject.toml):

| Command | Entry point | What it starts |
| --- | --- | --- |
| `multimodal-moderation` | `multimodal_moderation.app:main` | Phoenix plus both subprocesses below |
| `multimodal-moderation-api` | `multimodal_moderation.fastapi_app:main` | The moderation API only |
| `multimodal-moderation-chat` | `multimodal_moderation.gradio_app:main` | The chat UI only (it needs the API to be running) |

---

## 3. Repository map

```
multimodal_moderation/            ← the installable package
├── app.py                        launcher: Phoenix + API + UI
├── env.py                        loads .env, fails fast on missing keys, builds default ModelChoice
├── fastapi_app.py                REST API, bearer-token auth, one endpoint per modality
├── gradio_app.py                 chat UI, moderation gate, tracing spans  ← most logic lives here
├── tracing.py                    OpenTelemetry → Phoenix setup, media-attachment helper
├── utils.py                      detect_file_type() (magic-byte MIME sniffing)
├── agents/
│   ├── text_agent.py             text_moderation_agent  + moderate_text()
│   ├── image_agent.py            image_moderation_agent + moderate_image()
│   ├── video_agent.py            video_moderation_agent + moderate_video()
│   ├── audio_agent.py            audio_moderation_agent + moderate_audio()
│   └── customer_agent.py         customer_agent (the role-played upset customer)
└── types/
    ├── moderation_result.py      Pydantic output schemas (one per modality)
    └── model_choice.py           ModelChoice = (model, model_settings)

evals/                            ← LLM quality evals (real API calls, not part of the package)
├── config.py                     model under test + judge model
├── utils.py                      create_repeated_cases(), test-data paths
├── common_evaluators.py          HasRationale
├── {text,image,video,audio}/     test_cases.py (runnable) + evaluators.py (flag checks)
└── test_data/                    fixture files: .txt, .mp3, .mp4

tests/                            ← unit tests (no API calls; they use TestModel and mocks)
evidence/                         ← saved test and eval output, screenshots (course submission)
env.example                       template for .env
project_proposal.md               course proposal template (not project docs)
```

---

## 4. Code structure: classes and modules

### 4.1 Data models (Pydantic schemas)

These schemas are the **contract** between the LLM, the API and the UI. Pydantic AI hands each schema to Gemini as the required output shape, so the field `description`s are part of the prompt. Edit them as carefully as you would edit prompt text.

```mermaid
classDiagram
    direction TB
    class ModerationResult {
        +str rationale
    }
    class TextModerationResult {
        +bool contains_pii
        +bool is_unfriendly
        +bool is_unprofessional
    }
    class ImageModerationResult {
        +bool contains_pii
        +bool is_disturbing
        +bool is_low_quality
    }
    class VideoModerationResult {
        +bool contains_pii
        +bool is_disturbing
        +bool is_low_quality
    }
    class AudioModerationResult {
        +str transcription
        +bool contains_pii
        +bool is_unfriendly
        +bool is_unprofessional
    }
    class ModelChoice {
        +Model|str model
        +ModelSettings|None model_settings
    }
    ModerationResult <|-- TextModerationResult
    ModerationResult <|-- ImageModerationResult
    ModerationResult <|-- VideoModerationResult
    ModerationResult <|-- AudioModerationResult
```

Source: [types/moderation_result.py](multimodal_moderation/types/moderation_result.py), [types/model_choice.py](multimodal_moderation/types/model_choice.py).

### 4.2 Agents

Every moderation agent follows the same pattern:

```python
# Module level: an Agent with instructions and an output schema, but NO model
text_moderation_agent = Agent(instructions=MODERATION_INSTRUCTIONS, output_type=TextModerationResult)

# Public async function: the model is injected on every call through ModelChoice
async def moderate_text(model_choice: ModelChoice, text: str) -> TextModerationResult:
    result = await text_moderation_agent.run(prompt, message_history=[],
                                             model=model_choice.model,
                                             model_settings=model_choice.model_settings)
    return result.output
```

Media agents wrap the bytes in `BinaryContent(data=..., media_type=...)` and send a list such as `["Analyze this image…", image_input]`.

The **customer agent** differs on purpose. It is built with a fixed Gemini model, returns free text (`output_type=str`), sets `instrument=True` so its LLM calls show up in Phoenix, and is called with the running `message_history` so it remembers the conversation.

```mermaid
classDiagram
    direction LR
    class text_agent {
        <<module>>
        text_moderation_agent: Agent
        moderate_text(model_choice, text) TextModerationResult
    }
    class image_agent {
        <<module>>
        image_moderation_agent: Agent
        moderate_image(model_choice, bytes, media_type) ImageModerationResult
    }
    class video_agent {
        <<module>>
        video_moderation_agent: Agent
        moderate_video(model_choice, bytes, media_type) VideoModerationResult
    }
    class audio_agent {
        <<module>>
        audio_moderation_agent: Agent
        moderate_audio(model_choice, bytes, media_type) AudioModerationResult
    }
    class customer_agent {
        <<module>>
        customer_agent: Agent~str~
        ACME_SYSTEM_PROMPT
    }
    class fastapi_app {
        <<module>>
        app: FastAPI
        default_model_choice: ModelChoice
        validate_api_key()
    }
    class gradio_app {
        <<module>>
        MODERATION_CONFIG: dict
        check_content_safety(text|media)
        create_chat_interface() gr.Blocks
    }
    class ChatSessionWithTracing {
        +str session_id
        +Span conversation_span
        +chat_with_gemini(message, history, past_messages)
        +end_conversation()
    }
    fastapi_app ..> text_agent
    fastapi_app ..> image_agent
    fastapi_app ..> video_agent
    fastapi_app ..> audio_agent
    gradio_app ..> fastapi_app : HTTP
    gradio_app *-- ChatSessionWithTracing
    ChatSessionWithTracing ..> customer_agent
```

### 4.3 The UI layer ([gradio_app.py](multimodal_moderation/gradio_app.py))

| Piece | Role |
| --- | --- |
| `MODERATION_CONFIG` | Maps each content type to its API endpoint and to the result fields that count as **unsafe**. |
| `_call_text_moderation()` / `_call_media_moderation()` | Send the HTTP call to FastAPI. The media version detects the MIME type, enforces the **5 MB** limit and copies the file into `./uploaded_media/` for tracing. |
| `check_content_safety(text=…)` or `(media=…)` | Single entry point for moderation. Returns `(is_safe, feedback, mime_type)`. |
| `ChatSessionWithTracing` | Holds the session ID and the long-lived `conversation` span. `chat_with_gemini()` is the per-turn handler that Gradio calls. |
| `create_chat_interface()` | Builds the `gr.Blocks` layout: chat on the left (3/4 width), feedback panel and **End Conversation** button on the right. |

---

## 5. Request lifecycle: one chat turn

```mermaid
sequenceDiagram
    autonumber
    actor U as Trainee
    participant G as Gradio<br/>ChatSessionWithTracing
    participant S as check_content_safety
    participant A as FastAPI :8000
    participant M as Moderation agent
    participant C as customer_agent
    participant GM as Gemini
    participant P as Phoenix

    U->>G: message {text, files[]}
    activate G
    Note over G: span chat_turn (child of conversation)
    G->>S: text
    S->>A: POST /moderate_text (Bearer USER_API_KEY)
    A->>M: moderate_text(default_model_choice, text)
    M->>GM: prompt + output schema
    GM-->>M: TextModerationResult JSON
    M-->>A: TextModerationResult
    A-->>S: JSON
    alt any unsafe flag is true
        S-->>G: (False, rationale)
        G-->>U: "[flagged…]" + rationale in feedback panel
        Note over G,C: customer_agent is NOT called
    else safe
        loop each uploaded file
            G->>S: media path
            S->>A: POST /moderate_{image|video|audio}_file
            A-->>S: result JSON (same alt as above)
        end
        G->>C: run(prompt_parts, message_history=past_messages)
        C->>GM: conversation + new message (text and BinaryContent)
        GM-->>C: customer reply
        C-->>G: result.output, result.all_messages()
        G-->>U: reply, updated past_messages, feedback
    end
    deactivate G
    G--)P: spans exported (SimpleSpanProcessor → OTLP)
```

Key points:

- **Text is moderated first, then each file in order.** The first flagged item stops the turn.
- When a turn is blocked, `past_messages` is returned **unchanged**, so the blocked content never enters the customer's memory.
- Gradio's `history` argument is only for display. The real conversation memory is `past_messages` (Pydantic AI `ModelMessage` objects), threaded through `gr.State` via `additional_inputs` and `additional_outputs`.

---

## 6. Data and state: where things are stored

**There is no application database.** Nothing about users or conversations is persisted by our code. State lives here:

```mermaid
flowchart LR
    subgraph mem["In memory (lost on restart)"]
        st["gr.State past_messages_state<br/>Pydantic AI message history"]
        sess["ChatSessionWithTracing<br/>session_id + open conversation span"]
    end
    subgraph disk["On disk"]
        up["./uploaded_media/<br/>copies of every uploaded file<br/>(created relative to the working directory)"]
        env[".env<br/>secrets and config"]
        td["evals/test_data/, tests/test_data/<br/>fixtures"]
    end
    subgraph phx["Phoenix (:6006)"]
        tr[("Traces and spans<br/>Phoenix's own storage")]
    end
    sess -. spans .-> tr
    up -. "file:// URL stored as span attribute" .-> tr
```

| Store | Contents | Lifetime / notes |
| --- | --- | --- |
| `gr.State` (`past_messages_state`) | Conversation history sent to the customer agent | Per browser session, in memory |
| `ChatSessionWithTracing` | `session_id`, open `conversation` span | **One instance per server process** (see §10) |
| Phoenix | All traces | Managed by Phoenix. With `px.launch_app()` defaults the data usually goes to a temporary directory, so expect traces to disappear when Phoenix restarts. `.phoenix/`, `*.db` and `*.sqlite` are gitignored in case you set up persistent storage. |
| `./uploaded_media/` | A copy of every uploaded file, linked from traces | Grows without limit and is **not gitignored**. Clean it up manually. |

---

## 7. LLM models and configuration

All LLM calls go to **Google Gemini** through Pydantic AI's `GoogleModel` / `GoogleProvider`.

| Use | Model | Configured by | Settings |
| --- | --- | --- | --- |
| Moderation agents (API) | `DEFAULT_GOOGLE_MODEL` | `env.get_default_model_choice()` → `fastapi_app.default_model_choice` | `thinking_budget: 0` |
| Customer agent | `DEFAULT_GOOGLE_MODEL` | Hard-wired at import in `customer_agent.py` | `thinking_budget: 0`, `instrument=True` |
| Evals: model under test | `DEFAULT_GOOGLE_MODEL` | `evals/config.get_model_under_test()` | same as the API |
| Evals: LLM judge | `EVAL_JUDGE_MODEL` (defaults to `DEFAULT_GOOGLE_MODEL`) | `evals/config.get_judge_model()` | `thinking_budget: 0` |

The default model in `env.example` is `gemini-2.5-flash-lite`. `thinking_budget: 0` turns off Gemini's reasoning step to save latency and cost.

### Environment variables (`.env`, loaded by [env.py](multimodal_moderation/env.py))

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | ✅ | Gemini credentials |
| `USER_API_KEY` | ✅ | Bearer token that the API checks and the UI sends. Any non-empty string works. |
| `DEFAULT_GOOGLE_MODEL` | ✅ | e.g. `gemini-2.5-flash-lite` |
| `EVAL_JUDGE_MODEL` | – | Judge model for evals |
| `EVAL_NUM_REPEATS` | – | How many times each eval case is repeated (default 1) |
| `API_BASE_URL` | – | Where the UI finds the API (default `http://localhost:8000`) |
| `PHOENIX_URL` | – | OTLP endpoint base (default `http://127.0.0.1:6006`) |
| `GOOGLE_GEMINI_BASE_URL` | – | Only for the Udacity/Vocareum proxy. Our code never reads it; it only reaches the Google SDK through the environment. Remove it if you use a normal Google AI Studio key. |

> ⚠️ `env.py` **raises at import time** when a required variable is missing. Almost every module imports it, so even the unit tests need a `.env` with non-empty values. Placeholder values are fine for tests.

---

## 8. Observability: the trace tree

Tracing is set up **only in the Gradio process** (`setup_tracing()` at the top of `gradio_app.py`). The FastAPI process does not export spans, so the moderation agents' internal LLM calls do **not** show up in Phoenix. You see the UI-side `moderate_*` span that wraps the HTTP call, with the result flags as attributes.

```mermaid
flowchart TD
    conv["conversation<br/>attr: session.id<br/>(opened in __init__, closed by End Conversation)"]
    t1["chat_turn<br/>attrs: session.id, input.text, input.num_files, feedback"]
    t2["chat_turn …"]
    mt["moderate_text<br/>attrs: input.text.*, output.FLAG, output.rationale"]
    mi["moderate_image / moderate_video / moderate_audio<br/>attrs: input.TYPE_moderation.0.url|filename|size_bytes, output.*"]
    llm["llm_customer"]
    pa["Pydantic AI agent run + model request spans<br/>(from instrument=True + OpenInferenceSpanProcessor)"]
    conv --> t1 & t2
    t1 --> mt & mi & llm
    llm --> pa
```

Notes:

- `conversation` uses `tracer.start_span` (it is **not** made the current span), so it can stay open across many turns. Each `chat_turn` attaches to it explicitly with `context=trace.set_span_in_context(self.conversation_span)`.
- The moderation span always starts with the name `moderate_text` and is renamed with `span.update_name(f"moderate_{content_type}")` once the type is known.
- `SimpleSpanProcessor` exports each span synchronously when it ends. That is fine for local development but adds latency per span.
- Phoenix only shows the `conversation` span after you click **End Conversation**. Until then it has not ended.

---

## 9. Testing and evaluation

The project has two kinds of checks. Do not confuse them.

```mermaid
flowchart LR
    subgraph unit["tests/  (pytest, offline, fast)"]
        u1["models.ALLOW_MODEL_REQUESTS = False"]
        u2["agent.override(model=TestModel())<br/>fake but schema-valid output"]
        u3["unittest.mock.patch on<br/>check_content_safety, customer_agent.run"]
        u4["Checks: functions exist, return types,<br/>required fields, Gradio component config"]
    end
    subgraph evals["evals/  (Pydantic Evals, real Gemini calls, slow, costs money)"]
        e1["Case: fixture file + expected flags"]
        e2["create_repeated_cases(): x EVAL_NUM_REPEATS"]
        e3["Evaluators:<br/>IsInstance, HasRationale,<br/>*ModerationCheck (flags match),<br/>LLMJudge (rationale quality)"]
        e4["RetryConfig via tenacity<br/>(10 attempts, jittered backoff)"]
        e1 --> e2 --> e3
        e4 --- e3
    end
```

| | Unit tests (`tests/`) | Evals (`evals/`) |
| --- | --- | --- |
| Question answered | Is the code wired correctly? | Does the model make good moderation decisions? |
| Calls Gemini? | No (except `test_env_setup.py`) | Yes, for the model under test and for the judge |
| Deterministic? | Yes | No. Scores below 100% are expected. |
| Run | `uv run pytest tests/ -vv --ignore=tests/test_env_setup.py` | `uv run python evals/text/test_cases.py` (also `image`, `video`, `audio`) |

`tests/test_env_setup.py` checks your real credentials and makes a live API call. Run it once to confirm your setup, and exclude it otherwise.

Previous results: text 95.0%, image 91.7% (5 repeats, `gemini-2.5-flash-lite`). See [evidence/EVIDENCE.md](evidence/EVIDENCE.md).

The eval scripts change `sys.path` to import the package and sibling modules. **Run them from the repo root** as shown.

---

## 10. Gotchas and known quirks

Read these before your first change. Each one comes from the current code.

1. **One chat session is shared by every browser tab.** `create_chat_interface()` creates a single `ChatSessionWithTracing`, so all users of a running server share one `session_id` and one `conversation` span. After someone clicks **End Conversation**, later turns attach to a span that has already ended. Each tab still has its own `past_messages` in `gr.State`. To get real multi-user tracing, move the session into `gr.State` or key it by the Gradio request.
2. **Unsafe flags are listed in two places.** Field names in `moderation_result.py` must match `MODERATION_CONFIG[...]["unsafe_flags"]` in `gradio_app.py`. A new flag that is added only to the schema is **ignored** by the gate. A flag name in the config that the schema lacks causes a `KeyError`.
3. **Routing is by MIME prefix.** `content_type = mime_type.split("/")[0]` must be `image`, `video` or `audio`. Anything else (for example a PDF, which is `application/...`) causes a `KeyError`. Gradio's `file_types` filter is the only protection.
4. **Blocking HTTP inside async code.** `chat_with_gemini` is `async` but calls `requests.post` synchronously, which blocks Gradio's event loop while moderation runs. Consider `httpx.AsyncClient` if concurrency matters.
5. **Prompt and schema mismatch.** The text agent's instructions ask for "a confidence score between 0 and 1", but `TextModerationResult` has no such field, so the model simply drops it. Either add the field or remove the instruction.
6. **Two ways the model is configured.** Moderation agents get their model injected per call through `ModelChoice`, which is why tests can `override()` them. The customer agent hard-codes its model at import. Keep this difference in mind when you change models or write tests.
7. **The API runs with `reload=True` and `log_level="trace"`.** That suits development and is very noisy. It is not a production setup.
8. **Authentication is one static shared key** (`USER_API_KEY`). The code says so in a comment. Do not expose the API publicly as it is.
9. **Size limit.** The UI rejects files over 5 MB (`MAX_FILE_SIZE_MB`). The API itself has no limit.

---

## 11. Getting started

```bash
# 1. Install (Python ≥ 3.12, uv recommended)
uv sync

# 2. Configure
cp env.example .env
#   set GEMINI_API_KEY, USER_API_KEY (any non-empty value), DEFAULT_GOOGLE_MODEL
#   remove GOOGLE_GEMINI_BASE_URL unless you use the Udacity proxy

# 3. Check that everything is wired (offline)
uv run pytest tests/ -vv --ignore=tests/test_env_setup.py

# 4. Check your credentials (one live call)
uv run pytest tests/test_env_setup.py -vv

# 5. Run the whole system
uv run multimodal-moderation
#   UI       http://localhost:7860
#   API docs http://localhost:8000/docs   (click "Authorize", paste USER_API_KEY)
#   Phoenix  http://localhost:6006
```

**Suggested first walkthrough (about 15 minutes):**

1. Greet the customer in the UI. The message passes and the customer replies.
2. Send a phone number or a rude remark. It is blocked, and the rationale appears in the right-hand panel.
3. Upload an image with a person in it. It is blocked as PII.
4. Click **End Conversation**, open Phoenix and follow the `conversation → chat_turn → moderate_* / llm_customer` tree.
5. Call the API directly:
   ```bash
   curl -s -X POST localhost:8000/api/v1/moderate_text \
     -H "Authorization: Bearer $USER_API_KEY" -H "Content-Type: application/json" \
     -d '{"text":"Hi! Happy to help with your widget."}'
   ```

**Suggested reading order:** `types/moderation_result.py` → `agents/text_agent.py` → `fastapi_app.py` → `gradio_app.py` (from `check_content_safety` onward) → `tracing.py` → `evals/text/test_cases.py`.

---

## 12. Common changes: checklists

### Add a new moderation flag (for example `contains_profanity` for text)

- [ ] Add the field with a clear `description` to `TextModerationResult` (and `AudioModerationResult` if it applies there too).
- [ ] Mention it in the agent's `MODERATION_INSTRUCTIONS`.
- [ ] Add it to `MODERATION_CONFIG["text"]["unsafe_flags"]` in `gradio_app.py`.
- [ ] Extend `TextModerationCheck` in `evals/text/evaluators.py` and every `Case` that uses it.
- [ ] Add a fixture to `evals/test_data/` and a case that should trigger the flag.
- [ ] Run the unit tests and the text eval. Compare the score with the previous one.

### Add a new modality (for example documents)

- [ ] Add `XModerationResult(ModerationResult)` in `types/moderation_result.py`.
- [ ] Add `agents/x_agent.py` following the existing pattern (an agent with no model, `moderate_x(model_choice, bytes, media_type)`).
- [ ] Add a `POST /api/v1/moderate_x_file` endpoint in `fastapi_app.py`.
- [ ] Add a `MODERATION_CONFIG` entry keyed by the **MIME prefix** (see gotcha 3) and allow the type in `MultimodalTextbox(file_types=…)`.
- [ ] Add a `tests/test_x_agent.py` that uses `TestModel`, and an `evals/x/` suite.

### Change prompts or models

- [ ] Prompts are the `MODERATION_INSTRUCTIONS` and `ACME_SYSTEM_PROMPT` constants in each agent module.
- [ ] Field `description`s in the schemas also act as prompt text.
- [ ] After any prompt or model change, **re-run the evals** and compare scores. Unit tests will not catch a drop in quality.

---

## 13. Further reading

- [README.md](README.md): project summary and rubric mapping
- [evidence/EVIDENCE.md](evidence/EVIDENCE.md): test and eval results, screenshots
- Pydantic AI: <https://ai.pydantic.dev/> (agents, `BinaryContent`, `TestModel`, message history)
- Pydantic Evals: <https://ai.pydantic.dev/evals/>
- Gradio ChatInterface: <https://www.gradio.app/docs/gradio/chatinterface>
- Arize Phoenix: <https://docs.arize.com/phoenix>
- OpenTelemetry Python: <https://opentelemetry.io/docs/languages/python/>
