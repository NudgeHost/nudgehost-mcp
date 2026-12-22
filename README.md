# NudgeHost MCP server

NudgeHost is a file-hosting service for people and AI agents. Upload any file and get a link in seconds.

This repository describes NudgeHost's remote MCP server and holds its registry entry. The server runs at `https://www.nudgehost.com/api/mcp`, so there is nothing here to install or run. Full documentation is at [nudgehost.com/docs/api](https://www.nudgehost.com/docs/api).

## Registry entry

The server is listed in the official MCP Registry as `com.nudgehost/file-hosting`. [`server.json`](server.json) in this repository is that entry.

## You need an API key or a sign-in

The MCP server's tools act on a NudgeHost account, the same account you upload with on the website. Every request carries either an API key or, from a client that supports sign-in such as Claude, an access token from signing in to NudgeHost. A free account is enough. Every plan can use the API, including the free one. A free account made from 12 November 2026 holds 1 key at a time, and Lite and older free accounts hold 2.

1. Sign up at [nudgehost.com](https://www.nudgehost.com).
2. Open the API keys panel of your dashboard and create a key. It is shown once, so copy it before you close the panel.
3. Set the environment variable `NUDGEHOST_API_KEY` to that key, then start or restart your client.

Send every request to `www.nudgehost.com`. The apex, `nudgehost.com`, redirects to www, and the `Authorization` header is dropped on that hop, so a good key comes back 401. The setups below already use www.

## The four tools

| Tool | What it does |
|---|---|
| `share_text` | Publishes text as a file and returns the link, in one call. A filename ending in `.html` or `.htm` produces a page the recipient reads in the browser. A `.csv` or `.json` file opens in the table or JSON viewer. A `.md` or `.markdown` file shows as formatted text, with a Source view and a Copy source button, and HTML inside it shows as typed. Any other filename shows the text as plain text, with a Copy text button. Markdown and plain text also have the raw text at the link plus `/raw`. Content is capped at 2MB, measured in UTF-8 bytes. |
| `create_upload_url` | Starts an upload for a file the server does not hold, and returns the URL to send the bytes to. That URL expires after 300 seconds. |
| `complete_upload` | Finishes an upload once the bytes have been sent. Calling it twice is safe. A ZIP with a file named `index.html` inside, in any folder, becomes a hosted site at its own address. A ZIP without an `index.html`, or over 100MB, stays a download. |
| `list_links` | Lists the account's links, newest first, after a line saying how many active links the account has and how many its plan holds. `limit` takes a whole number from 1 to 100 and defaults to 50, and `cursor` fetches the next page. |

ChatGPT gets three more tools:

| Tool | What it does |
|---|---|
| `publish_file` | Publishes a file attached to the chat or a file ChatGPT made, such as a PDF, an image or a ZIP of a static website, up to 400MB or the plan's file size limit if that is lower. |
| `delete_link` | Deletes one link, named by its link name or address. The link stops opening at once, its file and any earlier versions are removed from storage, and the name is never given out again. Calling it again for a deleted link changes nothing. It works on the Lite, Pro and Studio plans, and each account can delete 10 links an hour from ChatGPT. A site with a custom domain is refused until the domain is removed in the dashboard. |
| `replace_file` | Replaces the file behind one link with an attached file or with text and a file name. The address, QR code, password, end date and open count stay the same. Pro keeps the old file as one of its last 10 earlier versions and Studio as one of its last 30, and on the free plan and Lite the old file is deleted. A web page or site takes only an HTML file or a ZIP that holds index.html, so its address keeps opening. The same content sent to the same link again within 10 minutes changes nothing. |

ChatGPT may ask you to confirm before it publishes, deletes or replaces something, and it doesn't always. Name the exact link in your message, because a deleted link can't be brought back, and on the free plan and Lite a replaced file is deleted. None of the tools adds a password or sets an end date. The account owner does those in the [dashboard](https://www.nudgehost.com/dashboard). A client that connects with an API key sees the four tools above.

## Connecting a client

These setups are copied from [Connecting a client](https://www.nudgehost.com/docs/api#connecting-a-client) on the docs page.

Each setup below names an environment variable, NUDGEHOST_API_KEY, rather than the key itself, so the key stays out of the config file. Set that variable to an API key from your dashboard, then start or restart the client so it reads the new value.

**Claude Code.** Put this in .mcp.json in the folder you start Claude Code from. Tested 13 October 2026, on its default runtime and with MCP_PROTOCOL_NEGOTIATION set to legacy.

```json
{
  "mcpServers": {
    "nudgehost": {
      "type": "http",
      "url": "https://www.nudgehost.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${NUDGEHOST_API_KEY}"
      }
    }
  }
}
```

**Cursor.** Add this entry to ~/.cursor/mcp.json, which Cursor reads for every project. Tested 13 October 2026.

```json
{
  "mcpServers": {
    "nudgehost": {
      "url": "https://www.nudgehost.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:NUDGEHOST_API_KEY}"
      }
    }
  }
}
```

**Codex CLI.** Add this table to ~/.codex/config.toml. It needs no feature flag. Tested 13 October 2026.

```toml
[mcp_servers.nudgehost]
url = "https://www.nudgehost.com/api/mcp"
bearer_token_env_var = "NUDGEHOST_API_KEY"
```

The Codex CLI test covered connecting and listing links.

## Cursor plugin

This repository is also a Cursor plugin. Its mcp.json points Cursor at the server above, and .cursor-plugin/plugin.json declares one required setting, NUDGEHOST_API_KEY, for an API key from the API keys panel of your NudgeHost dashboard. The plugin holds no key itself.

## Example

[Publishing a ZIP as a site from Cursor](examples/publish-a-zip-with-cursor.md) walks through the three steps that turn a folder into a live site.

## Rate limits

Each key gets a fixed number of requests per 60 second window, set by the account's plan.

- Free: 20 requests per 60 seconds
- Lite: 20 requests per 60 seconds
- Pro: 60 requests per 60 seconds
- Studio: 150 requests per 60 seconds

The MCP tools and the REST API share one budget per key. A client that signs in gets one budget per account instead, shared by every app signed in to it. Upload size and the number of live links also depend on the plan, and the [pricing page](https://www.nudgehost.com/pricing) has the current figures.

## Licence

The text and examples in this repository are under the [MIT licence](LICENSE). The NudgeHost service has its own [terms](https://www.nudgehost.com/terms).
