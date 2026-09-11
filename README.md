# Lobbyist Registry Explorer — SUPERSEDED

> **This repo is not the canonical source and is not deployed.**
> The live code is **`jmkyyz/statcan-explorer`, directory `lobbyist/`**.

This repo is a snapshot of the monorepo's `lobbyist/` directory taken on
**2026-07-06**. Development continued in the monorepo after the split (20 more
commits through 2026-07-21) and none of it landed here, so everything below is
stale. Nothing points at this repo.

## What is missing or broken here

- **`send_lobby_weekly.py` does not exist here.** The weekly alert email has
  always been sent by the monorepo copy.
- **`build_parquet.py`, `static/`, `wasm-prototype.html` are absent** — the
  DuckDB-WASM frontend was built after this snapshot.
- **`render.yaml` declares `rootDir: lobbyist`**, a directory that does not
  exist in this repo. A Render deploy from here fails at build.
- **`update_lobby_db.sh` uses monorepo-relative paths** (`REPO_ROOT="$SCRIPT_DIR/.."`
  and `python3 lobbyist/build_db.py`). Run from this layout it resolves to this
  repo's *parent* and a `lobbyist/` that isn't there.
- `app.py`, `build_db.py`, `patch_recent.py` and `lobby-explorer.html` are all
  two weeks behind their monorepo counterparts.

## Where things actually live

| Thing | Location |
|---|---|
| Source of truth | `jmkyyz/statcan-explorer` → `lobbyist/` |
| Daily data pipeline | `.github/workflows/lobby-db-update.yml` in the monorepo |
| Published database | `db-latest` release on `jmkyyz/statcan-explorer` |
| Render service `lobbyist-explorer` | built from the monorepo, `rootDir: lobbyist` |
| Weekly alert email | `lobbyist/send_lobby_weekly.py` in the monorepo |

Kept only so the URL keeps resolving. Do not develop here; do not point a
scheduler, deploy, or agent session at it.
