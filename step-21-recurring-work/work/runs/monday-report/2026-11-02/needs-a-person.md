# Needs a person — run stopped

| Item | Evidence | Policy / control | Person | Required timing |
| --- | --- | --- | --- | --- |
| PAY-9037 / INV-4220 allocation | The case file says a 2026-11-02 confirmation may exist, but the required `step-07-month-end-setup/work/month-end/corrections.csv` is missing. The payment reference is `OCT STATEMENT`, not an invoice number. Do not count this payment as applied or reduce the invoice without the approved allocation row. | Job sheet source rule; brief source order; §8.1 | Ben: verify and restore the confirmed record. Rosa: review the STOP gate and explicitly authorize stages 2 and 3. | Resolve before relying on any aged balance or report for 2026-11-02. |
| Whole-run stage gate | The review contract says stop after stage 1 and wait for Rosa's exact reply, `Go on to stages 2 and 3.` No reply is present in the approved run record. | `work/brief.md` STOP; `work/review-contract.md` §4 | Rosa | Before stages 2 and 3; report is not ready until then. |
