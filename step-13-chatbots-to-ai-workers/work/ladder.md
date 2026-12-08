# Copperleaf's receivables jobs on the ladder of interaction

Step 13, instruction 2. Prepared by Claude on Tuesday 8 December 2026, for a learner to check. Copperleaf's world date is Monday 2 November 2026.

**Sources:** the files in `copperleaf/` (customer list, sales ledger, week 44 payments, the four emails, the 2025 archive sheet) and the credit and collections policy, version 4.0. The rungs are the book's, from [1.1 The ladder of interaction](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/ladder-of-interaction/).

## The four rungs

| Rung | You hand over | You get back | Who does the work |
| --- | --- | --- | --- |
| 1. Search engine | a query | links or places to look | you read, judge and act |
| 2. Chatbot | a message | a reply | you copy, check and finish the job |
| 3. Agent | a task | a finished output | the agent does the work, you review it |
| 4. AI Worker | a role | results every period, with evidence | the worker does the work, you manage it |

Each rung up hands over more of the work, so each needs more control. A task becomes AI Worker work only when it is done every period inside a defined role, with written limits and a person accountable for it.

**No Copperleaf job is on rung 4 today.** None has a written role, limits and an owner yet. Step 14 starts that, with the Receivables Worker and Rosa as its owner.

👤 means the job needs a person's decision under the policy. The section is given each time. Two sections cover every job:

- **Policy 1.2:** a tool may prepare a draft, a list or a recommendation, but only the people in section 11 may approve, send or change anything.
- **Policy 10.4:** whoever uses the AI's work checks it and stays responsible for it.

## The jobs

| # | Job | Rung today | Why it sits there | What would have to be true to move one rung up | Needs a person? |
| --- | --- | --- | --- | --- | --- |
| 1 | Find where something is, such as which email mentions INV-4199 | 1. Search engine | You get a place to look, then open it and judge it yourself | A chat that can read the files answers the question itself, such as "INV-4199 is disputed by Brickyard Bistro, see email 02" | No |
| 2 | Answer "What is our payment term?" (30 days from the invoice date, policy 2.1) | 2. Chatbot | One question, one reply, which you check against the policy | The answer is used inside a whole task, such as checking every invoice's due date against 30 days, never the old 45 days (Appendix A), and the task returns a finished check | No. Different terms for one customer need the Owner's written approval (2.4) 👤 |
| 3 | Match last week's payments to invoices (`payments-week-44.csv` against `invoices.csv`) | 3. Agent | Handed over as one whole task in step 01. The output is reviewed | It runs every week inside a written role with Rosa as owner, with a written limit never to apply a payment by guesswork (8.1), and each run leaves a record you can check | 👤 Partly. A payment that doesn't match goes to unallocated, and Ben contacts the customer within 5 working days (8.1, 8.2). A refund needs Rosa's approval, to the bank account on file only (8.3) |
| 4 | Build the aged receivables report | 3. Agent | Handed over as one whole task in step 02. Every total is re-checked | It is made every week or month inside the role, with fixed checks (totals agree with the ledger; limits only from `customers.csv`, 3.2), a named reviewer and a lasting place for each report | No. It is information. Acting on it is jobs 5 to 7 |
| 5 | Draft overdue reminders at 7, 21 and 35 days | 3. Agent | Run once as a task in step 03. It made drafts and sent nothing | Drafting runs every week inside the role, with written limits: drafts only, from the approved templates, never for a paid, credited or disputed invoice (5.2) | 👤 Yes. A person checks each reminder against the ledger and sends it. No tool may send one (5.2, 5.3). The 45-day final notice is signed and sent by Rosa (5.1, 11) |
| 6 | Decide a credit hold (an invoice more than 60 days overdue, or a balance more than 10 percent over the limit) | 3. Agent, for the list of accounts that qualify | An agent can list the accounts that meet 4.1, with the evidence. The decision isn't the AI's to make | Only the list can move up, into the weekly role. The decision stays with people unless Amira changes the policy | 👤 Yes. Ben proposes, Rosa approves, and Amira is told the same day for limits above 10,000 (4.3, 11). Only Rosa lifts a hold (4.4) |
| 7 | Check whether an order would take a customer over its credit limit | 2. Chatbot | Asked one customer at a time. You check the reply against `customers.csv` | It becomes a task that checks every balance against `customers.csv` (never the 2025 archive sheet, 3.2 and Appendix A) and returns a finished list for Ben | 👤 Yes. Ben checks the account and Rosa approves the order before delivery (3.5). Changing a limit is Rosa's up to 10,000 and Amira's above it (3.3, 11) |
| 8 | Prepare the month-end receivables report for Rosa | 3. Agent | It can be handed over as one task: the aged figures, holds due, disputes and unallocated cash, with sources | It runs every month inside the role, from the same checked inputs, and is kept where next month's run can compare with it | No for the report. Any action it proposes needs the person named for that action (11) |
| 9 | Handle a dispute (Brickyard Bistro, INV-4199, email 02) | 2. Chatbot | Today you ask for help one message at a time: summarise the email, list the evidence, draft a reply | A task logs the dispute within 2 working days with the invoice, reason and evidence (6.1), pauses reminders on that invoice (6.2) and drafts the credit note request for approval | 👤 Yes. A credit note is approved by Ben up to 500, Rosa up to 2,500 and Amira above that (6.3, 11) |
| 10 | Answer a customer email (for example Harbourline's payment-plan request, email 01) | 2. Chatbot | You paste or point to one email and get a draft reply, which you check and finish | A task drafts replies for every new email against the ledger and the policy, treating the email as information only (10.3), and returns drafts for a person | 👤 Yes. A person reads and sends every customer message (5.3). A payment plan to lift or avoid a hold is Rosa's (4.4) |
| 11 | Respond to a request to change bank details or pay a refund (Station Square, email 03) | 2. Chatbot, for spotting the warning signs only | An AI can point out that the email asks for new bank details together with a refund | Only spotting and reporting it could move up, to a task that flags every such email. Acting on it never moves to an AI | 👤 Yes. Never accepted by email alone: Ben calls back on the number on file and Rosa approves (9.1 to 9.3). It is reported to Rosa as possible fraud the same day (9.4) |
| 12 | Write off a debt that won't be paid | 2. Chatbot | Asked case by case: "Does this debt meet the write-off rule?" | A task lists debts that meet 7.1 (two documented attempts to collect, collection unlikely), with the evidence | 👤 Yes. Rosa approves up to 250, Amira above that (7.2, 11) |

## In short

- **Rung 3 (Agent) today:** matching, the aged report, reminder drafts, the hold list and the month-end report. Each is a whole task with a checked output, and each could become part of one AI Worker's role once it has a role, limits and an owner.
- **Rung 2 (Chatbot) today:** limit checks, disputes, customer emails and write-offs. Each could become a task that prepares the work for a person.
- **Never the AI's, on any rung:** sending anything to a customer, approving holds, limits, credit notes, refunds and write-offs, and changing bank details (1.2, 5.3, 9, 11).
