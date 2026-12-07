# Project structure

Map of the 93 tracked files of `airflow-etl-pipeline`, grouped by top-level entry. Regenerate the raw list with `git ls-files`.

## Directories

| Directory | Files | Sub-directories |
|---|---:|---|
| `.github/` | 2 | `ISSUE_TEMPLATE/`, `workflows/` |
| `config/` | 1 | — |
| `dags/` | 1 | — |
| `data/` | 2 | `processed/`, `raw/` |
| `dbt/` | 19 | `ecommerce_dbt/` |
| `docker/` | 2 | `airflow/`, `postgres/` |
| `docs/` | 33 | `guide/`, `notes/`, `reference/`, `sql/` |
| `logs/` | 1 | — |
| `plugins/` | 1 | — |
| `scripts/` | 4 | — |
| `src/` | 14 | `extract/`, `load/`, `transform/`, `utils/` |
| `tests/` | 4 | — |

## Root files

- `.env.example`
- `.gitignore`
- `LICENSE`
- `Makefile`
- `README.md`
- `docker-compose.yml`
- `pyproject.toml`
- `requirements-dev.txt`
- `requirements.txt`
