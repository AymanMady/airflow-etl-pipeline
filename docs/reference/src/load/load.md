# `src/load/load.py`

> LOAD step: idempotent loading into PostgreSQL.

Reference for the public API of `src/load/load.py` (231 lines),
extracted from the source code: signatures and docstrings.

## Imports

- Third-party: `pandas`, `psycopg2`
- Project: `src.utils.config`, `src.utils.datasets`, `src.utils.exceptions`, `src.utils.logging_setup`
- Standard library: `pathlib`

## Constants

- `SCHEMA = 'raw'`
- `DDL_PATH = Path(__file__).parent / 'sql' / 'raw_tables.sql'`
- `BATCH_SIZE = 1000`

## Functions

### `get_connection`

```python
get_connection(config: PostgresConfig | None=None) -> PgConnection
```

Open a connection to the warehouse.

### `ensure_schema`

```python
ensure_schema(conn: PgConnection) -> None
```

Create the `raw` layer tables if they do not exist.

### `load_dataset`

```python
load_dataset(conn: PgConnection, spec: DatasetSpec, frame: pd.DataFrame) -> dict[str, int]
```

Load a dataset idempotently.

### `load_all`

```python
load_all(frames: dict[str, pd.DataFrame], config: PostgresConfig | None=None) -> dict[str, dict[str, int]]
```

Load the three datasets into the warehouse.
