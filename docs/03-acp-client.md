# ACP Client Call Chain — Hermes Calling Copilot CLI

> Direction B: Hermes → Copilot CLI

When you run `hermes --provider copilot-acp`, Hermes uses Copilot CLI as its LLM brain via the ACP protocol.

## The Full Call Chain

```
You type: hermes --provider copilot-acp "Help me write code"
    │
    ▼
❶ hermes_cli/main.py
    │   Parses command line arguments.
    │   Sees: provider = "copilot-acp"
    │   Passes config to AIAgent.
    │
    ▼
❷ hermes_cli/providers.py → HERMES_OVERLAYS
    │
    │   Looks up the provider configuration:
    │
    │   "copilot-acp": HermesOverlay(
    │       transport = "codex_responses",      ← response format
    │       auth_type = "external_process",     ← no API key needed!
    │       base_url  = "acp://copilot",        ← special marker URL
    │   )
    │
    │   Compare with the OTHER Copilot provider:
    │
    │   "github-copilot": HermesOverlay(
    │       transport = "openai_chat",          ← standard OpenAI API
    │       # Uses OAuth token, calls api.githubcopilot.com directly
    │   )
    │
    │   Key difference:
    │   - github-copilot = HTTP API (standard OpenAI SDK)
    │   - copilot-acp    = subprocess + stdio (needs custom client)
    │
    ▼
❸ hermes_cli/models.py
    │
    │   Model registry for copilot-acp:
    │
    │   _PROVIDER_MODELS = {
    │       "copilot-acp": ["copilot-acp"],
    │       ...
    │   }
    │
    │   Aliases:
    │   "github-copilot-acp" → "copilot-acp"
    │
    ▼
❹ hermes_cli/auth.py
    │
    │   For external_process auth_type:
    │   - No API key needed
    │   - No OAuth flow needed
    │   - The subprocess (copilot CLI) handles its own authentication
    │
    ▼
❺ run_agent.py → AIAgent.create_client()
    │
    │   This is where the magic happens:
    │
    │   if provider == "copilot-acp" or base_url.startswith("acp://copilot"):
    │       from agent.copilot_acp_client import CopilotACPClient
    │       return CopilotACPClient(
    │           acp_command="copilot",        # or HERMES_COPILOT_ACP_COMMAND
    │           acp_args=["--acp", "--stdio"]  # or HERMES_COPILOT_ACP_ARGS
    │       )
    │
    ▼
❻ agent/copilot_acp_client.py → CopilotACPClient (THE CORE)
    │
    │   This class is an "OpenAI-compatible shim" — it looks like the
    │   OpenAI SDK to the rest of Hermes, but internally it talks ACP.
    │
    │   ┌──────────────────────────────────────────────────────────┐
    │   │  CopilotACPClient                                        │
    │   │                                                          │
    │   │  .chat.completions.create(messages, model, tools, ...)   │
    │   │         │                                                │
    │   │         │  This is what AIAgent calls — same interface    │
    │   │         │  as openai.OpenAI().chat.completions.create()   │
    │   │         │                                                │
    │   │         ▼                                                │
    │   │  _create_chat_completion()                                │
    │   │         │                                                │
    │   │         ├── Step 1: Format messages as text prompt        │
    │   │         ├── Step 2: Spawn subprocess & communicate       │
    │   │         ├── Step 3: Parse tool calls from response       │
    │   │         └── Step 4: Return OpenAI-compatible response    │
    │   └──────────────────────────────────────────────────────────┘
```

## Deep Dive: What CopilotACPClient Does

### Step 1: Format Messages → Text Prompt

```python
_format_messages_as_prompt(messages, model, tools, tool_choice)
```

Converts OpenAI-format messages into a single text string:

```
Input (OpenAI format):
  messages = [
    {"role": "system", "content": "You are helpful"},
    {"role": "user", "content": "Write hello world"},
    {"role": "assistant", "content": "Sure!", "tool_calls": [...]},
    {"role": "tool", "content": "result of bash command"}
  ]

Output (text prompt):
  [SYSTEM] You are being used as active ACP agent backend...

  Available Tools:
  - bash: Run shell commands
  - edit: Edit files

  [SYSTEM] You are helpful
  [USER] Write hello world
  [ASSISTANT] Sure!
  [TOOL RESULT (call_123)] result of bash command
```

### Step 2: Spawn Subprocess & Communicate

```python
_run_prompt(prompt_text, timeout_seconds)
```

