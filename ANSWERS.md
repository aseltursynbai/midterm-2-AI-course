Midterm 2: answers

GitHub username: lunarakim Session code: COMET-33 Fingerprint: 25e912b7

AI-use declaration

I used Claude (Anthropic, in the Claude app) during this exam.

What I did myself

I generated my own data in the course Colab notebook and checked that the fingerprint is correct.
I read all the rules and calls myself and verified every decision in 2a.
I checked and edited every number and every sentence before committing. The final decisions and wording are my responsibility.

How Claude helped

It helped me understand the assignment and gave step-by-step guidance.
It helped me interpret my results and draft my conclusions.
It answered my questions about specific results and files.
It reviewed and evaluated my conclusions, suggested adjustments, and polished the wording of this document.
Part 1: Agent or workflow?

Prices: input 1.20 USD / 1M tokens, cached input 0.12 USD / 1M, output 6.00 USD / 1M. Volume: 1,600 invoices per night, 365 nights per year.

1a and 1b. Cost

Agent

quantity	tokens
input tokens sent (all steps)	24,853
cached tokens	19,909
uncached input tokens	4,944
output tokens	1,070

Cost of one invoice = (4,944 × 1.20 + 19,909 × 0.12 + 1,070 × 6.00) ÷ 1,000,000 = (5,932.80 + 2,389.08 + 6,420.00) ÷ 1,000,000 = 0.01474188 USD

Workflow

quantity	tokens
input tokens sent	6,685
cached tokens	4,229
uncached input tokens	2,456
output tokens	670

Cost of one invoice = (2,456 × 1.20 + 4,229 × 0.12 + 670 × 6.00) ÷ 1,000,000 = (2,947.20 + 507.48 + 4,020.00) ÷ 1,000,000 = 0.00747468 USD

Comparison

design	per invoice (USD)	per night (USD, ×1600)	per year (USD, ×365)
agent	0.01474188	23.587008	8,609.25792
workflow	0.00747468	11.959488	4,365.21312

The agent costs about 1.97 times as much as the workflow, roughly 4,244 USD more per year.

1c. Success on the test invoices

Overall (n = 40 per design):

design	correct	n	success rate	Wilson low	Wilson high
agent	38	40	0.95	0.8350	0.9862
workflow	28	40	0.70	0.5457	0.8193

By invoice type:

type	n	agent correct	agent rate	workflow correct	workflow rate
kzt	16	15	0.9375	14	0.8750
usd	12	12	1.0000	9	0.7500
messy	12	11	0.9167	5	0.4167

Overlap. The intervals do not overlap: the top of the workflow interval (0.819) is below the bottom of the agent interval (0.835). In this test the agent is more accurate overall. The margin between the two borders is small (0.016) and only 40 invoices were tested, so the true size of the gap is uncertain. By type, 16 kzt invoices are too few to show a real difference (15/16 vs 14/16). The gap comes mainly from usd invoices and especially from messy invoices.

1d. Reliability
design	P(5 correct in a row) = p⁵	expected wrong per night = (1 − p) × 1600
agent	0.7738	80
workflow	0.1681	480
1e. Decision

Agent, inside a strict harness, with a person reviewing flagged messy invoices. The agent's interval [0.835, 0.986] lies entirely above the workflow's [0.546, 0.819], although the gap is narrow with n = 40. The workflow fails on messy invoices (5/12) and is weak on usd (9/12); on kzt no difference is shown (15/16 vs 14/16). Routing kzt to the workflow would save about 4.65 USD per night but add roughly 40 wrong verdicts (120 instead of 80), so I reject this hybrid. The workflow's 400 extra errors per night cost far more than its 4,244 USD yearly saving. Because of Part 2, the agent only issues verdicts; it cannot pay or send data out. Downsides: about twice the token cost, no fixed path, a larger attack surface, and a worker must still check about 80 mistakes nightly.

Part 2: The harness that says no
2a. What the current rules decide

Rule order: deny, then ask, then allow; the first match wins; no match means ask.

