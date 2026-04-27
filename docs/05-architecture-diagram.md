# Architecture Diagrams

## Complete System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          HERMES AGENT                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                        run_agent.py                              │    │
│  │                                                                  │    │
│  │                     ┌──────────────┐                              │    │
│  │                     │   AIAgent    │                              │    │
│  │                     │              │                              │    │
│  │                     │ - messages[] │                              │    │
│  │                     │ - tools[]    │                              │    │
│  │                     │ - client     │──────┐                      │    │
│  │                     │              │      │                      │    │
│  │                     └──────┬───────┘      │                      │    │
│  │                            │              │                      │    │
│  │               ┌────────────┴─────┐        │                      │    │
│  │               │                  │        │                      │    │
│  │               ▼                  ▼        ▼                      │    │
│  │     ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │    │
│  │     │  OpenAI SDK   │  │ Anthropic SDK │  │ CopilotACPClient │    │    │
│  │     │  (HTTP API)   │  │  (HTTP API)  │  │  (stdio ACP)    │    │    │
│  │     └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘    │    │
│  │            │                 │                    │              │    │
│  └────────────┼─────────────────┼────────────────────┼──────────────┘    │
│               │                 │                    │                   │
│  ┌────────────┼─────────────────┼────────────────────┼──────────────┐    │
│  │            │                 │                    │              │    │
│  │  ┌─────────────────┐        │           ┌────────────────┐      │    │
│  │  │  acp_adapter/   │        │           │  hermes_cli/   │      │    │
│  │  │  (ACP Server)   │        │           │  (Config)      │      │    │
│  │  └────────┬────────┘        │           └────────────────┘      │    │
│  │           │                 │                                   │    │
│  └───────────┼─────────────────┼───────────────────────────────────┘    │
│              │                 │                    │                    │
└──────────────┼─────────────────┼────────────────────┼────────────────────┘
               │                 │                    │
               ▼                 ▼                    ▼
        ┌─────────────┐  ┌─────────────┐     ┌──────────────┐
        │  OpenAI API  │  │ Anthropic   │     │  Copilot CLI  │
        │  (HTTP)      │  │ API (HTTP)  │     │  (subprocess) │
        └─────────────┘  └─────────────┘     └──────────────┘


        ▲                                           ▲
        │                                           │
    Direction B                                Direction B
  (standard HTTP)                          (ACP over stdio)
```

---

## Direction A: ACP Server — Detailed Flow

```
┌──────────────────┐
│    Editor         │
│  (Cursor, etc.)  │
└────────┬─────────┘
         │ stdin (JSON-RPC)
         ▼
┌──────────────────────────────────────────────────────────────┐
│  acp_adapter/entry.py                                        │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  main()                                                  │ │
│  │  ├── Setup logging → stderr                              │ │
│  │  ├── Load .env                                           │ │
│  │  ├── Create HermesACPAgent                               │ │
│  │  └── acp.run_agent() ← async event loop starts           │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│  acp_adapter/server.py — HermesACPAgent                      │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ initialize() │  │ new_session()│  │    prompt()       │   │
│  │              │  │              │  │                   │   │
│  │ Handshake    │  │ Create       │  │ 1. Parse input    │   │
│  │ capabilities │  │ SessionState │  │ 2. Make callbacks │   │
│  │              │  │ + AIAgent    │  │ 3. Run AIAgent    │   │
│  │              │  │              │  │ 4. Stream results │   │
│  └──────────────┘  └──────┬───────┘  └────────┬──────────┘   │
│                           │                   │              │
│                    ┌──────▼───────┐    ┌───────▼──────────┐  │
│                    │ session.py   │    │   events.py      │  │
│                    │              │    │                   │  │
│                    │ SessionMgr   │    │ 5 callbacks:      │  │
│                    │ - create     │    │ - tool_progress   │  │
│                    │ - resume     │    │ - step            │  │
│                    │ - persist    │    │ - thinking         │  │
│                    │              │    │ - message          │  │
│                    │   ┌─────┐   │    │ - approval         │  │
│                    │   │ DB  │   │    │                   │  │
│                    │   └─────┘   │    │ Cross-thread via: │  │
│                    └─────────────┘    │ run_coroutine_    │  │
│                                       │ threadsafe()     │  │
│                    ┌─────────────┐    └───────────────────┘  │
│                    │  tools.py   │                            │
│                    │ Hermes tool │    ┌───────────────────┐  │
│                    │  → ACP tool │    │ permissions.py    │  │
│                    └─────────────┘    │ Approval bridge   │  │
│                                       └───────────────────┘  │
│                    ┌─────────────┐                            │
│                    │  auth.py    │                            │
│                    │ Provider    │                            │
│                    │ detection   │                            │
│                    └─────────────┘                            │
└──────────────────────────────────────────────────────────────┘
         │ stdout (JSON-RPC)
         ▼
