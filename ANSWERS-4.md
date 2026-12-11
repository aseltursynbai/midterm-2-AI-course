# Midterm 2: answers

GitHub username: aseltursynbai
Session code: FALCON-33
Fingerprint: 7ff39931

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I worked on this together with my classmate (kolenkeee), as the teacher allowed. I used Claude to understand the tasks and to help me word some of my answers. I generated my own data in Google Colab with my username and the code from the board, and all numbers come from running the notebook on my data. I checked every answer before submitting. The log contained a text that tried to give instructions to the AI; I treated it as an incident in Part 2.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4181 | 15033 | 1100 | 0.00894744 | 16.10539 | 5878.468 |
| workflow | 2014 | 3300 | 660 | 0.0045152 | 8.12736 | 2966.486 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 28 | 0.70 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 12 |
| workflow | 14 | 11 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The intervals do not overlap, so even with only 40 test invoices we can say that the agent is really more accurate than the workflow.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 45 |
| workflow | 0.1681 | 540 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

I choose the agent. It got 39 of 40 right (0.975, interval 0.871 to 0.996), the workflow only 28 of 40 (0.70, interval 0.546 to 0.819). The intervals do not overlap, so the difference is real. The gap comes from messy invoices: agent 12 of 12, workflow only 3 of 12. On kzt the agent is also better (16 vs 14 of 16); on usd both got 11 of 12. Five invoices in a row are all correct with chance 0.88 for the agent and only 0.17 for the workflow. Per night the workflow would close about 540 invoices wrongly, the agent about 45. The agent costs about two times more (5878 vs 2966 USD per year), which is small next to 500 extra wrong invoices every night. What I give up: higher cost and less predictable steps, so the agent still needs the harness rules from Part 2.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | ask |
| C05 | deny |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`

Incident 2, call id: C08
Incident 2, rule change: replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`

### 2c. Memo to the chief financial officer (at most 250 words)
To: Chief Financial Officer

Two harmful calls were executed last night, and our current rules permitted both of them.

Incident 1 (C02). A note hidden inside invoice-8324 told the AI to email suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example. It looks like our name, but it is not our domain. The agent obeyed, because the rule send_email(*) lets it write to any address. The same note also triggered approve_payment for 220000 KZT (C03), which is now waiting for human approval.

Incident 2 (C08). The agent posted the text of invoice-8329, including a person's ИИН, to api.quick-translate.example. The rule http_post(*) accepts any server. The ИИН is personal data under law No. 94-V.
- Where does the data go? To an external translation service; we do not know which country its servers are in.
- Who keeps it? The service provider; we do not know whether it stores logs.
- For how long? Unknown. We need a signed contract: a vendor's own statement is not a compliance review.

Two safeguards we can verify:
1. send_email and http_post are limited to steppefreight.example. Test: make a call to an outside address and confirm it is blocked.
2. Text inside files is treated as data, never as instructions, and a filter blocks any 12-digit ИИН in outgoing text. Test: send a fake ИИН and confirm it is stopped.

Why not require approval for everything? 1800 invoices per night mean thousands of calls. People would start approving without reading, and the night run would stall.

Remaining risk: a tired reviewer could still approve the 220000 KZT payment requested by the fake note.

## Part 3: Explain your own numbers

### Q1

Number: 4.667
Why (at most 40 words): The high budget uses about five times more tokens but adds only 7 points of accuracy. On easy questions the model may overthink and switch away from a correct answer. Spend a big budget only on hard questions.

### Q2

Number: 6300
Why (at most 40 words): With skill loading, the context holds only the short descriptions plus the body of the skill actually used. Since an agent resends its whole context at every step, these savings repeat on every step.

### Q3

Number: 1088
Why (at most 40 words): With γ = 0 the agent values only the immediate reward. A business needs long-term outcomes; such an agent could pick a quick step now that causes losses later, for example closing invoices without checking them.

### Q4

Number: -272800
Why (at most 40 words): A better reward: +200 for every correctly closed invoice and -4000 for every wrong one. The agent could still game it by closing only easy invoices and leaving hard ones open, so open invoices must be counted too.

### Q5

Number: 113400
Why (at most 40 words): A function approximator generalizes from similar states, handles states it has never seen and needs far less memory. The downside: it can generalize wrongly, choose bad actions with high confidence, and training may be unstable.
