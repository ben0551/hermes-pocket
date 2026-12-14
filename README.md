# Pocket for Hermes

Ask your agent about your Pocket recordings: what was decided, who committed to what, what is still open — then close the action items without opening the app.

This is a **portable Agent Plugin** (`plugin.json` + `mcp.json` + `skills/`) for [Hermes Agent](https://hermesagent.com). It declares [Pocket's official MCP server](https://public.heypocketai.com/mcp) and ships the skill that teaches an agent to use it properly.

> **Unofficial.** Not affiliated with, endorsed by or supported by Pocket / HeyPocket. It talks only to the public MCP endpoint Pocket publishes, with a credential you create.

## What you get

- **Search** recordings by keyword, date and folder; semantic search across titles, notes and transcripts.
- **Read** meeting notes (overview, decisions, action items) and full transcripts with speaker turns and timestamps.
- **Ask** across meetings (Pro plans).
- **Update** action items: mark done, reprioritise, reschedule, reassign.

## Install

Once listed in the Hermes plugin catalog:

```bash
hermes plugins install heypocket
hermes plugins enable heypocket
```

Straight from this repo:

```bash
hermes plugins install ben0551/hermes-pocket
hermes plugins enable heypocket
```

Or one command for just the MCP connection, no plugin:

```bash
hermes mcp add pocket https://public.heypocketai.com/mcp --header "Authorization: Bearer pk_your_key"
```

Desktop users can also open this link, which adds the server with the key left as a placeholder for your `POCKETAI_API_KEY`:

```
hermes://mcp/install?name=pocket&config=eyJ1cmwiOiJodHRwczovL3B1YmxpYy5oZXlwb2NrZXRhaS5jb20vbWNwIiwiaGVhZGVycyI6eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyICR7UE9DS0VUQUlfQVBJX0tFWX0ifX0
```

## Credentials

Create a key at **Pocket → Settings → Developer → API Keys**, then set it in the plugin's settings (`hermes plugins config heypocket`) — it is stored as a Hermes secret, never in this repo and never in `mcp.json`.

Use a **Read & write** key. A read-only key works for search and reading, but `update_pocket_actionitem` fails with `insufficient scope: recordings:write`. Pocket's OAuth flow is read-only (`mcp:read`) and is not the path for writes.

## Plans

The server advertises seven tools; a **free** plan exposes six. `get_pocket_conversation` (notes and full transcript by id) and `query_pocket_meetings` (Pocket's assistant) are Pro-only, so on a free plan use `search_pocket_conversations`, which returns notes and transcript excerpts, plus recency mode for full transcripts.

## Privacy and data flow

- The plugin holds no logic and no credentials. Requests go from your machine to `https://public.heypocketai.com/mcp` with your key, in the `Authorization` header, over HTTPS.
- Hermes interpolates `${POCKETAI_API_KEY}` at connect time from its secret store. Nothing is written to this repository.
- No telemetry, no analytics, no third-party hops. Recording data is whatever Pocket returns to your own account.
- Uninstalling removes the MCP server and the bundled skill; the key stays in your Hermes secret store until you delete it.

## Tools

| Tool | Purpose | Plan |
|---|---|---|
| `get_account_info` | identity, plan, organization | all |
| `list_pocket_folders` | folders and spaces with counts | all |
| `search_pocket_conversations` | search, or recent recordings with transcripts | all |
| `get_pocket_conversation` | notes + transcript by id | Pro |
| `query_pocket_meetings` | assistant answers across meetings | Pro |
| `search_pocket_actionitems` | one-tap actions with filters | all |
| `update_pocket_actionitem` | update one action | all |

## Licence

MIT. The skill is the useful part — read `skills/pocket/SKILL.md` if you want to know what it teaches and why.
