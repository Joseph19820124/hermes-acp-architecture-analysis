# ACP Overview — What Is It and Why Two Directions?

## What Is ACP?

ACP (Agent Communication Protocol) is a protocol that lets AI agents talk to each other or to editors/IDEs. Think of it as a **common language** — like how HTTP lets browsers talk to servers, ACP lets AI tools talk to each other.

The communication happens over **stdio** (standard input/output) using **JSON-RPC** messages — one JSON object per line:

```json
{"jsonrpc":"2.0","method":"session/prompt","params":{"text":"hello"},"id":1}
```

## The Two Directions

Here's the key insight that confuses most people: **Hermes uses ACP in TWO opposite directions**.

### Direction A: Hermes as ACP Server (被叫方)

```
Editor (Cursor/Copilot) ──ACP──▶ Hermes Agent
```

When you use Hermes inside an editor, the editor launches `hermes acp` as a subprocess. The editor sends your questions through stdin, and Hermes sends results back through stdout.

**Analogy**: Hermes is the **employee**, the editor is the **boss**.

**Code**: `acp_adapter/` directory (9 files)

### Direction B: Hermes as ACP Client (叫人方)

```
Hermes Agent ──ACP──▶ Copilot CLI
```

When you run `hermes --provider copilot-acp`, Hermes doesn't have its own LLM brain. Instead, it launches `copilot --acp --stdio` as a subprocess and sends questions to Copilot, getting answers back.

**Analogy**: Hermes is the **boss**, Copilot CLI is the **employee**.

**Code**: `agent/copilot_acp_client.py` + `hermes_cli/` config files

## Visual Summary

```
                    Direction A                     Direction B
              (Hermes = Employee)              (Hermes = Boss)

  ┌──────────┐    stdio     ┌──────────┐    subprocess  ┌──────────┐
  │  Cursor   │───────────▶│          │───────────────▶│ Copilot  │
  │  Editor   │◀───────────│  Hermes  │◀───────────────│   CLI    │
  └──────────┘             │  Agent   │                └──────────┘
                           └──────────┘
```

## The Communication Protocol

Both directions use the same JSON-RPC protocol:

| Method | Purpose |
|--------|---------|
| `initialize` | Handshake — announce capabilities |
| `session/new` | Create a new conversation session |
| `session/prompt` | Send a user message |
| `session/update` | Stream back response chunks |
| `session/request_permission` | Ask for approval (e.g., delete file) |

## Why Does This Matter?

Understanding these two directions explains:

1. **Why only Copilot ACP exists as a client** — Direction B requires a dedicated adapter per ACP harness
2. **Why the `acp_adapter/` folder exists** — It's the Direction A server code
3. **Why adding new ACP harnesses (like Cursor) requires new code** — Each needs its own client adapter in Direction B
