# Configuration

All settings live in `.env` in the repo root (gitignored). `env.template` lists everything with comments. `docker-compose.yml` passes the values into the containers. The native install keeps its own copy in `settings.env` in `~/.local/share/shadowrealms` (same keys, fresh secrets from `native/setup.sh`), see [docs/NATIVE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/NATIVE.md).

After changing `.env` on Docker, recreate the affected container so it picks up the new values (a plain restart is not enough):

```bash
docker compose up -d backend
```

On native, `./site.sh restart` is enough.

## The settings that matter

| Variable | What it does |
|---|---|
| `FLASK_SECRET_KEY`, `JWT_SECRET_KEY` | Secrets for sessions and login tokens. Generate your own (see [[Installation]]) |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Database name and credentials. Used by both the postgres container and the backend |
| `DATABASE_TYPE` | `postgresql` (SQLite is legacy, only for old migrations) |
| `DATABASE_HOST` | Must be `localhost` on Docker, because the backend runs on the host network |
| `LM_STUDIO_URL` | Default `http://localhost:1234` |
| `LM_STUDIO_MODEL` | `auto` picks the model LM Studio has loaded. Or set an exact id like `google/gemma-4-e2b` |
| `LM_STUDIO_TIMEOUT` | Seconds to wait for a reply (compose default 120) |
| `LM_STUDIO_REASONING_EFFORT` | `none` turns off "thinking" on reasoning models like Gemma 4. Leave empty for the model default. See [[AI Models]] |
| `LOCAL_GATE_SESSION` | Session name for the local gate (llama-swap behind opencode-local-gate). Empty means plain LM Studio |
| `EMBEDDING_URL` | Embeddings from another server than `LM_STUDIO_URL`. Empty means `LM_STUDIO_URL` |
| `OLLAMA_URL`, `OLLAMA_MODEL` | Ollama is on by default on Docker (`OLLAMA_URL` is in the template): `llama3.2:3b` is the default utility model and the last fallback. Set `OLLAMA_URL=` empty and nothing uses it. Native: off unless `SR_OLLAMA_URL` is set in `settings.env` |
| `VOICE_STT_ENGINE` | Which transcriber the voice uses: tinyasr, Whisper or auto. tinyasr is native only; Docker uses Whisper. Also in Admin → AI system → Speech recognition |
| `SR_AUTO_JOIN_USERS` | Usernames (comma-separated) of site admins who join every new chronicle as "admin", without taking a player's seat |
| `SR_MODE` | `native` or `docker`: which install `./site.sh` drives. Set it with `./site.sh mode native` |
| `SR_TRUSTED_PROXY` | Native only, in `settings.env`: the proxy in front of the site, so Caddy takes the player's real address from `X-Forwarded-For` |
| `SR_HTTP_PORT` | Native only: the web port, 8080 by default |
| `SMTP_*` | Optional. Leave `SMTP_HOST` empty to skip welcome emails |
| `MAIL_ADMIN_ALERT_EMAIL` | Optional. Gets an email when someone tries a wrong invite code (needs SMTP) |
| `BOOK_SOURCE_URL` | Only for `books/sync.sh`, see [[World of Darkness Books]] |

## Invite codes (`backend/invites.json`)

Registration is invite only. On Docker the file is `backend/invites.json`, gitignored; start from `backend/invites.template.json`. The native install keeps its own in `~/.local/share/shadowrealms/invites.json`:

```json
{
  "invites": {
    "ADMIN-XXXXXX-XXXXXX": {
      "type": "admin",
      "description": "My admin account",
      "max_uses": 1,
      "uses": 0,
      "created_at": "2026-10-04T00:00:00",
      "created_by": "setup"
    }
  }
}
```

- `type` is `admin` or `player`
- `uses` goes up by one on each registration. When it reaches `max_uses` the code stops working
- The backend re-reads the file on each registration, so no restart is needed after editing it

Use random codes (for example `ADMIN-$(openssl rand -hex 3)-$(openssl rand -hex 3)`), not the template examples.
