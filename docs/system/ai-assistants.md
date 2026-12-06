# AI Assistants (MCP)

Your WROLPi runs an [MCP](https://modelcontextprotocol.io) server, so an AI assistant can search and read your
library: videos and their captions, archived web pages, ebooks and documents, Zims, maps, tags, inventories, and the
download queue. Every answer carries a link back into your WROLPi.

The assistant runs on your computer (Claude Desktop, Claude Code, LM Studio, Unsloth Studio, or any MCP client); the
MCP server runs on your WROLPi as the `wrolpi-mcp` service. Nothing is installed on your computer except the assistant.

## Connect an assistant

Add an MCP server to your assistant with one of these URLs:

| URL | When to use it |
|---|---|
| `http://wrolpi.local:8089/mcp` | Works with every assistant. |
| `https://wrolpi.local/mcp` | Only if your computer trusts your WROLPi's [certificate](certificates.md). On a Docker WROLPi: `https://wrolpi.local:8443/mcp`. |

Replace `wrolpi.local` with the address you use in your browser (an IP address works too, and `localhost` on the
WROLPi itself). Links in the assistant's answers use that same address, so use one that opens on the computer where
you read them.

Claude Code:

```bash
claude mcp add --transport http wrolpi http://wrolpi.local:8089/mcp
```

Assistants configured with JSON (Claude Desktop, LM Studio, Cursor):

```json
{
  "mcpServers": {
    "wrolpi": {"url": "http://wrolpi.local:8089/mcp"}
  }
}
```

Use a model that supports tool calling. Small local models can call tools, but get less reliable as the list of tools
grows.

## What an assistant can do

Every tool only reads your library, except `upgrade_wrolpi`, which starts an [upgrade](upgrade.md); assistants ask you
before running it. Raw read-only SQL (`query_database`) works only after you set `allow_database_query: true` in
`config/wrolpi.yaml`.

Anyone on your network can use the MCP server, just as they can use your WROLPi in a browser. Stop the `wrolpi-mcp`
service in the [Controller](../controller/services.md) (and turn off its Boot toggle) if you do not want it.

## Troubleshooting

* **The assistant cannot connect:** check that `wrolpi-mcp` is running in the Controller's Services list. Caddy answers
  `503` at `/mcp` while it is stopped.
* **"certificate verify failed":** use the `http://...:8089/mcp` address, or install your WROLPi's
  [Root CA](certificates.md) on your computer.
* **Slow answers:** deep searches and searching every Zim at once can take minutes on a Raspberry Pi.