This is the subprocess lifecycle:

```
1. CREATE subprocess:
   proc = Popen(["copilot", "--acp", "--stdio"], stdin=PIPE, stdout=PIPE)

2. START reader threads:
   ┌─ stdout_reader thread ─┐     ┌─ stderr_reader thread ─┐
   │ Read JSON-RPC messages  │     │ Read debug output       │
   │ Put into queue          │     │ Log to debug            │
   └─────────────────────────┘     └─────────────────────────┘

3. SEND JSON-RPC commands via stdin:

   → {"jsonrpc":"2.0", "method":"initialize", "params":{...}, "id":1}
   ← {"jsonrpc":"2.0", "result":{...}, "id":1}

   → {"jsonrpc":"2.0", "method":"session/new", "params":{"cwd":"..."}, "id":2}
   ← {"jsonrpc":"2.0", "result":{"session_id":"abc"}, "id":2}

   → {"jsonrpc":"2.0", "method":"session/prompt",
      "params":{"session_id":"abc", "text":"..."}, "id":3}

4. COLLECT responses:
   ← {"method":"session/update", "params":{"text":"Hello!"}}      → text_parts.append()
   ← {"method":"session/update", "params":{"reasoning":"..."}}    → reasoning_parts.append()
   ← {"method":"session/request_permission", "params":{...}}      → deny (not supported)
   ← {"method":"fs/read_text_file", "params":{"path":"..."}}      → read & return
   ← {"jsonrpc":"2.0", "result":{"final":"response"}, "id":3}     → DONE

5. KILL subprocess:
   proc.kill()
```

### Step 3: Extract Tool Calls from Response Text

```python
_extract_tool_calls_from_text(response_text)
```

Copilot might embed tool calls in the response text:

```
Input text:
  "Let me check that file for you.
   <tool_call>
   {"name": "bash", "arguments": {"command": "cat foo.txt"}}
   </tool_call>"

Output:
  tool_calls = [
    SimpleNamespace(
      id="call_abc123",
      type="function",
      function=SimpleNamespace(
        name="bash",
        arguments='{"command": "cat foo.txt"}'
      )
    )
  ]
  cleaned_text = "Let me check that file for you."
```

### Step 4: Build OpenAI-Compatible Response

```python
return SimpleNamespace(
    choices=[
        SimpleNamespace(
            message=SimpleNamespace(
                content="Let me check that file for you.",
                tool_calls=[...],
                reasoning="...",
            ),
            finish_reason="tool_calls"  # or "stop"
        )
    ],
    usage=SimpleNamespace(
        prompt_tokens=0,
        completion_tokens=0,
        total_tokens=0,
    ),
    model="copilot-acp",
)
```

This looks exactly like what `openai.OpenAI().chat.completions.create()` returns!

## The Agent Loop

```
❼ run_agent.py → AIAgent.run_conversation()

    LOOP:
    ┌──────────────────────────────────────────┐
    │                                          │
    │  Call CopilotACPClient.create(messages)   │
    │         │                                │
    │         ▼                                │
    │  Got response                            │
    │         │                                │
    │         ├── Has tool_calls?               │
    │         │     YES → Execute tools         │
    │         │           Add results to msgs   │
    │         │           ↩ LOOP AGAIN          │
    │         │                                │
    │         └── No tool_calls?                │
    │               → finish_reason="stop"     │
    │               → Display to user ✅        │
    │               → EXIT LOOP                │
    │                                          │
    └──────────────────────────────────────────┘
```

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `HERMES_COPILOT_ACP_COMMAND` | `"copilot"` | Path to the Copilot CLI binary |
| `HERMES_COPILOT_ACP_ARGS` | `["--acp", "--stdio"]` | Arguments to pass |
| `COPILOT_ACP_BASE_URL` | `"acp://copilot"` | Base URL marker |

## The Key Insight

CopilotACPClient is essentially a **protocol translator**:

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│             │ OpenAI  │                  │   ACP    │             │
│   Hermes    │ format  │ CopilotACPClient │  stdio   │  Copilot    │
│   AIAgent   │────────▶│   (translator)   │────────▶│    CLI      │
│             │◀────────│                  │◀────────│             │
└─────────────┘ OpenAI  └──────────────────┘   ACP    └─────────────┘
                format                         stdio
```

The rest of Hermes doesn't know or care that Copilot is behind the scenes — it just sees a normal "OpenAI-like" client.
