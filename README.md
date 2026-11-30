# Agentic AI: Diploma Labs

Weekly lab work from the Kayfa Academy **Agentic AI Diploma**. Each session builds one agent, which gets a little more capable each week.

## Sessions

| Session | What I built | Stack |
|---|---|---|
| [`labs/session-01`](labs/session-01) | `first_agent.py`: a terminal travel-assistant agent with a system prompt, a message counter and a clean exit | PydanticAI · Gemini 2.5 Flash |
| [`labs/session-02`](labs/session-02) | `Rihla.py`: a scoped conversational travel agent with explicit guardrails (never books or pays, never states visa rules as fact, remembers earlier details like budget and dates) | PydanticAI · Gemini 2.5 Flash |

Screenshots of each run are in the session folders.

## Run a lab

```bash
cd labs/session-02
cp .env.example .env      # add your model API key
pip install pydantic-ai python-dotenv
python Rihla.py
```

Related practice: [agentic-ai-practice](https://github.com/DinaMMahfouz/agentic-ai-practice) (LangGraph routing, parallel branches, tool calling).
