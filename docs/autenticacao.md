# Autenticação

Conselho Regional de Farmácia SP: Certidão de Regularidade de Estabelecimento usa um único endpoint público (`https://api.mcp.ai/p_crf_sp_estabelecimento`).

Dois fluxos, escolhidos automaticamente pelo cliente:

- **OAuth 2.1** (recomendado, cliente moderno) — browser abre na 1ª chamada, login via magic-link, token rotaciona sozinho, nunca passa pelo chat.
- **agent-auth** (cliente sem OAuth) — o agente expõe a tool `authenticate(token)`. Você abre `https://app.mcp.ai/agent-auth`, faz login, copia o JWT e cola no chat. ⚠️ o JWT passa pelo provedor LLM — rotacione periodicamente.

Config do cliente nos dois casos:
```json
{ "mcpServers": { "crf_sp_estabelecimento": { "url": "https://api.mcp.ai/p_crf_sp_estabelecimento" } } }
```
