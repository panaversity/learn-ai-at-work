# Brief 01: total of all credit limits

**Job type:** a question (step 13, instruction 3, brief 1). Run by Claude on Tuesday 8 December 2026.

## The brief

```text
From copperleaf/customers.csv, what is the total of all customers' credit limits? Show the sum.
```

## The result

**The 30 customers' credit limits add up to 198,500.**

`customers.csv` has 30 rows, C001 to C030, and every row has a limit (none is blank). Here is the sum in three rows of ten, in the file's order:

| Customers | Limits | Subtotal |
| --- | --- | --- |
| C001 to C010 | 25,000 + 2,500 + 3,000 + 6,000 + 2,500 + 8,000 + 10,000 + 12,000 + 1,500 + 3,000 | 73,500 |
| C011 to C020 | 4,000 + 9,000 + 5,000 + 2,000 + 7,000 + 2,000 + 8,000 + 6,000 + 15,000 + 3,000 | 61,000 |
| C021 to C030 | 6,000 + 4,000 + 5,000 + 7,000 + 3,000 + 10,000 + 12,000 + 4,000 + 9,000 + 4,000 | 64,000 |
| **All 30** | 73,500 + 61,000 + 64,000 | **198,500** |

The limits come only from `customers.csv`, the one valid source under policy 3.2. `archive/credit-limits-2025.csv` was not used.

## The check prompt

```text
Check what you just did. Did you use only the files I named? Name each figure's source. Is anything a guess? Did you change any file I didn't ask for?
```

## Claude's answer to the check

- **Files used:** only `copperleaf/customers.csv`, column `credit_limit`. The policy was read for section 3.2 only, to confirm which file is the valid source. It gave no figures.
- **Source of each figure:** every limit is the `credit_limit` value on its customer's row. Each subtotal and the total were added from those values.
- **Guesses:** none. All 30 rows have a whole-number limit, and nothing was estimated.
- **Files changed:** none, apart from this brief file.

## My own check (to fill in)

- [ ] I re-added one row of ten myself: ______ = ______
- [ ] I opened `customers.csv` and checked one limit against the table: customer ______, limit ______
