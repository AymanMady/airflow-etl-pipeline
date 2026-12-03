# Dependencies

Python packages the project relies on, as pinned in the requirements files.

## Runtime (`requirements.txt`)

| Package | Constraint |
|---|---|
| `pandas` | `>=2.2,<3.0` |
| `psycopg2-binary` | `>=2.9,<3.0` |
| `SQLAlchemy` | `>=2.0,<3.0` |
| `python-dotenv` | `>=1.0,<2.0` |
| `pyarrow` | `>=17.0` |

## Development (`requirements-dev.txt`)

| Package | Constraint |
|---|---|
| `pytest` | `>=8.0,<9.0` |
| `pytest-cov` | `>=5.0,<7.0` |
| `ruff` | `>=0.6,<1.0` |

Upgrade policy: bump one package at a time and run the full test suite.
