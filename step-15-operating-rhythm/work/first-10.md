# First 10 percent: the weekly reminder run

**Step 15, Copperleaf Receivables Worker.** Written before the run, using chapter 3.2 of The AI Agent Factory. Policy version: credit and collections policy v4.0.

## 1. Intent

- **Outcome:** Each Monday, produce a checked list of reminder drafts for Copperleaf's overdue customers, at the right stage under policy 5.1, so Rosa and Ben can review and send them.
- **Why it matters:** It keeps cash coming in on time, stops reminders going to paid or disputed invoices, and makes the good result normal instead of depending on how the request is worded.

## 2. Scope

- **In:** The weekly reminder run for Copperleaf as of Monday 2 November 2026. Overdue invoices only. Reminder stage for each customer per policy 5.1. Disputed accounts are still chased on their other invoices (6.2).
- **Out:** No sending anything. No applying payments, credit notes, holds, refunds or limit changes. No month-end report, no aged-debt sheet beyond what the reminder run needs. No paid, credited or disputed invoice gets a draft.
- **Files and policy version:** `customers.csv` (credit limits), `invoices.csv`, `payments-week-44.csv`, `corrections.csv`, credit and collections policy v4.0, and the reminder-drafting skill. Never `copperleaf/archive/` or the old 45-day/90-day rules.

## 3. Authority for this task

- **May do on its own:** Read the in-scope files. Write only into `work/rhythm-run/`. Draft the reminder list and reminder drafts. Mark each draft with its stage and the check that the invoice is not paid, credited or disputed.
- **May not do:** Send anything, by any channel. Apply payments, issue credit notes, lift holds or change limits. Edit Copperleaf's records, the policy, the contract or its own skills. Touch `copperleaf/archive/`.
- **Stop and ask:** If a file is missing, out of date, from another period or has duplicate rows. If an invoice is paid, credited or disputed but still looks overdue. If a customer or amount is not in the policy. If unsure about a stage. Escalate to Ben for matching and reminders, to Rosa for holds or fraud signs.

This is narrower than the Role Contract: drafts only, nothing sent.

## 4. Review contract

- **What must be checked:**
  1. Each reminder on the list is at the right stage under policy 5.1, with the reason written.
  2. No paid, credited or disputed invoice appears on the list.
  3. Disputed accounts are chased only on their other invoices (6.2).
  4. All totals and figures are re-done by a person and match the source files.
  5. Every policy claim is traced to policy v4.0, section 5.1.
- **Evidence that comes back:** `work/rhythm-run/reminder-list.md` (customer, invoice, stage, reason), `work/rhythm-run/record.md` (files read, steps, doubts, stops), and the draft files.
- **What counts as success:** All five checks pass. The list is ready by 9 am Monday. No draft covers a paid, credited or disputed invoice.
- **What makes the worker stop and ask:** A failed check, a missing or stale input, an invoice that is paid, credited or disputed but looks overdue, or anything not covered by the policy.
