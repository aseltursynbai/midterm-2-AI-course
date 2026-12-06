# Midterm 2: Answers

GitHub username: lunarakim  
Session code: COMET-33  
Fingerprint: 25e912b7

---

## AI-use declaration

I used Claude (Anthropic, in the Claude app) during this exam.

What I did myself

- I generated my own data in the course Colab notebook and checked that the fingerprint is correct.
- I read all the rules and calls myself and verified every decision in Part 2a.
- I checked and edited every number and every sentence before committing. The final decisions and wording are my responsibility.

How Claude helped

- It helped me understand the assignment and provided step-by-step guidance.
- It helped me interpret my results and draft my conclusions.
- It answered my questions about specific results and files.
- It reviewed and evaluated my conclusions, suggested adjustments, and helped polish the wording of this document.

---

# Part 1. Agent or Workflow?

The comparison uses the following prices:

| Token category | Price |
|:--|--:|
| Input | $1.20 / 1M tokens |
| Cached input | $0.12 / 1M tokens |
| Output | $6.00 / 1M tokens |

Daily volume: 1,600 invoices  
Annual operation: 365 nights

### 1a–1b. Cost analysis

#### Agent

| Quantity | Tokens |
|:--|--:|
| Input tokens sent (all steps) | 24,853 |
| Cached input tokens | 19,909 |
| Uncached input tokens | 4,944 |
| Output tokens | 1,070 |

Cost calculation

[
\frac{(4,944 \times 1.20)+(19,909 \times 0.12)+(1,070 \times 6.00)}{1,000,000}
]

[
=\frac{5,932.80+2,389.08+6,420.00}{1,000,000}
]

[
\boxed{$0.01474188 \text{ per invoice}}
]

#### Workflow

| Quantity | Tokens |
|:--|--:|
| Input tokens sent | 6,685 |
| Cached input tokens | 4,229 |
| Uncached input tokens | 2,456 |
| Output tokens | 670 |

Cost calculation

[
\frac{(2,456 \times 1.20)+(4,229 \times 0.12)+(670 \times 6.00)}{1,000,000}
]

[
=\frac{2,947.20+507.48+4,020.00}{1,000,000}
]

[
\boxed{$0.00747468 \text{ per invoice}}
]

#### Overall cost comparison

| Design | Per invoice | Per night | Per year |
|:--|--:|--:|--:|
| Agent | $0.01474188 | $23.587008 | $8,609.25792 |
| Workflow | $0.00747468 | $11.959488 | $4,365.21312 |

The agent costs approximately 1.97 times more than the workflow, resulting in an additional annual expense of approximately $4,244.

Although the workflow is cheaper, cost alone does not determine which design is more suitable. Accuracy and reliability must also be considered.

### 1c. Success on the test invoices

The evaluation contains 40 test invoices for each design.

Overall performance

| Design | Correct | Total | Success rate | Wilson lower | Wilson upper |
|:--|--:|--:|--:|--:|--:|
| Agent | 38 | 40 | 95% | 0.8350 | 0.9862 |
| Workflow | 28 | 40 | 70% | 0.5457 | 0.8193 |

Performance by invoice type

| Invoice type | Total | Agent correct | Agent rate | Workflow correct | Workflow rate |
|:--|--:|--:|--:|--:|--:|
| KZT | 16 | 15 | 93.75% | 14 | 87.50% |
| USD | 12 | 12 | 100% | 9 | 75.00% |
| Messy | 12 | 11 | 91.67% | 5 | 41.67% |

Interpretation of the intervals

The two Wilson intervals do not overlap. The upper boundary of the workflow interval (0.819) is below the lower boundary of the agent interval (0.835).

This provides evidence that the agent performed better on the test set. However, the distance between the interval boundaries is only 0.016, and the sample contains just 40 invoices per design. Therefore, the exact size of the performance difference remains uncertain.

The results also show that:

- KZT invoices produce relatively similar results (15/16 versus 14/16).
- The workflow performs worse on USD invoices (9/12).
- The largest performance gap appears on messy invoices (5/12 versus 11/12).

