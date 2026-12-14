# Instalação rápida

Conselho Regional de Farmácia SP: Certidão de Regularidade de Estabelecimento é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_crf_sp_estabelecimento`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Conselho Regional de Farmácia SP: Certidão de Regularidade de Estabelecimento` / `https://api.mcp.ai/p_crf_sp_estabelecimento`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "crf_sp_estabelecimento": { "type": "http", "url": "https://api.mcp.ai/p_crf_sp_estabelecimento" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=crf_sp_estabelecimento&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jcmZfc3BfZXN0YWJlbGVjaW1lbnRvIn0=)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "crf_sp_estabelecimento": { "url": "https://api.mcp.ai/p_crf_sp_estabelecimento" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=crf_sp_estabelecimento&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_crf_sp_estabelecimento%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "crf_sp_estabelecimento": { "type": "http", "url": "https://api.mcp.ai/p_crf_sp_estabelecimento" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_crf_sp_estabelecimento
```

Dúvidas? [crf_sp_estabelecimento@mcp.ai](mailto:crf_sp_estabelecimento@mcp.ai)
