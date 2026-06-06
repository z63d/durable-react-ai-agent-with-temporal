# durable-react-ai-agent-with-temporal

Build a durable AI agent with Gemini and Temporal

https://ai.google.dev/gemini-api/docs/temporal-example

https://github.com/temporal-community/durable-react-agent-gemini

## usage

```
uv add temporalio google-genai httpx pydantic python-dotenv
```

```
temporal server start-dev
```

```
uv run python -m durable_agent_worker
```

```
uv run python -m start_workflow "are there any weather alerts for where I am?"
```
