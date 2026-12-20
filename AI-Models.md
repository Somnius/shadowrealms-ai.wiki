# AI Models

Everything runs locally by default. The models live on the host, behind [llama-swap](https://github.com/mostlygeek/llama-swap) and [opencode-local-gate](https://github.com/Somnius/opencode-local-gate) (what I use, set up in [docs/LOCAL_GATE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/LOCAL_GATE.md)) or in LM Studio, and the backend reaches them over `localhost`. With the gate, nothing is preloaded: a model loads on its first request and stops after a few idle minutes, so the GPU is shared with other work. Set `LOCAL_GATE_SESSION` to turn the gate on. Cloud providers are optional and only work with API keys an admin enters.

## Roles

The backend doesn't call "a model", it calls a **role**. Each role has a provider and a model, set in **Admin → AI**:

| Role | Default | Used for |
|---|---|---|
| Storyteller (English) | Strata Qwen4-35B-A3B (`strata-qwen4`) through the gate; with LM Studio, whatever model is loaded | the AI Storyteller in English |
| Storyteller (Greek) | `llama-krikri-8b-instruct` | the AI Storyteller in Greek |
| Utility | the model of the table's language that's already loaded | dice and combat helpers, slash commands, summaries, location suggestions |
| Classifier | Laya if installed, otherwise the loaded model | OOC moderation, message intent |

Ollama is optional. On Docker, `llama3.2:3b` on Ollama is the last fallback and the default utility model while `OLLAMA_URL` is set (it is in the template); set it empty in `.env` and nothing uses it. The native install leaves it off unless `SR_OLLAMA_URL` is set in `settings.env`. On my test prompts it got none of the 3 dice pools right, where Qwen4 and Krikri got all 3 ([docs/NATIVE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/NATIVE.md) has the table).

If a role's provider fails (down, timeout, bad key), the backend falls back to the local storyteller, all inside a 55 second budget so the page never hangs.

## Language

The Storyteller answers in the player's language:

- Greek letters in the message → Greek, and the Greek role (Krikri) answers.
- Latin text that isn't clearly English (for example Greeklish) follows the player's interface language.
- Krikri is the only installed model that writes clean Greek. Gemma and Qwen mix in characters from other scripts. If a Greek reply still contains them, the backend retries once and then cleans them out.

**VRAM:** Krikri takes about 6 GB. Qwen4 takes nearly the whole 16 GB card and about 52 GB of RAM in use in total while it's loaded (15.5 GB of VRAM), and stops after 5 idle minutes. If Krikri can't load, Greek messages fall back to the English model for 5 minutes. On a smaller card, set the English role to Krikri in Admin → AI system so it answers both languages.

## Memory and rule books (embeddings)

All memory and rule-book search uses **bge-m3**, on the CPU through llama-swap (or `text-embedding-bge-m3` in LM Studio). `EMBEDDING_URL` points at another server than the chat one. It's multilingual, so a Greek question finds an English passage and the other way round. `nomic-embed-text-v1.5` was tested and can't tell Greek texts apart.

If you change the embedding model (`EMBEDDING_MODEL` in `.env`), the backend re-embeds the stored collections at startup. Admins can also do it by hand from **Admin → AI → Embeddings**.

## The Storyteller prompt

Every reply gets: the chronicle's rules summary (Classic or V5), your character sheet, the room, the recent conversation, and relevant older scenes from memory. It's fitted to the model's context (8k for the default models). Older lines are trimmed first. If the model still says it's too long, the same model is retried with less history rather than dropping to a smaller model.

## Speech recognition

On the native install, voice messages are transcribed by tinyasr on the CPU, so they still work while the Storyteller's model fills the GPU. If tinyasr hears nothing, Whisper (`large-v3-turbo`, on the GPU) takes over. tinyasr isn't in the Docker speech image: Docker transcribes with Whisper. Admin → AI system → Speech recognition picks Auto, tinyasr only or Whisper only; the setting is `VOICE_STT_ENGINE`. More in [docs/VOICE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/VOICE.md).

## Moderation (OOC rooms)

Messages in an out-of-character room are checked for in-character roleplay:

- 3 warnings in 7 days → a temporary ban **in that chronicle only**.
- Admins, helpers and the chronicle's owner are never checked.
- The check takes about 0.15 s with the LLM classifier.
- If no classifier is available, nothing gets flagged (it fails open, so nobody is banned by an outage).

### Laya and Jev

- **Laya** is an open-weights text classifier that runs on the CPU. A ShadowRealms model (OOC vs in-character, message intent, English and Greek) is trained from `ml/laya/` in the repo. Once it's installed, the classifier role uses it automatically.
- **Jev** (Typesafe) is the hosted version. To use it, add a Typesafe API key in **Admin → AI → Classifier**.

## Cloud providers (optional)

In **Admin → AI → Cloud keys** an admin can add an **Anthropic** or **OpenAI** API key and point a role at it.

- Keys are stored encrypted and only ever shown as `••••` plus the last 4 characters.
- Each provider has a "Test connection" button.
- Subscriptions (Claude, ChatGPT, Cursor) are not API access; you need an API key from the provider's developer console.

## Checking from the chat

As an admin, in any chronicle chat:

- `/ai health`: are the models and ChromaDB up (no generation); Ollama shows as off when it isn't set
- `/ai model`: configured and active provider
- `/ai ping`: tiny generation, shows latency and the raw reply
- `/ai help`: everything else

## Settings in `.env`

| Variable | What it does |
|---|---|
| `LM_STUDIO_REASONING_EFFORT` | `none` turns off "thinking" on reasoning models (Gemma 4, Qwen 3.5). Otherwise short replies come back empty |
| `EMBEDDING_MODEL` | default `text-embedding-bge-m3` |
| `EMBEDDING_URL` | embeddings from another server than `LM_STUDIO_URL`, for example llama-swap directly. Empty means `LM_STUDIO_URL` |
| `LOCAL_GATE_SESSION` | the session name the site sends to the gate. Empty means plain LM Studio, no gate |
| `OLLAMA_URL` | on in `env.template` for Docker; set it empty in `.env` to turn Ollama off. Native: off unless `SR_OLLAMA_URL` is set in `settings.env` |
| `STORYTELLER_ATTEMPT_TIMEOUT` / `STORYTELLER_TIME_BUDGET` | per-model timeout (45 s) and total budget (55 s) for a Storyteller reply |
| `STORYTELLER_CONTEXT_TOKENS` | cap on the prompt budget (defaults to what LM Studio reports) |

More detail: [`docs/AI_SYSTEMS.md`](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/AI_SYSTEMS.md).
