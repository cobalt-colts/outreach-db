# Editing the Outreach DB site: a beginner's guide

This guide is for making small changes to the site (page text, wording, links) and sending them to Miles for review. You don't need to understand the whole codebase.

**The loop in one line:** get the code → make a branch → edit → preview it on your computer → commit → push → open a pull request (PR) to Miles → Miles reviews and merges → GitHub builds a new version of the site.

**Never push straight to `main`.** `main` isn't protected yet, so GitHub won't stop you. Always use a branch and a PR.

---

## What the site is built with

You only need this to know which files to touch.

| Part | Built with | Where it lives |
|---|---|---|
| Pages you see (frontend) | SvelteKit + Tailwind CSS | `src/` |
| Page text and layout | one `+page.svelte` file per page | `src/routes/` |
| Data and login (backend API) | Python, FastAPI, SQLite | `app/`, `main.py` |
| Bundled list of organizations | a CSV, loaded by a script | `tools/Outreach DB - v5 - All Cities.csv`, `tools/csv_to_event.py` |
| Production packaging | Docker + Caddy (HTTPS) | `Dockerfile`, `compose.yaml`, `data/db/Caddyfile.example` |
| Automatic builds | GitHub Actions | `.github/workflows/docker-image.yml` |

Pages and the files that make them:

| Page | File |
|---|---|
| Home (`/`) | `src/routes/+page.svelte` |
| Map (`/map`) | `src/routes/map/+page.svelte` |
| Playbooks (`/playbooks`) | `src/routes/playbooks/+page.svelte` |
| About (`/about`) | `src/routes/about/+page.svelte` |
| One organization (`/opportunities/...`) | `src/routes/opportunities/[slug]/+page.svelte` |
| Top menu, on every page | `src/lib/components/blocks/navbar.svelte` |

---

## 1. One-time setup

Install these once:

1. **Git**: https://git-scm.com/downloads (on a Mac, `git` may already be there).
2. **GitHub CLI (`gh`)**: https://cli.github.com. Then sign in with `gh auth login`. This step is optional, but it makes the PR step one command.
3. **Bun** (runs the frontend). macOS/Linux:
   ```sh
   curl -fsSL https://bun.sh/install | bash
   ```
   Windows (PowerShell):
   ```powershell
   powershell -c "irm bun.sh/install.ps1 | iex"
   ```
4. **uv** (runs the Python backend; it downloads the right Python, 3.13, by itself). macOS/Linux:
   ```sh
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   Windows (PowerShell):
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

Close and reopen your terminal so it finds the new commands.

**Windows:** the dev command (step 3) uses `&` to start two servers at once. If it doesn't work in PowerShell, use the two-terminal version shown there, or work in WSL or Git Bash.

## 2. Get the code (once)

```sh
git clone https://github.com/cobalt-colts/outreach-db.git
cd outreach-db
bun install
uv sync
```

**Create the local login key (once).** The backend won't start without it. This step isn't in the README yet.

```sh
./generatekeypair.sh
```

It creates `~/.ssh/id_rsa_jwt` and `~/.ssh/id_rsa_jwt.pub`. That key is only for your own computer; the real server makes its own. On Windows, run this in Git Bash.

**Load the sample organizations (once).** Without this, your local site has no listings:

```sh
uv run tools/csv_to_event.py
```

It should print something like `Imported 3700 organizations ...`. The data goes into `conf/db.sqlite` on your computer only. Git ignores that file, so it never gets committed.

## 3. Preview the site on your computer

```sh
bun run dev
```

Open **http://localhost:5173**. Leave this running while you edit. When you save a file, the page updates within a second or two.

Two-terminal version, if `bun run dev` doesn't start both servers:

```sh
# terminal 1 (backend API on port 8000)
uv run main.py --reload
# terminal 2 (website on port 5173)
bunx vite dev
```

To stop, press `Ctrl+C` in the terminal.

**If the page shows an error and the terminal says `ECONNREFUSED 127.0.0.1:8000`,** the backend isn't running. Scroll up in the terminal for the reason. Usually the login key from step 2 is missing.

## 4. Make an edit

**Start every change from an up-to-date `main` on a new branch.** Name the branch after what you're changing:

```sh
git checkout main
git pull
git checkout -b glenn/about-page-wording
```

Open the page's file in any editor (VS Code is a good free choice) and change the text. In a `.svelte` file:

- **Plain words between tags are safe to edit.** For example, the text inside `<p>...</p>` or `<h1>...</h1>`.
- **Leave alone:** anything inside `{ curly braces }`, the `<script>` block at the top, and attributes like `class="..."`, unless you mean to change them.
- Check http://localhost:5173 after each save.

Before committing, run the project's check. It should end with `0 ERRORS`:

```sh
bun run check
```

## 5. Commit and push your branch

```sh
git status                     # shows which files you changed
git diff                       # shows exactly what changed; press q to quit
git add src/routes/about/+page.svelte
git commit -m "About page: clearer description of what Outreach DB is for"
git push -u origin glenn/about-page-wording
```

- Add only the files you meant to change. If `git status` lists something you didn't touch (for example a file under `conf/`), don't add it.
- Write the commit message as a short sentence about what changed.

## 6. Open a pull request to Miles

**With the GitHub CLI:**

```sh
gh pr create --base main --reviewer milesmuehlbach \
  --title "About page: clearer description" \
  --body "What I changed and why. Screenshot if it's visual."
```

**On the website:** after `git push`, go to https://github.com/cobalt-colts/outreach-db. Click the yellow **Compare & pull request** banner, set the base to `main`, add **milesmuehlbach** under *Reviewers*, then **Create pull request**.

A good PR is small: one idea per PR. It should say what changed and include a screenshot for anything visual.

**If Miles asks for changes,** edit on the same branch, then:

```sh
git add <files>
git commit -m "Address review: ..."
git push
```

The PR updates by itself, so don't open a new one.

**Don't merge your own PR.** Wait for Miles to approve and merge it.

## 7. What happens after Miles merges

1. **GitHub builds a new version automatically.** Every push to `main` runs the workflow **Build and Push Docker Image** (`.github/workflows/docker-image.yml`). It takes about a minute. It packages the site and publishes it as `ghcr.io/cobalt-colts/outreach-db:latest` (plus a copy tagged with the commit ID). You can watch it in the repo's **Actions** tab. A green check means it built.
2. **The live site does not update by itself.** The build only publishes a new package. Whoever runs the server has to pull it in:
   ```sh
   docker compose pull outreach-db
   docker compose up -d
   ```
   Run these in the server's copy of the repo (where `compose.yaml` is). Data is safe across updates: the database and login keys live in a Docker volume (`outreach-data`), not in the package.
3. **The test site is live at https://outreach.ftc6547.org.** A merged change appears there only after whoever runs the server runs the two commands above. "Merged" means "in the next version." Once they've updated the server, open the page you changed, reload it (Shift+Reload clears the cached copy), and check your edit. What's left before the real launch is in `docs/launch-checklist.md`.

After a merge, tidy up your computer:

```sh
git checkout main
git pull
git branch -d glenn/about-page-wording
```

## Cheat sheet

```sh
git checkout main && git pull            # start fresh
git checkout -b glenn/<what-you-change>  # new branch
bun run dev                              # preview at http://localhost:5173
bun run check                            # must say 0 ERRORS
git add <files> && git commit -m "..."   # save a step
git push -u origin glenn/<what-you-change>
gh pr create --base main --reviewer milesmuehlbach
```
