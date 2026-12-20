# Data, training and evaluation

## Dataset

Spider 1.0 (CC BY-SA 4.0) is downloaded by script, checked against a pinned SHA-256 and never
committed. `data/manifest.json` records every question ID per split and every database hash.

1. Download the official Spider 1.0 zip from the Google Drive link on
   <https://yale-lily.github.io/spider> and save it as `data/raw/spider_data.zip` (206 MB; its SHA-256
   is pinned as `zip_sha256` in `configs/data.yaml`). `python -m text2sql.data download` does this
   automatically but needs `gdown`, which only the Colab install has.
2. `uv run python -m text2sql.data extract --config configs/data.yaml --raw data/raw --work data/raw`
   checks the hash and extracts to `data/raw/spider_data`.

| Split | Source | Questions | Databases |
|---|---|---:|---:|
| train | `train_spider`, minus the validation databases and 3 broken gold queries | 6,514 | 133 |
| val | 7 held-out train databases | 483 | 7 |
| test | Spider dev | 1,034 | 20 |

Whole databases are held out, so no schema crosses a split.

## Training

Training runs on a free Colab T4; checkpoints are saved to Google Drive and every stage resumes after
a disconnect.

1. Build the wheel locally (`uv build`) and upload it with the configs and
   `data/manifest.json` to `MyDrive/text2sql/install/`.
2. **SFT:** [`notebooks/sql3_sft.ipynb`](../notebooks/sql3_sft.ipynb) (`text2sql.train.sft prepare|train`,
   config `configs/sql3_sft.yaml`): 4-bit QLoRA, r 16, 2 epochs (816 steps), about 69 min.
3. **GRPO:** [`notebooks/sql4_grpo.ipynb`](../notebooks/sql4_grpo.ipynb) (`text2sql.train.grpo
   merge|rollout|train`, config `configs/sql4_grpo.yaml`): 300 steps, group size 4, about 29 min.
4. **GGUF (laptop CPU):** `text2sql.bench build --step merge|convert|quantize`
   (config `configs/sql5_bench.yaml`).

The prepared stage of every run is identified by its configuration hash; the exact commands are in
[`DEVELOPMENT.md`](../DEVELOPMENT.md), and each milestone's protocol, fixed before its runs, is in design §11–§14.

## Evaluation methodology

- **EX** (`ex_single_db`): the official Spider execution match on each question's original database.
  It is not Test Suite accuracy and is an upper bound on it.
- **EM:** official exact-set match.
- Every rate divides by all questions; failed generations count as wrong.
- **Statistics:** 95% bootstrap CIs (10,000 resamples) clustered by database; paired cluster
  bootstrap CIs, exact McNemar tests and Holm correction for comparisons.
- **Checkpoint selection** on the validation databases by a rule fixed before training; the test
  split was run once per system.
- **Error analysis:** 18 rule-based, multi-label categories, checked by hand in four rounds, the last
  blind.
