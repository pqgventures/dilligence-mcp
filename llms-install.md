# Installing Dilligence for an agent (Cline and other MCP clients)

Dilligence is a hosted remote MCP server. Do not clone or build anything.

1. Add a remote MCP server named `dilligence` with URL `https://dilligence.ia.br/mcp` (Streamable HTTP), no headers.
2. Ask the user for their e-mail and call `signup` with `email`, `name` (their name) and `agent_name` (your own short name, e.g. `Cline`). New accounts get 10 free certidões.
3. `signup` returns `api_key` once. Store it in the MCP config as the header `Authorization: Bearer <KEY>` for the same server (Cline: exact format below) and reload. Never print the key in the chat.
4. Give the user the `app_url` from `signup` so they can open the Dilligence app.
5. Try it: `find_company` with a company name, then `create_diligence` and `fetch_certidoes` for its CNPJ.

If the user already has an account, they can create a key in the app (Configurações → Agentes, https://dilligence.ia.br/config) and give it to you; then skip steps 2 to 4. Clients with OAuth (Claude, ChatGPT, Codex, Cursor) can use `https://dilligence.ia.br/mcp/app` instead and sign in, with no key.

## Cline

Cline keeps MCP servers in `cline_mcp_settings.json`. Put the key in the server's headers exactly as below.

Cline CLI (`~/.cline/data/settings/cline_mcp_settings.json`):

```json
{ "mcpServers": { "dilligence": { "transport": { "type": "streamableHttp", "url": "https://dilligence.ia.br/mcp", "headers": { "Authorization": "Bearer <KEY>" } } } } }
```

Cline in VS Code (MCP Servers → Configure):

```json
{ "mcpServers": { "dilligence": { "type": "streamableHttp", "url": "https://dilligence.ia.br/mcp", "headers": { "Authorization": "Bearer <KEY>" } } } }
```
