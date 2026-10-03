# AI Models

The models run on the host, not in Docker. The backend reaches them over `localhost` because it uses the host network.

## What's used

| Model | Where | Used for |
|---|---|---|
| `google/gemma-4-e2b` | LM Studio | The AI Storyteller: roleplay, storytelling, world building, character creation, general chat |
| `nomic-embed-text-v1.5` | LM Studio | Embeddings for memory and rule book RAG |
| `llama3.2:3b` | Ollama | Dice and combat prompts (tried first for those), and the OOC moderation check |

The routing lives in `backend/services/smart_model_router.py`. For dice/combat it goes to Ollama first. If Ollama is down, those prompts return an error instead of falling back, so keep Ollama running.

With `LM_STUDIO_MODEL=auto` the backend uses whatever LLM LM Studio currently has loaded.

## Thinking / reasoning models

Gemma 4 "thinks" before it answers. In LM Studio that thinking eats into `max_tokens`, so:

- short requests (like `/ai ping`, which allows 8 tokens) come back empty
- every normal reply is slower, because it pays for the hidden reasoning first

Set `LM_STUDIO_REASONING_EFFORT=none` in `.env` to turn it off. The backend then sends `reasoning_effort: "none"` with every LM Studio request. With it, `/ai ping` went from an empty reply in 458 ms to `pong` in 78 ms.

## Checking from the chat

As an admin, in any campaign chat:

- `/ai health`: is LM Studio, Ollama and ChromaDB up, and which models are available (no generation)
- `/ai model`: configured and active provider
- `/ai ping`: tiny generation, shows latency and the raw reply
- `/ai help`: everything else

## Useful LM Studio commands

```bash
lms server start
lms server status
lms ls                       # downloaded models
lms load google/gemma-4-e2b -y
lms ps                       # what's loaded
```
