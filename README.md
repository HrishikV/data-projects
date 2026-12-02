# Data Projects

## Structure

Each data project lives in its own subfolder, typically initialized as a **separate git repo** (`git init` inside it). This keeps dependencies, history, and releases independent.

```
data_projects/
├── README.md              ← you are here
├── PROJECT_TEMPLATE.md    ← scaffold template for new projects
│
├── project-alpha/         ← sub-repo (contains its own .git/)
│   ├── README.md
│   └── ...
│
├── project-beta/          ← sub-repo
│   └── ...
```

| Project | Description |
|---------|-------------|
| [zerodha_ml ↗](https://github.com/HrishikV/zerodha-ml) | Nifty 50 pipeline: Kite ingestion, OHLCV loader, LSTM/Transformer notebooks (checkpoints/model weights excluded) |
| [nyc-taxi-lakehouse ↗](https://github.com/HrishikV/nyc-taxi-lakehouse) | CDC lakehouse: Postgres—Debezium—Redpanda—Iceberg/MinIO + dbt hot path + Soda DQ gates (portfolio DE flagship) |
| [query-engine-shootout ↗](https://github.com/HrishikV/query-engine-shootout) | NYC Taxi benchmark: pandas vs DuckDB vs Spark with shared timing methodology — the writeup is the artifact |

---

## Starting a New Project

Run the following steps to scaffold a new data project. Replace `my-project` with your actual name (kebab-case).

### Step 1 — Create folder & nested sub-repo

```bash
cd ~/workspace/data_projects            # go to this parent repo
mkdir my-project && cd my-project        # create and enter
git init -b main                         # each project is its own git repo
```

### Step 2 — Scaffold standard directory layout

```bash
mkdir -p data/raw data/processed
mkdir -p notebooks src tests outputs
touch data/.gitkeep processed/.gitkeep
touch outputs/.gitkeep
```

Standard structure:
| Directory | Contents |
|-----------|----------|
| `data/raw/`          | Unchanged source files (ingested as-is) |
| `data/processed/`    | Cleaned / transformed datasets |
| `notebooks/`         | Exploratory / Jupyter work |
| `src/`               | Reusable Python modules & pipeline code |
| `tests/`             | Unit and integration tests |
| `outputs/`           | Generated artifacts (CSV, models, reports) |

### Step 3 — Initialize the virtual environment

```bash
python3 -m venv .venv                  # create inside the sub-project
source .venv/bin/activate              # activate it
echo ".venv" > .gitignore               # never commit env files
git add .gitignore && git commit -m "init: add gitignore"
```

### Step 4 — Add a requirements starter (optional)

```bash
cat > requirements.txt <<EOF
# Data & analysis
pandas>=2.0
numpy>=1.26
scikit-learn>=1.4
matplotlib>=3.8
jupyter>=1.0
pytest>=7.0
black>=24.0
flake8>=7.0
tqdm>=4.66
pyarrow>=15.0   # for parquet support
EOF
```

### Step 5 — Copy the project README template

```bash
cp ../PROJECT_TEMPLATE.md README.md
# Edit README.md to fill in purpose, data sources, setup instructions,
etc.
git add README.md && git commit -m "init: scaffold project with README template"
```

### Step 6 — (Optional) Add an initial pipeline skeleton

```bash
cat > src/__init__.py <<EOF
"""My Project – reusable pipeline code."""
EOF

cat > src/pipeline.py <<'PYEOF'
"""Entry-point script for the data pipeline.

Usage:
    python -m src.pipeline [--dry-run]
"""
from __future__ import annotations

import argparse
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
DATA_IN  = ROOT / "data/raw"
DATA_OUT = ROOT / "data/processed"

def run(dry_run: bool = False) -> None:
    DATA_OUT.mkdir(parents=True, exist_ok=True)
    print("Pipeline complete" if dry_run else "Done")

def main() -> None:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args()

    try:
        run(dry_run=args.dry_run)
    except Exception as exc:
        print(f"Pipeline failed: {exc}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()
PYEOF

cat > tests/__init__.py <<EOF
tests for my-project
EOF

git add src/ tests/ && git commit -m "init: add pipeline skeleton & empty test dir"
```

### Step 7 — Make the first committed state

```bash
git status                           # review changes
git add .                              # stage everything
```

*Review the staged diff, then:* **commit** it as `init: scaffold my-project`. A healthy commit graph at this point looks like:

```
init: add pipeline skeleton & empty test dir  (sub-project)
init: add gitignore                             (sub-project)
scaffold project with README template           (sub-project)
```

## Sub-Project README Requirements

Every sub-project must have its own `README.md` covering:
- **Purpose** – what problem it solves / question it answers
- **Data sources** – where the data comes from (URLs, DBs, files)
- **Setup** – dependencies & how to run it (`pip install`, `poetry install`, etc.)
- **Outputs** – artifacts generated (datasets, models, reports)
