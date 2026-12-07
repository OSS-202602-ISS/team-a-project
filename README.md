# Lost and Found Tracker

A simple Python tool that reads lost-item records from a CSV file, identifies items that have not yet been collected, and displays them in a readable format.

**Team A** — Track: **A only**

**Team Members**
- PM: @crisdinatamang123-del
- Developer: @hossenfahad-TU
- Documentation: @mainuddin1005
- Reviewer: @rekha2059

---

## 1. What This Tool Does

Lost and Found Tracker is designed to help manage lost-item records.

It reads item information from a CSV file, checks which items have not been collected, and displays those records so they can be reviewed.

### Input, Processing, and Output

| Stage | Description |
|---|---|
| Input | CSV file containing item name, location, date, and collection status |
| Processing | Find items that have not yet been collected |
| Output | A readable list of uncollected items in the terminal |

## 2. Technologies and Libraries

| Technology / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Reading and processing CSV data |
| Rich | Displaying formatted terminal output |

## 3. Project Structure

```text
team-a-project/
├── data/
│   └── sample_input.csv
├── docs/
│   ├── project-plan.md
│   └── manual-test-table.md
├── src/
│   ├── main.py
│   ├── process.py
│   └── io_utils.py
├── tests/
│   └── test_process.py
├── config.yaml
├── requirements.txt
├── AI_USAGE.md
├── THIRD_PARTY.md
└── README.md
```

## 4. Installation
```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m src.main
python -m pytest
```