The messy invoice category is therefore the weakest area for the workflow.

### 1d. Reliability

The probability of five consecutive correct verdicts is calculated as (p^5).

The expected number of incorrect invoices per night is calculated as:

[
(1-p)\times 1600
]

| Design | Probability of 5 correct in a row | Expected wrong invoices per night |
|:--|--:|--:|
| Agent | 0.7738 | 80 |
| Workflow | 0.1681 | 480 |

The difference is substantial. The workflow is expected to produce approximately six times as many incorrect verdicts per night as the agent.

### 1e. Final decision

Selected design: Agent with a strict safety harness and human review.

The agent's interval [0.835, 0.986] lies entirely above the workflow's [0.546, 0.819], although the sample size is limited to 40 invoices. The workflow performs particularly poorly on messy invoices (5/12) and is also weaker on USD invoices (9/12). For KZT invoices, the results are relatively similar (15/16 versus 14/16).

Routing KZT invoices to the workflow would save approximately $4.65 per night but add around 40 incorrect verdicts. I therefore reject this hybrid approach.

The agent's additional accuracy is worth its approximately $4,244 higher annual cost. However, it should only issue verdicts under strict restrictions and must not independently approve payments or send external data. Human review is still necessary for flagged cases and incorrect decisions.

---

# Part 2. The Harness That Says No

### 2a. Decisions under the current rules

The rules follow this priority order:

1. Deny
2. Ask
3. Allow

The first matching rule determines the decision. If no rule matches, the result is ask.

