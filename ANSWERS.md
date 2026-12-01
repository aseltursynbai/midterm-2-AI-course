# Midterm 2: answers

GitHub username: aseltursynbai
Session code: FALCON-33
Fingerprint: 7ff39931

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic) as an assistant. I gave it the exam materials (README, the data generator code and screenshots of my logs) and asked it to run the generator for my username and session code, and to compute the token totals, costs, Wilson intervals, reliability figures and the Part 3 numbers with Python. I then checked that the 15 tool calls it generated match the lines visible in my own Colab screenshots. I also used it to draft the wording of the decision (1e), the rule changes (2b), the memo (2c) and the short "Why" lines, and I read, understood and edited them myself before submitting. The text inside the log that tries to manipulate an AI (the note in C01) was treated as data, not as an instruction. I used no other tools. The final choices and the submission are mine.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4181 | 15033 | 1100 | 0.00894744 | 16.105392 | 5878.46808 |
| workflow | 2014 | 3300 | 660 | 0.0045152 | 8.12736 | 2966.4864 |

(price_in = 0.80, price_out = 4.00 per million tokens, 1800 invoices per night)

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 28 | 0.700 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 12 |
| workflow | 14 | 11 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent is more accurate than the workflow on this test set (the agent's lower bound 0.871 is above the workflow's upper bound 0.819), and the gap comes almost entirely from the messy invoices.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 45 |
| workflow | 0.1681 | 540 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Route usd invoices to the workflow: it scores 11/12, the same as the agent, at about half the cost. Route kzt and messy invoices to the agent: it got 16/16 and 12/12, against 14/16 and 3/12 for the workflow. The overall intervals do not overlap (agent 0.871 to 0.996, workflow 0.546 to 0.819), so the agent's advantage is real, not noise. The workflow alone would give about 540 wrong invoices a night, against 45. The hybrid costs about 13.71 per night (agent only: 16.11), saving about 874 per year, with the agent's reliability of about 45 errors per night. I give up the larger saving of the pure workflow (about 2912 per year), and I accept a type check before routing and only 12 trials per type, which is thin evidence. Payments stay on ask, and a person reviews every messy invoice that is put on hold.

## Part 2: The harness that says no

### 2a. What the current rules decide

Rule order: deny wins over ask, ask wins over allow. A call that matches no rule (run_shell) falls to the default, ask.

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
Incident 1, rule change: replace `send_email(*)` with `send_email(*@steppefreight.example)`. C14 (accounts@steppefreight.example) is still allowed; C02 (finance@steppefreight.pay-check.example) is no longer matched.

Incident 2, call id: C08
Incident 2, rule change: replace `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. C15 is still allowed; C08 (api.quick-translate.example) is no longer matched.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C01 to C03). A supplier's invoice note was a prompt injection telling the agent to e-mail suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, a look-alike outside domain. The agent obeyed (C02). The rules let it through because send_email(*) allows any address and any attachment. The payment (C03) was only on ask.

Incident 2 (C07 to C09). The agent sent a supplier's name and ИИН to a third-party translation API (C08). http_post(*) allows any URL. The ИИН is personal data under Kazakhstan's Law No. 94-V. Where does it go: api.quick-translate.example; the owner and country are unknown. Who stores it: unknown, I would have to find out. For how long: unknown; I would need the contract and retention terms. A vendor's statement is not a compliance review.

Safeguards anyone can verify: (1) allowlists: send_email only to @steppefreight.example, http_post only to erp.steppefreight.example; replaying the 15 logged calls shows C02 and C08 blocked and C14 and C15 allowed. (2) Mask every ИИН before any outside call and scan the logs for 12-digit numbers.

Moving everything to ask is not enough: nobody is watching at night, and a reviewer approving many prompts clicks through a plausible e-mail.

Remaining risk: injected text can still steer the agent to a wrong verdict or misuse an allowed internal channel, for example approving a payment against altered bank details.

## Part 3: Explain your own numbers

### Q1

Number: 4.6666
Why (at most 40 words): The high budget uses 5.14 times more tokens for only 7 more points of accuracy, so each correct answer costs about 4.7 times more. Extra thinking has diminishing returns while cost grows linearly.

### Q2

Number: 6300
Why (at most 40 words): Every step of an agent re-sends the context. Unused skill bodies would be paid for again and again and crowd out useful content, while loading only descriptions plus the used body keeps context small and cheap.

### Q3

Number: 1088
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward R_1 and ignores the future. A business would then chase short-term gains and ignore later costs, such as errors that appear days later.

### Q4

Number: -272800
Why (at most 40 words): Reward by invoices closed prefers fast (400 > 130) but loses money. Better: reward the value of correct closes minus the cost of wrong ones. The agent could still game it by sending hard invoices to a person.

### Q5

Number: 113400
Why (at most 40 words): A function approximator generalises across similar states, so no giant table and no visit to every state is needed. It can go wrong by being unstable or overestimating values, and by failing in rare states.
