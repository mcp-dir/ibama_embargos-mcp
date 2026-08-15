# IBAMA Embargos

### IBAMA Embargos for Claude, ChatGPT and AI agents

Issues the environmental embargo clearance from IBAMA for a person or company from the CPF or CNPJ. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `IBAMA Embargos`, URL `https://api.mcp.ai/p_ibama_embargos`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=ibama_embargos&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9pYmFtYV9lbWJhcmdvcyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=ibama_embargos&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_ibama_embargos%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_ibama_embargos
```

---

## 1 tool

| Tool | Description |
|---|---|
| `ibama_embargos_consultar` | Emite a certidão negativa de embargos ambientais do IBAMA para uma pessoa ou empresa a partir do CPF ou CNPJ. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_ibama_embargos` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
