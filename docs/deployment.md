# Running locally and with Docker

## Local (API + UI)

```bash
# 1. API (needs the GGUF artifact root; a model loads on the first question)
T2S_ARTIFACT_ROOT=/path/to/text2sql-artifacts uv run python -m text2sql.api --port 8000
# 2. UI (Node 24): http://localhost:5173
cd web && npm ci && npm run dev
```

The API only accepts browser requests from `http://localhost:5173` and `http://127.0.0.1:5173`, so
the dev server refuses to start on any other port. UI tests: `npm test`, `npm run coverage`,
`npm run lint`, `npm run typecheck`; the live end-to-end test against the real API and model is
opt-in (`T2S_E2E_LIVE=1 npm run e2e:live`).

## Docker

[`compose.yaml`](../compose.yaml) runs the API (FastAPI + llama.cpp, CPU only) and the UI (static files
served by nginx). Both ports bind to `127.0.0.1` only.

**Prerequisites**
- Docker Desktop (WSL 2) on an x86-64 CPU with AVX2; about 5 GiB of free RAM before Docker starts
  (the WSL VM is capped at 4 GB here, and a model needs 2.5 GiB of it).
- The Spider data in `data/raw/spider_data` ([training.md](training.md); `tables.json` is required at startup).
- The artifact root (GGUF files + `manifest.json`, the tokenizer, the benchmark runs), built with
  `python -m text2sql.bench build` (see [`DEVELOPMENT.md`](../DEVELOPMENT.md)).

**Start, check, stop**
```bash
T2S_HOST_ARTIFACT_DIR=/path/to/text2sql-artifacts docker compose up -d --build
docker compose ps                              # both services "healthy"
curl http://127.0.0.1:8000/v1/ready            # 200 when the sft_q4_k_m GGUF is available
# UI: http://localhost:5173    API docs: http://localhost:8000/docs
docker compose down                            # removes the containers and network only
```
`T2S_HOST_SPIDER_DIR` and `T2S_COMPOSE_MODEL` (default `sft_q4_k_m`) are optional; see
[`.env.example`](../.env.example). The images contain the application code, configuration, and required
runtime dependencies. Model files (GGUF, tokenizer, benchmark runs) and Spider data are mounted
read-only from the host at startup, never copied into an image. No `.env` value is passed to a
container.

**Docker notes**
- The first build compiles llama.cpp: 10+ minutes for the API image (measured here: 10.4 min, of
  which 4.7 min was the compile), plus about 3.5 min for the UI image. Later builds use the cache.
- F16 models cannot load under the 4 GB WSL cap (the API returns a clear error). Only the
  `sft_q4_k_m` benchmark runs are mounted, so the other models show no benchmark data.
- The first question loads the model through Windows file sharing (hash check + load), so it is
  slower than later ones. Model inference inside Docker has not been timed.
