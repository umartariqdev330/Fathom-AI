# Database

SQLite file: `backend/meetly.db`. SQLAlchemy models are in `backend/app/models.py`. The same models are written to work against PostgreSQL. Nothing in the queries depends on SQLite-specific SQL beyond the development default.

Boot calls `ensure_columns()`, which adds a missing column and leaves an existing column alone.

## Tables

### `users`

`id`, `name`, `email`, `avatar`, `created_at`. A workspace owner row. Not used as an authentication principal.

### `settings`

`key` (primary key), `value`. Holds `openai_api_key` and the selected model names. The key is a secret stored as a plain string in this file.

### `meetings`

| Column | Notes |
|---|---|
| `title`, `description` | |
| `date`, `duration` | |
| `meeting_type`, `platform` | |
| `recording_url` | |
| `status` | Product status such as recorded or upcoming |
| `media_filename`, `media_mime` | File under `backend/media/` |
| `source` | Live recording versus authored demo |
| `processing_status`, `processing_error` | `processing`, `ready`, `failed` |
| `created_at` | |

### Children of `meetings`

| Table | Columns |
|---|---|
| `participants` | `meeting_id`, `name`, `email`, `avatar`, `role` |
| `transcript_segments` | `meeting_id`, `speaker`, `start_time`, `end_time`, `text` |
| `summaries` | `meeting_id`, `overview`, `key_points`, `decisions`, `topics`, `insights`, `generated_by` |
| `action_items` | `meeting_id`, `task`, `assignee`, `due_date`, `status`, `timestamp` |
| `highlights` | `meeting_id`, `title`, `start_time`, `end_time`, `transcript_excerpt`, `speaker`, `category`, `created_at` |
| `clips` | `meeting_id`, `title`, `start_time`, `end_time`, `share_token`, `views`, `created_at`, `media_filename` |

`generated_by` is the provenance flag: language model, local extraction, or hand-authored demo content.

## Relationships

```text
meetings 1 ── * participants
meetings 1 ── * transcript_segments
meetings 1 ── 0..1 summaries
meetings 1 ── * action_items
meetings 1 ── * highlights
meetings 1 ── * clips
settings     (independent key/value)
users        (independent)
```

Deleting a meeting deletes its media file. Clip audio is a second file named on the clip row. Orphan sweeping lives in `services/storage.py`.

## Seed data

`python seed.py` creates tables and leaves them empty. `python seed.py --demo` inserts eight meetings through the same models. Boot-time seeding runs only when the database has no meetings and no settings, so a restart does not drop a saved API key.

## Media files

Audio bytes are not BLOBs. `media_filename` points at `backend/media/`. HTTP Range on that file is what makes the player seek. Clip cutting re-encodes with ffmpeg so the cut lands on the requested second rather than the nearest keyframe.
