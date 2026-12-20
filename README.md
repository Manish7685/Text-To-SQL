# Text-To-SQL

**Small-model Text-to-SQL with verifiable rewards: QLoRA SFT, GRPO and GGUF serving on a laptop CPU.**

[![CI](https://github.com/Manish7685/Text-To-SQL/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Manish7685/Text-To-SQL/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Manish7685/Text-To-SQL)](https://github.com/Manish7685/Text-To-SQL/releases)
[![Model on Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20model-spider--text--to--sql-yellow)](https://huggingface.co/Manish1806/spider-text-to-sql)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Takeaway:** supervised fine-tuning did the heavy lifting (+10.5 execution accuracy on Spider);
> RL with an execution reward added nothing measurable on top, and 4-bit GGUF made CPU serving
> practical (5.3 s median, 2.1 GiB) at a cost of 1.9 points that is not significant.

Qwen2.5-Coder-1.5B-Instruct, fine-tuned on Spider with QLoRA and then GRPO, evaluated on one harness
with paired statistics, and served on CPU through FastAPI, a read-only SQL executor and a React UI.
The released model is on Hugging Face as
[`Manish1806/spider-text-to-sql`](https://huggingface.co/Manish1806/spider-text-to-sql).

![Query view](docs/screenshots/query-desktop.png)

## Results

Spider dev (1,034 questions, 20 unseen databases), execution accuracy (EX) with database-clustered
95% CIs.

| System | EX (95% CI) | EM |
|---|---|---:|
| Base, 0-shot | 63.5 (54.9–72.6) | 36.2 |
| Base, 3-shot | 64.9 (57.0–73.4) | 50.9 |
| **SFT (QLoRA)** | **74.1** (65.9–83.2) | 68.8 |
| GRPO on SFT | 74.6 (66.5–83.4) | 69.3 |

- **SFT vs base: +10.5 EX** (paired CI 6.9 to 14.7), significant after Holm.
- **GRPO vs SFT: +0.5 EX** (CI −0.2 to 1.2, p = 0.54), not significant, so no GRPO gain is claimed. An
  audit of 2,400 rollouts found no growing reward hack.
- **Schema linking is the main failure** (191 of 268 SFT errors); an oracle column list adds +4.7 EX.

**Serving on a laptop CPU** (Intel Core Ultra 5 125H, no GPU):

| Model | EX | Median latency | Peak memory |
|---|---:|---:|---:|
| SFT F16 | 74.0 | 9.96 s | 3.49 GiB |
| SFT Q8_0 | 73.9 | 8.84 s | 2.18 GiB |
| **SFT Q4_K_M** (default) | **72.0** | **5.30 s** | **2.14 GiB** |

No quantization step is significant after Holm. Turning the KV cache off makes generation 13× slower
with identical outputs.

Full tables: [`results/`](results/) · write-up: [technical report](docs/reports/SQL_technical_report.md).

## How it works

```mermaid
flowchart LR
    subgraph Offline["Training: Colab T4, resumable from Drive"]
        D["Spider"] --> S["SFT (QLoRA)"] --> G["GRPO<br/>execution reward"]
        S --> Q["GGUF F16 / Q8_0 / Q4_K_M"]
    end
    subgraph Online["Serving: laptop or Docker, CPU"]
        UI["React UI"] --> API["FastAPI /v1"] --> LLM["llama.cpp"]
        API --> EX["read-only SQLite executor"]
    end
    Q --> LLM
```

One package, `text2sql`, holds the code both halves share (prompting, SQL extraction, executor,
metrics, reward), so training, evaluation and serving use the same code.

## Quickstart

```bash
git clone https://github.com/Manish7685/Text-To-SQL.git && cd Text-To-SQL
uv sync --locked          # Python 3.12
uv run pytest             # 434 tests
```

To download the released model and run it end to end, follow [`REPRODUCE.md`](REPRODUCE.md).

## Documentation

| | |
|---|---|
| [Technical report](docs/reports/SQL_technical_report.md) | Method, results, error analysis |
| [Data, training and evaluation](docs/training.md) | Spider splits, Colab training, metrics |
| [API](docs/api.md) | Endpoints and the `/v1/generate` contract ([OpenAPI](docs/openapi.json)) |
| [Running locally and with Docker](docs/deployment.md) | API + UI, Docker Compose |
| [`REPRODUCE.md`](REPRODUCE.md) · [`DEVELOPMENT.md`](DEVELOPMENT.md) | Clean-clone inference · every command |
| [Design](docs/design/SQL-1_design.md) | Decisions and pre-registered protocols |

## Limitations

- One training seed and one GRPO configuration; results test this budget, not GRPO in general.
- EX is Spider's single-database execution match, not Test Suite accuracy.
- Spider-style SQLite only; other schemas and dialects are untested.
- Local deployment only; no hosted demo.

## License

Code: [MIT](LICENSE). Model files: CC BY-SA 4.0 (base model Apache-2.0). Third-party material:
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
