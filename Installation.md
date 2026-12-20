# Installation

This is the full fresh install on a clean Linux machine. Expect about an hour, most of it downloads.

There are two ways to run it. Docker is the simplest if you already use it. The native install needs no Docker and no root, and installs nothing system-wide: everything runs as plain processes from one folder, `~/.local/share/shadowrealms`, with Caddy instead of nginx. That's how my own site runs. Steps 1 to 4 are mostly the same for both, with two differences: the native settings are in `~/.local/share/shadowrealms/settings.env`, which `native/setup.sh` makes with fresh secrets (so edit that file after setup, not `.env`), and its invite codes are in `~/.local/share/shadowrealms/invites.json`. Step 6 has a part for each. The native details are in [docs/NATIVE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/NATIVE.md).

## What you need

- Linux. For the Docker install: Docker with the Compose v2 plugin (`docker compose`) and your user in the `docker` group. For the native install: `uv`, `gh`, `curl`, `tar`, `make`, a C compiler and Node 22 for the frontend, and `cargo` for tinyasr (without it Whisper does all the transcribing). The build script fetches its own Python, PostgreSQL, Redis and Caddy
- An NVIDIA GPU is strongly recommended (the app is tuned for 16 GB VRAM). It works on CPU, just slowly
- A model server on the host: [llama-swap](https://github.com/mostlygeek/llama-swap) behind [opencode-local-gate](https://github.com/Somnius/opencode-local-gate) (what I use), or [LM Studio](https://lmstudio.ai/) with its `lms` command line tool
- Disk: about 23 GB of images for Docker, about 3.7 GB for the native runtime, plus the models and whatever your rule book PDFs take
- Models: an English chat model (Strata Qwen4-35B-A3B with the gate, any chat model works), `llama-krikri-8b-instruct` for Greek, and `bge-m3` for embeddings; see [[AI Models]]
- Ollama is optional. On Docker, `llama3.2:3b` on Ollama is the default utility model and the last fallback while `OLLAMA_URL` is set (it is in the template); set it empty in `.env` and nothing uses it. The native install leaves it off unless `SR_OLLAMA_URL` is set in `settings.env`

## 1. Clone

```bash
git clone https://github.com/Somnius/shadowrealms-ai.git
cd shadowrealms-ai
```

## 2. Create `.env`

```bash
cp env.template .env
chmod 600 .env
```

Then fill in your own secrets. Never keep the template values:

```bash
python3 -c 'import secrets;print(secrets.token_hex(32))'   # FLASK_SECRET_KEY
python3 -c 'import secrets;print(secrets.token_hex(32))'   # JWT_SECRET_KEY
echo "sr_$(openssl rand -hex 4)"                            # POSTGRES_USER
python3 -c 'import secrets;print(secrets.token_urlsafe(24))' # POSTGRES_PASSWORD
```

On Docker, set `DATABASE_HOST=localhost`. The backend container uses the host network, so the compose service name `postgresql` doesn't resolve from inside it. The native setup writes its own settings (see step 6).

See [[Configuration]] for every setting.

## 3. Create invite codes

Registration needs an invite code. Copy the template and replace the example codes with your own random ones:

```bash
cp backend/invites.template.json backend/invites.json
chmod 600 backend/invites.json
```

On native the codes go in `~/.local/share/shadowrealms/invites.json` instead. Each code has a `type` (`admin` or `player`) and `max_uses`. Keep one admin code for your own account. More in [[Configuration]].

## 4. Set up the models

With the gate, set up llama-swap with the entries from [docs/LOCAL_GATE.md](https://github.com/Somnius/shadowrealms-ai/blob/main/docs/LOCAL_GATE.md#setup) and put this in `.env` (Docker) or `settings.env` (native):

```
LM_STUDIO_URL=http://localhost:6262
LM_STUDIO_MODEL=strata-qwen4
LOCAL_GATE_SESSION=<your session name>
EMBEDDING_URL=http://localhost:6263
STORYTELLER_ATTEMPT_TIMEOUT=75
STORYTELLER_TIME_BUDGET=85
```

Nothing is preloaded: each model loads on its first request and stops after a few idle minutes.

With LM Studio, load them there:

```bash
lms server start
lms load llama-krikri-8b-instruct -y --context-length 32768   # use 16384 on smaller cards
lms load text-embedding-bge-m3 -y                             # multilingual embeddings
```

See [[AI Models]] for which model does what.

## 5. GPU stats in Docker (optional)

Docker only. The `monitoring` container reads GPU stats. It needs the NVIDIA container runtime:

```bash
sudo pacman -S nvidia-container-toolkit     # or your distro's package
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Note that restarting Docker stops every running container. Containers with restart policy `no` stay stopped.

## 6. Build and start

Docker:

```bash
./site.sh start
./scripts/build-frontend.sh                   # writes frontend/build/, which nginx serves
```

The backend runs on gunicorn. Only nginx (:80) is reachable from the network; everything else listens on localhost. On a first start PostgreSQL loads `backend/init_postgresql_schema.sql` automatically. That only happens when the volume is empty.

Native:

```bash
(cd frontend && npm ci && npm run build)   # or ./scripts/build-frontend.sh if you have Docker
native/build.sh --voice     # the runtime in ~/.local/share/shadowrealms (drop --voice for no speech)
native/setup.sh             # settings with fresh secrets and an empty database (copies frontend/build)
                            #   or: native/setup.sh --from-docker .   to move a Docker install over
                            #   with Docker still running, give it other ports:
                            #   SR_HTTP_PORT=58080 SR_BACKEND_PORT=55000 SR_PG_PORT=55432 SR_REDIS_PORT=56379 SR_CHROMA_PORT=58000 SR_SPEECH_PORT=55055 native/setup.sh --from-docker .
./site.sh mode native       # make site.sh drive the native install
./site.sh start
```

The native web port defaults to 8080 (set `SR_HTTP_PORT` for another). After the first time `./site.sh start` is all you need, for either install. `./site.sh` also has `stop`, `status`, `logs`, `gui` (a small window), `install-launcher`, `autostart` and `mode`. See [RUNNING.md](https://github.com/Somnius/shadowrealms-ai/blob/main/RUNNING.md).

For the voice on Docker, set `SPEECH_SECRET` in `.env` and run `docker compose --profile voice up -d speech`. Native starts the speech service by itself when it was built with `--voice`, and `setup.sh` already wrote a `SPEECH_SECRET` (with `--from-docker` it copies the value from `.env`).

## 7. Check it

```bash
./site.sh status                     # services, the site's answer, the AI servers
curl -s localhost:5000/health        # Docker; the native backend port is in settings.env
```

Open `http://localhost`, register with your admin invite code (passwords need 12+ characters), create a chronicle (Classic or V5), and type `/ai health` in the chat. The models and ChromaDB should say OK. On the native install the address is `http://localhost:8080` unless you changed the port.

## 8. Reaching it from other devices on your LAN

nginx (Caddy on native) listens on its port on all interfaces. If your machine runs a firewall, allow the site's port (80, or 8080 on native) from your local network only, for example with ufw:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp comment 'ShadowRealms AI'
```

Use your own subnet. Then open `http://<server-ip>` from the other device. If you expose it to the internet, put HTTPS in front of it (a reverse proxy with a certificate); the app itself serves plain HTTP on port 80.

## 9. Rule books (optional)

See [[World of Darkness Books]].
