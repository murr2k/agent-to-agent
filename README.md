# Agent-to-Agent (A2A) Protocol Demonstration

A hands-on experiment that demonstrates the **Agent2Agent (A2A)** protocol on a single
machine: two AI agents, each backed by its own Claude Code instance, discover one another,
delegate work, and coordinate across an **opaque boundary**, without exposing their internals.

> Status: **planned / scaffold**. This repo currently holds the project idea and the staged
> build plan ([`docs/PLAN.md`](docs/PLAN.md)). The implementation is intentionally deferred so
> the design can be reviewed first.

## What is A2A

[Agent2Agent (A2A)](https://a2a-protocol.org/) is an open protocol for letting AI agents built
on different frameworks, and by different vendors, discover each other, exchange work, and
coordinate. It was launched in 2025 and is now an open-source project under the Linux
Foundation (Apache 2.0). The current spec line is v0.3.0+, with `a2a-sdk` v1.1.0 on PyPI.

The framing that makes A2A interesting: agents are treated as **opaque**. An agent does not
reveal its tools, memory, or chain of thought to a peer. It advertises *capabilities* and
accepts *delegated work* as a black box. That is the deliberate contrast with MCP:

- **MCP is vertical:** it standardizes how an agent talks *down* to tools, APIs, and data.
- **A2A is horizontal:** it standardizes how agents talk *across* to each other, including
  across organization and trust boundaries.

Both are now Linux Foundation projects, pitched as complementary layers rather than competitors.

## The three primitives

| Primitive | What it is |
|---|---|
| **Agent Card** | A capability manifest served at `/.well-known/agent-card.json`. The discovery mechanism: how a client agent learns what a remote agent can do and how to authenticate to it. |
| **Task** | The unit of delegated work, with an explicit lifecycle: `submitted`, `working`, `input-required`, `completed`, `failed`, `canceled`, `rejected`. Server-Sent Events stream progress on long-running tasks. |
| **Client / remote model** | A client agent identifies a task to delegate, locates a suitable remote agent via its card, and sends the task over A2A. |

Mechanically it is deliberately boring, which is its strength: HTTP plus Server-Sent Events
plus JSON-RPC 2.0. No new transport layer.

## The experiment

The scenario is domain-flavored (hardware design) to make the opacity boundary feel like a
real cross-team specialist:

- **HDL Specialist** (remote agent) advertises a `generate-verilog-module` skill via its Agent
  Card. Given a natural-language spec, it returns a Verilog module as a streamed artifact.
- **Firmware Planner** (client agent) receives a higher-level request, for example "generate a
  parameterized N-bit synchronous up/down counter with enable and load," and delegates the
  module-generation subtask to the HDL Specialist over A2A.

The Planner only ever sees the Specialist's Agent Card, the returned artifact, and the task
lifecycle states. It never sees the Specialist's system prompt, tools, or reasoning. That
black-box contract is the whole point.

```mermaid
flowchart LR
    Client[Firmware Planner client agent]
    Card[Agent Card manifest]
    Remote[HDL Specialist remote agent]
    Client -->|discover| Card
    Card -->|describes| Remote
    Client -->|delegate task over A2A| Remote
    Remote -->|stream lifecycle and artifact| Client
```

## Staged build

The build is staged so the protocol plumbing is proven before any LLM or bridge complexity is
added. Full detail in [`docs/PLAN.md`](docs/PLAN.md).

1. **Stub protocol, zero tokens.** Two A2A servers with deterministic stub executors plus a
   plain Python client. Proves discovery, delegation, the task lifecycle, and SSE on the real
   wire, with no LLM cost.
2. **Claude in the loop.** Swap the stub executors for headless Claude Code
   (`claude -p --output-format stream-json`), so the remote agent is a genuine second Claude
   instance generating real output.
3. **MCP bridge, live demo.** A small custom MCP server exposes `a2a_discover` and
   `a2a_delegate` tools so an *interactive* Claude Code CLI can delegate across A2A to the
   remote Claude-backed agent. One run then shows MCP vertical plus A2A horizontal plus the
   opacity contract together.

## Stack

- Python 3.10+
- [`a2a-sdk`](https://pypi.org/project/a2a-sdk/) v1.1.0 (A2A server and client)
- Uvicorn (ASGI server)
- Claude Code headless mode as the agent backend (stages 2 and 3)

## References

- [A2A specification](https://a2a-protocol.org/latest/specification/)
- [A2A protocol repo](https://github.com/a2aproject/A2A)
- [Python SDK](https://github.com/a2aproject/a2a-python)
- [Samples](https://github.com/a2aproject/a2a-samples)

## License

MIT. See [`LICENSE`](LICENSE). The A2A protocol and its SDKs are separately licensed under
Apache 2.0 by their respective maintainers.
