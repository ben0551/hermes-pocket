# Pocket REST API (fallback)

The MCP server covers every normal task. Use REST only when the user needs a shape MCP does not return, or when the MCP server is unreachable.

**Base:** `https://public.heypocketai.com/api/v1`
**Auth:** `Authorization: Bearer pk_...` — key from Pocket → Settings → Developer → API Keys.

## GET /public/recordings

Paginated list.

```json
{
  "success": true,
  "data": [
    {
      "id": "desktop_xxx",
      "title": "Meeting name",
      "duration": 3501,
      "state": "completed",
      "language": "en",
      "recording_at": "2026-10-16T02:10:27Z",
      "created_at": "2026-10-16T03:10:00Z"
    }
  ],
  "pagination": {"page": 1, "limit": 50, "total": 9}
}
```

`duration` can be `null`; `recording_at` is UTC.

## GET /public/recordings/{id}

Full recording with transcript and summaries.

```json
{
  "success": true,
  "data": {
    "id": "desktop_xxx",
    "title": "Meeting name",
    "transcript": {
      "metadata": {"duration": 3501.76, "language": "en"},
      "segments": [{"start": 0, "end": 21.44, "text": "..."}],
      "text": "full transcript text"
    },
    "speakers": [],
    "summarizations": {
      "uuid-key": {
        "id": "...",
        "processingStatus": "completed",
        "v2": {"summary": {"markdown": "## Summary\n\n..."}}
      }
    }
  }
}
```

- `summarizations` is a **dict keyed by UUID**, not a list. Iterate `.values()` and pick `processingStatus == "completed"`.
- Notes live three levels deep: `summarizations.{key}.v2.summary.markdown`.
- **No action-item field.** Action items appear only as prose inside that markdown. Use MCP `search_pocket_actionitems` for structured actions.

## POST /public/search

Semantic search across recordings.

```json
{
  "success": true,
  "data": {
    "userProfile": {"dynamicContext": ["..."], "staticFacts": ["..."]},
    "relevantMemories": [
      {
        "content": "...",
        "metadata": {"source": "turbopuffer"},
        "recordingDate": "2026-10-16T03:31:08.825Z",
        "recordingId": "desktop_xxx",
        "relevanceScore": 12.75
      }
    ]
  }
}
```

## Parsing gotchas

- **Control characters.** Responses contain raw newlines inside string values, so `json.loads()` on piped curl output fails. Save to a file first, then `json.loads(raw, strict=False)` or strip `[\x00-\x1f\x7f]` before parsing.
- **401 with a working key.** A bearer key that authenticates over MCP has returned 401 on `/public/recordings`. Re-authenticate and retest before concluding the endpoint is gone; prefer MCP, which returns full transcripts without a second detail call.

## Minimal client

```python
import json, subprocess

def recordings(api_key, page=1, limit=50):
    out = subprocess.run(
        ["curl", "-s", "-H", f"Authorization: Bearer {api_key}",
         f"https://public.heypocketai.com/api/v1/public/recordings?page={page}&limit={limit}"],
        capture_output=True, text=True).stdout
    return json.loads(out, strict=False)["data"]
```
