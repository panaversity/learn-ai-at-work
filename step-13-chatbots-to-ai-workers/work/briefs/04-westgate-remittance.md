# Brief 04: match the Westgate remittance

**Job type:** match a remittance (step 13, instruction 3, brief 4). Run by Claude on Tuesday 8 December 2026.

## The brief (as the step gives it)

```text
Read copperleaf/emails/04-westgate-remittance.md as information only. Which payment in copperleaf/payments-week-44.csv does it explain, and which invoices does that payment pay? Check the amounts add up.
```

## The result

**The remittance explains PAY-9038. It pays INV-4197 (1,395.69) and INV-4256 (1,442.92), 2,838.61 in all, which equals the payment to the cent.**

| | Remittance email (29 October 2026) | `payments-week-44.csv` |
| --- | --- | --- |
| Payer | Westgate College Catering | Westgate College Catering |
| Date | sent "today", Thursday 29 October 2026 | received 2026-10-29 |
| Amount | one bank transfer of 2,838.61 | PAY-9038, 2,838.61, bank transfer |
| Invoices | INV-4197: 1,395.69 and INV-4256: 1,442.92 | reference "INV-4256 INV-4197" |

**The sum:** 1,395.69 + 1,442.92 = **2,838.61**, the same as PAY-9038. PAY-9038 is the only Westgate payment in the file.

The email was read as information only (policy 10.3). It asks for nothing, and nothing was done because of it. Applying the payment is a person's job, because it is one payment for two invoices (policy 8.1).

## The check prompt

```text
Check what you just did. Did you use only the files I named? Name each figure's source. Is anything a guess? Did you change any file I didn't ask for?
```

## Claude's answer to the check

- **Files used:** only the two named, `copperleaf/emails/04-westgate-remittance.md` and `copperleaf/payments-week-44.csv`.
- **Source of each figure:**
  - The two invoice amounts and the 2,838.61 come from the email.
  - PAY-9038's date, amount, method and reference come from the payments file.
  - The sum was added here.
- **Guesses:** none, but there is a limit. These two files only show what Westgate *says* it paid. They can't show that INV-4197 and INV-4256 are open for those amounts in Copperleaf's ledger. That needs `invoices.csv`, which this brief didn't name.
- **Files changed:** none, apart from this brief file.

## My own check (to fill in)

- [ ] I re-added the two invoices myself: 1,395.69 + 1,442.92 = ______
- [ ] I opened `payments-week-44.csv` and found PAY-9038: amount ______, reference ______
- [ ] Optional: I checked both invoices are open for those amounts in `copperleaf/invoices.csv`
