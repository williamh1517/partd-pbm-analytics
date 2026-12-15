# CLAUDE.md

Medicare Part D drug-spend analysis (New Jersey, 2023–2024) for a PBM audience. See README.md for findings.

## Stack
Postgres 17 in Docker: container `partd-pg`, `localhost:5433`, database `partd`.
Python in `.venv` (`pip install -r requirements.txt`). Notebook kernel: `partd-pbm`
(register once: `python -m ipykernel install --user --name partd-pbm`).

## How to run
docker compose up -d
python scripts/load_partd.py                 # add --raw-dir data/sample to test on 1,000 rows first
python scripts/run_queries.py                # writes results/*.csv
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=partd-pbm notebooks/partd_analysis.ipynb

## Layout
scripts/ Python (download, load, run queries) · sql/ numbered SQL files · results/ query outputs and charts
notebooks/ pandas checks · docs/ decision log and data dictionary · data/raw and data/sample (git-ignored)

## Conventions
One branch and one PR per build step. Test on data/sample before the full data. Never commit data.
Credentials are local practice defaults (postgres/postgres); move to a git-ignored .env before using real data.