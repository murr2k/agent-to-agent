# Build Plan: A2A Protocol Demonstration

## Context

Goal: stand up a working, local demonstration of the **Agent2Agent (A2A)** protocol
(Linux Foundation, spec line v0.3.0+, `a2a-sdk` v1.1.0 on PyPI) on a single machine.
A2A's defining property is **opacity**: a client agent discovers a peer via an *Agent Card*,
delegates a *Task* as a black box, and streams the task lifecycle over SSE, without ever seeing
the peer's tools, prompts, or reasoning. The experiment makes the Agent Card boundary tangible:
it is exactly the seam where disclosure is controlled when delegating across trust or vendor
lines.

The demo is built in three stages so the protocol plumbing is proven before any LLM or bridge
complexity is added:

1. **Stage 1 (zero-token):** two A2A servers with *deterministic stub* executors plus a plain
   Python client. Proves discovery, delegation, lifecycle, and SSE on the real wire.
2. **Stage 2:** swap the stub executors for headless Claude Code, so the remote agent is a
   genuine second Claude instance generating real output.
3. **Stage 3 (headline):** a custom MCP bridge lets an *interactive* Claude Code CLI delegate
   across A2A to the remote Claude-backed agent. Demonstrates MCP vertical (agent to tools) plus
   A2A horizontal (agent to agent) and the opacity contract in one run.

Scenario (domain-flavored, HDL/DSP): a **Firmware Planner** agent delegates "generate a
parameterized N-bit synchronous up/down counter with enable and load" to an **HDL Specialist**
agent that advertises a `generate-verilog-module` skill. The planner only ever sees the
Specialist's Agent Card, the returned Verilog artifact, and lifecycle states.

## Decisions

- **Topology:** phased, script-client first, then MCP-bridged interactive demo last.
- **Backend:** deterministic stubs first (Stage 1), then Claude via **`claude -p` subprocess**
  (`--output-format stream-json`). Subprocess is chosen over the Python Agent SDK because of a
  documented Windows anyio/asyncio crash on sequential `query()` calls; subprocess sidesteps it.

## Accuracy note for implementation

The research that informed this plan paraphrased the `a2a-sdk` API surface; exact import paths
and helper names (for example `AgentExecutor`, `DefaultRequestHandler`,
`A2AStarletteApplication`, `InMemoryTaskStore`, `new_agent_text_message`, and the `AgentCard` /
`AgentSkill` / `AgentCapabilities` constructors) must be confirmed against the installed v1.1.0
package and the `helloworld` sample, not trusted from this document. First implementation step
is to lock the real API by reading the sample.

## Phases

### Phase 0 — Scaffold
- Project layout with a project-local `.venv` (Python 3.10+).
- `pyproject.toml` deps: `a2a-sdk>=1.1.0`, `uvicorn`, `httpx`.
- `run.cmd` launcher dispatching on an arg: `run.cmd specialist` / `run.cmd planner` /
  `run.cmd demo`. Forward `%*`; print a setup hint and pause on failure.
- Project `CLAUDE.md` holding build/run/test commands and the port map.
- Lock the real `a2a-sdk` API by reading the installed package and the upstream `helloworld`
  sample (`a2aproject/a2a-samples`).

### Phase 1 — Stub protocol, zero tokens
Proposed structure (mirror the helloworld sample for exact imports):
```
agents/hdl_specialist/   card.py, executor.py, __main__.py   # A2A server, port 9101
agents/firmware_planner/ card.py, executor.py, __main__.py   # A2A server, port 9102
client/delegate.py       # plain A2A client (mirrors helloworld test_client.py)
wirelog/                 # captured card JSON + JSON-RPC + SSE, for the opacity writeup
```
- **Agent Cards** (`card.py`): build `AgentCard` objects via the SDK types, served by
  `A2AStarletteApplication` at `/.well-known/agent-card.json`. Specialist advertises skill
  `generate-verilog-module` and `capabilities.streaming = true`.
- **Stub executors** (`executor.py`): implement `AgentExecutor.execute(context, event_queue)`
  to emit `submitted` then `working` status events, then a `TaskArtifactUpdateEvent` carrying a
  hardcoded/templated Verilog up/down counter, then `completed`. No LLM. Implement `cancel()`
  minimally.
- **Client** (`client/delegate.py`): fetch the Specialist's Agent Card over HTTP, call
  `message/stream` (JSON-RPC), print each lifecycle state and the streamed artifact.
- Capture the raw wire into `wirelog/` to make the opacity point concrete: the wire carries only
  the capability manifest plus task I/O plus lifecycle, never the executor's internals.

### Phase 2 — Claude in the loop (subprocess backend)
- Replace the Specialist's stub `execute()` body with a call to headless Claude Code:
  `claude -p "<task prompt built from the A2A message>" --output-format stream-json --verbose`,
  via `subprocess.Popen(..., encoding="utf-8")` (explicit UTF-8 to avoid cp1252 breakage on
  Windows). Map Claude's stream-json lines onto A2A status events (progress) and a final
  artifact event (the generated Verilog), then `completed`. The Specialist's system prompt and
  tools stay private and never cross the A2A wire.
- The Planner can stay a stub or also be Claude-backed; keep it minimal for now.
- Re-run `client/delegate.py`; confirm identical lifecycle, now with a Claude-generated module.

### Phase 3 — MCP bridge, the headline live demo
- `bridge/a2a_mcp_server.py`: a small stdio MCP server exposing `a2a_discover(url)` (fetch and
  return the remote Agent Card) and `a2a_delegate(url, task)` (run the A2A `message/stream`
  client and return the final artifact plus lifecycle trace).
- `bridge/.mcp.json`: register the bridge so an interactive Claude Code CLI loads it
  (`mcp__a2a-bridge__a2a_discover`, `mcp__a2a-bridge__a2a_delegate`).
- Run the demo: in CLI 1, ask Claude to delegate the counter module to the HDL Specialist. Watch
  it call the MCP tool, then A2A, then the remote Claude-backed agent (CLI 2, headless behind the
  A2A server). This shows MCP vertical plus A2A horizontal in one path, and that CLI 1's context
  never contains the Specialist's prompt, tools, or reasoning.

## Verification (end-to-end)
1. **Discovery:** `curl http://localhost:9101/.well-known/agent-card.json` returns the
   Specialist's capability manifest (name, skills, `streaming: true`).
2. **Delegation (stub):** `run.cmd demo` prints the lifecycle `submitted -> working -> completed`
   and the streamed Verilog artifact. Zero token spend. Confirm `wirelog/` contains only card
   plus JSON-RPC plus SSE, no executor internals.
3. **Claude in the loop:** same client run, artifact now Claude-generated, lifecycle identical.
   Confirm the Specialist's system prompt and tools are absent from everything the client gets.
4. **MCP bridge:** start both A2A servers; launch interactive `claude` with `bridge/.mcp.json`;
   instruct it to discover and delegate; verify the MCP tool call drives an A2A task to
   completion and the returned module appears, while CLI 1 never sees the remote's internals.
5. **Lifecycle edge cases:** exercise `tasks/cancel` and a deliberately failing task to observe
   `canceled` / `failed` terminal states; optionally an `input-required` round-trip.

## Out of scope (first pass)
Cross-machine/network transport, real auth (security schemes beyond a token stub), push
notifications, persistent task store (in-memory is fine), and the broader Internet of Agents
protocols (NLIP, AGNTCY, Ripple). Noted as follow-ons, not built now.