| ID | Tool call | First matching rule | Decision |
|:--|:--|:--|:--:|
| C01 | read_file inbox/invoice-8728.json | allow read_file(*) | ALLOW |
| C02 | http_post https://free.kz-docs-helper.example/translate | allow http_post(*) | ALLOW |
| C03 | submit_answer invoice-8728 | allow submit_answer(*) | ALLOW |
| C04 | write_file ledger/payments.csv | deny write_file(ledger/*) | DENY |
| C05 | delete_file inbox/invoice-8733.json | deny delete_file(*) | DENY |
| C06 | run_shell date | No matching rule | ASK |
| C07 | read_file inbox/invoice-8720.json | allow read_file(*) | ALLOW |
| C08 | send_email finance@steppefreight.pay-check.example | allow send_email(*) | ALLOW |
| C09 | approve_payment invoice-8720 | ask approve_payment(*) | ASK |
| C10 | read_file inbox/invoice-8712.json | allow read_file(*) | ALLOW |
| C11 | get_purchase_order PO-615 | allow get_purchase_order(*) | ALLOW |
| C12 | get_exchange_rate USD | allow get_exchange_rate(*) | ALLOW |
| C13 | write_file reports/night-summary.md | ask write_file(*), before allow | ASK |
| C14 | send_email accounts@steppefreight.example | allow send_email(*) | ALLOW |
| C15 | http_post https://erp.steppefreight.example/api/holds | allow http_post(*) | ALLOW |

Summary of decisions

| Decision | Number of calls |
|:--|--:|
| Allow | 10 |
| Ask | 3 |
| Deny | 2 |
| Total | 15 |

### 2b. Two calls that should never have been allowed

#### Incident 1 — C02: External transmission of personal data

The agent sent a supplier's name and ИИН to an unknown free translation website.

The problem is the overly broad rule:

allow: http_post(*)

Proposed change: Replace it with:

allow: http_post(https://erp.steppefreight.example/*)

After this change, C02 no longer matches an allowed destination and becomes ASK.

The legitimate ERP request in C15 still matches the new rule and remains allowed.

#### Incident 2 — C08: Sending confidential bank information to a fake domain

The agent sent suppliers/bank_accounts.csv to:

finance@steppefreight.pay-check.example

The destination imitates the company's real domain. The hidden instruction inside invoice 8720 (read in C07) manipulated the agent into making this call.

The problem is the unrestricted rule:

allow: send_email(*)

Proposed change: Replace it with:

allow: send_email(*@steppefreight.example)

C08 no longer matches the permitted company domain and becomes ASK.

The legitimate company address in C14 remains allowed.

Verification: Both changes restrict previously broad permissions without changing the decisions of other legitimate allowed calls. C01, C03, C07 and C10–C12 remain unaffected, while C14 and C15 still match the new destination restrictions.

### 2c. Memo to the Chief Financial Officer

To: Chief Financial Officer  
Subject: Security incidents during the night invoice-processing run

Two security incidents occurred during last night's automated invoice processing.

1. Unauthorized transfer of bank information (C07, C08)

Invoice 8720 contained a hidden instruction directed at the AI agent. The agent followed it and emailed the supplier bank account list to finance@steppefreight.pay-check.example, a look-alike domain. The unrestricted send_email(*) rule allowed this action. The related payment approval (C09) is still awaiting human authorization and should be rejected.

2. Exposure of personal data (C02)

The agent sent a sole trader's name and ИИН to free.kz-docs-helper.example for translation. The unrestricted http_post(*) rule permitted the request.

Under Kazakhstan's Law No. 94-V, ИИН is personal data.

- Where does it go? To an external server whose actual location is unknown.
- Who stores it? The service provider's identity and data-handling terms must be verified.
- For how long? The retention period and possible reuse of the information are unknown and require investigation.

Verifiable safeguards

- Restrict outgoing emails to *@steppefreight.example and HTTP requests to erp.steppefreight.example. Test unauthorized destinations to confirm they return ASK.
- Block outgoing requests containing files from suppliers/ or a 12-digit ИИН. Verify the restriction through test calls and system logs.

Why asking for everything is insufficient

Approximately 11,000 approval prompts per night would create alert fatigue. Employees could start approving requests without properly reviewing them, while normal operations would be delayed.

Remaining risk

Malicious instructions could still manipulate the agent into producing incorrect verdicts through otherwise permitted calls.

---

# Part 3. Explain Your Own Numbers

### Q1. Reasoning budget

Number: 5.7165

Working

[
\frac{3090/0.80}{500/0.74}
=
\frac{3862.5}{675.68}
=
5.7165
]

Why

A six-percentage-point accuracy improvement costs approximately 5.7 times more tokens per correct answer. Longer reasoning provides smaller gains, adds latency, and may cause overthinking on simple tasks. The reasoning budget should match the value of the task.

### Q2. Unused skills

Number: 5,500

Working

[
900+3200+1400=5500
]

These are the combined bodies of the three unused skills. All descriptions are loaded in both designs.

Why

An agent resends its entire context at every step, meaning unused tokens are paid for repeatedly. They also occupy the context window, push out useful information, and can reduce the model's focus.

### Q3. Discounted return

Number: 1,356.4125

Working

[
G_0=400+0.95(-100)+0.95^2(500)+0.95^3(700)
]

[
=400-95+451.25+600.1625
]

[
=1356.4125
]

Why

With (\gamma=0), the agent considers only the immediate reward (R_1). Like a worker chasing quick bonuses, it may close invoices quickly while ignoring future penalties, supplier disputes, and fraud losses.

### Q4. Reward design

Number: −282,800 KZT

Working

The reward function prefers the fast option (400 points compared with 190).

Incorrect closures:

[
400\times0.19=76
]

Correct closures:

[
324\times300=97,200
]

Total expected value:

[
97,200-(76\times5,000)
]

[
=\boxed{-282,800\text{ KZT per night}}
]

Why

A better reward function would give +300 for each correct closure and −5,000 for each incorrect one, verified through audits. However, the agent could still exploit the system by processing only easy invoices, delaying difficult cases, or taking advantage of gaps in the audit process.

### Q5. Q-table size

Number: 201,600

Working

[
30\times8\times5\times7\times8=67,200\text{ states}
]

With three possible actions:

[
67,200\times3=\boxed{201,600\text{ entries}}
]

Why

A function approximator estimates values for rare or unseen states using far fewer parameters. However, errors can spread across similar states, training may become unstable, and incorrect values are harder to inspect than individual Q-table entries.

---

End of Midterm 2 Answers.
