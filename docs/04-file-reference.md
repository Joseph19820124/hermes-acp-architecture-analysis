# File Reference — All ACP-Related Source Files

> Excluding tests and website/docs — 27 source files total.

## 📦 ACP Server Module (`acp_adapter/`) — 9 files

These files make Hermes act as an ACP **server** that editors can call.

| # | File | Lines | Purpose |
|---|------|-------|---------|
| 1 | `acp_adapter/__init__.py` | ~10 | Module initialization, version info |
| 2 | `acp_adapter/__main__.py` | ~5 | Python entry point (`python -m acp_adapter`), calls `entry.main()` |
| 3 | `acp_adapter/entry.py` | ~80 | Bootstrap: logging to stderr, load .env, create agent, start event loop |
| 4 | `acp_adapter/server.py` | ~400 | **Core**: `HermesACPAgent` class implementing ACP protocol (initialize, new_session, prompt) |
| 5 | `acp_adapter/session.py` | ~250 | `SessionManager`: create/resume/persist sessions with AIAgent instances |
| 6 | `acp_adapter/events.py` | ~200 | 5 callback factories translating AIAgent events → ACP streaming updates |
| 7 | `acp_adapter/tools.py` | ~100 | Convert Hermes tool definitions → ACP `ToolKind` format |
| 8 | `acp_adapter/permissions.py` | ~80 | Bridge dangerous-operation approvals between AIAgent and editor |
| 9 | `acp_adapter/auth.py` | ~60 | Provider detection and credential resolution for ACP sessions |

### Call order:
```
__main__.py → entry.py → server.py → session.py
                                   → events.py
                                   → tools.py
                                   → permissions.py
                                   → auth.py
```

---

## 🔌 ACP Client Module — 1 file

This file makes Hermes call **out** to Copilot CLI as an LLM backend.

| # | File | Lines | Purpose |
|---|------|-------|---------|
| 10 | `agent/copilot_acp_client.py` | ~500 | `CopilotACPClient`: OpenAI-compatible shim that talks ACP over stdio to Copilot CLI subprocess |

### Key functions inside:
| Function | Purpose |
|----------|---------|
| `CopilotACPClient.__init__()` | Setup command path and args |
| `_create_chat_completion()` | Main entry — formats prompt, runs subprocess, parses response |
| `_format_messages_as_prompt()` | Convert OpenAI messages[] → text prompt |
| `_run_prompt()` | Spawn `copilot --acp --stdio`, send JSON-RPC, collect response |
| `_extract_tool_calls_from_text()` | Parse `<tool_call>` blocks from response |
| `_handle_server_message()` | Handle inbound JSON-RPC calls (fs/read, fs/write) |

---

## ⚙️ CLI / Provider Configuration — 10 files

These files configure how `copilot-acp` appears as a selectable provider.

| # | File | Key Content |
|---|------|-------------|
| 11 | `hermes_cli/providers.py` | `HERMES_OVERLAYS["copilot-acp"]` — transport, auth_type, base_url |
| 12 | `hermes_cli/models.py` | `_PROVIDER_MODELS["copilot-acp"]` — available model list + aliases |
| 13 | `hermes_cli/auth.py` | `external_process` auth type handling — no API key needed |
| 14 | `hermes_cli/model_normalize.py` | Normalize model name strings (e.g., "copilot" → "copilot-acp") |
| 15 | `hermes_cli/model_switch.py` | Runtime model switching logic |
| 16 | `hermes_cli/runtime_provider.py` | Resolve provider config at runtime (env vars, defaults) |
| 17 | `hermes_cli/setup.py` | First-time setup flow for providers |
| 18 | `hermes_cli/main.py` | CLI main — dispatches `hermes acp` command, parses --provider flag |
| 19 | `hermes_cli/profiles.py` | Profile management (saved provider configs) |
| 20 | `hermes_cli/tips.py` | User-facing tips mentioning ACP |

### How they connect:
```
main.py → providers.py → find overlay config
        → models.py    → find available models
        → auth.py      → resolve credentials
        → runtime_provider.py → resolve command/args
```

---

## 🏃 Runtime Files — 6 files

These files interact with ACP during actual execution.

| # | File | Key Content |
|---|------|-------------|
| 21 | `run_agent.py` | `AIAgent.create_client()` — instantiates `CopilotACPClient` when provider is copilot-acp |
| 22 | `cli.py` | CLI entry point — dispatches subcommands including `hermes acp` |
| 23 | `toolsets.py` | Toolset configuration — includes ACP-related tool restrictions |
| 24 | `gateway/run.py` | Gateway mode — can bridge ACP sessions |
| 25 | `tui_gateway/server.py` | TUI gateway — terminal UI for ACP interactions |
| 26 | `cron/scheduler.py` | Cron scheduler — references ACP for scheduled tasks |

---

## 📋 Registry — 1 file

| # | File | Purpose |
|---|------|---------|
| 27 | `acp_registry/agent.json` | ACP agent descriptor — metadata that editors use to discover Hermes |

Example content:
```json
{
  "name": "hermes",
  "display_name": "Hermes Agent",
  "description": "...",
  "capabilities": ["tools", "streaming", "sessions"]
}
```

---

## Summary by Direction

```
Direction A (Server):  acp_adapter/* (9 files)
Direction B (Client):  agent/copilot_acp_client.py (1 file)
Configuration:         hermes_cli/* (10 files)
Runtime:               run_agent.py + 5 others (6 files)
Registry:              acp_registry/agent.json (1 file)
                       ─────────────────────────
                       Total: 27 files
```
