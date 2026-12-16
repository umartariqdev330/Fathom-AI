# Architecture

**Meetly** (repository folder `Fathom AI`) records a browser tab, transcribes it, and turns the transcript into summaries, action items, highlights, and shareable clips.

This file is the structural view. The product narrative and the "real versus authored" table live in `README.md`.

| Layer | Choice |
|---|---|
| UI | React 19, Vite, Tailwind v4, TanStack Query, React Router 7 |
| API | FastAPI, Pydantic v2 |
| Database | SQLAlchemy on SQLite (`backend/meetly.db`) |
| Media | Files on disk, served with HTTP Range |
| Speech and language | OpenAI Whisper (`verbose_json`, segment timestamps) and Chat Completions |
| Clips | ffmpeg through `imageio-ffmpeg` |

```mermaid
flowchart LR
  REC[MediaRecorder] -->|blob plus marks| API[POST /api/meetings/record]
  API --> FS[(media files)]
  API --> BG[BackgroundTasks]
  BG --> W[Whisper]
  W --> G[Summarize]
  G --> DB[(SQLite)]
  UI[React] <--> API
  API -->|ffmpeg| FS
```

Upload returns as soon as the meeting row exists with `processing_status=processing`. The UI polls until `ready` or `failed`. A failure is written onto the row.

## Modules

| Path | Role |
|---|---|
| `backend/app/models.py` | Nine tables |
| `backend/app/api/recordings.py` | Upload, transcribe, summarize, resolve mid-call marks |
| `backend/app/api/meetings.py` | List, detail, transcript, media, summary templates, stats |
| `backend/app/api/clips.py` | Cut a range and serve it by share token |
| `backend/app/api/search.py` | `ILIKE` across transcript, title, summary, actions, highlights, participants |
| `backend/app/api/settings.py` | Runtime model key, stored in `settings` |
| `backend/app/services/` | Whisper, LLM plus local extraction fallback, templates, storage, ffmpeg |
| `backend/app/seed/` | Eight authored meetings loaded by `seed.py --demo` |
| `frontend/src/pages/` | Dashboard, meetings, detail, highlights, search, calendar, settings, shared clip |

Schema changes are an idempotent column check in `database.ensure_columns()` on boot. There is no Alembic history.

## Design choices

- **The transcript is the source of truth.** Summaries, highlights, and search offsets all point at segment times. The UI keeps the transcript on screen for that reason.
- **Tab audio plus microphone is the capture path.** A bot that joins Zoom, Meet, or Teams is not part of the system. `getDisplayMedia` with tab audio is.
- **Provenance is stored.** `summaries.generated_by` records whether the text came from the model, local extraction, or the hand-authored seed.
- **Template switches re-read the transcript.** They do not rename sections of a cached blurb.
- **Demo rows are real rows.** `source` distinguishes them. They use the same tables as a recording.
- **Calendar connect is the placeholder.** `POST /api/calendar/connect` returns `simulated: true`. Other routes read and write SQLite.

## Accounts

There is no user authentication. `users` exists as a workspace-owner row for seeded data. Public clip links are public by design. See [SECURITY.md](SECURITY.md).
