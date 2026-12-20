# API

The OpenAPI 3.1 spec is published at [`openapi.json`](openapi.json), exported from the app
itself; a test fails if it drifts from the code (regenerate with
`T2S_WRITE_OPENAPI=1 uv run pytest -k openapi`). While the API runs, FastAPI also serves
interactive docs at `http://localhost:8000/docs`.

| Endpoint | Purpose |
|---|---|
| `GET /v1/health` | Liveness |
| `GET /v1/ready` | 200 when the default model file and databases are present; 503 with reasons otherwise |
| `GET /v1/models` | Servable models, each with its GGUF hash and benchmark status |
| `GET /v1/databases` | Spider test databases |
| `GET /v1/databases/{db_id}/schema` | One database's schema |
| `POST /v1/generate` | Question + database (+ optional model) → SQL |
| `POST /v1/execute` | Runs SQL read-only (5 s timeout, 1,000-row cap); writes and multiple statements are rejected |

The default model is `sft_q4_k_m` (decision D1; override with `T2S_DEFAULT_MODEL`). One model is held
in memory at a time, behind a free-RAM check.

## `/v1/generate` contract (interface I1)

This is the interface other projects build on (the analytics copilot calls it through an MCP server).

- **Request:** `question` (required, at most 1,000 characters) and **exactly one** schema source:
  - `db_id`: one of the served Spider databases; the API builds its schema itself; or
  - `schema_ddl`: a schema supplied by the caller, at most 20,000 characters and 100 tables. It may
    contain only `CREATE TABLE` statements (no `CREATE TABLE … AS SELECT`); anything else is rejected
    with 422 `invalid_request`.
  - `model` (optional): one of `/v1/models`; the default model when omitted.
- **Schema format:** the prompt uses the schema text verbatim. For served databases it is one
  `CREATE TABLE` statement per table, built deterministically from Spider's `tables.json` (original
  names, column types, primary and foreign keys, in file order); `GET /v1/databases/{db_id}/schema`
  returns exactly that text as `ddl`. A `schema_ddl` in the same style matches what the model was
  trained on.
- **Response:** `request_id`, `model`, `status` (`ok`, or `no_sql` when no SQL can be extracted
  from the output), `sql` (or `null`), `format_ok`, `raw_output` and `timing` (prompt and generated
  tokens, stop reason, time to first token, latency, prompt and decode speed, and model load time when
  the request loaded the model).
- **Not run:** generation never executes SQL. `/v1/execute` runs SQL only on a served `db_id`, so a
  question about a caller's own schema returns SQL that the caller runs.

Errors use one shape, `{"error": {"code", "message", "request_id"}}`; validation errors never echo
the rejected input.
