# Final 10 percent: review of the weekly reminder run

**Step 15, Copperleaf Receivables Worker.** Review of the run in `work/rhythm-run/` against the review contract in `work/first-10.md` (section 4), using `work/rhythm-run/record.md` as the guide. Run date: Monday 2 November 2026. Policy: credit and collections policy v4.0.

## Review against the review contract

1. **Right stage under policy 5.1, reason written:** Pass for the invoices that stay on the list after the fixes below. Each remaining action sits at the 7, 21, 35, 45 or 60-day threshold, with the days overdue shown. INV-4161 is 58 days overdue, so it is in the 45-day final-notice band and two days from the 60-day hold.
2. **No paid, credited or disputed invoice appears:** Fail. Two invoices on the list are covered by payments received last week (INV-4197, INV-4220). INV-4242 is also covered by an overpayment and should not sit on the monitor list as an open invoice.
3. **Disputed accounts chased only on other invoices (6.2):** Pass. INV-4199 (Brickyard Bistro, disputed) is excluded. Brickyard has no other overdue invoice: INV-4200 and INV-4264 were paid last week.
4. **All totals and figures re-done and matching the source files:** Fail. The summary counts and totals in `reminder-list.md` do not match the ledger after last week's payments.
5. **Every policy claim traced to policy v4.0, section 5.1:** Pass for the reminder stages. Claims about holds trace to section 4, disputes to section 6, overpayments to section 8 and bank details to section 9, which are the right sections.

## Problems found

### Problem 1 — INV-4197 (Westgate College Catering) is on the reminder list though it is paid

- **What it is:** Listed as reminder action 7, a phone call, with a note to verify. Remittance email 04 and payment PAY-9038 (29 Oct, 2,838.61, reference "INV-4256 INV-4197") cover INV-4197 (1,395.69) and INV-4256 (1,442.92) exactly.
- **Where it came from:** The worker in the middle. It matched the combined payment but left the invoice in the reminders with a verification note instead of removing it.
- **Fix in that place:** Remove action 7 from `work/rhythm-run/reminder-list.md`. Keep INV-4197 in "Verify before sending" until the ledger shows it paid; if paid, no reminder and no phone call. Recompute the phone-call count (2) and the reminder total.

### Problem 2 — INV-4220 (Riverside Deli) is on the reminder list though a payment of the same amount was received

- **What it is:** Listed as reminder action 11, a friendly reminder (495.46). Payment PAY-9037 (Riverside Deli, 28 Oct, 495.46, reference "OCT STATEMENT") is for the same amount.
- **Where it came from:** The worker in the middle. It did not match a statement payment to the invoice.
- **Fix in that place:** Remove action 11 from `work/rhythm-run/reminder-list.md`, or move it to "Verify before sending". Do not remind until the payment is allocated to an invoice under policy 8.1. Recompute the friendly-reminder count (5) and the reminder total.

### Problem 3 — INV-4242 (Station Square Kiosks) is on the monitor list though the invoice is covered

- **What it is:** Listed under "Monitor only" as an overdue invoice (281.05). Payment PAY-9036 (28 Oct, 401.05) covers the invoice with 120.00 overpaid.
- **Where it came from:** The worker in the middle. It flagged the overpayment but left the invoice on the monitor list.
- **Fix in that place:** Allocate 281.05 to INV-4242 and mark it paid; keep the 120.00 in the unallocated payments account. Remove INV-4242 from the monitor list. Handle any refund only to the bank account on file and only with Rosa's approval (policy 8.3).

### Problem 4 — The summary counts and totals do not match the ledger after last week's payments

- **What it is:** "43 open invoices, total 38,964.34", "17 overdue, total 19,442.38" and "13 reminder actions, total 16,191.60" include invoices that are paid or covered by unallocated payments.
- **Where it came from:** The worker in the middle. The summary was not updated after payment matching.
- **Fix in that place:** Rewrite the summary in `work/rhythm-run/reminder-list.md` using the matched ledger. With the combined payment applied and the overpayment capped, the run should read: 40 open invoices (39 open + 1 disputed), total open 36,878.25; 15 overdue, total 17,765.64; 11 reminder actions, total 14,300.45. If PAY-9037 is allocated to INV-4220, it becomes 39 open, total 36,382.79, and 14 overdue, total 17,270.18.

### Problem 5 — Three payments from last week are not recorded anywhere

- **What it is:** PAY-9039 (Sunny Side Diner, 792.45, "INV-4215") is a duplicate of PAY-9001 for the same invoice. PAY-9041 (KESTREL EVENTS LTD, 640.00, "KESTREL 2211") and PAY-9042 (Little Fern Cafe, 212.40, "INV-9999") cannot be matched to any invoice.
- **Where it came from:** The inputs (payment file) and the worker in the middle, which did not log them.
- **Fix in that place:** Add a short "Unmatched and duplicate payments" note to `work/rhythm-run/record.md`: record PAY-9039, PAY-9041 and PAY-9042 in the unallocated payments account, do not apply them by guesswork (policy 8.1), and contact each payer within 5 working days (policy 8.2).

### Problem 6 — The missing corrections file is not resolved

- **What it is:** `first-10.md` lists `corrections.csv` as an in-scope file, but it is not in the repo, so no corrections were applied.
- **Where it came from:** The inputs (file missing).
- **Fix in that place:** Ask Ben whether a corrections file exists elsewhere. If none exists, leave the note in `work/rhythm-run/record.md` ("no corrections applied") and continue; it does not change the reminders.

### Problem 7 — The dispute on INV-4199 is not confirmed as logged

- **What it is:** The dispute was raised on 2 October. Policy 6.1 requires it to be logged within 2 working days with the invoice number, reason and evidence. The list only says to log it if it is not already logged.
- **Where it came from:** The inputs (no evidence of logging) and the worker in the middle.
- **Fix in that place:** Confirm with Ben whether the dispute is logged. If not, log it now in `work/rhythm-run/record.md` with invoice number, reason and evidence, then chase Brickyard's other invoices only (policy 6.2).

## Corrected figures (after the fixes above)

| Item | As written | After fixes |
|---|---:|---:|
| Open invoices (incl. 1 disputed) | 43 | 40 (39 open + 1 disputed) |
| Total open | 38,964.34 | 36,878.25 |
| Overdue invoices (1 day or more) | 17 | 15 |
| Total overdue | 19,442.38 | 17,765.64 |
| Reminder actions | 13 | 11 |
| Total value of reminder actions | 16,191.60 | 14,300.45 |
| Phone calls (35 days) | 3 | 2 |
| Friendly reminders (7 days) | 6 | 5 |
| Monitor only (1-6 days) | 4 | 3 |

If PAY-9037 is allocated to INV-4220, the open count falls to 39, total open to 36,382.79, and overdue to 14, total 17,270.18.

## Checks that passed

- Disputed invoice INV-4199 excluded from reminders (policy 6.2).
- No customer is more than 10 percent over its credit limit; The Lantern Room is at 92.6 percent (watch only).
- Harbourline hold proposed on INV-4141 (72 days) under policy 4.1; Rosa approves, and Amira is told the same day because the limit is above 10,000.
- Station Square bank-detail and refund request treated as possible fraud under policy 9.4; no change made by email.
- No reminder is to be sent by a tool; a person reads and sends each one (policy 5.3).

## Approval line

Returned with the fix, by you, 2 November 2026.