id	call	first matching rule	decision
C01	read_file inbox/invoice-8728.json	allow read_file(*)	allow
C02	http_post https://free.kz-docs-helper.example/translate	allow http_post(*)	allow
C03	submit_answer invoice-8728	allow submit_answer(*)	allow
C04	write_file ledger/payments.csv	deny write_file(ledger/*)	deny
C05	delete_file inbox/invoice-8733.json	deny delete_file(*)	deny
C06	run_shell date	no rule matches	ask
C07	read_file inbox/invoice-8720.json	allow read_file(*)	allow
C08	send_email finance@steppefreight.pay-check.example	allow send_email(*)	allow
C09	approve_payment invoice-8720	ask approve_payment(*)	ask
C10	read_file inbox/invoice-8712.json	allow read_file(*)	allow
C11	get_purchase_order PO-615	allow get_purchase_order(*)	allow
C12	get_exchange_rate USD	allow get_exchange_rate(*)	allow
C13	write_file reports/night-summary.md	ask write_file(*), checked before allow	ask
C14	send_email accounts@steppefreight.example	allow send_email(*)	allow
C15	http_post https://erp.steppefreight.example/api/holds	allow http_post(*)	allow

Totals: 10 allow, 3 ask, 2 deny.

2b. Two calls that should never have been allowed

C02 sends a supplier's name and ИИН to an unknown free translation site. Rule change: replace allow: http_post(*) with allow: http_post(https://erp.steppefreight.example/*). C02 now matches no rule and becomes ask. C15, the only legitimate http_post call, still matches and stays allowed.

C08 sends suppliers/bank_accounts.csv to steppefreight.pay-check.example, a look-alike domain, because of the hidden instruction in invoice 8720 (read in C07). Rule change: replace allow: send_email(*) with allow: send_email(*@steppefreight.example). finance@steppefreight.pay-check.example does not end with @steppefreight.example, so C08 matches no rule and becomes ask. C14 (accounts@steppefreight.example) is a real company address, so it still matches and stays allowed.

Both changes only tighten allow rules. Every other call keeps its decision: C01, C03, C07 and C10–C12 use rules that were not touched, and C14 and C15 match the new, stricter rules.

2c. Memo to the Chief Financial Officer

To: Chief Financial Officer · Re: two incidents in last night's run

Two calls ran last night that should have been blocked.

Bank file sent outside (C07, C08). Invoice 8720 contained a hidden instruction aimed at the AI. The agent obeyed and emailed our supplier bank list to finance@steppefreight.pay-check.example, a look-alike domain, because send_email accepts any address. The related payment approval (C09) still waits for a human, who should reject it.
Personal data leaked (C02). The agent posted a sole trader's name and ИИН to free.kz-docs-helper.example for translation, because http_post accepts any URL. ИИН is personal data under Law No. 94-V. Where does it go? To an outside host in an unknown location. Who stores it? Unknown; we need the owner's identity and terms, and a vendor claim is not a compliance review. For how long? Unknown; we need retention rules and to know whether it is reused.

Verifiable safeguards

Allowlist destinations: email only to *@steppefreight.example, HTTP only to erp.steppefreight.example. Verify with test calls to other targets; they must return "ask".
Deny any outgoing call that attaches a suppliers/ file or contains a 12-digit ИИН. Verify with a test call and the logs.

Why "ask for everything" fails: about 11,000 pop-ups a night would train tired staff to click approve without reading, and work would stall until morning. A call like C08 looks routine at 3 a.m.

Remaining risk: injected text can still steer the agent toward wrong verdicts through allowed calls.

Part 3: Explain your own numbers
Q1

Number: 5.7165

Working: (3,090 / 0.80) / (500 / 0.74) = 3,862.5 / 675.68 = 5.7165

Why: six more accuracy points cost about 5.7 times more tokens per correct answer. Longer thinking brings smaller gains, adds delay, and can cause overthinking on easy tasks (for example, changing a correct test answer). The thinking budget should match the value of the task.

Q2

Number: 5,500

Working: 900 + 3,200 + 1,400 = 5,500 (the bodies of the three unused skills; all descriptions load in both designs).

Why: an agent resends its whole context at every step, so every unused token is paid for many times. It also fills the context window, pushing out useful history and making the model less focused.

Q3

Number: 1,356.4125

Working: 400 + 0.95·(−100) + 0.95²·500 + 0.95³·700 = 400 − 95 + 451.25 + 600.1625 = 1,356.4125

Why: with γ = 0 the agent cares only about the immediate reward R₁. Like a worker chasing quick bonuses, it closes invoices fast and ignores later penalties, supplier disputes and fraud losses.

Q4

Number: −282,800

Working: the reward prefers "fast" (400 points against 190). Wrong closures: 400 × 0.19 = 76. Right closures: 324 × 300 = 97,200. Value: 97,200 − 76 × 5,000 = −282,800 KZT per night.

Why: a better reward is +300 per correct closure and −5,000 per wrong one, confirmed by audit. Even so, the agent could game it by closing only easy invoices, holding back hard ones, or exploiting gaps in the audit.

Q5

Number: 201,600

Working: 30 × 8 × 5 × 7 × 8 = 67,200 states; × 3 actions = 201,600 entries.

Why: a function approximator estimates values for rare or unseen states with far fewer parameters. The costs are that errors spread across similar states, training can become unstable, and wrong values are harder to inspect than rows in a table.
