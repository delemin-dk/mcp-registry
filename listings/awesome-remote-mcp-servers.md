# PR text – punkpeye/awesome-remote-mcp-servers

Prepared, not opened. Conditions of that list (CONTRIBUTING.md, December 2026): the opening account has starred the repo;
the server is listed as a Glama connector (https://glama.ai/mcp/connectors) and the entry carries its badge; a page on
delemin.com links back to the Glama connector (a README or the Glama page does not count) – put that page's URL in the PR;
the endpoint answers `initialize` (it answers 401 with OAuth metadata, which their CI reads as 🔐); public sign-up.

Category: 💰 Finance (alphabetical – »deleminMCP« sorts under d, case-insensitive).

## Entry (README.md)

```markdown
- [deleminMCP](https://delemin.com/developers/mcp) `https://delemin.com/mcp`
  [![deleminMCP MCP connector](https://glama.ai/mcp/connectors/NAMESPACE/NAME/badges/score.svg)](https://glama.ai/mcp/connectors/NAMESPACE/NAME)
  🔐 - Official data on Danish companies: CVR register, annual accounts, owners, capital, notices and properties.
```

Replace NAMESPACE/NAME with the reverse-DNS id from the Glama connector URL (expected `io.github.delemin-dk/delemin` once
the server is in the official MCP Registry). The description is 109 characters.

## PR title

Add deleminMCP (official Danish company data)

## PR description

Adds deleminMCP, delemin's hosted MCP server for official data on Danish companies: every company in the Danish company
register (CVR), annual reports filed with Erhvervsstyrelsen normalised over the years, owners and management, share capital,
Statstidende notices (bankruptcies, liquidations), properties, public contracts and grants – about 90 read-only tools.

- Endpoint: `https://delemin.com/mcp` (Streamable HTTP, stateless)
- Auth: OAuth 2.1 with PKCE, dynamic client registration and client ID metadata documents
  (`/.well-known/oauth-protected-resource/mcp`); API keys also work as a bearer token
- Public sign-up with a free plan: https://delemin.com
- Maintained by delemin.tech_ ApS, the operator of the service
- Official MCP Registry: `io.github.delemin-dk/delemin`
- Backlink to the Glama connector: <URL of the delemin.com page that links to it>
