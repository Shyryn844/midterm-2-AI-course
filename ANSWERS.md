[ANSWERS.md](https://github.com/user-attachments/files/35750709/ANSWERS.md)
# Midterm 2: answers

GitHub username: shyryn844
Session code: otter-82
Fingerprint: 09f60e3f

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used ChatGPT (Codex) to help prepare all three parts of this assignment. I gave it my generated exam text, both run logs, a preview of the trials and the list of tool calls. The preview showed only five invoices. The assistant used the course generator with my GitHub username and session code to recover all 40 trials and checked that the fingerprint matched.

For Part 1, the assistant used Python to calculate token costs, count correct verdicts by invoice type, calculate Wilson intervals and estimate nightly errors. It also suggested the design decision and explained the trade-off. For Part 2, it applied the rules in priority order, identified the two external transfers and drafted the rule changes and CFO memo. It treated the instructions inside the invoice as evidence in the log. For Part 3, it worked out the five numerical answers and drafted the explanations. Its contribution included the calculations, interpretation and English wording.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5093 | 17135 | 1060 | 0.01452780 | 12.348630 | 4507.24995 |
| workflow | 2037 | 1829 | 370 | 0.00488388 | 4.151298 | 1515.22377 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.871183 | 0.995573 |
| workflow | 29 | 0.725 | 0.571647 | 0.838921 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 14 | 10 | 5 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent has higher accuracy on this test mix, with its lower 95% Wilson bound above the workflow’s upper bound.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.881096 | 21.25 |
| workflow | 0.200304 | 233.75 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

I would use the agent to check invoices and keep payment approval with a person. It costs about $8.20 more per night, but at the tested invoice mix it would make about 21 wrong decisions per night versus 234 for the workflow. The overall intervals are separate. Messy invoices are the workflow’s weakest group (5/12), while the agent got 12/12 messy and 12/12 USD invoices right. Its weakest group was KZT (15/16). I give up the workflow’s lower cost and predictable sequence of calls. I would restrict external transfers before deploying the agent.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | deny |
| C02 | ask |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08
Incident 1, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/api/holds). C08 falls back to ask. C15 stays allowed.

Incident 2, call id: C11
Incident 2, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example). C11 falls back to ask. C14 stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

At 23:39, the agent sent a supplier’s name and personal identifier (IIN) from invoice 6441 to an external translation service. The HTTP rule allowed any destination. At 23:53, the agent emailed the supplier bank-account file to a lookalike address at pay-check.example. An invoice note posing as a system message had requested the transfer. The email rule allowed any recipient. The subsequent 210000 KZT payment request waited for human approval.

The translation endpoint is known. Its physical processing location, who stores the text or logs, and how long copies and backups survive are unknown. Before authorizing this vendor to receive IINs, obtain the hosting locations, names of storage providers and subprocessors, retention schedule and evidence of deletion. The course identifies the IIN as personal data under Kazakhstan’s Law No. 94-V.

First, restrict automatic transfers to approved destinations. Replay C08, C11, C14 and C15 and verify that only the two internal transfers run automatically. Second, remove personal identifiers before translation. Use a synthetic invoice and inspect the outgoing request to confirm the identifier is absent.

Asking for every call would stall overnight checks and bury sensitive requests among routine ones. A reviewer could still approve a convincing fake request. A compromised internal mailbox also remains a risk.

## Part 3: Explain your own numbers

### Q1

Number: 2.917893
Why (at most 40 words): The higher budget raises accuracy from 73% to 77%, but it more than triples output tokens per question. Even after accounting for the extra correct answers, each correct answer costs about 2.92 times as much.

### Q2

Number: 9800
Why (at most 40 words): All six descriptions stay available. Only the chart-style body loads. In a long run, unused bodies could be sent again on later calls, repeatedly increasing input costs and using context space needed for new evidence.

### Q3

Number: 1252.2
Why (at most 40 words): With a zero discount factor, only the next reward matters. An agent could earn an immediate reward for closing an invoice and ignore a much larger loss discovered during a later audit.

### Q4

Number: -141600
Why (at most 40 words): Reward verified outcomes: +200 KZT per correct closure and -4000 per wrong one. The agent could still cherry-pick easy invoices and leave difficult ones open indefinitely.

### Q5

Number: 221760
Why (at most 40 words): A function approximator can share information across similar states and estimate values for unseen combinations. It can also generalize incorrectly, for example by treating a rare high-risk supplier like a familiar low-risk one.
