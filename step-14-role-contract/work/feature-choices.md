# Feature choices for the Copperleaf Receivables Worker

Step 14, instruction 5. Prepared by Claude on Tuesday 8 December 2026, for the learner to check against [2.4 Choosing a surface and a model](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/surface-and-model/).

**The project is shared by every job.** All eight jobs reuse the same instructions and files (the policy, `customers.csv`, `invoices.csv`), so they run in one project (2.4: "work that reuses the same instructions and files"). The project holds copies and standing instructions; it is listed under Runtime needs, not Knowledge, because it can be rebuilt if the vendor changes.

**The surface is scheduled tasks, not an always-on agent.** The worker is Standing, and 2.4 gives two ways to keep a standing role going: an always-on agent, or scheduled tasks that each start fresh and rebuild from durable records. The worker has no memory between runs and keeps everything in files, so scheduled tasks fit.

✅ = needed · ➖ = not needed

| # | Job | Project | Skill | Research | Code execution | Connector | Scheduled task |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Match payments | ✅ same files each week | ✅ matching rules must run the same way every time (step 7 skill) | ➖ all inputs are Copperleaf's own files | ✅ exact amounts must equal; the model's own arithmetic can slip | ➖ the payments file is placed in the folder; a bank connector would give reach it doesn't need | ✅ Monday 7 am |
| 2 | Aged-debt sheet | ✅ | ✅ age bands and the disputed total, the same way each week (step 7 skill) | ➖ | ✅ totals and bands are reported figures | ➖ | ✅ Monday 7 am |
| 3 | Due-this-week list | ✅ | ➖ one filter on dates; project instructions are enough | ➖ | ✅ the total is a reported figure | ➖ | ✅ Monday 7 am (proved in step 13's hand-off) |
| 4 | Statements and reminder drafts | ✅ | ✅ the reminder-drafting skill (step 6) fixes the stage, the template and "never send" | ➖ | ✅ balances on each statement | ➖ and no email connector: sending is "never" (5.3) | ✅ Monday 7 am |
| 5 | Limit and hold proposals | ✅ | ➖ two rules (over limit, over 60 days) fit in project instructions | ➖ | ✅ balance against limit, days overdue | ➖ `customers.csv` is the only valid source (3.2) | ✅ Monday 7 am |
| 6 | Email reading | ✅ | ➖ for now; a skill if dispute logging grows | ➖ the emails are the source; outside sources add nothing | ➖ reading and summarising, no sums | ➖ for Draft 1: emails arrive as files. A **read-only** inbox connector is the later choice (2.4: a connector for information that keeps changing), see open question 5 | ✅ on arrival (an email trigger), or a daily check until that exists |
| 7 | Month-end report | ✅ | ✅ the month-end skill and script (step 7) | ➖ | ✅ the step 7 script does the arithmetic | ➖ | ✅ first working morning of the month |
| 8 | Note for Rosa and one-off briefs | ✅ | ➖ each brief differs | ➖ by default; ✅ only if a one-off brief needs outside facts, such as a lender's terms, checked and cited | ✅ only where a brief reports figures | ➖ | ➖ started by a brief from Rosa or Ben |

## What the worker does not use, and why

- **Memory:** ➖ for every job. Settled points are kept in files Rosa can inspect (`corrections.csv`, last week's `runs/`), not in the app's memory (contract, "What it works with").
- **Research:** ➖ for the weekly jobs. Every fact comes from Copperleaf's own files and policy; research is for many outside sources (2.4).
- **A connector that sends:** never. No job needs to reach a customer or the bank; sending is "never" in the authority table.

## Model and effort

Following 2.4's three rules: start with the recommended default model at default effort, fix the brief, data or tools before raising effort or changing model, and decide with Copperleaf's own test cases, not a leaderboard. Those test cases don't exist yet (open question 3, step 18), so the choice in Runtime needs is a starting point, not a tested result.
