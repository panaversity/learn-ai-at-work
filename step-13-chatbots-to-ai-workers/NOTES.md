# Step 13: Notes

**How this run was done.** This is a redo of step 13, done on Tuesday 8 December 2026, on the branch `new-practice`.

- I sent each prompt in my Claude project's main chat. It ran in a Claude Code cloud session on a copy of my fork, not on my computer.
- Every brief was followed by the step's check prompt.
- The hand-off ran on its own as a one-time scheduled task.
- Copies of every file are also in the project's shared files (`step-13/`).
- The earlier run's files were replaced. They are still in Git history.

## What I made

- **`work/ladder.md`:** 12 receivables jobs on chapter 1.1's four rungs, each saying what would have to be true to move it up a rung. Every job that needs a person under the policy is marked 👤 with its section.
  - **No job is on the AI Worker rung yet**, because none has a written role, limits and an owner.
  - **Agent rung today:** matching, the aged report, reminder drafts, the hold list and the month-end report.
  - **Never the AI's:** sending, approving holds, limits, credit notes, refunds and write-offs, and changing bank details (policy 1.2, 5.3, 9 and 11).
- **`work/briefs/`:** the briefs, each with its result and the check:

  | Brief | Result | Step's expected answer |
  | --- | --- | --- |
  | 01 Credit limits | **198,500** | 198,500 ✅ |
  | 02 Overdue sheet (`02-overdue.xlsx`) | **19,442.38** across 9 customers, as `figures.csv` stands; **17,765.64** across 8 if Westgate's and Station Square's payments are applied | 17,765.64 across 8 ✅ (explained in the sheet's note) |
  | 03 Due 2 to 6 November | **919.51** | 869.02 ❌ (see below) |
  | 04 Westgate remittance | PAY-9038 pays INV-4197 + INV-4256 = **2,838.61** | 2,838.61 ✅ |
  | 05 Note for Rosa | **Not run yet** | n/a |

- **`work/where-it-lives.md`:** where each brief ran (in the cloud, not on my computer) and where its result is kept: uncommitted files in the cloud copy, plus the project's shared files. It also says what deleting the thread would lose.
- **`work/hand-off.md` and `work/hand-off-result.md`:** brief 3 handed off as a scheduled task (details below).
- **`work/announcement-for-amira.md`:** Anthropic's "Agents for financial services" (5 May 2026), read with chapter 1.6's four questions.

## Why brief 3 doesn't match 869.02

Step 02's `figures.csv` was made before last week's payments were applied. Bluebell paid 50.49 of INV-4247 (PAY-9035), which leaves 50.50 open, so 50.50 + 818.52 = **869.02**. My brief 3 and the hand-off both used `figures.csv` as it is, so both gave 919.51.

Brief 2 had the same gap. I changed that prompt to list any payment that would change a row. The sheet's note shows how applying PAY-9038 and PAY-9036 gives 17,765.64.

## What the checks caught

- **Brief 2:** matching Riverside Deli's PAY-9037 ("OCT STATEMENT") to INV-4220 would be a guess, even though the amounts are equal. It was listed as a possibility, not applied (policy 8.1).
- **Brief 3:** my prompt said "figures.csv" without a folder. The check made Claude say which file it picked. Only one file has that name.
- **Brief 4:** with only the two named files, it confirms what Westgate *says* it paid. Confirming that both invoices are open needs `invoices.csv`.
- **Hand-off:** it labelled its one assumption: every row in `figures.csv` is open, and it did not check later payments.

## The hand-off (instruction 5)

- **How:** a one-time scheduled task, set at 7:57 PM Karachi time to run at 8:00 PM. Its instruction was complete on its own:
  - use only `figures.csv`;
  - save `work/hand-off-result.md`;
  - change nothing else and send nothing;
  - push only that file to `new-practice`.
- **Where and how long:** in its own fresh cloud session, from 15:00:33 to 15:00:46 UTC (13 seconds). Nobody watched it.
- **Review:** it made commit `6753a44`, changing only `hand-off-result.md`. I checked the commit before bringing it in.
- **Result:** the same two invoices and **919.51**, matching my brief 3.

## My answer to Amira

- **An AI can take these today, as tasks a person reviews:** matching payments, the aged report, reminder drafts, the list of accounts due a hold, and the month-end report. These briefs and steps 01 to 03 did each one, and they held up when checked.
- **None of them is yet a worker that runs every week with an owner.** That needs a role, limits and a lasting record, which step 14 starts.
- **An AI can't take decisions, or anything that leaves the company,** however good it gets:
  - sending reminders or replies;
  - approving holds, limits, credit notes, refunds and write-offs;
  - anything to do with bank details.

  The policy keeps these with Ben, Rosa and Amira. The announcement she keeps reading about has templates for the month-end close, but none for receivables, and none changes who signs.

## One prompt I changed, and why

**Brief 2.** I added: "Use figures.csv exactly as it is, apply no payments yourself, and list any payment from last week that would change a row, in a note beside the sheet."

The step's prompt doesn't say what to do with last week's payments, and the last run left that silent. With the change, the sheet says which payments would change it, and a person decides (policy 8.1). I didn't make the same change to brief 3, and its total shows why I should have.

## ChatGPT run

Not done. It's optional.

## Still to do

- [ ] **Brief 5**, the note for Rosa: send it, run the check, then update `where-it-lives.md`
- [ ] **My own check boxes** at the end of each brief file: re-add one total and open one source row

## To fill in yourself

- **Time:** ______ hours
- **Next day:** the fresh-thread test, recorded at the bottom of `work/where-it-lives.md`
- **Check yourself:** my score in each exam domain from the book's [Check yourself](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/check-yourself/) round, done on my own without AI:
  - ______ : ___ %
  - ______ : ___ %
  - Sections I will re-read for any domain under 70 percent: ______
- **Reflection:**
  - What I learned: ______
  - What was hard, and how I got past it: ______
  - What I will learn next on my own: ______
