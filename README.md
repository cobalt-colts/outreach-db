# Outreach DB

Outreach DB is a full-featured platform to connect FIRST teams and nonprofits with local opportunities to help out and connect with other organizations in the local community. Right now, it has opportunity indexing, SEO, and a map for viewing where you are in relation to the opportunities.
<img width="2502" height="1714" alt="image" src="https://github.com/user-attachments/assets/04b6f090-1f4e-456f-b232-212f5e583d1b" />
<img width="2502" height="1714" alt="image" src="https://github.com/user-attachments/assets/40aaa20f-a2f6-4976-8057-92e1ae8b0053" />

## Development

Install JavaScript and Python dependencies, create the local login
(JWT) keypair, then start both development servers:

```sh
bun install
uv sync
./generatekeypair.sh
bun run dev
```

`./generatekeypair.sh` only needs to run once. It writes
`~/.ssh/id_rsa_jwt` and `~/.ssh/id_rsa_jwt.pub`. Without them, the API
fails to start, and the site shows `ECONNREFUSED 127.0.0.1:8000`
errors. (On Windows, run it in Git Bash or WSL.) The Docker image
creates its own keys, so production doesn't need this step.

## Building for Production

Build the frontend and run FastAPI and the SvelteKit server:

```sh
bun run build
uv run main.py
API_ORIGIN=http://127.0.0.1:8000 bun run start
```

Expose the SvelteKit server (port `3000`); it proxies `/api`
requests to `API_ORIGIN`.

## Docker Compose

For local development, build and start the application with:

```sh
docker compose up --build -d
```

On a production host, it's as simple as
```sh
docker compose up
```
To initialize or refresh the database from the CSV of opportunities bundled in `tools/`, run:
```sh
docker compose exec outreach-db python tools/csv_to_event.py
```
