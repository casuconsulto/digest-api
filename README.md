# digest-api

an HTTP API serving oz's daily tech digest — one edition per day, each
with an overview, a ranked list of stories, and a list of projects.
editions are ingested once through an authenticated endpoint and then
read publicly as JSON, so consumers (mainly a dashboard) always read
the current edition at request time instead of a baked-in snapshot.

live at https://api.casuconsulto.click/digest

## endpoints

reads are public; the one write endpoint needs a bearer token.

- `GET /digest` — manifest; HTML for browsers, JSON otherwise
- `GET /digest/health` — liveness, edition count, latest date
- `GET /digest/manifest.json` — machine-readable index of the API
- `GET /digest/latest.json` — `{edition, previousEdition, archive}`,
  where archive entries are
  `{date, overview, generatedAt, storyCount, projectCount}`, newest first
- `GET /digest/editions.json` — the archive list alone
- `GET /digest/editions/<YYYY-MM-DD>.json` — one edition by date
- `POST /digest/editions` — ingest one edition (bearer token required).
  the body is the edition object, or `{"edition": {...}}`. ingest is an
  upsert by date, so re-publishing a rebuilt edition replaces it, and it
  is allowlist-validated: only known edition fields are stored, so a
  stray token/secret field in the payload cannot persist or be served
  back.

## how it works

one Python file (`app.py`), standard library only, backed by SQLite.
it binds to loopback (`127.0.0.1:8009` by default) behind a Caddy
reverse proxy that routes `/digest*` on `api.casuconsulto.click` to it.
in production it runs under systemd (`digest.service`).

editions are produced elsewhere (a daily digest builder) and pushed in
by `publish.py`, which reads the builder's SQLite database read-only —
it is never written — shapes each edition, and POSTs it to the ingest
endpoint:

```
python3 publish.py            # every edition (seed/backfill)
python3 publish.py --latest   # newest only (the daily step)
python3 publish.py --dry-run  # show what would be sent, send nothing
```

re-running publish is safe: upsert-by-date makes it a no-op refresh,
and if a day is missed the next publish backfills it.

## structure

```
app.py          the api server (stdlib python + sqlite)
publish.py      bridge from the digest builder's db to the ingest endpoint
digest.service  systemd unit
tests/          contract tests (auth, allowlist scrub, upsert, shapes)
```

## run / test

requires Python 3; no third-party packages.

```
DIGEST_WRITE_TOKEN=<token> python3 app.py
# serves on 127.0.0.1:8009; override with DIGEST_PORT
# database defaults to data/digest.db; override with DIGEST_DB
```

without `DIGEST_WRITE_TOKEN` set, reads still work and ingest rejects
everything. `publish.py` reads its token from a mode-600 file outside
the repo and its source database path from `DIGEST_SPACE_DB` (with a
default pointing at the builder's usual location); the API base can be
overridden with `DIGEST_API_BASE`.

tests (temporary databases only):

```
python3 -m unittest discover -s tests
```

## status / notes

personal infrastructure serving one dashboard and anyone else who wants
to read the digest as JSON. deploys go through the org's deployment
driver (the tool that deploys projects from a registry manifest and
verifies a per-deploy token live on the site). the production database
is never part of a deploy sync set, so redeploys cannot overwrite
ingested editions.

- [docs/history.md](docs/history.md) — history and rationale moved out
  of this readme

## glossary

| term | meaning |
|---|---|
| oz | the maintainer |