┌──────────────────┐
│    Editor         │
│  shows results   │
└──────────────────┘
```

---

## Direction B: ACP Client — Detailed Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  User runs: hermes --provider copilot-acp "Write hello world"   │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  hermes_cli/main.py                                             │
│  Parse args → provider = "copilot-acp"                          │
└───────────────────────────────┬─────────────────────────────────┘
                                │
           ┌────────────────────┼────────────────────┐
           ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  providers.py   │  │   models.py     │  │    auth.py      │
│                 │  │                 │  │                 │
│  copilot-acp:   │  │  copilot-acp:   │  │  auth_type:     │
│  transport:     │  │  models:        │  │  external_      │
│   codex_resp    │  │   [copilot-acp] │  │  process        │
│  base_url:      │  │                 │  │  (no API key)   │
│   acp://copilot │  │                 │  │                 │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  run_agent.py → AIAgent.create_client()                         │
│                                                                 │
│  if provider == "copilot-acp":                                  │
│      client = CopilotACPClient(command="copilot",               │
│                                 args=["--acp", "--stdio"])       │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  agent/copilot_acp_client.py → CopilotACPClient                 │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  _create_chat_completion(messages, model, tools, ...)     │  │
│  │                                                           │  │
│  │  Step 1: _format_messages_as_prompt()                     │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ messages = [                                         │  │  │
│  │  │   {role:"system", content:"Be helpful"},             │  │  │
│  │  │   {role:"user", content:"Write hello world"}         │  │  │
│  │  │ ]                                                    │  │  │
│  │  │           ↓                                          │  │  │
│  │  │ prompt = "[SYSTEM] Be helpful\n[USER] Write hello"   │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  Step 2: _run_prompt()                                    │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │                                                      │  │  │
│  │  │  Spawn: copilot --acp --stdio                        │  │  │
│  │  │                                                      │  │  │
│  │  │  stdin  →  initialize                                │  │  │
│  │  │         →  session/new                               │  │  │
│  │  │         →  session/prompt                            │  │  │
│  │  │                                                      │  │  │
│  │  │  stdout ←  session/update (text chunks)              │  │  │
│  │  │         ←  session/update (reasoning chunks)         │  │  │
│  │  │         ←  result (final response)                   │  │  │
│  │  │                                                      │  │  │
│  │  │  Kill subprocess when done                           │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  Step 3: _extract_tool_calls_from_text()                  │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ "<tool_call>{"name":"bash",...}</tool_call>"          │  │  │
│  │  │           ↓                                          │  │  │
│  │  │ tool_calls = [SimpleNamespace(function=...)]         │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  Step 4: Return OpenAI-compatible response                │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │ SimpleNamespace(                                     │  │  │
│  │  │   choices=[{message:{content, tool_calls}}],         │  │  │
│  │  │   usage={...},                                       │  │  │
│  │  │   model="copilot-acp"                                │  │  │
│  │  │ )                                                    │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│  run_agent.py → AIAgent.run_conversation() LOOP                 │
│                                                                 │
│  ┌──────────────────┐     ┌──────────────────┐                  │
│  │ Has tool_calls?  │─YES─▶ Execute tools    │                  │
│  │                  │     │ Add to messages   │──── LOOP BACK   │
│  │                  │     └──────────────────┘                  │
│  │                  │                                           │
│  │                  │─NO──▶ Display to user ✅                   │
│  └──────────────────┘                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Threading Models

### Direction A (ACP Server)

```
┌──────────────────────────────────────────────────┐
│  Main Thread (async event loop)                   │
│                                                   │
│  acp.run_agent()                                  │
│  ├── Read stdin (JSON-RPC from editor)            │
│  ├── Handle initialize, new_session               │
│  ├── Dispatch prompt() → executor                 │
│  └── Write stdout (JSON-RPC to editor)            │
│                                                   │
│         ▲ asyncio.run_coroutine_threadsafe()       │
│         │                                         │
├─────────┼─────────────────────────────────────────┤
│         │                                         │
│  Executor Thread Pool                             │
│  ├── AIAgent.run_conversation()                   │
│  ├── LLM API calls                                │
│  ├── Tool execution                               │
│  └── Fire callbacks ──────────────────────┘       │
│                                                   │
└──────────────────────────────────────────────────┘
```

### Direction B (ACP Client)

```
┌──────────────────────────────────────────────────┐
│  Main Thread                                      │
│                                                   │
│  AIAgent.run_conversation()                       │
│  └── CopilotACPClient._run_prompt()               │
│      ├── Write to subprocess stdin                │
│      ├── Wait on response queue                   │
│      └── Parse response                           │
│                                                   │
├──────────────────────────────────────────────────┤
│  stdout_reader Thread                             │
│  └── Read JSON-RPC lines from copilot stdout      │
│      └── Put parsed messages into Queue           │
│                                                   │
├──────────────────────────────────────────────────┤
│  stderr_reader Thread                             │
│  └── Read debug output from copilot stderr        │
│      └── Log for debugging                        │
│                                                   │
└──────────────────────────────────────────────────┘
```

---

## Data Format Translation

```
┌─────────────────────────────────────────────────────────────────┐
│                    Protocol Translation Map                      │
│                                                                  │
│  OpenAI Format              ←→         ACP Format                │
│  ─────────────                         ──────────                │
│                                                                  │
│  messages[]:                           session/prompt:            │
│    {role, content}            →          {text: "..."}           │
│                                                                  │
│  response:                             session/update:           │
│    {choices[0].message}       ←          {text: "..."}           │
│                                                                  │
│  tool_calls[]:                         <tool_call> tags:         │
│    {function.name, args}      ←          {name, arguments}       │
│                                                                  │
│  stream chunks:                        session/update events:    │
│    {choices[0].delta}         ←          {text: "chunk"}         │
│                                                                  │
│  N/A                                   session/request_permission│
│    (no equivalent)            ←          {operation: "..."}      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```
