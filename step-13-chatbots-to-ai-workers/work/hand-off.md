# Hand-off: brief 3 run without me watching

Step 13, instruction 5. Written by Claude on Tuesday 8 December 2026, after reviewing the run.

## How I handed it off

- **As a one-time scheduled task**, set at 7:57 PM Karachi time to run at 8:00 PM (15:00 UTC). It started a fresh thread in my Claude project, with none of this conversation.
- **Its instruction was complete on its own.** It said:
  - work on the branch `new-practice` only;
  - use only `step-02-three-deliverables/work/claude/figures.csv`;
  - list every open invoice due from Monday 2 to Friday 6 November 2026, with the total and the addition shown;
  - save the result as `work/hand-off-result.md` with start and finish times and a check;
  - change no other file and send nothing to anyone;
  - commit and push only that one file.
- Nobody watched it run.

## Where it ran and how long it took

- **Where:** in the cloud, in its own fresh Claude Code session with its own copy of my GitHub fork. Not on my computer.
- **How long:** 13 seconds of work, from 15:00:33 to 15:00:46 UTC (8:00 PM Karachi time).
- **What it left:** one commit on `new-practice`, `6753a44` ("step-13: hand-off result (scheduled task)"), changing only `step-13-chatbots-to-ai-workers/work/hand-off-result.md`.

## Reviewing it before I kept it

Before bringing the commit into my copy, I read its list of changed files and the result:

- [x] Only `hand-off-result.md` changed. No other file was touched.
- [x] It sent nothing. No email, message or pull request.
- [x] It used only `figures.csv`, and says where each figure came from.
- [x] It labelled its one assumption: every row in `figures.csv` counts as open, because the file has no status column. It did not check payments received since the file was made.

## Did it match brief 3?

**Yes.** It found the same two invoices and the same total as my brief 3:

| | Brief 3 (with me) | Hand-off (without me) |
| --- | --- | --- |
| INV-4247, Bluebell Tea House, due 4 November | 100.99 | 100.99 |
| INV-4251, Corner Cup Coffee Co., due 6 November | 818.52 | 818.52 |
| **Total** | **919.51** | **919.51** |

**Both match each other, and both differ from the step's expected 869.02.** Both used `figures.csv` as it is, and that file was made before Bluebell's 50.49 part payment (PAY-9035), which leaves 50.50 on INV-4247: 50.50 + 818.52 = 869.02. Running the task without me repeated exactly what I asked for, including what I didn't ask for. A better instruction would say what to do about last week's payments.
