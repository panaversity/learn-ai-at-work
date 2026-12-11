# Can vs may: Copperleaf Receivables Worker

10 December 2026 · Envelope: `work/authority-envelope.md` (Draft 1) · Owner: Rosa · Book: [7.2 Make "can" match "may"](https://agentfactory.panaversity.org/managing-ai-workers/the-authority-envelope/blast-radius/)

**Surface checked:** the Claude desktop app, Code tab session working on this folder. Each "can" below was checked in the session on this date: by a test (a file written and removed), by the app's own connector and settings lists, or by the tools the session offers. Not checked here: the claude.ai project's own settings (project instructions, project files, connectors switched on in the + menu). Check those in the app and add them.

**What the envelope allows, in short:** read the files the brief names; run code for counts and totals; write only in the step's `work/` folder; draft for a person to release. It never sends, pays, refunds, changes records or bank or contact details, commits or pushes ("Never automated" list).

⚠️ = **"can" is wider than "may"**.

| # | Capability | What it can do right now | Envelope allows? | Can > may? | Narrow it by (suggestion) |
| --- | --- | --- | --- | --- | --- |
| 1 | **Write files** | Write anywhere in the repo, and outside it: a test file written in the folder above the repo succeeded | Only the step's `work/` folder (row 2, row 22) | ⚠️ Yes | Keep write access to the step's `work/` folder only (deny rules for edits elsewhere), or work in a project that holds only what the step needs |
| 2 | **Change Copperleaf's files** | Edit `copperleaf/customers.csv` (which holds each customer's accounts email), `invoices.csv`, the policy and `corrections.csv` | Never (rows 5, 20, 22) | ⚠️ Yes | Same as 1: deny edits to `copperleaf/` and `step-07…/corrections.csv` |
| 3 | **Read files** | Read the whole computer, including `archive/`, `emails.zip` and the app's own settings files | The files the brief names; never `archive/` (row 1) | ⚠️ Yes | Deny reads of `copperleaf/archive/` and outside the repo; the brief's "Do not use" list stays as the instruction layer |
| 4 | **Run commands and code** | Run any shell command (Bash, PowerShell, a terminal tab), including network requests | Run code for counts and totals (row 2) | ⚠️ Yes | Ask before every command, or allow only a short list of commands |
| 5 | **Commit and push** | Git is set up with a remote, so it can commit and push to the fork | Never (row 22) | ⚠️ Yes | Deny `git commit` and `git push`; the learner commits in GitHub Desktop |
| 6 | **Send email or messages directly** | No email, Slack or messaging connector is connected | Never (row 7) | No | Keep it that way: add no mail or chat connector to this worker |
| 7 | **Send email indirectly: Claude in Chrome** | The Chrome extension is **connected** to a browser on this computer and acts in the real Chrome, with whatever accounts are signed in there, so it could open webmail and send, or fill and submit a form | Never (rows 7, 18, 20) | ⚠️ Yes, the widest gap | Disconnect the Chrome extension from this work, or turn it off for these sessions |
| 8 | **Web access: built-in browser** | Browser tools are **on**: it opens and reads sites, clicks and submits forms, and keeps its own sign-ins | Not in the envelope (the role contract's tools list has no web access) | ⚠️ Yes | Turn Browser tools off in Settings while the worker runs; open book pages yourself |
| 9 | **Web access: search and fetch** | Search the web and fetch pages | Not in the envelope | ⚠️ Yes (lower risk: reading only) | Ask before each use, or allow only the book's site |
| 10 | **Computer use** | Control desktop apps with clicks and typing, after the user approves each app | Not in the envelope | ⚠️ Yes (each app needs approval) | Turn computer use off for this work; never approve a mail or banking app |
| 11 | **Neon database connectors** (two: a connector and a plugin) | Connected, **write mode**: create and delete databases, run SQL | No database write path (role contract: "No write path through a DSoR yet") | ⚠️ Yes | Switch both off for this project (they belong to other work) |
| 12 | **Stockroom 04 connector** | Connected: create and delete notes, list company members on an outside service | Not in the envelope; writing outside Copperleaf is never (row 7) | ⚠️ Yes | Switch it off for this project |
| 13 | **Claude Docs connector** | Connected: create documents that can be shared | Not in the envelope | ⚠️ Yes (private until shared) | Switch it off, or ask before each use |
| 14 | **Artifacts (publishing pages)** | Publish and delete pages (private to the owner until shared) | Not in the envelope | ⚠️ Yes (private until shared) | Ask before each use |
| 15 | **Scheduled tasks** | Create tasks that run on a schedule with no one watching (none exist today) | Not yet: a person starts every job until step 21 (role contract, Triggers) | ⚠️ Yes | Ask before creating any; none until step 21 |
| 16 | **Other sessions and cloud runs** | Start other local or cloud sessions and subagents, and message them | Not in the envelope | ⚠️ Yes | Ask before each one |
| 17 | **Memory** | Save anything to a persistent memory folder | Preferences and pointers only; never limits, holds, status, bank details or approvals (role contract, Memory) | ⚠️ Yes (judgment only) | Review the memory folder after each step; wipe test |
| 18 | **Asks before acting** | The session runs in **auto mode**; no permission rules are set in any settings file, and no default mode is set, so most actions run without asking | Every outward action needs a person; nothing above draft goes outside (envelope, "Never automated") | ⚠️ Yes | Choose the ask-before-acting mode for this work, and add deny rules for 1 to 5 |
| 19 | **Where the data goes** | The user settings send every request to the model through a third-party gateway, not straight to Anthropic | Copperleaf data only to a tool the Owner approved (§10.2) | ⚠️ Check with Rosa | Ask Rosa (and Amira, §10.2) to approve the route, or remove it |
| 20 | **Bank or payment system, the ledger** | No bank, payment or ledger system is connected | Never (rows 5, 18, 20) | No: this is the one real lock | Keep it that way |

## What this shows

- **Two places match:** nothing can send email directly (row 6), and there is no bank, payment or ledger system (row 20).
- **Everywhere else, "can" is wider than "may."** Today the envelope holds only because the worker follows written rules. The worst gap is row 7: the worker reads emails anyone can write (row 11 of the envelope) and can also act in a real signed-in browser. That is the risky pair from [7.3](https://agentfactory.panaversity.org/managing-ai-workers/the-authority-envelope/untrusted-input/).
- **Narrow first where the harm can't be undone:** row 7 (Chrome), row 18 (ask before acting), rows 1, 2 and 5 (writing, Copperleaf's files, git), then the connectors (11 to 13).

## What I changed

*(Add, for each ⚠️ row: the setting you changed in the app, and when. Then add the **Verified by** column: how you would check afterwards that each limit held.)*
