# Receivables case file

**Purpose:** hand off what earlier runs found and what still needs a person. This file is not the accounting ledger, a policy source, or proof that a payment was applied. Verify current facts against the approved source files before acting. Do not put contact names, phone numbers, or bank details here.

**Last reviewed:** 2 November 2026 · **Policy:** Credit and Collections Policy v4.0

## Open unallocated payments from last week

Rosa's Step 2 decisions left these five items unallocated after her approved partial applications. Their total is **1,917.76**. The worker must not treat any of these as paid or allocated until a separate authorized person confirms the allocation in an approved record.

| Payment | Payer | Amount still unallocated | Known issue / state | Next person |
| --- | --- | ---: | --- | --- |
| PAY-9036 | Station Square Kiosks | 120.00 | Original payment 401.05; Rosa's Step 2 decision applied 281.05 to INV-4242 and left the 120.00 excess unallocated. | Ben investigates; §8.2 within 5 working days of identifying the unmatched amount. |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate of PAY-9001; do not apply again. | Ben investigates and contacts the customer as needed; §8.2. |
| PAY-9040 | Quarry Lane Café | 152.91 | Reference INV-4122, which the ledger already shows paid in full. | Ben investigates; §8.2. |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Payer is not in the customer list. | Ben investigates; §8.2. |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999, which is not in the invoice ledger. | Ben investigates; §8.2. |

### Confirmed Riverside payment

Step 7 records that Ben called Riverside Deli on 2 November 2026 and confirmed that PAY-9037, 495.46, pays INV-4220 in full. Step 7 instructs the learner to record that confirmation in `step-07-month-end-setup/work/month-end/corrections.csv`. This case-file note is only a pointer: before treating it as confirmed, verify the actual correction row. If that row is missing or cannot be read, keep PAY-9037 pending/unallocated and ask Ben; do not use this note alone as allocation authority.

## Disputed invoice

| Invoice | Customer | Amount | Status and evidence | Next person |
| --- | --- | ---: | --- | --- |
| INV-4199 | C004 · Brickyard Bistro | 1,084.06 | Invoice ledger marks it Disputed. Customer email dated 2 October 2026 says four of six cases of takeaway cups arrived crushed/wet and were returned on 1 September; it says a signed returns note and photo were attached, but the attachment is not in the supplied files. No dispute-log record is supplied here, so logging status is unknown. | Ben verifies the dispute log immediately; if missing, logs the invoice, reason, and available evidence and records the timing gap against §6.1. No reminder for INV-4199 until settled (§6.2); other invoices for the customer may still be chased. |

## Run history

Append each Monday report and payment-file check here with its date, output path, what was checked, items still open, and the named reviewer. Keep prior entries; do not mark a matter resolved without the confirming record and authorized person's decision.

### 2026-11-02 — Monday report run stopped

- **Output path:** `step-21-recurring-work/work/runs/monday-report/2026-11-02/` (`run-status.md` and `needs-a-person.md` only; aged report files were not created).
- **Counts and totals:** No aged-invoice counts, balances, aging totals, hold candidates, or final-notice candidates calculated. The required confirmed-allocation file `step-07-month-end-setup/work/month-end/corrections.csv` is missing, so PAY-9037 cannot be treated as allocated from the case-file note alone.
- **Items needing a person:** Ben must verify/restore the approved PAY-9037 allocation record. Rosa must review the stage-1 STOP and explicitly reply `Go on to stages 2 and 3.` before aging work proceeds. Neither was marked resolved.
- **Reviewer:** Rosa is the required reviewer; no direct alert was sent. The blocked status is recorded in the run folder for Ben and Rosa.
