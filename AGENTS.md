# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is the **Go 夜读 (TalkGo / Night Reading Go)** community website — a Hugo static site at `talkgo.org`. The primary build tool is Hugo; a trivial Go module exists at the root for contributor CI badges.

### Services

| Service | Purpose | Command |
|---|---|---|
| Hugo dev server | Serves site locally with live-reload | `hugo server -D --bind 0.0.0.0 --port 1313 --baseURL http://localhost:1313` |

### Key commands

- **Build site**: `make all` (runs `hugo -D --minify`, output in `public/`)
- **Dev server**: `hugo server -D` (live-reload on content changes)
- **Go tests**: `go test -v ./...`
- **Go lint**: `go vet ./...`

### Gotchas

- Hugo must be installed as a system package (`sudo apt-get install -y hugo`); it is not managed via `go.mod`.
- The config file is `config.toml` (Hugo TOML format). The site uses the `hugo-material-docs` theme bundled under `themes/`.
- `config.toml` sets `canonifyurls = true` and `baseurl = "https://talkgo.org/"`. When running locally, pass `--baseURL http://localhost:1313` to avoid broken asset URLs.
- The `examples/gin_examples/` sub-directory is a standalone Gin demo app (requires Docker/Postgres) and is not part of the main site build.
