# Brief 03: what falls due this week

**Job type:** a list (step 13, instruction 3, brief 3). Run by Claude on Tuesday 8 December 2026.

## The brief (as the step gives it)

```text
From figures.csv, list every open invoice that falls due from Monday 2 to Friday 6 November 2026, with customer, amount and due date, and the total.
```

## The result

**2 open invoices fall due from Monday 2 to Friday 6 November 2026. They total 919.51.**

| Invoice | Customer | Amount open | Due date |
| --- | --- | --- | --- |
| INV-4247 | C016 Bluebell Tea House | 100.99 | Wednesday 4 November 2026 |
| INV-4251 | C026 Corner Cup Coffee Co. | 818.52 | Friday 6 November 2026 |
| **Total** | | **919.51** | |

`figures.csv` is the only file of that name in the folder: `step-02-three-deliverables/work/claude/figures.csv`. Neither invoice is disputed. No invoice is due on 2, 3 or 5 November.

## The check prompt

```text
Check what you just did. Did you use only the files I named? Name each figure's source. Is anything a guess? Did you change any file I didn't ask for?
```

## Claude's answer to the check

- **Files used:** only `step-02-three-deliverables/work/claude/figures.csv`. The brief said "figures.csv" without a folder. I searched the project and found only this one, so I used it.
- **Source of each figure:** the invoice number, customer, `amount_open` and `due_date` columns of the two rows whose due date is from 2026-11-02 to 2026-11-06. The total is 100.99 + 818.52.
- **Guesses:** only which `figures.csv` was meant, and there was only one. No other files were opened.
- **Files changed:** none, apart from this brief file.

## My own check (to fill in)

- [ ] I re-added the total myself: 100.99 + 818.52 = ______
- [ ] I opened `figures.csv` and checked one row: invoice ______, amount ______, due ______
