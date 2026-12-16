# API

FastAPI. Interactive docs: `http://localhost:8000/docs` when `uvicorn app.main:app` is running.

No authentication is required on any route.

## Meetings

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/meetings` | List. Query `status=recorded`, `upcoming`, or `all` |
| `GET` | `/api/meetings/{id}` | Meeting plus participants, segments, summary, action items, highlights |
| `POST` | `/api/meetings` | Create a record without audio |
| `DELETE` | `/api/meetings/{id}` | Delete the row and its media |
| `GET` | `/api/meetings/{id}/transcript` | Segments only |
| `GET` | `/api/meetings/{id}/media` | Audio file, HTTP Range |
| `GET` | `/api/meetings/{id}/summary?template=` | Summary for one of the five templates |
| `GET` | `/api/stats` | Dashboard counts |
| `GET` | `/api/templates` | General, Sales, Engineering, 1-on-1, Product |

## Recording

`POST /api/meetings/record` as `multipart/form-data`.

| Field | Meaning |
|---|---|
| `audio` | Browser blob |
| `title` | Meeting title |
| `platform` | Zoom, Meet, Teams, or similar |
| `marks` | JSON array of elapsed seconds marked during the call |

```json
{ "meeting_id": 14, "title": "Client call - Northwind" }
```

Poll `GET /api/meetings/{id}`. `processing_status` moves from `processing` to `ready`, or to `failed` with `processing_error`.

## Highlights, actions, clips

| Method | Path |
|---|---|
| `GET` | `/api/highlights` |
| `POST` | `/api/meetings/{id}/highlights` |
| `DELETE` | `/api/highlights/{id}` |
| `GET`, `POST` | `/api/meetings/{id}/action-items` |
| `PATCH`, `DELETE` | `/api/action-items/{id}` |
| `POST` | `/api/clips` |
| `GET` | `/api/clips/{token}` |
| `GET` | `/api/clips/{token}/media` |

Highlight create body:

```json
{ "title": "Pricing objection", "category": "insight", "start_time": 30, "end_time": 45 }
```

`POST /api/clips` runs ffmpeg, stores a new file, and returns a share token. `GET /api/clips/{token}` is public and includes the transcript slice for that range.

## Search, settings, calendar

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/search?q=` | Keyword search across six sources. Hits carry a timestamp when the source has one |
| `GET` | `/api/settings/ai` | Masked key status and selected models |
| `PUT` | `/api/settings/ai` | Save key, summary model, transcription model |
| `GET` | `/api/settings/ai/models` | Models visible to that key |
| `POST` | `/api/settings/ai/test` | Live provider check |
| `GET` | `/api/calendar` | Upcoming and past rows from the database |
| `POST` | `/api/calendar/connect` | Placeholder. Body of the response includes `simulated: true` |

The OpenAI key is read from the `settings` table on each request. The process clears `OPENAI_API_KEY` from the environment on boot so a shell variable cannot silently override the Settings screen.

Media routes depend on Range requests. A client that only understands `200` with a full download will not seek correctly.
