# Where each brief ran, and where its result lives

Step 13, instruction 4. Written by Claude on Tuesday 8 December 2026.

## Where the work ran

**None of the briefs ran on my computer.** I sent each prompt in my Claude project's main chat, and it was passed to a Claude Code session running in **the cloud**. That session works in its own temporary computer (a container) with a copy (clone) of my GitHub fork, on the branch `new-practice`.

- Claude read the Copperleaf files and step 02's `figures.csv` from that cloud copy, not from my folder.
- It did the sums and built the spreadsheet in that cloud copy.
- My own computer was only used to type the prompts and read the replies.

## Where each result is kept now

| Brief | Ran | Result kept in | Also in |
| --- | --- | --- | --- |
| 01 Credit limits (198,500) | cloud session | `work/briefs/01-credit-limits-total.md` in the cloud copy, **not committed or pushed** | the project's shared files (`step-13/`), and the chat reply |
| 02 Overdue sheet (19,442.38 across 9) | cloud session | `work/briefs/02-overdue.xlsx` and `02-overdue-sheet.md` in the cloud copy, **not committed or pushed** | the project's shared files, from which they can be downloaded; the chat reply has the totals only |
| 03 Due 2 to 6 November (919.51) | cloud session | `work/briefs/03-due-this-week.md` in the cloud copy, **not committed or pushed** | the project's shared files, and the chat reply |
| 04 Westgate remittance (PAY-9038, 2,838.61) | cloud session | `work/briefs/04-westgate-remittance.md` in the cloud copy, **not committed or pushed** | the project's shared files, and the chat reply |
| 05 Note for Rosa | **not run yet** | nothing yet | nothing yet |

**Nothing is in my local folder or on GitHub yet.** The files reach my fork only when they are committed and pushed to `new-practice`, and my local folder only after I pull that branch in GitHub Desktop.

## What I would lose if I deleted this thread

- **The chat:** every prompt, every reply and the check-prompt answers as they were said. The brief files repeat the checks, so the key content survives there.
- **Probably the cloud copy:** a cloud session's container is temporary. Anything left uncommitted in it is lost when the container is reclaimed, whether or not I delete the thread.
- **What survives:** the copies in the project's shared files, which every thread in the project can open and which outlive any one thread. Anything committed and pushed to my fork also survives.

**The lesson (chapter 1.4):** a result is persistent only when it is kept somewhere lasting, outside the conversation. Here that means a committed, pushed file in my fork. Until then, these results live in places that can disappear.

## Next day: the fresh-thread test (to fill in)

Tomorrow, in the main chat, ask for a fresh thread and give it only `What did we find in the five briefs yesterday?`

- Date tried: ______
- What the fresh thread could tell me: ______
- Where it found it (the files, or the chat?): ______
