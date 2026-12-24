# Getting Started with the Google Antigravity SDK

In this tutorial you will install `google-antigravity`, configure authentication, build a streaming agent, attach stateful Python tools, and extract validated JSON with Pydantic.

## 1. Install the Package

```bash
pip install google-antigravity
```

## 2. Configure Authentication

The SDK defaults to hosted Gemini models via `LocalAgentConfig` (default model: `gemini-3.8-flash`). Choose the auth option that matches your environment:

=== "Gemini API Key (Default)"

    Create a key in [Google AI Studio](https://aistudio.google.com/app/api-keys) and export it:

    ```bash
    export GEMINI_API_KEY="your-api-key"
    ```

    `LocalAgentConfig()` reads `GEMINI_API_KEY` from the environment (or you can pass `api_key="..."` directly in code).

=== "Vertex AI / Express Mode"

    ```python
    from google.antigravity import LocalAgentConfig

    config = LocalAgentConfig(
        vertex=True,
        api_key="your-express-api-key",
    )
    ```

=== "Vertex AI / Standard Mode (ADC)"

    First authenticate locally:

    ```bash
    gcloud auth application-default login
    ```

    Then configure project and location:

    ```python
    from google.antigravity import LocalAgentConfig

    config = LocalAgentConfig(
        vertex=True,
        project="your-gcp-project",
        location="us-central1",
    )
    ```

=== "Local On-Device (No API Key)"

    For offline or local runs, use `LiteRTAgentConfig` (e.g., Gemma 4 26B via LiteRT-LM) or `LocalOpenAIAgentConfig` (Ollama, LM Studio):

    ```python
    import os
    from google.antigravity import Agent, LiteRTAgentConfig

    config = LiteRTAgentConfig(
        model_path=os.path.expanduser(
            "~/.litert-lm/models/gemma4-26b/model.litertlm"
        ),
    )
    ```

!!! tip "Leave `model` unset unless needed"
    Avoid hardcoding guessed model names. Leaving `model` unset uses the SDK default (`gemini-3.8-flash`).

## 3. Your First Agent & Streaming

The `Agent` class is an async context manager. Calling `await agent.chat(...)` returns a response object you can await for the full text or iterate over to stream tokens and reasoning thoughts.

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig


async def main():
    async with Agent(LocalAgentConfig()) as agent:
        # 1. Basic response
        response = await agent.chat("Hello, World!")
        print(await response.text())

        # 2. Stream answer tokens
        response = await agent.chat("Tell me a short joke about pipelines.")
        async for token in response:
            print(token, end="", flush=True)
        print()

        # 3. Stream reasoning thoughts before the final answer
        response = await agent.chat("Compare batch vs streaming ETL in one paragraph.")
        async for thought in response.thoughts:
            print(thought, end="", flush=True)
        print("\n---\n", await response.text())


if __name__ == "__main__":
    asyncio.run(main())
```

## 4. Custom Tools & Stateful `ToolContext`

Any Python function with clear type hints and a docstring can be passed in `tools=[...]`. The model reads the docstring to decide when and how to call it.

To persist state across turns in the same conversation, add a `ctx: ToolContext` parameter—the SDK injects it automatically:

```python
from google.antigravity import Agent, LocalAgentConfig, ToolContext


def record_metric(metric_name: str, value: int, ctx: ToolContext) -> str:
    """Records a pipeline metric and updates the running total.

    Args:
        metric_name: Name of the metric, e.g. "rows_loaded".
        value: Increment to add to the metric.
        ctx: Injected conversation tool context.
    """
    counts = ctx.get_state("metrics", {})
    counts[metric_name] = counts.get(metric_name, 0) + value
    ctx.set_state("metrics", counts)
    return f"Recorded {value} for {metric_name}. Running total: {counts[metric_name]}."


config = LocalAgentConfig(
    tools=[record_metric],
    system_instructions=(
        "You are a data pipeline assistant. Use record_metric to track "
        "counts reported by the user."
    ),
)

async with Agent(config) as agent:
    r1 = await agent.chat("Batch job loaded 1200 rows_loaded.")
    print(await r1.text())

    r2 = await agent.chat("Retry loaded another 350 rows_loaded.")
    print(await r2.text())
```

!!! note "Overriding built-in tools"
    Registering a custom tool with the same name as a built-in tool (for example `view_file` or `run_command`) automatically overrides the built-in implementation.

## 5. Structured Output with Pydantic

When downstream code expects strict JSON rather than free-form prose, pass a Pydantic model as `response_schema` and read the result with `await response.structured_output()`:

```python
import pydantic
from google.antigravity import Agent, LocalAgentConfig


class ActionItem(pydantic.BaseModel):
    assignee: str
    task: str
    deadline: str


class MeetingSummary(pydantic.BaseModel):
    action_items: list[ActionItem]


config = LocalAgentConfig(response_schema=MeetingSummary)

async with Agent(config) as agent:
    response = await agent.chat(
        "Alice will update tests by Monday. Bob will run benchmarks tomorrow."
    )
    data = await response.structured_output()
    print(data)
```

## 6. Inspect Token Usage & Default Safety

Two habits worth adopting from day one:

1. **Check token usage (including thinking tokens):**

    ```python
    usage = agent.conversation.total_usage
    print(f"Prompt: {usage.prompt_token_count}")
    print(f"Output: {usage.candidates_token_count}")
    print(f"Thoughts: {usage.thoughts_token_count}")
    print(f"Total: {usage.total_token_count}")
    ```

2. **Know the default policy:** `LocalAgentConfig` ships with `policy.confirm_run_command()`, which **denies** `run_command` while allowing non-shell tools. When you need shell execution in an automated script, opt in explicitly with `policies=[policy.allow_all()]` (and consider `RunCommandConfig(enable_sandbox=True)`).

## Next Steps

Ready to expand this deep dive? Good next pages to add:

- **Safety Policies & Sandboxing** (9-level policy precedence, predicates, OS-level command sandbox)
- **Subagents & Hierarchies** (`SubagentConfig`, `max_subagent_depth`, `allowed_subagents`)
- **Observability, Hooks & Budgets** (`PreToolCallDecideHook`, `PostToolCallHook`, `BudgetConfig`)
