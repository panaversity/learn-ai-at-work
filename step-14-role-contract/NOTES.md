# Step 14: Notes

**How this step was done.** Tuesday 8 December 2026, on the branch `new-practice`. I sent each prompt in my Claude project's main chat, and it ran in a Claude Code cloud session on a copy of my fork, not on my computer. Copies of every file are also in the project's shared files (`step-14/`).

> ✍️ Lines marked **[to fill in]** are mine to write. Everything else was drafted by Claude from this session, for me to check.

## What I made

- **`work/role-contract.md`, Draft 2:** the Role Contract for the Copperleaf Receivables Worker, with the book's six headings (2.6). Owner: Rosa, Finance Manager. Kind: Standing. Draft 1 is kept as `work/role-contract-draft-1.md`.
- **`work/feature-choices.md`:** for each of the eight jobs, which features it needs. In short: one project for all jobs, scheduled tasks rather than an always-on agent, code execution for every figure, skills where the steps repeat exactly, and no memory, research or sending connector.
- **`work/contract-test.md`:** the four checks from 2.6. Draft 1 passed all four; Draft 2 still passes. Portability: "almost". Draft 1 named the skills by step, not by file path, and Draft 2 fixed that. The changes from Draft 1 to Draft 2 are listed there.
- **`work/chatgpt-contract-review.md`:** the second opinion from ChatGPT, each of its 64 points marked: **51 accepted, 13 rejected**.

## The quiz (instruction 2)

**3 of 5.** I got the agent, the AI Worker and the model right. I called the overnight macro an assistant (it's an **automation**: fixed steps written in advance) and Rosa's chat a model (it's an **assistant**: a model behind a chat, where the person decides each step). Both misses come down to 2.2's first test: *who decides the steps?*

## One prompt I changed, and why

**Instruction 3.** I added "(the work folders in my repo)" after "steps 1 to 13", so Claude would gather the jobs from my own work rather than from the step READMEs. On this branch only steps 1 to 7 and 13 have `work` folders, so that's where the list came from.

## What the second opinion found

- **A real error in my Draft 1:** I wrote the hold rule as "over limit or over 60 days", but policy 4.1 says the balance must be **more than 10 percent over** the limit. Fixed in Draft 2.
- **A conflict inside the policy itself:** 4.1 says a hold at "more than 60 days" overdue, but 5.1's table says "60". The worker shouldn't decide which wins, so it's now open question 9.
- **Other accepted changes:**
  - an exact-match rule for payments;
  - "Ben accepts the match; a person makes the ledger entry";
  - a paid, credited or disputed check just before each draft;
  - input checks that stop a job instead of guessing;
  - new run folders only;
  - all three kinds of detail change named (bank, accounts email, refund destination);
  - a signed `checked.md` for each run.
- **What I rejected, and why:**
  - moving the runtime to ChatGPT, because the worker runs in Claude and Runtime needs is the one line meant to change;
  - order and new-customer rules, because this worker never sees orders;
  - procedure details that the step 7 files already hold;
  - the 15 acceptance tests, which I'm keeping for step 18.

## Open questions for Rosa

1. Is `runs/` the right home for results, or Copperleaf's shared drive? Who controls the worker's account?
2. May Ben accept payment matches alone, or does Rosa check a sample?
3. How often is the whole worker tested, on what cases, and what score is enough?
4. What monthly share of drafts sent unchanged would she call good?
5. Who forwards emails to the worker, and how fast must inbox notes be ready?
6. Has Amira approved this tool for customer contact names (policy 10.2)?
7. Who covers for Rosa and Ben when they're away, and how fast must they answer an escalation?
8. Who may change the worker's skills and knowledge, and how is a change recorded?
9. Policy 4.1 says "more than 60 days", 5.1 says "60". Which wins?
10. Which holiday calendar decides a "working morning"?

## How the apps compared

- **ChatGPT's review** was long and thorough. It read the contract line by line against the policy and found the 10 percent error and the 4.1 vs 5.1 conflict, which Claude and I had both missed. It also spent a lot of space on moving the worker to ChatGPT, and on my own plan, which the contract doesn't need.
- **Something useful for a future move:** ChatGPT says that a scheduled task made inside a ChatGPT project can't see that project's files. If Copperleaf ever moved the worker, Runtime needs would have to say where the task reads its files from.
- **My own view:** [to fill in]

## Checked

- **Every rung and every "person only" job, checked by me against policy section 11:** [to fill in: say you did it, and anything you changed]

## Hours

- **How many hours the step took me:** [to fill in]

## Check yourself

- **My scores** from the book's [Check yourself](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/check-yourself/), done on my own without AI: [to fill in: a score for each exam domain]
- **Sections I'll re-read** for any domain under 70 percent: [to fill in]

## Reflection

- **What I learned:** [to fill in]
- **What was hard, and how I got past it:** [to fill in]
- **What I will learn next on my own:** [to fill in]
