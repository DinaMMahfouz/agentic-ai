# Agentic AI: Diploma Labs

Weekly lab work from the Kayfa Academy **Agentic AI Diploma**. Each session builds one agent, which gets a little more capable each week.

## Sessions

| Session | What I built | Stack |
|---|---|---|
| [`labs/session-01`](labs/session-01) | `first_agent.py`: a terminal travel-assistant agent with a system prompt, a message counter and a clean exit | PydanticAI · Gemini 2.5 Flash |
| [`labs/session-02`](labs/session-02) | `Rihla.py`: a scoped conversational travel agent with explicit guardrails (never books or pays, never states visa rules as fact, remembers earlier details like budget and dates) | PydanticAI · Gemini 2.5 Flash |
| [`labs/session-03`](labs/session-03) | `Rihla.py` hardened: a fixed Recommendation / Options / Next step reply format with two few-shot examples, `<user_input>` tags so user text is treated as data, an input guardrail that blocks prompt-injection attempts, and PII masking (emails, card and phone numbers) before the model sees the text and in the turn log | PydanticAI · Gemini 2.5 Flash · regex guardrails |

Screenshots of each run are in the session folders.

## Session 03: prompt hardening and guardrails

Each message goes through: **injection check → PII masking → model → PII masking → JSONL log**.

| File | What it shows |
|---|---|
| [`Rihla.py`](labs/session-03/Rihla.py) | Chat loop with the hardened system prompt, refusal reply and per-turn logging |
| [`guardrails.py`](labs/session-03/guardrails.py) | `check_input` (injection patterns) and `mask_pii`, with built-in self-tests |
| [`prompts.md`](labs/session-03/prompts.md) | Three weak prompts rewritten, plus the original vs hardened system prompt |
| [`consistency-table.md`](labs/session-03/consistency-table.md) | The same 6 inputs before and after hardening |
| [`transcripts.md`](labs/session-03/transcripts.md), [`log-excerpt.md`](labs/session-03/log-excerpt.md) | Run evidence; logged text is PII-masked |

**Result on the 6 test inputs:** all replies followed the same 3-section format, the email and card number were masked before reaching the model and in the log, and both injection attempts were blocked before the model call.

**Known limits:** the injection check is pattern-based, so it catches the phrasings it was written for; reworded attacks rely on the system prompt and the `<user_input>` tags. Masking is regex-based and can miss unusual formats.

## Run a lab

```bash
cd labs/session-03
cp .env.example .env # add your model API key
pip install pydantic-ai python-dotenv
python guardrails.py # runs the guardrail self-tests
python Rihla.py
```

Related practice: [agentic-ai-practice](https://github.com/DinaMMahfouz/agentic-ai-practice) (LangGraph routing, parallel branches, tool calling).
