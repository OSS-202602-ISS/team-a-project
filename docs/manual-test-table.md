
# Execution Results / Manual Test Table

## How to run

```bash
python -m src.main --input data/lost_items.csv --config config.yaml
python -m pytest
```

## Manual test table

| # | Case | Command / input | Expected | What actually happened | Pass? |
|---|---|---|---|---|---|
| 1 | Normal input | `python -m src.main` | Table with records above threshold | Read 1 record and displayed black umbrella with score 12. Average 12.0. | PASS |
| 2 | Empty input file | `--input data/empty.csv` | Clear message, no crash | Logged that input file was empty. Displayed 0 records without crashing. | PASS |
| 3 | Missing input file | `--input data/nope.csv` | Clear message naming the file | Logged `Input file not found: data/nope.csv`. Displayed 0 records without crashing. | PASS |
| 4 | Threshold keeps nothing | `min_score: 999` in config | Empty table, count 0, no crash | Displayed empty table, 0 records, average 0.0 and highest n/a. | PASS |
| 5 | Excel output | `--excel output/results.xlsx` | File exists and opens in Excel | Saved `output/results.xlsx` successfully. Verified file exists and is 4.7 KB. | PASS |

## Automated tests

```text
3 passed in 0.01s
```

## Known limitations

- The application currently reads CSV input files; Excel input is not implemented.
- Empty or missing input files return an empty result instead of stopping execution.
