# ShadowRealms AI Wiki

ShadowRealms AI is a self-hosted web app for playing tabletop RPGs (mainly World of Darkness) with an AI Storyteller. Everything runs on your own machine: Docker for the app, and a local LLM through LM Studio (plus Ollama as a small helper model).

This wiki is the practical side: how to install it, configure it, and fix it when it breaks. Design notes and history live in the repo under [`docs/`](https://github.com/Somnius/shadowrealms-ai/tree/main/docs) and in [`SHADOWREALMS_AI_COMPLETE.md`](https://github.com/Somnius/shadowrealms-ai/blob/main/SHADOWREALMS_AI_COMPLETE.md).

## Pages

- [[Installation]]: fresh install from zero, step by step
- [[Rules Editions]]: Classic (oWoD Revised) vs V5, dice and characters
- [[Configuration]]: the `.env` file and invite codes
- [[AI Models]]: LM Studio, Ollama, which models and why
- [[World of Darkness Books]]: getting rule books into RAG
- [[Architecture]]: what each container does and how they talk
- [[Security]]: logins, sessions, rate limits, the public site
- [[Troubleshooting]]: known problems and fixes
- [[Development and CI]]: tests, CI checks, security scanning

## Quick facts

| | |
|---|---|
| Version | 0.8.0, working towards 0.9 (see the [roadmap](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/ROADMAP_v0.9.md)) |
| Backend | Flask on gunicorn + PostgreSQL 16, ChromaDB (bge-m3) for memory/RAG, Redis |
| Frontend | React (served through nginx on port 80) |
| LLM | LM Studio on the host (`localhost:1234`), Ollama on the host (`localhost:11434`) |
| Tested on | Linux (Arch-based) with an NVIDIA RTX 4080 SUPER, 16 GB VRAM |
| License | MIT |
