# Hi, I'm Daemon 👋

Building practical developer tools around **LLM Infrastructure**, **AI Agents**, **MCP**, and **Document / RAG Pipelines**.

- Focus: Python, TypeScript, LLM Gateways, Agent Tooling, RAG & Document Parsing
- Active open-source contributor to widely used AI engineering repositories
- Building zero-bloat CLI utilities that solve everyday AI developer pain points

---

### Featured Project

- [**mcp-token-doctor**](https://github.com/Daemon4444/mcp-token-doctor) — Cross-platform, zero-dependency CLI, native `pre-commit` hook & reusable GitHub Action that audits **15+ AI clients** (**Claude Code / Cursor / Windsurf / Claude Desktop / VS Code / Gemini CLI / Codex CLI / OpenCode / Zed / Kiro / Cline / Roo Code / Copilot CLI / Amazon Q / Antigravity**) MCP servers for context token bloat, tool-poisoning prompt injection (tags, Unicode/BiDi smuggling, tool-name spoofing, cross-tool hijacking, MCP 2025 `title`/`annotations`/`outputSchema`/`enum`/`const`), misleading `ToolAnnotations` (`MISLEADING_TOOL_ANNOTATION`), overbroad host filesystem/home/credential path args (`OVERBROAD_PATH_SCOPE`), insecure runtime configs (`INSECURE_RUNTIME_CONFIG`: TLS verification bypasses, `LD_PRELOAD`/`DYLD_INSERT_LIBRARIES`, exposed `--inspect=0.0.0.0`), unsafe command wrappers & obfuscated execution (`UNSAFE_COMMAND_WRAPPER`), untrusted package registries & direct remote URLs (`UNTRUSTED_PACKAGE_REGISTRY`), untrusted remote endpoints & stdio HTTP/SSE bridges (`UNTRUSTED_REMOTE_ENDPOINT`: cloud metadata/link-local SSRF, OAST/webhook exfil, wildcard DNS rebinding, IDN/punycode & userinfo spoofing, ephemeral public tunnels, raw non-loopback IPs, and `mcp-remote`/`supergateway`/`mcp-proxy` checks), privileged Docker/Podman containers (`PRIVILEGED_CONTAINER`), rug-pull schema hash drift (`SCHEMA_DRIFT` SARIF + `--fail-on-drift`), unpinned & floating-range package/Docker supply-chain risks, startup latency, duplicate tool names, and hardcoded secrets including URI-embedded & `--header` credentials (with project policy files `.mcp-token-doctor.toml`/`pyproject.toml`, scoped rule suppressions, baseline diff, SARIF 2.1.0 Code Scanning, and `$GITHUB_STEP_SUMMARY`).
  ```bash
  uvx --from git+https://github.com/Daemon4444/mcp-token-doctor mcp-token-doctor --demo
  ```

---

### Open-Source Contributions

Contributing bug fixes, security hardening, and database/runtime refactors to high-impact AI infrastructure projects:

| Project | Focus Area | Highlights |
| --- | --- | --- |
| [**langgenius/dify**](https://github.com/langgenius/dify) | Backend / SQLAlchemy & Testing | **21 merged PRs** migrating legacy global `db.session` / `db.engine` usage to scoped `session_factory` & `@with_session` across `ApiExternalDataTool` ([#47375](https://github.com/langgenius/dify/pull/47375)), console audio ([#47666](https://github.com/langgenius/dify/pull/47666)), console plugin ([#47789](https://github.com/langgenius/dify/pull/47789)), console model ([#47852](https://github.com/langgenius/dify/pull/47852)), web human-input form ([#47922](https://github.com/langgenius/dify/pull/47922)), console human-input form ([#48015](https://github.com/langgenius/dify/pull/48015)), service-API human-input & workflow events ([#48087](https://github.com/langgenius/dify/pull/48087)), web & service-API workflow events ([#48198](https://github.com/langgenius/dify/pull/48198)), inner-API credentials & plugin endpoints ([#48333](https://github.com/langgenius/dify/pull/48333)), workspace plugin permissions ([#48403](https://github.com/langgenius/dify/pull/48403)), workspace MCP tool providers ([#48448](https://github.com/langgenius/dify/pull/48448)), TiDB serverless scheduled task ([#48505](https://github.com/langgenius/dify/pull/48505)), API token last-used scheduled task ([#48641](https://github.com/langgenius/dify/pull/48641)), builder reconcile scheduled task ([#48715](https://github.com/langgenius/dify/pull/48715)), upgradable plugin check scheduled task ([#48828](https://github.com/langgenius/dify/pull/48828)), human-input email delivery task ([#48904](https://github.com/langgenius/dify/pull/48904)), community telemetry heartbeat task ([#48973](https://github.com/langgenius/dify/pull/48973)), human-input timeout tasks ([#49054](https://github.com/langgenius/dify/pull/49054)), RAG pipeline run tasks ([#49247](https://github.com/langgenius/dify/pull/49247)), and builder cognition policy ([#49412](https://github.com/langgenius/dify/pull/49412)), plus eliminating `__new__` constructor bypasses in `SnippetService` tests ([#47567](https://github.com/langgenius/dify/pull/47567)); follow-ups in review ([#48576](https://github.com/langgenius/dify/pull/48576), [#49144](https://github.com/langgenius/dify/pull/49144), [#49509](https://github.com/langgenius/dify/pull/49509)) |
| [**docling-project/docling**](https://github.com/docling-project/docling) | Document Parsing / Backends | **Merged PR** ([#5637](https://github.com/docling-project/docling/pull/5637)) fixing RFC 3986 case-insensitive URI scheme handling across `ImageResourceLoader` and `HTMLDocumentBackend._coerce_base_url` |
| [**BerriAI/litellm**](https://github.com/BerriAI/litellm) | LLM Gateway / Security | Preventing Anthropic credential fallback leakage for MiniMax & Tencent provider routing ([#54824](https://github.com/BerriAI/litellm/pull/54824)) |

---

### Tech Stack

`Python` · `TypeScript` · `FastAPI` · `SQLAlchemy` · `pytest` · `uv` · `MCP` · `LLM APIs` · `Docker`

---

### Connect

- GitHub: [@Daemon4444](https://github.com/Daemon4444)
- Open to collaborating on AI engineering tooling, MCP ecosystem tools, and open-source maintenance.
