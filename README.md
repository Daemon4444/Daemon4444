# Hi, I'm Daemon 👋

Building practical developer tools around **LLM Infrastructure**, **AI Agents**, **MCP**, and **Document / RAG Pipelines**.

- Focus: Python, TypeScript, LLM Gateways, Agent Tooling, RAG & Document Parsing
- Active open-source contributor to widely used AI engineering repositories
- Building zero-bloat CLI utilities that solve everyday AI developer pain points

---

### Featured Project

- [**mcp-token-doctor**](https://github.com/Daemon4444/mcp-token-doctor) — Zero-dependency CLI & reusable GitHub Action that audits **Claude Code / Cursor / Windsurf / Claude Desktop / VS Code / Gemini CLI / Codex CLI** MCP servers for context token bloat, tool-poisoning prompt injection, rug-pull schema hash drift (`--fail-on-drift`), unpinned package supply-chain risks, startup latency, duplicate tool names, and hardcoded secrets (with baseline diff & SARIF 2.1.0 CI output).
  ```bash
  uvx --from git+https://github.com/Daemon4444/mcp-token-doctor mcp-token-doctor --demo
  ```

---

### Open-Source Contributions

Contributing bug fixes, security hardening, and database/runtime refactors to high-impact AI infrastructure projects:

| Project | Focus Area | Highlights |
| --- | --- | --- |
| [**langgenius/dify**](https://github.com/langgenius/dify) | Backend / SQLAlchemy Lifecycle | Migrated `ApiExternalDataTool` to injected `session_maker` ([#47375](https://github.com/langgenius/dify/pull/47375), **merged**), console audio handlers to `@with_session(write=False)` ([#47666](https://github.com/langgenius/dify/pull/47666), **merged**), and console plugin handlers to `@with_session` ([#47789](https://github.com/langgenius/dify/pull/47789), **merged**); migrating console model handlers ([#47852](https://github.com/langgenius/dify/pull/47852)) & `SnippetService` test initialization ([#47567](https://github.com/langgenius/dify/pull/47567)) |
| [**docling-project/docling**](https://github.com/docling-project/docling) | Document Parsing / Backends | Fixing RFC 3986 case-insensitive URI scheme handling in shared declarative backend image loading ([#5637](https://github.com/docling-project/docling/pull/5637)) |
| [**BerriAI/litellm**](https://github.com/BerriAI/litellm) | LLM Gateway / Security | Preventing Anthropic credential fallback leakage for MiniMax & Tencent provider routing ([#54824](https://github.com/BerriAI/litellm/pull/54824)) |

---

### Tech Stack

`Python` · `TypeScript` · `FastAPI` · `SQLAlchemy` · `pytest` · `uv` · `MCP` · `LLM APIs` · `Docker`

---

### Connect

- GitHub: [@Daemon4444](https://github.com/Daemon4444)
- Open to collaborating on AI engineering tooling, MCP ecosystem tools, and open-source maintenance.
