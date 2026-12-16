# Security

Meetly is an assignment build that records real audio and sends it to OpenAI with a key the operator pastes into Settings. It has no accounts. Treat a running instance as a single-operator workstation.

## Assets

| Asset | Where | Exposure |
|---|---|---|
| OpenAI API key | `settings.value` for key `openai_api_key` | SQLite file, and `PUT /api/settings/ai` with no auth |
| Meeting audio | `backend/media/` | `GET /api/meetings/{id}/media` with no auth |
| Transcripts, summaries, action items | SQLite | List and detail routes with no auth |
| Clip files | `backend/media/` plus `clips.share_token` | Intentionally public to anyone with the token |
| Authored demo meetings | Same tables, `source` flagged | Not customer data, still served by the same open API |

The server clears the `OPENAI_API_KEY` environment variable on boot and then reads the key from the database. A key in the environment is not a second secret channel. A key in the database is readable by anyone with the file or the settings endpoint.

## Trust boundaries

```text
Browser on the operator's machine
        │  no session
        ▼
FastAPI  ──►  SQLite and media directory
        └──►  OpenAI Whisper and Chat Completions
Public internet
        │  if the port or a clip URL is shared
        ▼
same API, including settings and media
```

`GET /api/clips/{token}` and `GET /api/clips/{token}/media` are documented as public. Sharing a clip means sharing that slice of audio and transcript with anyone who has the URL.

`POST /api/calendar/connect` does not perform OAuth. The response says `simulated: true`.

## Threats

| Threat | Notes |
|---|---|
| Another process on the machine reads `meetly.db` | The API key and every transcript are in that file |
| The API is bound on a public interface | Meetings, audio, and the key endpoint are all open |
| A forwarded clip link | Working as designed. There is no expiry or revoke flow described on the token |
| Prompt injection from a transcript | The transcript is sent to the model as the source text. A participant can say things that try to steer the summary |
| Seeding on an empty database | Boot seeding refuses to run once a settings row exists, specifically so a saved key survives an empty meeting list |

## What this deployment is for

Local demo and the hosted assignment pair (API on Render, UI on Vercel, `CORS_ORIGINS` set to the frontend). It is not a multi-tenant recorder. Do not point it at meetings whose participants have not agreed to the recording, and do not reuse the SQLite file from a demo as if it were empty of secrets.

Adding accounts later is a `user_id` column and a filter on every query, which the README calls out as the migration. Until that filter exists, network access is the only access control.
