# Launch checklist

**Last checked: 2026-12-23.** The test site is live at **https://outreach.ftc6547.org**. Cloudflare sits in front of it, and Caddy on the server serves a Let's Encrypt certificate (valid until 2027-02-28). Every page loads (`/`, `/map`, `/about`, `/playbooks`, `/login`, `/admin`). The API serves all 3,700 organizations, and creating an event without logging in is refused (401). Every push to `main` still publishes a Docker image (`ghcr.io/cobalt-colts/outreach-db`). The live site changes only when someone updates the server.

Update this file whenever an item changes. Change the date at the top, move finished items to **Done**, and keep the open table short.

## Open

| # | Item | Waits on | Notes |
|---|---|---|---|
| 8 | **Remove the committed database backup** `conf/db.sqlite.bak-20260818-194414`, and **change the password** of the admin account inside it. | Miles | The file is public and holds one admin's email and argon2 password hash. Deleting it doesn't remove it from git history, so the password change is the part that matters. Make sure no live admin account uses that password. Also add `conf/*.bak*` (or `conf/*.sqlite*`) to `.gitignore`. Today it only ignores `conf/*.sqlite`, so the next backup could be committed by accident too. |
| 9 | **Protect `main`**: require a PR with one approval, and don't let admins bypass it. | Miles | `main` accepts direct pushes. 12 people have access, and 6 of them are admins. If admins can bypass the rule, it protects very little. This makes "send PRs to Miles" the enforced workflow. |
| 7 | **Admin accounts on the live site**: one per person who needs the Admin page, with strong passwords (`docker compose exec outreach-db python tools/create_user.py`). | Miles | Can't be checked from outside. Confirm who has one. |
| 12 | **Backups**: copy the `outreach-data` volume (SQLite database + login keys) on a schedule. | Miles | More urgent now that the site is live. Losing the keys logs everyone out. Losing the database loses admin edits. |
| 11 | **How updates reach the live site**: manual `docker compose pull && docker compose up -d` after merges, or an auto-updater. Write down who has server access. | Miles | Today a merge builds a new image but doesn't change the live site. |
| 15 | **Test site or real launch?** Decide whether `outreach.ftc6547.org` is the final address. | Glenn + Miles | `robots.txt` allows all crawling, so search engines can already index the test site, including unverified listings. If it's still a test, add a `noindex` until launch. |
| 16 | **Cloudflare SSL mode**: confirm it's set to **Full (strict)**. | Miles / whoever runs Cloudflare | The server has a valid certificate, so strict mode works. The weaker modes leave the Cloudflare-to-server hop unchecked. |
| 10 | **Content review**: About and Playbooks text, home page wording, and whether unverified listings go live. | Glenn + Miles | Good small PRs for Glenn using `docs/editing-guide.md`. All 3,700 listings are live as "active". |
| 14 | **README: add the local key step** (`./generatekeypair.sh`) to the Development section. | Glenn (first PR) → Miles review | Without it, `bun run dev` starts the website but the API crashes. |
| 17 | **Small bugs seen on the live site** | Miles (later) | `/sitemap.xml` returns 404, even though the README mentions SEO. A bad opportunity link like `/opportunities/abc` returns error 422 instead of a "not found" page. |
| 13 | **Map tiles**: the maps load tiles straight from `tile.openstreetmap.org` (credit line present). | Miles (later) | Fine at low traffic. If traffic grows, OSM's tile policy expects a tile provider. `@maptiler/leaflet-maptilersdk` is already a dependency, but it's unused. |

## Done

| # | Item | When |
|---|---|---|
| 1 | Host chosen: a Docker server running `compose.yaml` (web app + Caddy). | by 2026-12-23 |
| 2 | Domain: `outreach.ftc6547.org` (test URL). | by 2026-12-23 |
| 3 | DNS points at the server through Cloudflare. | by 2026-12-23 |
| 4 | Caddyfile on the server, HTTPS working (Let's Encrypt cert issued 2026-11-30). | by 2026-12-23 |
| 5 | First start: the site and API are both up. | by 2026-12-23 |
| 6 | Data loaded: 3,700 organizations served by the API. | by 2026-12-23 |
