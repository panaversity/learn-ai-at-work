# Hand-off result, step 13 brief 3, run unattended by a scheduled task

- **Started:** 2026-12-08 15:00:33 UTC
- **Finished:** 2026-12-08 15:00:46 UTC

## Open invoices due Monday 2 to Friday 6 November 2026 (inclusive)

| Invoice | Customer id | Customer name | amount_open | Due date |
|---|---|---|---:|---|
| INV-4247 | C016 | Bluebell Tea House | 100.99 | 2026-11-04 |
| INV-4251 | C026 | Corner Cup Coffee Co. | 818.52 | 2026-11-06 |

**Total amount_open: 919.51**

Addition: 100.99 + 818.52 = 919.51

## Check

- **File used:** `step-02-three-deliverables/work/claude/figures.csv` only (43 invoice rows, 9 columns each, no quoted fields). No other file was opened for the figures.
- **Source of each figure:** invoice number, customer id, customer name, amount_open and due date are copied as written from the `invoice_no`, `customer_id`, `customer_name`, `amount_open` and `due_date` columns of those two rows. The total is my own addition of the two `amount_open` values, shown above.
- **Filter:** `due_date` from 2026-11-02 to 2026-11-06 inclusive. The nearest dates outside the window are 2026-10-31 (before) and 2026-11-08 (after), so nothing sits on the edge.
- **Guesses:** none on the figures. One assumption, labelled: the file has no status column, so I treated every row as open because each has an `amount_open` above zero. I did not check payments received since the file was made.
- **Files changed:** only `step-13-chatbots-to-ai-workers/work/hand-off-result.md` (this file, replaced). Nothing was sent to anyone.
