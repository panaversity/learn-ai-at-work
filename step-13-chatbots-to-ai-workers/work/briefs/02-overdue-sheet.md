# Brief 02: overdue sheet for Ben

**Job type:** a sheet for Ben (step 13, instruction 3, brief 2). Run by Claude on Tuesday 8 December 2026. The sheet is `02-overdue.xlsx`.

## The brief (changed by me before pasting)

```text
From step-02-three-deliverables/work/claude/figures.csv, make a spreadsheet of every customer with an overdue invoice, with balance, overdue amount and oldest days overdue, saved as step-13-chatbots-to-ai-workers/work/briefs/02-overdue.xlsx. Use figures.csv exactly as it is, apply no payments yourself, and list any payment from last week that would change a row, in a note beside the sheet.
```

**What I changed, and why:** the step's prompt only names `figures.csv`. The last run of this brief left last week's "needs a person" payments unapplied without saying so, and its total didn't match the step's. I added the last sentence so the sheet says which payments would change it, and a person decides.

## The result

**9 customers have 17 overdue invoices, 19,442.38 overdue in all,** as `figures.csv` stands (days overdue at Monday 2 November 2026). The sheet's **Overdue** tab has one row per customer, oldest first. Its **Notes** tab has the rules and the payments.

| Customer | Balance (all open) | Overdue | Oldest days overdue | Overdue invoices |
| --- | --- | --- | --- | --- |
| C001 Harbourline Hotels Group | 10,211.79 | 10,211.79 | 72 | 5 |
| C009 Pocket Espresso Bar | 339.22 | 339.22 | 37 | 2 |
| C019 Westgate College Catering | 7,538.14 | 5,374.68 | 36 | 3 |
| C030 Seven Bridges Hostel | 341.14 | 341.14 | 19 | 1 |
| C010 Riverside Deli | 1,144.43 | 495.46 | 17 | 1 |
| C024 Maple Court Care Home | 2,417.84 | 1,487.44 | 16 | 1 |
| C025 Fig & Honey Patisserie | 1,316.03 | 708.88 | 8 | 2 |
| C005 Morning Tide Coffee | 1,539.89 | 202.72 | 5 | 1 |
| C018 Station Square Kiosks | 1,277.90 | 281.05 | 3 | 1 |
| **Total** | **26,126.38** | **19,442.38** | | **17** |

**The rules used:**

- **Overdue** means `days_overdue` above 0 and `disputed` = no.
- **Balance** means everything the customer owes in `figures.csv`, due or not yet due.
- **Left out:** Brickyard Bistro's INV-4199 (1,084.06) is past due but disputed, so it is not chased (policy 6.2).
- **Over 60 days:** Harbourline's INV-4141 is 72 days overdue, past the hold trigger in policy 4.1. Holds are Ben's to propose and Rosa's to approve.

### Payments from last week that would change a row

Step 01's matching marked these "needs a person". None is applied in the sheet.

| Payment | What it would change if a person applies it |
| --- | --- |
| PAY-9038, Westgate, 2,838.61 | Its reference names INV-4197 (overdue, 1,395.69) and INV-4256 (not yet due, 1,442.92), which add up to the payment. Westgate's overdue would fall by 1,395.69 and its oldest days overdue from 36 to 15 |
| PAY-9036, Station Square, 401.05 | Its reference is INV-4242 (281.05). Station Square would leave the sheet. The extra 120.00 would go to unallocated payments (8.1) |
| PAY-9037, Riverside Deli, 495.46 | Its reference is "OCT STATEMENT". The amount equals INV-4220, but applying it would be a guess until Ben confirms it with the customer (8.1, 8.2) |

**If PAY-9038 and PAY-9036 were applied:** 19,442.38 − 1,395.69 − 281.05 = **17,765.64 across 8 customers**. If PAY-9037 were also confirmed: 17,270.18.

## The check prompt

```text
Check what you just did. Did you use only the files I named? Name each figure's source. Is anything a guess? Did you change any file I didn't ask for?
```

## Claude's answer to the check

- **Files used:** the sheet's figures come only from `figures.csv`. For the payment note, I read step 01's `step-01-first-whole-job/work/claude/payment-matches.csv`. The brief asked for last week's payments, and that file is where they were matched. The policy was read for sections 4.1, 6.2 and 8.1 only.
- **Source of each figure:**
  - Each balance, overdue amount and day count is a sum or maximum of the `amount_open` and `days_overdue` columns in `figures.csv`, by `customer_id`.
  - The payment amounts and references come from `payment-matches.csv`.
  - The "if applied" totals are subtractions shown above.
- **Guesses:** none in the sheet. Matching PAY-9037 to INV-4220 would be a guess, so it is only listed as a possibility, not applied.
- **Files changed:** only `02-overdue.xlsx` and this file. `figures.csv` was not changed.

## My own check (to fill in)

- [ ] I re-added one customer's overdue invoices in `figures.csv`: customer ______, ______ = ______
- [ ] I opened `figures.csv` and checked one row on the sheet: invoice ______, amount ______, days ______
