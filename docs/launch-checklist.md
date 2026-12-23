# Launch checklist

State of the repo on 2026-12-23: the code builds, and every push to `main` publishes a Docker image (`ghcr.io/cobalt-colts/outreach-db`, publicly pullable). Nothing is hosted yet. There are no deployments, no GitHub Pages, and no real `Caddyfile` (only `data/db/Caddyfile.example`). There are also no issues or PRs tracking launch.

| # | Item | Waits on | Notes |
|---|---|---|---|
| 1 | **Pick a host**: a small Linux server with Docker. | Miles + Glenn | Anything that runs `docker compose`, with ports 80/443 open. This decides cost and who has server access. |
| 2 | **Pick the domain / subdomain.** | Glenn + Miles | Replaces `outreach.example.com` in the Caddyfile. |
| 3 | **Point DNS at the server** (an A/AAAA record). | Glenn | Has to be in place before Caddy can get an HTTPS certificate. |
| 4 | **Create the real Caddyfile on the server**: `cp data/db/Caddyfile.example data/db/Caddyfile`, set the domain, and optionally an email for certificate notices. | Miles | Git ignores this file, so it lives only on the server. |
| 5 | **First start**: `docker compose pull && docker compose up -d`. | Miles | The container generates its own login keys in the `outreach-data` volume on first run. |
| 6 | **Load the data**: `docker compose exec outreach-db python tools/csv_to_event.py`. | Miles | Imports 3,700 organizations, all marked active, none verified yet. Decide whether that's acceptable for launch (see #10). |
| 7 | **Create admin accounts**: `docker compose exec outreach-db python tools/create_user.py`. | Miles | One account per person who needs the Admin page. Use strong passwords. |
| 8 | **Remove the committed database backup in `conf/`** and change the password of the account it contains. | Miles | Git history keeps the file even after deletion, so the password change matters more than the delete. |
| 9 | **Protect `main`**: require a PR with one approval before merging. | Miles (repo admin) | Many people have write access, and `main` currently accepts direct pushes. This makes "send PRs to Miles" the enforced workflow. |
| 10 | **Content review**: About and Playbooks text, home page wording, and whether unverified listings go live. Also remove the README's work-in-progress warning when ready. | Glenn + Miles | Good first PRs for Glenn using `docs/editing-guide.md`. |
| 11 | **Decide how updates reach the live site**: manual `docker compose pull && up -d` after merges, or an auto-updater on the server. | Miles | Today a merge builds a new image but doesn't change the live site. |
| 12 | **Backups**: copy the `outreach-data` volume (SQLite database + keys) on a schedule. | Miles | Losing the keys logs everyone out. Losing the database loses admin edits. |
| 13 | **Map tiles**: the maps load tiles straight from `tile.openstreetmap.org` (credit line present). | Miles (later) | Fine at low traffic. If traffic grows, OSM's tile policy expects a tile provider. `@maptiler/leaflet-maptilersdk` is already a dependency, but it's unused. |
| 14 | **README: add the local key step** (`./generatekeypair.sh`) to the Development section. | Glenn (first PR) | Without it, `bun run dev` starts the website but the API crashes. |
