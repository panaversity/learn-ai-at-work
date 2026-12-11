2-
Using chapter 9.1 of The AI Agent Factory, make step-21-recurring-work/work/delegation-map.md for Copperleaf's weekly receivables work, from the payments arriving to reminders going out. For each step: who does it (the worker or a named person: Rosa, Ben or me), the three gates (may it go to a worker; who should own it; what supports it), and the policy section that applies. Show the three common mapping errors from 9.1, if any appear. Keep sending, approving holds, refunds and anything about bank details with people. Never commit or push.

-----
Review `work/delegation-map.md` against Copperleaf Policy v4.0, especially §11. Make only these corrections:

1. Keep receipt posting unresolved until Rosa names an authorized person.
2. Clarify Ben's payment-allocation check as an operational responsibility, not a §11 approval.
3. Add credit-note approval thresholds: Ben ≤500; Rosa >500–2,500; Amira >2,500.
4. Clarify that Ben proposes refunds and Rosa approves; name the executor only if their operational responsibility is confirmed. Refunds must go to the bank account already on file.
5. Add a manual baseline: approximately 90 minutes weekly, explicitly labelled an estimate. Include actual time, correction rounds and errors as future comparison measures.

Verify all policy references. Preserve correct content and structure. Edit only this file; do not commit or push.

-----
3-
Write two job sheets in step-21-recurring-work/work/jobs/, following chapter 9.2:
1. monday-report.md: scheduled every Monday at 7:00. It produces the aged-debt report (as in step 7) and a list of what needs a person.
2. unmatched-payment-check.md: event-triggered, starting when a new payments file arrives in step-21-recurring-work/work/inbox/. For each payment, it checks the case file and the open invoices, and either proposes a match with the evidence, or lists it as unallocated for Ben (policy 8.1, 8.2). It never allocates a payment itself.
For each job: the trigger, the inputs (the brief, the KSoR concepts, and the case file it reads first: work/case-file.md), what it may do (from the Authority Envelope), what it writes back to the case file, who checks the result and by when, and how a failure shows (it must never fail silently). Also create work/case-file.md with what we know today: last week's unallocated payments, Riverside's confirmed payment from step 7, and the disputed INV-4199. Never commit or push.

-----

Create a project task that runs every Monday at 7:00, with exactly the instructions below.

Read step-21-recurring-work/work/jobs/monday-report.md first, and do that job exactly as it is written, as of Monday 2 November 2026. Save the result in step-21-recurring-work/work/runs/monday-report/ and write back to the case file as the job sheet says. Then commit your work to a new branch and push that branch. Don't push to main, don't merge, and don't open a pull request.

Use [https://github.com/samra82/learn-ai-at-work/](https://github.com/samra82/learn-ai-at-work/) githum repo and *Cloud run only.*