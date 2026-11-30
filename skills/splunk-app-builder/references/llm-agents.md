---
name: llm-agents
description: Embedding an LLM agent in a Splunk app using the public splunklib.ai SDK — provider-agnostic (OpenAI/Anthropic/Google/Ollama), BYO API key, structured output, local tools, security, packaging.
---

# LLM Agents with `splunklib.ai`

## What it is

`splunklib.ai` is the public, provider-agnostic LLM agent layer in the Splunk Python SDK. It runs *inside* another extension point — typically a modular input or custom search command — and is not a standalone extension point. The user brings their own API key and LLM provider.

---

## Prerequisites

Install the base SDK plus a provider extra into your app's `bin/lib/` directory:

```bash
uv pip install --target bin/lib/ "splunk-sdk[openai]"      # OpenAI and compatible APIs (incl. Ollama via OpenAI protocol)
uv pip install --target bin/lib/ "splunk-sdk[anthropic]"   # Anthropic API (incl. Ollama via Anthropic protocol)
uv pip install --target bin/lib/ "splunk-sdk[google]"      # Google Gemini / Vertex AI
```

> Extras confirmed in [pyproject.toml](https://github.com/splunk/splunk-sdk-python/blob/develop/pyproject.toml). The base `splunk-sdk` package has no LLM provider dependencies — you must install at least one provider extra.
>
> Python >=3.13 is required by `splunklib.ai` (enforced at import time with `ImportError`).

The API key must be stored in the **encrypted credential store** (see `security.md`), never hardcoded in a conf file or Python script.

---

## Basic usage

```python
import asyncio
from splunklib.ai import Agent, OpenAIModel
from splunklib.ai.messages import HumanMessage

model = OpenAIModel(
    model="gpt-4o-mini",
    base_url="https://api.openai.com/v1",
    api_key=api_key,   # retrieved from StoragePasswords at runtime
)

async def run():
    async with Agent(
        model=model,
        system_prompt="You are a helpful Splunk analyst.",
        service=service,   # splunklib.client.Service — from self.service in a modinput
    ) as agent:
        result = await agent.invoke([HumanMessage(content="Summarize today's errors.")])
        return result.final_message.content

output = asyncio.run(run())
```

`asyncio.run()` is the simplest entry point from synchronous modular input code (`stream_events` is sync by default).

---

## Supported providers

| Provider | Class | Notes |
|---|---|---|
| OpenAI (and compatible APIs) | `OpenAIModel` | Pass any `base_url`; works with Ollama, local servers, proxy gateways |
| Anthropic | `AnthropicModel` | Direct Anthropic API |
| Google Gemini | `GoogleModel` | Gemini API (`api_key` only) or Vertex AI (`project` + credentials) |
| Self-hosted via Ollama | `OpenAIModel` or `AnthropicModel` | Point `base_url` at the Ollama server URL |

---

## `invoke` vs `invoke_with_data`

| Method | When to use |
|---|---|
| `agent.invoke([HumanMessage(...)])` | Plain conversational messages; trusted input |
| `agent.invoke_with_data(instructions=..., data=...)` | Passing untrusted/external data; separates instructions from data to reduce prompt injection risk |

```python
result = await agent.invoke_with_data(
    instructions="Analyze this log and classify the error severity.",
    data=raw_log_text,   # untrusted external data kept separate from instructions
)
```

---

## Local tools (custom functions the LLM can call)

Create `bin/tools.py` in your app:

```python
from splunklib.ai.registry import ToolRegistry, ToolContext
from splunklib.results import JSONResultsReader

registry = ToolRegistry()

@registry.tool()
def search_errors(ctx: ToolContext) -> list[str]:
    """Return the last 10 error messages from the main index."""
    stream = ctx.service.jobs.oneshot(
        "search index=main log_level=ERROR | head 10 | table _raw",
        output_mode="json",
    )
    return [r["_raw"] for r in JSONResultsReader(stream) if isinstance(r, dict)]

if __name__ == "__main__":
    registry.run()
```

Enable local tools in the Agent:

```python
from splunklib.ai.tool_settings import ToolSettings

async with Agent(
    model=model,
    service=service,
    system_prompt="...",
    tool_settings=ToolSettings(local=True),
) as agent:
    result = await agent.invoke([HumanMessage(content="What errors happened today?")])
```

---

## Structured output (Pydantic)

```python
from pydantic import BaseModel
from typing import Literal

class Analysis(BaseModel):
    severity: Literal["critical", "high", "medium", "low"]
    summary: str

async with Agent(
    model=model,
    service=service,
    system_prompt="You classify Splunk alerts.",
    output_schema=Analysis,
) as agent:
    result = await agent.invoke_with_data(
        instructions="Classify this alert.",
        data=alert_text,
    )
    analysis = result.structured_output
    event = Event()
    event.data = json.dumps({"severity": analysis.severity, "summary": analysis.summary})
    ew.write_event(event)
```

---

## Conversation history (`InMemoryStore`)

```python
from splunklib.ai.conversation_store import InMemoryStore

async with Agent(
    model=model,
    service=service,
    system_prompt="...",
    conversation_store=InMemoryStore(),
) as agent:
    await agent.invoke([HumanMessage(content="My name is Alice.")])
    result = await agent.invoke([HumanMessage(content="What's my name?")])
    # result.final_message.content == "Alice"
```

`InMemoryStore` is scoped to the `Agent` context manager. For persistence across invocations, implement a custom store backed by a KV Store collection.

---

## Built-in security

| Feature | Default | Notes |
|---|---|---|
| System-prompt hardening | Always on | Injection-resistance rules appended to every agent's system prompt automatically |
| `invoke_with_data` separation | Opt-in | Use when passing any externally-sourced data |
| `detect_injection(text)` | Opt-in | Scan user input before passing to the agent |
| `truncate_input(text)` | Opt-in | Cap input length before passing to the agent |

```python
from splunklib.ai import detect_injection, truncate_input

if detect_injection(user_input):
    raise ValueError("Potential prompt injection detected.")
safe_input = truncate_input(user_input)
```

See `security.md` for credential storage, capability gating, and audit logging guidance.

---

## Default limits

| Limit | Default | Override via |
|---|---|---|
| Max tokens | 200,000 | `AgentLimits(max_tokens=...)` |
| Max steps | 100 | `AgentLimits(max_steps=...)` |
| Timeout | 600 seconds per invoke | `AgentLimits(timeout=...)` |
| Structured output retries | 3 per invoke | `AgentLimits(max_structured_output_retries=...)` |

```python
from splunklib.ai.limits import AgentLimits

async with Agent(
    model=model,
    service=service,
    system_prompt="...",
    limits=AgentLimits(max_tokens=50_000, timeout=60.0),
) as agent:
    ...
```

---

## Packaging notes

### Vendor dependencies into `bin/lib/`

```bash
uv pip install --target bin/lib/ "splunk-sdk[openai]"
```

Deps not in `bin/lib/` will `ImportError` inside Splunk even if they are installed in your dev virtualenv.

### AppInspect known issues with the OpenAI package

AppInspect flags `bin/lib/openai/helpers/microphone.py` from the `openai` package. Add `--exclude='bin/lib/openai/helpers/microphone.py'` to the canonical `gtar` packaging command in [exporting.md § Building the tarball](exporting.md#building-the-tarball).

### CA trust store SSL workaround

If you see SSL certificate errors inside Splunk, the `SSL_CERT_FILE` environment variable may point to a path that doesn't exist on the target instance:

```python
import os

CA_TRUST_STORE = "/opt/splunk/openssl/cert.pem"
if os.environ.get("SSL_CERT_FILE") == CA_TRUST_STORE and not os.path.exists(CA_TRUST_STORE):
    os.environ["SSL_CERT_FILE"] = ""
```

Add this block near the top of your script, before any network calls.

---

## Gotchas

- **`asyncio.run()` from sync code:** `stream_events` in a modular input is synchronous — `asyncio.run()` is the correct bridge. Do not mix event loops.
- **Never log model response content or user input** — it may contain PII. Log metadata only (tool names, call IDs, token counts).
- **API keys from `StoragePasswords` only** — never from conf file cleartext, environment variables baked into conf, or hardcoded strings. AppInspect will flag them.
- **Deps in `bin/lib/`** — vendored into the app, not the system Python. Run `uv pip install --target bin/lib/` not a regular install.
- **Tool docstrings matter** — the LLM reads the docstring to decide when to call a tool. Write clear, specific docstrings on every `@registry.tool()` function.
