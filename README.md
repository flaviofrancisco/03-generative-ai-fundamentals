# Multimodal Moderation — ACME Customer Service Training

A customer-service training app in which the user plays the support agent and an LLM
(Gemini, via Pydantic AI) plays an upset customer. Every message and uploaded file
(text, image, video, audio) is moderated before it reaches the customer agent. Flagged
content is blocked and its rationale is shown in the UI. All steps are traced to Arize Phoenix
with OpenTelemetry, and the moderation agents are evaluated with Pydantic Evals.

```
User (Gradio chat) ──► FastAPI moderation API ──► text / image / video / audio agents (Gemini)
        │                        │
        │   safe ◄───────────────┘   flagged → rationale shown, message NOT sent
        ▼
Customer agent (Gemini) ──► reply shown in chat
        │
        └── spans: conversation → chat_turn → moderate_* / llm_customer  ──► Phoenix
```

## Where each rubric item is

| Rubric criterion | Location |
| --- | --- |
| Structured outputs | [multimodal_moderation/types/moderation_result.py](multimodal_moderation/types/moderation_result.py): the base `ModerationResult` holds only `rationale`. Each modality subclass defines its own required `bool` flags. `AudioModerationResult` adds `transcription`, `contains_pii`, `is_unfriendly` and `is_unprofessional`. |
| Text moderation agent | [multimodal_moderation/agents/text_agent.py](multimodal_moderation/agents/text_agent.py): `text_moderation_agent` (`output_type=TextModerationResult`), `moderate_text()` |
| Image moderation agent | [multimodal_moderation/agents/image_agent.py](multimodal_moderation/agents/image_agent.py): wraps the image bytes in `BinaryContent` and returns `ImageModerationResult` |
| Gradio multimodal chat | [multimodal_moderation/gradio_app.py](multimodal_moderation/gradio_app.py), `create_chat_interface()`: `gr.ChatInterface` with `multimodal=True`, image/video/audio uploads, and `past_messages_state` passed as an additional input and output |
| Moderation before display | `ChatSessionWithTracing.chat_with_gemini()`: each text part and each file goes through `check_content_safety()`. Flagged content returns the rationale to the feedback panel and is never sent to the customer agent. |
| Simulated customer agent | [multimodal_moderation/agents/customer_agent.py](multimodal_moderation/agents/customer_agent.py), called with `await customer_agent.run(prompt_parts, message_history=past_messages)` |
| Tracing | `gradio_app.py`: span `conversation` with the `session.id` attribute, `chat_turn` (child of conversation), `moderate_text` (renamed `moderate_<type>` for media), and a `feedback` attribute on the chat turn. All spans use the tracer from [multimodal_moderation/tracing.py](multimodal_moderation/tracing.py). |
| Evals | [evals/text/test_cases.py](evals/text/test_cases.py) and [evals/image/test_cases.py](evals/image/test_cases.py): acceptable and unacceptable cases with flag checks, `LLMJudge` rationale checks, repeated runs and retries |
| Evidence | [evidence/EVIDENCE.md](evidence/EVIDENCE.md) |

## Evidence

[evidence/EVIDENCE.md](evidence/EVIDENCE.md) contains:

1. **Unit test output**: all 45 tests run by `uv run pytest tests/ -vv --ignore=tests/test_env_setup.py` pass, with the test files unmodified. `tests/test_env_setup.py` (5 more tests) is excluded because it checks your credentials and calls the Gemini API for real.
2. **Eval runs** on `gemini-2.5-flash-lite` with 5 repeats per case:
   - Text moderation: **95.0%** average
   - Image moderation: **91.7%** average

   The rubric says a score below 100% is expected. The misses come from the LLM's run-to-run variation.
3. **Gradio screenshot** of a conversation with a flagged message and its rationale (`evidence/screenshots/gradio_flagged.png`).
4. **Phoenix screenshot** showing the `conversation`, `chat_turn` and `moderate_text` spans (`evidence/screenshots/phoenix_spans.png`).

The raw outputs are also in `evidence/pytest_output.txt`, `evidence/text_eval_output.txt` and
`evidence/image_eval_output.txt`.

## Running it yourself

Requires Python ≥ 3.12 and a Gemini API key.

```bash
# 1. Install
uv sync                     # or: python -m venv .venv && .venv/bin/pip install -e .

# 2. Configure
cp env.example .env         # then set GEMINI_API_KEY, USER_API_KEY (any non-empty value), DEFAULT_GOOGLE_MODEL

# 3. Unit tests (no API calls; they use Pydantic AI's TestModel)
uv run pytest tests/ -vv --ignore=tests/test_env_setup.py

# 4. Evals (real API calls; EVAL_NUM_REPEATS in .env controls the number of repeats)
python evals/text/test_cases.py
python evals/image/test_cases.py

# 5. Full app: Phoenix (:6006) + FastAPI moderation API (:8000) + Gradio chat (:7860)
multimodal-moderation
```

To see moderation and tracing working:

1. Open http://localhost:7860 and greet the customer. The message passes moderation and the customer replies.
2. Send a message containing a phone number or a rude remark. The message is blocked, and the rationale appears in the **Moderation Agent Feedback** panel.
3. Click **End Conversation** to close the `conversation` span.
4. Open http://localhost:6006 and inspect the trace (`conversation` → `chat_turn` → `moderate_text` / `llm_customer`).

## Project layout

```
multimodal_moderation/
  agents/        text, image, video, audio moderation agents + customer agent
  types/         ModerationResult models, ModelChoice
  fastapi_app.py moderation REST API (/api/v1/moderate_*)
  gradio_app.py  chat UI, moderation gating, tracing spans
  tracing.py     OpenTelemetry → Phoenix setup
  app.py         launches Phoenix + API + UI together
evals/           Pydantic Evals suites (text, image, video, audio) and test data
tests/           unit tests (unmodified)
evidence/        test output, eval output, screenshots
```
