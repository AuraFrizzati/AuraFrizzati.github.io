# Google Antigravity SDK Deep Dive

The **Google Antigravity SDK** (`google-antigravity`) lets you design, configure, and orchestrate autonomous AI agents and multi-agent systems in Python—from simple streaming chat scripts to sandboxed, policy-governed workflows backed by custom tools, MCP servers, and hierarchical subagents.

This multi-part guide walks through the SDK architecture, core primitives, and production patterns.

## Architecture Overview

The SDK is built around three core pillars: **Agent**, **Conversation**, and **Connection**.

```mermaid
flowchart LR
    C[AgentConfig<br/>Local / LiteRT / LocalOpenAI] --> A[Agent]
    A -->|creates & manages| V[Conversation<br/>history, turns, compaction]
    V -->|streams prompts & steps| N[Connection]
    N --> S1[LocalConnectionStrategy<br/>Gemini API / Vertex AI]
    N --> S2[LiteRTConnectionStrategy<br/>On-device LiteRT-LM]
    N --> S3[LocalOpenAIConnectionStrategy<br/>Ollama / LM Studio]
```

| Pillar | Responsibility |
| --- | --- |
| **`Agent`** | Entry point and lifecycle manager. Applies configuration (model, tools, subagents, policies, hooks, budget limits) and starts the session. |
| **`Conversation`** | Stateful session hub. Tracks turn history, handles context compaction, exposes `chat()` streaming, and accumulates `total_usage` token metrics. |
| **`Connection`** | Abstract transport layer. Sends prompts and receives execution steps, decoupling your agent code from whether the backend is hosted Gemini or a local runtime. |

## Typical Request Flow

1. **Configure** behavior and capabilities via an `AgentConfig` subclass (`LocalAgentConfig`, `LiteRTAgentConfig`, or `LocalOpenAIAgentConfig`).
2. **Instantiate** `Agent(config=config)` inside an `async with` block so resources and connections clean up cleanly.
3. **Send a turn** with `await agent.chat("...")`. The `Conversation` forwards the message over the `Connection` and streams back text tokens, reasoning thoughts, or structured JSON.
4. **Govern & observe** execution with declarative `policies`, lifecycle `hooks`, `BudgetConfig` limits, and `agent.conversation.total_usage`.

## Deep Dive Roadmap

- **[Getting Started](getting-started.md):** Setup, authentication options, streaming responses & thoughts, custom tools (`ToolContext`), and Pydantic structured output.
- **Planned next parts:**
    - *Safety Policies & Sandboxing* — priority-based `allow`/`ask_user`/`deny` rules, `workspace_only()`, and `RunCommandConfig(enable_sandbox=True)`.
    - *Multi-Agent Systems* — `SubagentConfig`, `max_subagent_depth`, and `allowed_subagents` hierarchies.
    - *Observability & Budgets* — tracking prompt/candidate/thinking tokens, lifecycle hooks, and `BudgetConfig` stop reasons.
    - *MCP & Local Models* — connecting external tools via MCP and running offline with `LiteRTAgentConfig` or `LocalOpenAIAgentConfig`.
