# ACP Server Call Chain — Hermes Being Called by Editors

> Direction A: Editor → Hermes

When an editor (Cursor, VS Code + Copilot, etc.) wants to use Hermes as its AI backend, it runs `hermes acp` and communicates over stdio.

## The Full Call Chain

```
You type in Cursor: "Help me write a hello world"
    │
    ▼
❶ cli.py
    │   Entry point. Dispatches `hermes acp` command.
    │
    ▼
❷ acp_adapter/__main__.py
    │   Python module entry point.
    │   Simply calls entry.main()
    │
    ▼
❸ acp_adapter/entry.py → main()
    │   Bootstrap:
    │   ├── Redirect logging to stderr (so it doesn't interfere with JSON-RPC on stdout)
    │   ├── Load .env files
    │   ├── Create HermesACPAgent instance
    │   └── Call acp.run_agent() → start async event loop listening on stdin
    │
    ▼
❹ acp_adapter/server.py → HermesACPAgent (THE CORE)
    │
    │   This class implements the ACP protocol. Three key methods:
    │
    │   ┌─────────────────────────────────────────────────┐
    │   │  initialize()                                    │
    │   │  Called once when editor connects.                │
    │   │  Returns: "Here's what I can do" (capabilities)  │
    │   └─────────────────────────────────────────────────┘
    │   ┌─────────────────────────────────────────────────┐
    │   │  new_session(cwd)                                │
    │   │  Called when starting a new conversation.         │
    │   │  Creates SessionState with an AIAgent inside.    │
    │   │  Returns: session_id                             │
    │   └─────────────────────────────────────────────────┘
    │   ┌─────────────────────────────────────────────────┐
    │   │  prompt(user_text, session_id)                   │
    │   │  Called for each user message. This is where     │
    │   │  the real work happens:                          │
    │   │                                                  │
    │   │  1. Extract text from ACP content blocks         │
    │   │  2. Create 5 event callbacks (see ❻)             │
    │   │  3. Run AIAgent.run_conversation() in thread     │
    │   │  4. Stream updates back to editor in real-time   │
    │   │  5. Save history to database                     │
    │   │  6. Return final PromptResponse                  │
    │   └─────────────────────────────────────────────────┘
    │
    ▼
❺ acp_adapter/session.py → SessionManager
    │
    │   Manages conversation lifecycle:
    │
    │   create_session()
    │   ├── Generate session_id
    │   ├── Create AIAgent instance (the actual brain)
    │   ├── Store in memory dict: {session_id: SessionState}
    │   └── Persist to ~/.hermes/state.db (SQLite)
    │
    │   resume_session()
    │   └── Restore a previous conversation from database
    │
    │   SessionState dataclass:
    │   {
    │     session_id: str,
    │     agent: AIAgent,        ← the brain
    │     cwd: str,              ← working directory
    │     history: list,         ← message history
    │     cancel_event: Event    ← for cancellation
    │   }
    │
    ▼
❻ acp_adapter/events.py → Callback Factories
    │
    │   The "translation layer" between Hermes internals and ACP.
    │
    │   When AIAgent does something, these callbacks tell the editor:
    │
    │   ┌─────────────────┬──────────────────────────────────┐
    │   │ Callback         │ What it translates                │
    │   ├─────────────────┼──────────────────────────────────┤
    │   │ tool_progress_cb │ "I started running bash..."      │
    │   │                  │  → ACP ToolCallStart event       │
    │   ├─────────────────┼──────────────────────────────────┤
    │   │ step_cb          │ "bash finished, here's output"   │
    │   │                  │  → ACP ToolCallProgress event    │
    │   ├─────────────────┼──────────────────────────────────┤
    │   │ thinking_cb      │ "I'm thinking about..."          │
    │   │                  │  → ACP agent_thought_text event  │
    │   ├─────────────────┼──────────────────────────────────┤
    │   │ message_cb       │ "Here's my answer..."            │
    │   │                  │  → ACP agent_message_text event  │
    │   ├─────────────────┼──────────────────────────────────┤
    │   │ approval_cb      │ "Can I delete this file?"        │
    │   │                  │  → ACP request_permission event  │
    │   └─────────────────┴──────────────────────────────────┘
    │
    │   Threading: callbacks use asyncio.run_coroutine_threadsafe()
    │   because AIAgent runs in a thread but ACP uses async event loop.
    │
    ▼
❼ acp_adapter/tools.py
    │
    │   Converts Hermes tool definitions → ACP tool format.
    │
    │   Example:
    │   Hermes tool: { name: "bash", params: {command: str} }
    │     → ACP tool: { kind: ToolKind.SHELL, name: "bash", ... }
    │
    ▼
❽ acp_adapter/permissions.py
    │
    │   Handles "dangerous operation" approval flow:
    │
    │   Hermes wants to delete a file
    │     → Send request_permission to editor
    │     → Editor shows popup: "Allow Hermes to delete foo.txt?"
    │     → User clicks "Allow"
    │     → Hermes proceeds
    │
    ▼
❾ acp_adapter/auth.py
       Detects which LLM provider to use for this session.
       Resolves credentials (API keys, OAuth tokens, etc.)
```

## Threading Model

This is important to understand:

```
┌─────────────────────────────────────────────┐
│           Main Thread (async)                │
│                                              │
│  acp.run_agent() event loop                  │
│  ├── Listens on stdin for JSON-RPC           │
│  ├── Handles initialize, new_session         │
│  └── Dispatches prompt() calls               │
│                                              │
├─────────────────────────────────────────────┤
│         Executor Thread (sync)               │
│                                              │
│  AIAgent.run_conversation()                  │
│  ├── Calls LLM API                           │
│  ├── Executes tools                          │
│  └── Fires callbacks ──┐                     │
│                         │                    │
│    asyncio.run_coroutine_threadsafe()         │
│    (sends ACP updates back to main thread)    │
└─────────────────────────────────────────────┘
```

## Data Persistence

```
In-memory:
  SessionManager._sessions = {
    "session-abc": SessionState(agent=..., history=[...]),
    "session-xyz": SessionState(agent=..., history=[...]),
  }

On-disk:
  ~/.hermes/state.db (SQLite)
  ├── Sessions can survive process restarts
  └── History is preserved for resume
```

## Key Takeaway

The ACP Server direction is essentially a **protocol adapter** — it wraps Hermes's existing AIAgent with a JSON-RPC interface that any ACP-compatible editor can speak to. The actual AI logic (LLM calls, tool execution, reasoning) all lives in `run_agent.py`'s `AIAgent` class, which is shared with the regular CLI mode.
