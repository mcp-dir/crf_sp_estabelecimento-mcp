# Instalação detalhada

Conselho Regional de Farmácia SP: Certidão de Regularidade de Estabelecimento é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_crf_sp_estabelecimento`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_crf_sp_estabelecimento` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_crf_sp_estabelecimento` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_crf_sp_estabelecimento` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.crf_sp_estabelecimento` (ou `servers.crf_sp_estabelecimento` no VS Code) do config do cliente e reinicie.
