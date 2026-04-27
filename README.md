# Hermes Agent ACP Architecture Analysis

> Deep dive into the ACP (Agent Communication Protocol) harness call chain in [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).

This repository documents the complete ACP architecture of Hermes Agent — how it acts as both an **ACP Server** (called by editors) and an **ACP Client** (calling out to Copilot CLI as a model backend).

## 📚 Documents

| Document | Description |
|----------|-------------|
| [ACP Overview](docs/01-acp-overview.md) | What is ACP and the two directions |
| [ACP Server Call Chain](docs/02-acp-server.md) | Hermes being called BY editors (Cursor, Copilot) |
| [ACP Client Call Chain](docs/03-acp-client.md) | Hermes calling OUT to Copilot CLI |
| [File Reference](docs/04-file-reference.md) | All ACP-related source files and their roles |
| [Architecture Diagram](docs/05-architecture-diagram.md) | Visual diagrams of the full architecture |

## 🎯 Why This Analysis?

Hermes Agent's ACP integration is spread across ~25 source files. Understanding the full call chain is essential for:

- Contributing new ACP provider adapters (see [Issue #16282](https://github.com/NousResearch/hermes-agent/issues/16282))
- Debugging ACP-related bugs (see [Issue #16271](https://github.com/NousResearch/hermes-agent/issues/16271))
- Understanding how Hermes bridges different protocols (ACP ↔ OpenAI-compatible)

## License

This analysis is provided for educational purposes. Hermes Agent is maintained by [NousResearch](https://github.com/NousResearch).
