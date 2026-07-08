# Lobbyist Registry Explorer

Flask + SQLite explorer over the federal Registry of Lobbyists bulk data
export, with an AI assistant (`/api/ask`, Claude via the Anthropic API) that
answers questions over the database.

## Files

- `app.py` — Flask app serving `lobby-explorer.html` and the JSON API
- `build_db.py` — builds `lobby.db` from the lobbycanada.gc.ca bulk export
- `patch_recent.py` — light top-up of recent registrations
- `update_lobby_db.sh` — refresh script (bulk file + light checks only; no
  per-record scraping of lobbycanada.gc.ca)
- `render.yaml` — Render deploy config

## Run locally

```bash
pip install -r requirements.txt
python build_db.py     # one-time: builds lobby.db (not committed)
python app.py
```

## Environment

- `ANTHROPIC_API_KEY` — enables the `/api/ask` AI assistant (optional; the
  endpoint returns 503 without it)

---

Split out of the `jmkyyz/statcan-explorer` monorepo (July 2026); this repo is
the canonical home.
