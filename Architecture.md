# Architecture

Seven containers from `docker-compose.yml`, plus two LLM servers on the host.

```
 browser ──► nginx :80 ──┬──► frontend :3000 (React dev server)
                         └──► backend :5000 (Flask, /api/*)
                                  │
         ┌────────────────────────┼─────────────────────────────┐
         ▼                        ▼                             ▼
  postgresql :5432          chromadb :8000              monitoring :8001
  (users, campaigns,        (memory, rule book RAG)     (CPU/RAM/GPU stats →
   characters, messages)                                 data/logs/system_status.json)
         redis :6379

  host: LM Studio :1234 (chat + embeddings)   Ollama :11434 (llama3.2:3b)
```

## Containers

| Service | Notes |
|---|---|
| `nginx` | Host network. `/` goes to the frontend, `/api/` to the backend. Config in `nginx/nginx.conf` |
| `frontend` | React dev server. Source is mounted, so changes reload live |
| `backend` | Flask on the host network so it can reach the host LLMs on `localhost`. Source is mounted; restart the container after Python changes |
| `postgresql` | Postgres 16. On first start it loads `backend/init_postgresql_schema.sql` |
| `chromadb` | Data in `data/vector_db` |
| `redis` | Cache |
| `monitoring` | Writes `data/logs/system_status.json`. The backend waits for that file before it starts. Needs the NVIDIA runtime for GPU stats |

## Database schema

The full schema is `backend/init_postgresql_schema.sql` (24 tables). On every start the backend also runs `migrate_db()` in `backend/database.py`, which adds newer columns and tables if they are missing. On a database created from the schema file that's a no-op, and CI checks exactly that.

The backend uses `RealDictCursor`, so rows are dicts. Read columns by name (`row['role']`), never by position or tuple unpacking.

## Where things live

- `backend/routes/`: API endpoints (auth, users, admin, campaigns, characters, locations, messages, dice, ai, rule_books)
- `backend/services/`: LLM router, RAG, embeddings, dice, OOC moderation, mail, GPU monitor
- `frontend/src/SimpleApp.js`: most of the UI
- `books/`: rule book scripts
- `data/`: runtime data (gitignored)
