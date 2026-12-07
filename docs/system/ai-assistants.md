# AI Assistants (MCP)

Your WROLPi runs an [MCP](https://modelcontextprotocol.io) server, so an AI assistant can search and read your
library: videos and their captions, archived web pages, ebooks and documents, Zims, maps, tags, inventories, and the
download queue. Every answer carries a link back into your WROLPi.

The assistant runs on your computer (Claude Code, LM Studio, Unsloth Studio, or another MCP client). The MCP server
runs on your WROLPi as the `wrolpi-mcp` service, so the assistant only needs its address.

## Addresses

| Address | Use it when |
|---|---|
| `http://wrolpi.local:8089/mcp` | Works with every assistant. Plain HTTP: not encrypted on your network. |
| `https://wrolpi.local/mcp` | The computer running the assistant trusts your WROLPi's [certificate](#https). |

On a Docker WROLPi the HTTPS address uses the app's port: `https://wrolpi.local:8443/mcp`. The plain HTTP address is
the same.

Replace `wrolpi.local` with the address you use in your browser. An IP address works too, and so does `localhost` on
the WROLPi itself. Links in the assistant's answers use the address it connected to, so pick one that opens on the
computer where you read them.

## Connect an assistant

Use a model that supports tool calling. Small local models can call tools, but they get less reliable as the list of
tools grows.

### Claude Code

```bash
claude mcp add --transport http wrolpi http://wrolpi.local:8089/mcp
```

Or add it to a project's `.mcp.json`:

```json
{
  "mcpServers": {
    "wrolpi": {"type": "http", "url": "http://wrolpi.local:8089/mcp"}
  }
}
```

Use the plain HTTP address: Claude Code does not use the certificates your computer trusts.

### LM Studio

Open a chat, switch to the **Program** tab in the right-hand sidebar, click **Install > Edit mcp.json**, and add:

```json
{
  "mcpServers": {
    "wrolpi": {"url": "http://wrolpi.local:8089/mcp"}
  }
}
```

Save the file, then turn the `wrolpi` server on in the Program tab.

### Unsloth Studio

Add an MCP server in Studio's settings and enter one of the [addresses](#addresses). On macOS and Windows, Studio uses
the certificates your computer trusts, so the HTTPS address works once your WROLPi's Root CA is
[installed](#https).

### Other assistants

Any MCP client that connects to a "Streamable HTTP" server by URL works. An assistant that can only start a program
can run the MCP server on your computer instead; see [wrolpi-mcp](https://github.com/wrolpi/mcp).

## HTTPS

The HTTPS address works when the computer running the assistant trusts your WROLPi's Root CA. Each WROLPi has its own,
so install the one from each WROLPi you connect to: see [Downloading the Root CA
Certificate](certificates.md#downloading-the-root-ca-certificate) and [Installing the
Certificate](certificates.md#installing-the-certificate).

An assistant that keeps its own list of trusted certificates (instead of your computer's) reports something like
"certificate is not trusted" even after you install the Root CA. Use the plain HTTP address with it.

## What an assistant can do

Every tool only reads your library, except `upgrade_wrolpi`, which starts an [upgrade](upgrade.md); assistants ask you
before running it. Raw read-only SQL (`query_database`) works only after you set `allow_database_query: true` in
`config/wrolpi.yaml`.

Anyone on your network can use the MCP server, just as they can use your WROLPi in a browser. To turn it off, stop the
`wrolpi-mcp` service in the [Controller](../controller/services.md) and turn off its Boot toggle.

## Troubleshooting

* **The assistant cannot connect:** check that `wrolpi-mcp` is running in the Controller's Services list. While it is
  stopped, both addresses answer `503` with "The WROLPi MCP server (wrolpi-mcp) is not running."
* **"certificate is not trusted":** use the plain HTTP address, or [install](#https) your WROLPi's Root CA on the
  computer running the assistant.
* **Searches return nothing right after an upgrade or restart:** the WROLPi's API may still be starting. Wait a minute
  and ask again.
* **Slow answers:** deep searches and searching every Zim at once can take minutes on a Raspberry Pi.
