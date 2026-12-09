# Connect ZeroTag to Cursor / Grok Build

ZeroTag hosts its MCP server at `https://api.zerotag.dev/mcp` (Streamable HTTP). You do not need to run a local server.

1. Use a ZeroTag API key for a site you control. Prefer a read-scoped key for querying Web Vitals or browser errors. See [the live ZeroTag spec](https://zerotag.dev/llms.txt) for account setup and key scopes.
2. Set `ZEROTAG_API_KEY` in the environment that launches your editor. An app started from a desktop launcher might not inherit variables from your interactive shell.
3. Copy [the example](./mcp.json.example) into your user MCP configuration, or merge the `zerotag` entry into your existing `mcpServers` object. For a Cursor project configuration, use `.cursor/mcp.json`. See the [client's MCP documentation](https://docs.grok.com/build/agents-window/mcp) for setup and environment interpolation.
4. Reload the editor and check that its MCP panel lists ZeroTag tools. A `401` means the request did not authenticate. Check that the app can read the environment variable and that the key is valid.

Never put the real key in version control, a shared workspace file, or browser code. The example contains only an environment-variable reference.
