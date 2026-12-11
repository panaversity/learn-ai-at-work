# Job sheet: Monday aged-debt report

**Owner:** Rosa, Finance Manager · **Operational reviewer:** Rosa; if Ben runs the job in Rosa's absence, Ben checks the figures before use. · **Worker:** Receivables Worker

## Trigger

Run every Monday at 7:00 a.m. The run date is the as-of date. Run one instance at a time. If a run for that date already has an output, do not overwrite it or start a second copy; record a duplicate trigger and alert Rosa.

## Read first and inputs

1. Read `step-21-recurring-work/work/case-file.md` first. It is a dated handoff record, not the ledger or proof of current payment status. Use it to find open items and prior run outcomes; verify each fact against current source records before relying on it.
2. Read `work/brief.md`, `work/authority-envelope.md`, and all five approved concepts in `work/ksor/`.
3. Read the current `copperleaf/policies/credit-and-collections-policy.md` v4.0. It governs rules; older documents and emails do not override it.
4. Read the current open-invoice ledger `copperleaf/invoices.csv`, `copperleaf/customers.csv` for current credit limits (§3.2), and the dated payments and confirmed allocation records for this run. For the first run only (Monday 2 November 2026), use `copperleaf/payments-week-44.csv` and the confirmed records named in the brief. Use `step-07-month-end-setup/work/month-end/corrections.csv` only if it exists and its relevant row is confirmed. For later runs, use only the current dated payment files and current ledger supplied for that as-of date; never reuse week 44 as new activity.
5. Do not use `copperleaf/archive/`, chat history, or memory as a source. Do not read or copy bank details or contact names into AI inputs or outputs (§10.2). If any required input is missing, stale, unreadable, or conflicts with the case file without a source-of-truth resolution, stop the affected calculation and report it to Ben; stop the whole run if the ledger or payment totals cannot be checked.

## What the worker does

Prepare files only in `step-21-recurring-work/work/runs/monday-report/YYYY-MM-DD/`:

- `aged-invoices.csv`: each open invoice, amount paid before and this week only where the source record confirms it, open amount, days overdue from due date, aging band, and disputed status. Do not use an unconfirmed proposal as a payment or reduce an invoice with it.
- `aged-debt-report.md`: as-of date and source files; open total and totals for Not yet due, 1–30, 31–60, 61–90, and Over 90 days; disputed total; unallocated payments and total; five largest balances compared with current credit limits; formal hold candidates under §4.1; and invoices at the 45-day final-notice stage. Cite policy sections and trace figures to source rows.
- `needs-a-person.md`: each unmatched or overpaid payment, unresolved allocation, disputed invoice, hold candidate, day-45 final notice, source conflict, missing record, and other exception; include evidence, policy section, named person, and required timing. No customer contact names or bank details.
- `run-status.md`: run date, start/completion or failure, files read, checks passed/failed, output paths, unresolved blockers, and the person alerted.

The worker may read and report (observe), calculate and create these work-folder files (execute in `work/` only), and recommend or draft only within the Authority Envelope. It does not apply or post payments, change the ledger or `corrections.csv`, send a message, place or lift a hold, approve a refund, issue a credit note, or write off a debt. A day-60 schedule entry starts a hold review; a formal hold requires §4.1 eligibility and human approval (§4.3). A day-45 notice is listed for Rosa to sign, not drafted or sent by the worker.

## Case-file writeback

After creating the outputs, append a dated run entry to `work/case-file.md`: run date, output path, counts and totals, each new or continuing item needing a person, and any item verified resolved with its source. Never erase history or mark an item resolved from a worker proposal alone. Do not change Copperleaf files or the approved concepts.

## Human check and failure signal

Rosa checks the dated report and its totals before anyone relies on it; when Ben runs the job in Rosa's absence, Ben checks the calculations before use and sends any customer message only after his own review (§5.2–5.3). Policy sets no clock-time deadline for that review; it must happen before use on the run date. Rosa also checks each Monday that a dated `run-status.md` has arrived before relying on the scheduled job. A missing status file, failed check, missing output, or blocked input means the report is not ready: Rosa starts a manual run or names a person to resolve the blocker. The worker records failures in `run-status.md` and `needs-a-person.md`; if it cannot write those files, the missing dated status is the failure signal Rosa must act on.

## Review contract

| Check | Evidence and pass condition | Stop / owner |
| --- | --- | --- |
| Source and date | Every input is listed in `run-status.md`, is appropriate to the as-of date, and agrees with the brief's source order. | Missing or conflicting required source: stop the affected item; missing ledger/payment source or unreconciled totals: stop the run and alert Ben. |
| Aging and amounts | Every open invoice traces to the ledger; only separately authorized and confirmed allocations reduce it; balances and aging-band totals reconcile to the report. | Any unexplained difference: fail the report; Ben investigates. |
| Policy and exceptions | Terms, reminder stages, disputes, holds, limits, and final-notice candidates cite the current policy; disputed, credited, paid, or unresolved-payment cases are not treated as ordinary reminder-ready items. | Policy silent or source status unresolved: list for a person; never infer approval. |
| Authority | No payment applied; nothing sent or changed; holds, refunds, bank details, credit notes, write-offs, and final notices stay with authorized people. | Any breach: fail the run and alert Rosa immediately. |
| Result arrives | Rosa sees the dated status and outputs on Monday before relying on them. | No dated status/output: treat as failed even if no error message appears. |
