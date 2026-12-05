# Personal Expense Management System (Python)

A menu-driven expense tracker with budget monitoring, Pandas analysis and Matplotlib charts.
Everything runs from one application file: `expense_system.py`.

## Features
| Menu | Feature |
|------|---------|
| 1 | Add expense (title, category, amount, date, payment method, notes) |
| 2 | View all expenses (with running total) |
| 3 | Update an expense (Enter keeps the old value) |
| 4 | Delete an expense (asks for confirmation) |
| 5 | Search by title, category, payment method, date or notes |
| 6 | Set monthly budget (saved in `data/budget.json`) |
| 7 | Expense report: totals, category share, payment methods, monthly totals, budget status, insights |
| 8 | Generate 4 charts into `charts/` |
| 9 | Exit (data is saved after every change) |

## Folder structure
```
expense_system/
├── expense_system.py        <- the application (run this)
├── requirements.txt
├── README.md
├── data/
│   ├── expenses.csv         <- live data (auto-created if missing)
│   └── sample_expenses.csv  <- 20 sample records (Oct-Dec 2026)
├── charts/                  <- generated PNG charts
├── tests/test_expense.py    <- 30 unit tests
└── docs/
    ├── REPORT.md            <- short project report
    ├── output_trace.txt     <- recorded session with valid + invalid inputs
    ├── demo_input.txt       <- keystrokes used for the trace
    └── test_results.txt     <- unit test output
```

## How to run
```bash
pip install -r requirements.txt
python expense_system.py
```
Run the tests: `python -m unittest tests.test_expense -v`

Reproduce the recorded demo:
```bash
cp data/sample_expenses.csv data/expenses.csv
python expense_system.py < docs/demo_input.txt
```
To start fresh, delete `data/expenses.csv`; the app creates an empty one.

## Data format
`id, date, title, category, amount, payment_method, notes`
* Date: `YYYY-MM-DD` or `DD-MM-YYYY` (stored as `YYYY-MM-DD`)
* Amount: 0.01 to 10,000,000 (commas and "Rs" are accepted when typing)
* Payment method: Cash / UPI / Card / Net Banking / Other
* Category: Food, Transport, Education, Entertainment, Shopping, Bills, Health, Other, or a custom name

## Error handling
Invalid amount, date, payment method or empty title -> clear message and re-prompt.
Invalid menu choice -> message, menu again. Missing data file -> created automatically.
Wrong CSV header -> file backed up as `.bak`. Bad or duplicate rows -> skipped with a warning.
Corrupt budget file -> reset to "not set". Unknown or non-numeric ID -> message with retry option.
