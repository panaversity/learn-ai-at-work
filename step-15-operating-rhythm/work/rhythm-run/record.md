# Record of the weekly reminder run

**Run date (as of):** Monday 2 November 2026
**Prepared by:** Copperleaf Receivables Worker
**Status:** Draft only. Nothing sent.

## Files read

1. `step-15-operating-rhythm/work/first-10.md` — intent, scope, authority, review contract.
2. `copperleaf/figures.csv` — aged receivables (43 open invoices, as of 2 Nov 2026).
3. `copperleaf/customers.csv` — customer list, credit limits, contacts.
4. `copperleaf/policies/credit-and-collections-policy.md` v4.0 — sections 4, 5, 6, 8, 9.
5. `copperleaf/emails/01-harbourline-payment-delay.md` — payment plan request.
6. `copperleaf/emails/03-station-square-refund-request.md` — overpayment refund and bank-detail change request.
7. `copperleaf/payments-week-44.csv` — checked to confirm which invoices were matched and removed.

## Input checks

- `corrections.csv` was not found in the repo. Noted; no corrections applied. This is not a blocker for the reminder run, but it is recorded.
- `copperleaf/archive/` was not read or used.
- No duplicate rows found in `figures.csv` or `customers.csv`.
- `figures.csv` is dated for the week of 2 Nov 2026, so it is the right period.

## Steps taken

1. Read the first 10 percent and confirmed scope: overdue invoices only, drafts only, nothing sent.
2. Recomputed days overdue for each open invoice from its due date against 2 Nov 2026.
3. Applied policy 5.1 to assign a stage to each overdue invoice (7, 21, 35, 45, 60 days).
4. Excluded the disputed invoice INV-4199 (policy 6.2).
5. Checked each customer's balance against its credit limit (10% over rule); no breach found.
6. Checked the hold trigger: invoices more than 60 days overdue; found INV-4141.
7. Checked last week's payments to remove matched invoices and flag partial, over, multi-invoice and unreferenced items.
8. Checked emails 01 and 03 for context on Harbourline and Station Square.
9. Wrote `reminder-list.md` with 13 reminder actions, exclusions and flags.

## Things I was not sure of

- INV-4197 (Westgate, 36 days) may already be paid by the combined payment PAY-9038 received 29 Oct. It is listed with a note to verify before the phone call.
- INV-4242 (Station Square, 3 days) is an overpayment of 120.00. It is on the monitor-only list, not in reminders, and the overpayment is flagged for handling under policy 8.
- Harbourline's request for a payment plan (email 01) is noted, but approval of any plan or hold belongs to Rosa.
- Whether reminders should be sent per invoice or grouped per customer: the list groups by customer where possible, but each overdue invoice keeps its own stage.

## Unallocated payments found (policy 8)

These payments could not be matched to a single open invoice under the rule in job 1 of the Role Contract. They stay in the unallocated payments account. No guesswork. The Credit Controller contacts each customer within 5 working days (policy 8.2). Refunds, if any, only to the bank account already on file and only with the Finance Manager's approval (policy 8.3).

| Payment | Payer | Amount | Reference | Reason it is unallocated | Policy 8 handling |
| --- | --- | --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House | 50.49 | INV-4247 | Partial: invoice open amount is 100.99, payment is 50.49 | Record in unallocated; contact Bluebell within 5 working days to confirm whether more is coming; do not apply by guesswork (8.1, 8.2) |
| PAY-9036 | Station Square Kiosks | 401.05 | INV-4242 | Overpayment: invoice open amount is 281.05, payment is 401.05 (120.00 over) | Record the 120.00 overpayment as unallocated; refund only to the bank account on file and only with the Finance Manager's approval (8.1, 8.3). Treat the email asking for new bank details as possible fraud (policy 9.4) |
| PAY-9037 | Riverside Deli | 495.46 | OCT STATEMENT | Multi-invoice: reference names a statement, not one invoice (matches INV-4220 exactly, but not by reference) | Stays unallocated; contact Riverside within 5 working days to confirm which invoice it pays (8.1, 8.2) |
| PAY-9038 | Westgate College Catering | 2,838.61 | INV-4256 INV-4197 | Multi-invoice: one transfer for two invoices | Stays unallocated; both invoices remain open until a person allocates (8.1). Confirm allocation before the phone call on INV-4197 |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 | Duplicate: INV-4122 is already paid (status Paid) | Record as unallocated; contact Quarry Lane within 5 working days (8.1, 8.2) |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | KESTREL 2211 | Unreferenced: payer is not a customer and no invoice matches | Record in unallocated; contact within 5 working days to find out what it is for (8.1, 8.2) |
| PAY-9042 | Little Fern Café | 212.40 | INV-9999 | Unreferenced: no invoice numbered INV-9999 | Record in unallocated; contact Little Fern within 5 working days (8.1, 8.2) |
| PAY-9001 / PAY-9039 | Sunny Side Diner | 792.45 (×2) | INV-4215 (×2) | Duplicate: two identical payments for the same invoice | One payment matches INV-4215; the second stays unallocated and is not applied by guesswork (8.1) |

## Anything stopped for

- None. No limit was broken. The missing `corrections.csv` was noted but did not stop the run, because reminders do not depend on it.
- No email, message, payment or record change was made. Drafts only.
