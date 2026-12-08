# deleminMCP in the MCP Registry

This repository holds `server.json`, the entry for **deleminMCP** – delemin's hosted MCP server for official data on Danish
companies – in the official MCP Registry (https://registry.modelcontextprotocol.io), under the name
`io.github.delemin-dk/delemin`.

| | |
| --- | --- |
| Endpoint | `https://delemin.com/mcp` (Streamable HTTP, stateless) |
| Authentication | OAuth 2.1 with PKCE S256 – discovery at `https://delemin.com/.well-known/oauth-protected-resource/mcp`; dynamic client registration and client ID metadata documents are supported. An API key (`dlm_…`) also works as a bearer token. |
| Server name in `initialize` | `delemin` |
| Documentation | https://delemin.com/developers/mcp |

The server itself is not open source; this repository only describes it to the registry.

## Connect

```bash
claude mcp add --transport http delemin https://delemin.com/mcp
```

Other clients (ChatGPT, Cursor, VS Code …): add a remote MCP server with the URL `https://delemin.com/mcp`; the client opens
delemin's sign-in the first time. Step-by-step guides: https://delemin.com/developers/mcp.

## Publishing

`.github/workflows/publish.yml` publishes `server.json` with GitHub OIDC (`mcp-publisher login github-oidc`), which proves the
run belongs to the delemin-dk organisation – no token and no personal login. The interactive `mcp-publisher login github`
cannot publish to an organisation namespace today (registry issue #1468).

1. Raise `version` in `server.json` (a published version is immutable).
2. Run the workflow by hand (Actions → publish → Run workflow) or push a tag `v<version>`.
3. The workflow validates, logs in, publishes and prints the listing.

It does nothing until the repository variable `MCP_PUBLISH` is `true`. `ci.yml` validates `server.json` with
`mcp-publisher validate` and checks that the endpoint answers like an OAuth-protected MCP server.

`listings/` holds prepared texts for community lists of remote MCP servers.

## Dansk

Dette repository rummer `server.json` – deleminMCP's post i det officielle MCP Registry som `io.github.delemin-dk/delemin`.
deleminMCP giver AI-assistenter officielle data om danske selskaber; forbind med adressen `https://delemin.com/mcp` og log
ind med delemin. Udgivelse sker fra GitHub Actions (OIDC), når variablen `MCP_PUBLISH` er `true`.

---

MIT licence (this repository). delemin is run by delemin.tech_ ApS.
