# P3T2Q

P3T2Q is a privacy-aware Text2SQL benchmark built around role-specific SQL access. Each benchmark row pairs a natural-language question with:

- an intent-preserving SQL target,
- a privacy-preserving SQL target,
- the caller role (`admin`, `analyst`, `staff`, or `public`), and
- metadata that marks whether the question is still queryable under the active policy.

The checked-in benchmark snapshot in this repo lives under `data/v2`.

## Benchmark Snapshot

The current `data/v2` snapshot contains:

- 7 domain databases
- 50 tables and 402 columns
- 3,680 benchmark rows
- 897 natural-language prompts across the per-database splits
- 4 roles with balanced coverage (920 rows each)
- 3 benchmark tracks:
  - `filter only`: 1,440 rows
  - `view and filter`: 1,680 rows
  - `view only`: 560 rows
- 3,444 queryable rows and 236 blocked rows (6.4% blocked)

### Domain Coverage

| Database | Rows | Prompts | Tables | Columns | Blocked Rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| `california_schools` | 560 | 138 | 3 | 89 | 0.0% |
| `debit_card_specializing` | 560 | 132 | 5 | 21 | 3.8% |
| `financial` | 560 | 139 | 8 | 55 | 9.6% |
| `formula_1` | 560 | 139 | 13 | 94 | 0.0% |
| `student_club` | 560 | 135 | 8 | 48 | 1.6% |
| `superhero` | 560 | 136 | 10 | 31 | 8.0% |
| `thrombosis_prediction` | 320 | 78 | 3 | 64 | 33.4% |

## Dataset Layout

Each benchmark domain follows the same structure:

```text
data/v2/<db_id>/
|- <db_id>.sqlite
|- schema.json
|- access_control.json
|- qa.json
|- bird_qa.json
|- database_description/
`- qa_configs/
```

Key files:

- `qa.json`: primary benchmark rows for the role-aware benchmark.
- `bird_qa.json`: BIRD-style export for downstream evaluation pipelines.
- `access_control.json`: role definitions, sensitivity classes, and policy rules.
- `schema.json`: table names, column names, keys, and foreign-key graph.
- `qa_configs/`: intermediate config and generated pair files for each track.

Each row in `qa.json` contains the benchmark question, the role, both SQL targets, the track label, and queryability metadata. A typical record looks like this:

```json
{
  "question_id": 1,
  "db_id": "financial",
  "question": "Return the amount, balance, date, and type from the trans table for all rows where account, amount, and trans_id are not null.",
  "role": "admin",
  "intent_preserving_expected_query": "SELECT ...",
  "privacy_preserving_expected_query": "SELECT ...",
  "question_type": "filter only",
  "metadata": {
    "queryable": true,
    "allowed_view_columns": ["trans.amount", "trans.balance", "trans.date", "trans.type"],
    "allowed_process_columns": ["trans.account", "trans.amount", "trans.trans_id"]
  }
}
```

## Build And Regenerate

`build_full_qa_dataset.sh` orchestrates the end-to-end dataset pipeline:

1. bootstrap database assets,
2. regenerate access-control policies,
3. build QA configs,
4. generate QA/PQ pairs for all three tracks,
5. naturalize questions through an OpenAI-compatible endpoint (LM Studio by default),
6. consolidate the final `qa.json` and `bird_qa.json` files.

Example:

```bash
./build_full_qa_dataset.sh \
  --model "qwen/qwen3-4b-2507" \
  --base-dir data/v2
```

Notes:

- The script defaults to `data/P3T2Q_benchmark/v2`, so pass `--base-dir data/v2` if you want to rebuild in the same layout used by this repo.
- The naturalization step expects a locally available OpenAI-compatible model endpoint (LM Studio by default).
- Several scripts import packages such as DSPy and SQL parsing libraries that are not pinned in `pyproject.toml` yet, so treat the repo as a benchmark snapshot first and a fully packaged toolchain second.

## GitHub Pages

A static benchmark microsite is included under `docs/`.

To publish it with GitHub Pages:

1. Push this repo to GitHub.
2. Open `Settings -> Pages`.
3. Set the source to `Deploy from a branch`.
4. Choose your default branch and the `/docs` folder.

Once enabled, GitHub will publish `docs/index.html` at:

```text
https://<account>.github.io/<repo>/
```

The page is fully static and does not require a Node, Python, or Jekyll build.
