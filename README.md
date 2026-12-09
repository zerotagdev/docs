# ZeroTag documentation

Public documentation for [ZeroTag](https://zerotag.dev/): real-user page-speed and frontend error monitoring, with a first-party collector you review and deploy in your own application.

| What you need | Documentation |
| --- | --- |
| Instructions for coding agents: install, check and operate ZeroTag | [llms.txt](./llms.txt) ([live](https://zerotag.dev/llms.txt)) |
| API endpoints, request schemas and authentication | [openapi.json](./openapi.json) ([live](https://zerotag.dev/openapi.json)) |
| Hosted MCP server, transport and authentication requirements | [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=dev.zerotag%2Fzerotag) |
| Connect the hosted MCP server in Cursor / Grok Build | [MCP setup](./cursor-mcp.md) |
| Set up browser CSP violation reporting | [CSP reporting guide](https://zerotag.dev/guides/csp-reporting/) |
| Check a public page for leftover third-party hosts | [Free script checker](https://zerotag.dev/check/) |

## Start here

Give your coding agent the [live instructions](https://zerotag.dev/llms.txt) and ask it to check the existing integration before making changes. Keep any ZeroTag API key in your own secret store; do not put keys in this repository or in client-side code.

The repository mirrors public documentation. The live site is the source of truth. This is not the ZeroTag server source or a self-hosting distribution.
