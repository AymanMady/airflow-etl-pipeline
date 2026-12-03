# `src/transform/transform.py`

> TRANSFORM step: cleaning and business validation.

Reference for the public API of `src/transform/transform.py` (358 lines),
extracted from the source code: signatures and docstrings.

## Imports

- Third-party: `pandas`
- Project: `src.utils.config`, `src.utils.datasets`, `src.utils.logging_setup`
- Standard library: `dataclasses`, `pathlib`, `re`

## Constants

- `DATE_FORMATS = ('%Y-%m-%d %H:%M:%S', '%Y-%m-%d', '%d/%m/%Y')`
- `EMAIL_PATTERN = re.compile('^[^@\\s]+@[^@\\s]+\\.[A-Za-z]{2,}$')`
- `TRANSFORMERS` (dict with 3 keys)

## class `TransformReport`

Numbers summarising the cleaning of one dataset.

| Method | Description |
|---|---|
| `rows_removed(self) -> int` | — |
| `reject(self, reason: str, count: int) -> None` | Record a rejection reason (ignored when no row is affected) |
| `log(self) -> None` | Write the summary to the logs, in a format readable at a glance |

## Functions

### `flush_quarantine`

```python
flush_quarantine(output_dir: Path | None=None) -> dict[str, Path]
```

Write the rejected rows to disk and empty the buffer.

### `transform_customers`

```python
transform_customers(frame: pd.DataFrame) -> tuple[pd.DataFrame, TransformReport]
```

Clean the customers table.

### `transform_products`

```python
transform_products(frame: pd.DataFrame) -> tuple[pd.DataFrame, TransformReport]
```

Clean the product catalogue.

### `transform_orders`

```python
transform_orders(frame: pd.DataFrame) -> tuple[pd.DataFrame, TransformReport]
```

Clean the orders.

### `transform_all`

```python
transform_all(frames: dict[str, pd.DataFrame], output_dir: Path | None=None) -> tuple[dict[str, pd.DataFrame], dict[str, TransformReport]]
```

Apply the cleaning to the three datasets.
