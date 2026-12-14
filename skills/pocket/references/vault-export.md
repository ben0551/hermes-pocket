# Exporting Pocket recordings into a vault or wiki

Use when the user asks to copy Pocket conversations, transcripts or summaries into Obsidian, a wiki or another note store.

## 1. Read from MCP, not REST

`search_pocket_conversations` with no query returns recent recordings with full transcripts, newest first, paged by `data.meta.hasMore` / `data.meta.nextCursor`. Walk every page and record the page total. This avoids a second detail call per recording.

## 2. Pre-flight the destination

- Find the real folder and its exact case (`Pocket/Conversations`, not `pocket/conversations`). On a case-sensitive filesystem a lowercase config silently creates a second, empty tree.
- Read any plugin tracker (`.obsidian/user/*/plugins/*/data.json`) but treat it as a cache: it can list files that no longer exist and miss new ones. Compare tracked paths, actual file count and directory listing before writing.

## 3. Dedupe on the stable recording id

Put `recording_id` in frontmatter and write one file per id. Write only ids not already present; never overwrite an existing note. If an existing note cannot be tied to a recording, resolve it first — do not guess which file is authoritative.

## 4. Date the folder from UTC, not from the display string

`recordingDateLocal` is a human-readable string (weekday, month name, day, year, time) and fails ISO validation silently, which kills an export halfway. Use `recordingDate` (UTC ISO 8601 with `Z`), parse it, convert to the user's timezone, then slice the calendar date for the path — a UTC timestamp can land on a different local day.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

def local_date(recording_date, tz):
    return datetime.fromisoformat(recording_date.replace("Z", "+00:00")) \
        .astimezone(ZoneInfo(tz)).date().isoformat()
```

## 5. Report missing content as missing

A recording with no transcript is unavailable — do not drop it silently and do not backfill a summary in its place. Summaries can be absent even when a transcript exists; report those separately.

## 6. Verify before claiming success

Re-read the destination and report: file count, distinct ids, duplicate ids (must be 0), returned ids missing from disk, and unavailable recordings. Summed folder counts are not a library total.

## 7. Do not call a vault copy device sync

A successful write proves the vault received it, nothing more. Claiming phones or desktops received it requires checking the sync service is running and reading back on a device.

## 8. Prove a scheduled export idempotent

A second run over unchanged data must add 0 files and change 0 — test that before scheduling. Do not restrict a scheduled job's toolsets to a list that omits the Pocket MCP connector: per-job allowlists drop hosted connector tools. Run the job once as a real scheduled fire before trusting it.
