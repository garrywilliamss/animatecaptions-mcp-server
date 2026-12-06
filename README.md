<p align="center">
  <a href="https://animatecaptions.com"><img src="logo.png" alt="AnimateCaptions" width="240"></a>
</p>

# AnimateCaptions MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [AnimateCaptions](https://animatecaptions.com), a generator for animated, word-by-word captions on short-form video. Connect it to Claude, Cursor, VS Code or any MCP client. Your agent can then caption a video, wait for the render and get a download link for the captioned MP4.

There is nothing to install or run. The server is hosted by AnimateCaptions.

| | |
|---|---|
| **Endpoint** | `https://animatecaptions.com/api/mcp` |
| **Transport** | Streamable HTTP (stateless, plain JSON responses). Send requests with `POST`. |
| **Auth** | Your API key as a bearer token: `Authorization: Bearer ac_live_...` (an `X-API-Key` header also works) |
| **Docs** | <https://animatecaptions.com/developers> |
| **Official MCP Registry** | [`com.animatecaptions/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.animatecaptions/mcp) |

This repository holds documentation for the hosted server. The official, domain-verified registry entry is [`com.animatecaptions/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.animatecaptions/mcp). The service itself is closed source.

## Get an API key

1. Sign in at <https://animatecaptions.com/developers>.
2. Create an API key. It starts with `ac_live_` and is shown once, so copy it.

API keys are free. Jobs created through the API use your plan's monthly uploads and also appear in **My projects** on the website, where you can fine-tune them in the editor. The free plan adds a watermark and has a monthly limit. See [animatecaptions.com/pricing](https://animatecaptions.com/pricing) for current plans.

## Tools

The server exposes these 9 tools (checked against the live `tools/list` response on 6 December 2026):

| Tool | What it does |
|---|---|
| `list_caption_styles` | List the available caption styles (ids, names, colours), the named positions, and the customization options accepted by `create_caption_job`. |
| `get_account` | Show the account's plan, remaining monthly uploads/renders, and limits (max video length, file size, watermark). |
| `create_caption_job` | Start adding animated captions to a video. Provide one source: `source_url` (a public direct link to an `.mp4`/`.mov` file) or `filename` + `file_size` (returns a presigned upload URL to PUT the bytes to, then call `start_caption_job`). Optional: style, position (`top`/`middle`/`bottom` or `position_x`/`position_y` in %), colours, font size, font family, animation, AI keyword highlighting, saved theme, language. Returns the `job_id`. |
| `start_caption_job` | Start processing a job after its video was PUT to the upload URL from `create_caption_job`. Safe to call twice. |
| `get_caption_job` | Get a job's status: `awaiting_upload`, `queued`, `transcribing`, `rendering`, `completed` or `failed`. Completed jobs include a 1-hour `download_url`. |
| `wait_for_caption_job` | Wait until a job is completed or failed (polls every 5 s, up to `timeout_sec`, max 50 s on the hosted server). If it times out, call it again. |
| `download_captioned_video` | Get a 1-hour download URL for the finished MP4 of a completed job. |
| `list_caption_jobs` | List the account's recent caption jobs, newest first. Filter by `source` (`api` or `web`) and paginate with `before`. |
| `delete_caption_job` | Permanently delete a job together with its source video and captioned output. |

Typical flow: `list_caption_styles` → `create_caption_job` → `wait_for_caption_job` (repeat until done) → `download_captioned_video`.

Because the hosted server cannot read your local files, videos come in as a public `source_url` or through the presigned upload URL, and finished videos come back as download URLs.

## Connect your client

Replace `ac_live_YOUR_KEY` with your API key.

### Claude Desktop

Claude Desktop connects to remote servers through the `mcp-remote` bridge. Add this to `claude_desktop_config.json` (Settings → Developer → Edit Config):

```json
{
  "mcpServers": {
    "animatecaptions": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://animatecaptions.com/api/mcp",
        "--header",
        "Authorization:${AC_AUTH}"
      ],
      "env": { "AC_AUTH": "Bearer ac_live_YOUR_KEY" }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http animatecaptions https://animatecaptions.com/api/mcp \
  --header "Authorization: Bearer ac_live_YOUR_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "animatecaptions": {
      "url": "https://animatecaptions.com/api/mcp",
      "headers": { "Authorization": "Bearer ac_live_YOUR_KEY" }
    }
  }
}
```

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` (or run **MCP: Add Server** from the Command Palette):

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "animatecaptions-key",
      "description": "AnimateCaptions API key",
      "password": true
    }
  ],
  "servers": {
    "animatecaptions": {
      "type": "http",
      "url": "https://animatecaptions.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:animatecaptions-key}" }
    }
  }
}
```

### Any other MCP client

This is the format shown on the [developers page](https://animatecaptions.com/developers):

```json
{
  "mcpServers": {
    "animatecaptions": {
      "type": "http",
      "url": "https://animatecaptions.com/api/mcp",
      "headers": { "Authorization": "Bearer ac_live_YOUR_KEY" }
    }
  }
}
```

### Test it with curl

```bash
curl -s https://animatecaptions.com/api/mcp \
  -H "Authorization: Bearer ac_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Without a key the endpoint answers `401` with a JSON-RPC error that says `Missing API key. Send "Authorization: Bearer ac_live_..." (create one at /developers).`

## Example prompts

- "Add animated captions to https://example.com/clip.mp4 in the Hormozi style, at the bottom of the frame."
- "List the caption styles, pick a neon one, and caption this video."
- "How many uploads do I have left this month on AnimateCaptions?"

## Also available

- REST API (the same jobs without MCP): see [animatecaptions.com/developers](https://animatecaptions.com/developers)
- Web editor: [animatecaptions.com](https://animatecaptions.com)


## Glama

The hosted server is listed as a [Glama MCP connector](https://glama.ai/mcp/connectors/com.animatecaptions/mcp). You can browse its tools and try it in the [MCP Inspector](https://glama.ai/mcp/inspector) from that page.

[![AnimateCaptions MCP connector](https://glama.ai/mcp/connectors/com.animatecaptions/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.animatecaptions/mcp)

## License

The files in this repository are released under the [MIT License](LICENSE). Use of the hosted AnimateCaptions service is subject to its [terms](https://animatecaptions.com/terms).
