---
name: pocket
description: "Use when working with Pocket recordings, meeting notes or action items."
version: 0.1.0
author: Ben Fischer
license: MIT
platform: [linux, macos, windows]
---

# Pocket (heypocket) recordings

Pocket records meetings and conversations, transcribes them, writes meeting notes (overview, decisions, action items), and generates one-tap actions. This plugin connects Pocket's official MCP server, so the agent can search recordings, read notes and transcripts, and update actions.

Tools surface as `mcp__pocket__<tool>` (this package names its server `pocket`). Do not guess the names: call `tool_search` for `pocket meetings` or `pocket action items` and use what it returns.

## Verify the connection before reporting anything

`get_account_info` is the cheapest proof of a working connection: one call returns email, display name, plan (`free` or `pro`) and active organization. Call it before telling a user Pocket is unavailable — a cached "not connected" line from an earlier session is the most common false negative, and reporting a connected service as broken is worse than saying nothing.

## Tools and plan gating

| Tool | What it does | Plan |
|---|---|---|
| `get_account_info` | identity, plan, active organization | all |
| `list_pocket_folders` | folders and spaces with recording counts | all |
| `search_pocket_conversations` | semantic + keyword search over titles, notes and transcripts; with no query, recent recordings with full transcripts, paged by `data.meta.hasMore` / `data.meta.nextCursor` | all |
| `get_pocket_conversation` | notes + full transcript by `recordingId` (up to three per call) | Pro |
| `query_pocket_meetings` | Pocket's own assistant answers across meetings; 20–90s | Pro |
| `search_pocket_actionitems` | one-tap actions, filtered by status, priority, type, due or recording dates | all |
| `update_pocket_actionitem` | change status, priority, due date, label, assignee, context | all |
| `search_pocket_conversations_timerange` | deprecated; call search without a query instead | all |

The server advertises seven tools; a free-plan connection exposes six. A missing Pro tool is plan gating, not missing data — say which it is.

## Reads: the order that works

1. **`search_pocket_conversations`** with a few keywords, not a sentence, narrowed by `recordingDateAfter` / `recordingDateBefore` (ISO 8601) and `folderIds`. Hits carry `notes` (the full meeting notes) and `transcriptMatches` excerpts in time order.
2. **`get_pocket_conversation`** with `recording_ids` for the record itself. `text` (default) is one line per speaker turn prefixed `[mm:ss]`; `segments` returns raw timed segments. Read the transcript for commitments, exact wording and numbers — notes are a summary.
3. **`query_pocket_meetings`** only to locate meetings or to recap. Its answer is synthesized and can leave items out, so confirm specifics against the transcript. Use `detail: complete` for prep, recaps and follow-ups.

`sharedSearchIncomplete` in a search response means not every shared meeting was searched: narrow the dates or folder before concluding nothing mentions it. `transcriptAvailable: false` means not transcribed yet, not empty.

## Action items

- Search with `search_pocket_actionitems`, then filter `status == "TODO"` and leave `COMPLETED` alone.
- `update_pocket_actionitem` takes a single `actionItemId`. Batch by issuing several calls in one turn, never one call carrying an array.
- Omitted fields are unchanged; `dueDate`, `assignee` and `context` are cleared with `""` or `null`. `dueDate` accepts `YYYY-MM-DD` or an ISO 8601 timestamp that includes a timezone.
- Re-search after writing and compare against `data.total` to prove every item flipped.
- `insufficient scope: recordings:write` means the credential is read-only. Pocket requires a Read & write API key for this tool; retrying with another `_turn_id` will not fix a scope denial, and reads working does not prove writes work.
- `search_pocket_actionitems` returns only the one-tap actions. A meeting's complete follow-up list lives in the notes returned by `get_pocket_conversation`.

## Pitfalls

- **`_turn_id`**: omit it on the first tool call of a new prompt; otherwise copy the id from the most recent tool result in the same turn. Never reuse an id from an earlier turn.
- **Timestamps are UTC.** `recordingDate` is UTC ISO 8601; `recordingDateLocal` is a human-readable display string, so never parse it as a date. Convert to the user's timezone before quoting a time, a date or a folder path.
- **`duration` can be null.** Use `duration or 0`.
- **OAuth is read-only.** The server's OAuth scope is `mcp:read` only; updating action items needs the API key path.
- **Folder counts are not a total.** Shared and root recordings may sit in no folder, so summed counts can understate the library.
- **Prefer MCP over REST.** The REST payload nests notes three levels deep at `summarizations.{uuid}.v2.summary.markdown` and returns no action-item field at all. See `references/rest-api.md` when REST is unavoidable.

## Exporting recordings into a vault or wiki

See `references/vault-export.md`. Dedupe on the recording id, write only ids not already present, and reconcile counts before claiming success.
