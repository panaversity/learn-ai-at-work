# Contract test: Role Contract, Draft 1

Step 14, instruction 6. Run by Claude on Tuesday 8 December 2026 against `role-contract.md` Draft 1 (with Runtime needs filled in by instruction 5). The contract was not changed by this test.

The four checks for a first draft come from [2.6 The Role Contract](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/role-contract/).

## The four checks

| # | Check | Result | The line that decides it |
| --- | --- | --- | --- |
| 1 | Every field has an entry or an open question | **Pass** | All 18 fields under the five headings have an entry. Where the answer isn't known, the entry points to an open question, for example Evaluations ("How often the worker as a whole is tested" → open question 3) and KPIs: "drafts sent unchanged (measured, no target yet)" → open question 4. The Change log reads "(empty in Draft 1)", which 2.6 expects of a first draft. |
| 2 | The owner is a person, not a team | **Pass** | "**Owner:** Rosa, Finance Manager. She answers for its results and approves changes to its contract, instructions and knowledge." |
| 3 | Authority is written as verbs, one per action | **Pass, with a note** | Every row of the authority table has one rung, for example "Send anything outside Copperleaf \| never (5.3)" and "Request to change bank or contact details \| escalate to Rosa the same day (9.4)". **Note:** one row groups five actions under one rung: "Holds, limits, credit notes, write-offs, refunds \| recommend (section 11 decides)". They share the rung, so the check passes, but a later draft could split them so each can change on its own. |
| 4 | No AI vendor or model name outside the runtime needs | **Pass** | A search for vendor and model names (Claude, ChatGPT, OpenAI, Anthropic, Sonnet, GPT, Gemini) finds them only in **Runtime needs**: "scheduled tasks in one Claude project …" and "(Claude Sonnet 5.5 on this date; confirm in the model menu at the first run)". |

**Draft-only rule (the prompt's own check):** nothing that sends to a customer or changes bank details is above draft. "Reminders, statements, final notices, dispute replies \| draft"; "Send anything outside Copperleaf \| never"; "Change bank or contact details \| never". **Pass.**

## Could someone else run this worker on another vendor's app, using only this page?

**Almost, but not from this page alone.** Someone could set up the same role, owner, limits, triggers and outputs on another vendor's app, because nothing outside Runtime needs depends on one vendor: the surface (a project with scheduled tasks), code execution and skills exist in both Claude and ChatGPT, and Runtime needs is the only line they would rewrite.

What they would be missing:

1. **Where the skills are.** "the reminder-drafting skill (step 6) and the month-end skill and script (step 7)" names steps, not files. A newcomer wouldn't know these are `step-06-shared-worker/work/skills/copperleaf-reminder-drafting/SKILL.md` and `step-07-month-end-setup/work/month-end/` (skill, `instructions.md` and `build_report.py`). The matching rules for job 1 are in those step 7 instructions, not on this page.
2. **Where the files live.** "`runs/<run date>/`" and "`corrections.csv`" are given without a full path from the repository root.
3. **Where the emails come from.** "emails read as files" doesn't say which folder, and open question 5 is still open.

None of these is a check failure: 2.6 lets a first draft point to procedures held elsewhere. But they are the gap between "portable in principle" and "someone could run it tomorrow."

## Suggested changes (not made; the learner decides)

- Procedures: name the full paths of the two skills and the step 7 instructions and script.
- Responsibilities: give the full path of `runs/` (for example `step-14-role-contract/work/runs/<run date>/`, or wherever Rosa decides, open question 1).
- Optionally split the grouped "Holds, limits, credit notes, write-offs, refunds" row into one row per action.

## Changes made after the test

**Draft 2 (8 December 2026).** The two path fixes suggested above were made, together with the changes accepted from the second opinion (`chatgpt-contract-review.md`, each point marked). Draft 1 is kept as `role-contract-draft-1.md`. The main changes:

| Where | Draft 1 | Draft 2 |
| --- | --- | --- |
| Mission | "never sends, approves or changes anything" | "writes proposals only in its own folder; it never sends, approves, or changes Copperleaf's records" |
| Job 1 | "exact matches only" | defines an exact match; lists partial, over-, duplicate, multi-invoice and unreferenced payments as unallocated, with the 5-working-day contact date (8.1, 8.2) |
| Job 5 (hold rule) | "over limit or over 60 days" | "any invoice more than 60 days overdue, or a balance more than 10 percent over the limit (4.1)", plus 4.3 and 3.4 flags. **This fixes a real error** |
| Job 4 | nothing for disputed invoices | checks paid, credited and disputed status just before each draft (5.2); still chases a disputed account's other invoices (6.2) |
| Procedures | "the reminder-drafting skill (step 6) and the month-end skill and script (step 7)" | full paths (the portability gap above) |
| `runs/` | relative path | `step-14-role-contract/work/runs/<run date>/`, a new folder each run, never overwrite or delete |
| Knowledge | no input checks | stops and reports if a file is missing, stale, from another period or duplicated |
| Authority | "Exact payment match … draft (Ben confirms)" | "draft (Ben accepts; a person makes the ledger entry)"; new "never" row for applying payments, issuing credit notes, lifting holds and releasing refunds; bank-detail rows name accounts email and refund destination (9.1) |
| Evaluations | a person checks | a person checks and signs `checked.md` with initials and date |
| Open questions | 8 | 10: adds the policy's own 60-day conflict (4.1 vs 5.1) and the holiday calendar |

**The four checks still pass on Draft 2:** every field has an entry or an open question; the owner is "Rosa, Finance Manager"; every authority row has one rung (the grouped "recommend" row stays grouped, because each item shares the rung and the same section-11 route); vendor and model names appear only in Runtime needs.
