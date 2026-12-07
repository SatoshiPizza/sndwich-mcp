# Sndwich

Official remote MCP server for [Sndwich](https://sndwich.app) — the social media scheduler that writes in your voice. Hosted [Model Context Protocol](https://modelcontextprotocol.io/) server, Streamable HTTP, OAuth 2.1.

**Server URL:** `https://sndwich.app/api/mcp`

See your connected social accounts and the persona each one writes as, turn an idea into a finished post in that persona's voice, plan a week of posts, save drafts, schedule or publish, attach your own media, and check how recent posts did — all from chat.

## Connect

**Claude (claude.ai, desktop)** — Settings → Connectors → Add custom connector → paste `https://sndwich.app/api/mcp`, name it Sndwich → Connect → sign in → Allow.

**Claude Code**

```bash
claude mcp add --transport http sndwich https://sndwich.app/api/mcp
```

Then run `/mcp`, pick sndwich and sign in.

**ChatGPT** — add a custom MCP server (remote) with the URL above; sign-in is OAuth.

**Cursor** — add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sndwich": {
      "url": "https://sndwich.app/api/mcp"
    }
  }
}
```

**VS Code, Windsurf, Codex and other MCP clients** — add a Streamable HTTP server with the URL above. Sign-in is OAuth with dynamic client registration — no client ID or API key to configure. If a client can't do OAuth, create a personal key in Sndwich → Settings → AI assistants and send it as `Authorization: Bearer <key>`.

## Before you connect

You need a Sndwich account ([sign up](https://sndwich.app)) with at least one connected social account (X, Instagram, Telegram, Threads, or Facebook). Writing posts in a persona's voice uses your plan's AI allowance. Rate limits: 10 writes and 20 saves a minute.

## What agents can do

| Category | Capabilities |
| --- | --- |
| Accounts | `list_accounts` lists connected social accounts and the persona each one writes as; `list_personas` lists the voices posts can be written in |
| Writing | `write_post` rewrites an idea as a finished post in a persona's voice, shaped for X, Instagram, or Telegram, and saves nothing; `plan_week` drafts a week of posts for an account, each with a suggested time, and saves nothing |
| Posts | `create_post` saves a draft by default and schedules or publishes only when asked — on X also as a thread or an X Article; `create_posts` saves up to 14 posts at once; `list_scheduled_posts` shows scheduled and recent posts with status, link, and error |
| Changes | `reschedule_post` moves a post that hasn't gone out; `cancel_post` cancels a draft or scheduled post that hasn't gone out |
| Media | `list_media` lists your recent images and videos; `upload_media` copies one in from a public https link so it can be attached via `media_ids` |
| Results | `get_results` returns views, likes, reposts, and replies for recent posts, best first |

The hosted runtime is the source of truth for tool names and schemas.

## Notes

- **Publishing is live to real social accounts.** `create_post` / `create_posts` with `mode: "now"` publish immediately and `mode: "schedule"` publishes at the given time. Confirm the account, text, and time before letting the agent publish or schedule, and leave your client's tool-approval prompts on for write tools.
- Posts are saved as drafts unless you ask to schedule or publish.
- The server can't see passwords, session cookies, social network tokens, or billing, and can't edit or delete posts that are already published.
- Disconnect any time in Sndwich → Settings → AI assistants; access ends at once.

## Docs

- MCP guide: https://sndwich.app/mcp
- Privacy policy: https://sndwich.app/privacy
- Server URL: https://sndwich.app/api/mcp
- Official MCP Registry: [`app.sndwich/sndwich`](https://registry.modelcontextprotocol.io/v0/servers?search=app.sndwich)
- Support: hi@sndwich.app

This repository holds the server's public listing metadata (`server.json` for the MCP Registry); the server itself is hosted by Sndwich.

## License

MIT
