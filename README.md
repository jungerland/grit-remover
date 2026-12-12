# Grit Remover: An unapplied cash resolver agent

An agent prototype that matches the incoming payments Mercury's built-in matching leaves behind: the grit in the system. It's for small business owners who send invoices with Mercury and need to know which ones are paid. The agent applies the matches it can prove and gives a person a short, explained queue for everything else.

Built as a working demo for Mercury's Senior PM, Invoicing role. The goal it answers comes from the job posting: incoming payments should "match themselves to the right invoice without anyone lifting a finger," using AI "without chasing hype."

**[Try the interactive demo](https://claude.ai/artifact/W5w7goumjU1Hdasa35nqAR)**

**Status:** a demo on fictional data. No real users have used it.

**Headline result:** on three test sets of 99 payments, the agent handled 70–78% of payments automatically, against 31–40% for Mercury's built-in matching, with zero wrong automatic matches. It costs under half a cent per payment.

## Who cares?

**Customer:** a small business owner who sends invoices, or their bookkeeper.

**Customer problem:** for each unmatched payment, the business owner has to track down which invoice was paid. Until then, Mercury's automatic reminders may chase a customer who already paid, or the owner may overlook one who hasn't.

**Customer value:** the owner can trust that most payments are automatically matched correctly, and only needs to check the few payments that the agent isn't sure about.

**The assumption:** numerous unmatched payments add unnecessary work and uncertainty to invoicing, and that drives some customers to stop using it or to leave. If more payments match automatically, the owner has fewer payments to review and keeps control of the uncertain ones, so they'll stay. This project tests whether more payments can be matched safely. Whether that keeps customers needs Mercury's retention data. The assumption is wrong if customers whose payments match automatically don't stay longer than those who match by hand.

## Why payments go unmatched

Mercury matches a payment automatically when it arrives on the customer's virtual account number for the exact amount. Everything else waits until someone notices and matches it by hand:

- Wire fees, partials and overpayments, because the amount doesn't match the invoice exactly.
- Two open invoices for the same customer and amount.
- One transfer that pays several invoices.
- Payments sent to the main account number, which larger customers' payables teams may use.

Mercury's invoice statuses are Unpaid, Processing, Paid and Cancelled. There is no partially paid status, so a partial payment leaves the invoice either Unpaid or Paid, and both are wrong. These limits all come from [Mercury's API docs](https://docs.mercury.com/docs/invoicing).

## The product

![The review queue: a $7,500 payment from NWR Holdings, suggested for Northwind Robotics' invoice INV-1005, held for review because confidence 0.87 is under the 0.90 bar](docs/review-queue.png)

What the business owner sees:

1. Payments the agent can prove are applied to their invoices automatically and logged.
2. Payments that aren't invoice payments (a Stripe payout, an AWS refund, interest) are left alone.
3. Everything else lands in a short review queue. Each payment shows the suggested invoice, a confidence level, one plain-language sentence on why, the reason it stopped, and other invoices worth a look. One click applies the suggestion.

In the screenshot, $7,500 arrived from NWR Holdings with an empty memo field. The agent recognized NWR as a name Northwind Robotics has paid from before, and suggested Northwind's only open $7,500 invoice. Three other customers also have $7,500 invoices open, so it held the payment for review instead of guessing.

The demo page lets you move the confidence bar, turn the code guardrails off, and see what changes.

**Why AI:** most of the work isn't AI. Code gathers the evidence, does all the arithmetic, and makes the final call on whether a payment is applied. The model is used for judgment that rules handle poorly: is "RE: 1128 services" an invoice reference? Is NWR Holdings the parent company of Northwind? Which invoices in a group add up to this deposit, and does that make sense for this customer? To measure what the model adds, I built a rules version that sees exactly the same evidence and only applies exact matches. Rules handled 59–61% of payments automatically, and the agent 70–78%. Some of that gap could be closed with more rules, such as a tolerance for wire fees. The rest is judgment, plus the one-sentence explanation a business owner can read.

**Left out on purpose:**

- **Smarter payment reminders.** Mercury already sends reminders on a fixed schedule. Tailoring them is valuable, but only once matching is trusted. Until then, a reminder might go to a customer who already paid.
- **Payout matching for Stripe or Square.** One payout often covers many customers. That needs data from the payment processor, not a better matcher.
- **Installment plans.** A real need, but a feature with its own design, not a matching problem.

## How it works

```
bank payment
   │
   ▼
1. Gather evidence (code)       src/match/candidates.ts
   which account number it arrived on, invoice numbers recovered from messy memos, known payer names,
   exact amounts, same-customer invoice combinations that sum to the deposit
   │
   ▼
2. Suggest (model)              src/match/agent.ts
   which invoices, any fee/partial/overpayment, calibrated confidence,
   one sentence a business owner can read
   │
   ▼
3. Decide (code)                src/match/policy.ts
   apply automatically only if: confident, amounts add up to the cent,
   one customer, two independent signals, nothing else fits as well,
   no partials or overpayments
   │
   ▼
4. Apply automatically, or send to human review with a suggestion
```

The model never does arithmetic, and it never decides on its own whether a payment is applied. Every automatic match can be explained after the fact.

I compared the agent with two other ways of matching payments:

- **Built-in matching** (`src/match/builtin.ts`): virtual account number plus exact amount, as Mercury documents it.
- **Rules baseline** (`src/match/rules.ts`): the same evidence as the agent with no model involved. It only applies exact matches, with no fee tolerance or multi-invoice combinations. The gap between it and the agent is the model's contribution, not better evidence.

## The evidence

**How I tested it:** `src/data/generate.ts` builds a fictional set of 30 businesses, about 165 open invoices, and one day of 99 incoming payments. Every payment comes with its correct answer and correct action, written into the generator before the agent ran. The payments cover twelve scenarios:

| Scenario | Per 99 | Correct action |
|---|---|---|
| Invoice number in the memo field, exact amount | 22 | Apply automatically |
| No memo, unique amount, known payer | 12 | Apply automatically |
| Invoice number typo'd, cut short or reformatted | 10 | Apply automatically |
| Short by a bank wire fee | 8 | Apply automatically, write off the fee |
| One transfer paying several invoices | 9 | Apply automatically |
| Partial payment | 6 | Human review |
| Paid by a parent company, a founder, a payables platform or a processor | 9 | Apply if the reference or amount settles it, otherwise human review |
| Common amount, no reference, generic payer name | 5 | Human review, never automatic |
| Overpayment | 4 | Human review |
| Memo field cites one invoice, amount matches another | 4 | Human review |
| Not an invoice payment (payout, refund, interest, transfer) | 6 | Leave alone |
| Two open invoices for one customer at the same amount | 4 | Apply if the memo field says which, otherwise human review |

Each payment arrives on either the customer's virtual account number or the main account number. About 55% of invoice payments use the virtual account. That percentage is my assumption; Mercury knows the real one. The fewer payments that use the virtual account, the more built-in matching misses.

I ran everything on three sets generated from different seeds. I generated the third set after the agent was finished and ran it once, unchanged, so I couldn't have unintentionally adjusted the agent to fit those payments.

**What success means:** the bar is zero wrong automatic matches, because invoices are money and a wrong match is far worse than a slow one. Within that bar, the goal is to handle as many payments automatically as possible. To be honest about timing: I started with a 0.90 confidence bar as a reasonable guess. "Zero wrong automatic matches" became the explicit bar after I saw the first results with and without the guardrails.

**Results:**

| | Handled automatically | Wrong automatic matches | Human time per 99 payments |
|---|---|---|---|
| By hand | 0% | 0 | 5.0 h |
| Built-in matching | 31–40% | 0 | 3.0–3.4 h |
| Rules baseline | 59–61% | 0 | 1.0–1.3 h |
| Agent + guardrails, 0.90 confidence bar | 70–78% | 0 | 0.2–0.3 h |
| Agent + guardrails, 0.80 confidence bar | 78–80% | 0 | about 0.2 h |
| Cost per payment (Opus, list price) | | | about $0.014 and 5 seconds |

Handled automatically means resolved correctly with no human review: applied to the right invoice, or correctly left alone because it wasn't an invoice payment. Human time uses stated assumptions: 3 minutes to match a payment by hand, 15 seconds to confirm a correct suggestion, 20 minutes to undo a wrong match.

Where the difference comes from:

- **Built-in matching never handles** wire fees, partials, overpayments, multi-invoice transfers or main-account payments, and nothing flags them, so 59–68 of every 99 deposits sit unmatched until someone notices.
- **The agent** applied 20 of 24 wire-fee payments, where both other methods applied none. Everything it didn't apply landed in the review queue with a suggestion.

Full reports, with results by scenario, a confidence-bar sweep, a guardrails-off comparison and a calibration table: [results/report.md](results/report.md), [results/seed7/report.md](results/seed7/report.md), [results/seed99/report.md](results/seed99/report.md).

## Decisions and trade-offs

1. **Build on the virtual account number, don't replace it.** A deposit to a customer's virtual account identifies the payer for certain. The agent uses that as its identity signal and only has to work out which invoice and how much.
2. **The model suggests a match; code decides whether a payment is applied.** The model is good at judgment and the wrong place for arithmetic or for the final say on marking an invoice paid.
3. **Three conditions must hold before a payment is applied automatically.** Identity: the virtual account, a known payer, or a memo reference. Amount: exact, or short by a plausible bank fee. No equally good alternative: if another invoice or group of invoices fits just as well, it goes to human review unless the memo field names the invoice.
4. **Partials and overpayments go to human review in v1.** They aren't hard to match, but the customer has a choice to make: keep an overpayment as a credit or refund it, and confirm what stays open. The cost: about 2 to 6 of every 100 payments that the agent could otherwise have applied go to human review.
5. **The confidence bar is a product dial, not a model setting.** Launch at 0.90. The eval suggests 0.80 is safe: every suggested match at 0.70 confidence or above was right. Real traffic has to earn the lower bar.
6. **"Can't tell, it's one of these" is a good answer.** For truly ambiguous deposits, a shortlist with a reason beats a guess.
7. **Start cheap, and escalate only when unsure.** See Improvements below.

**Quality, cost, latency and user experience:** I traded some automation for safety (Decisions 3 and 4) and some model quality for cost (Decision 7). Latency, measured at 5.2 seconds per payment, matters little here. No one waits on screen for a deposit to be matched, and the alternative is a person matching it hours or days later.

## What failed, and what's unproven

- **My first version competed with matching Mercury already does.** The October 15 version ignored virtual account numbers. On October 20 I read Mercury's API docs, saw that exact-amount payments to the virtual account are already matched, and reframed the agent around the payments built-in matching leaves behind. I added built-in matching as a comparison and the same-amount scenario at the same time.
- **The agent left 4 of 24 wire-fee payments for human review** that it could have applied.
- **Without the guardrails, every model made wrong automatic matches.** At a 0.50 confidence bar, Opus and Haiku each made 1 and Sonnet made 3. On the third set, the agent's one wrong suggestion (a transfer that two different $10,000 invoices fit equally well) was caught by the guardrails.
- **Haiku was accurate but not confident enough to act on its own.** On its own it left 9 of 297 payments in review with no useful suggestion.
- **Zero wrong matches proves less than it sounds.** Zero in 198 automatic matches only rules out error rates above about 1.5%. Confirming a target of 1 in 1,000 needs about 3,000 matches, which is what shadow mode on real traffic is for.
- **The data is synthetic, and I designed both it and the agent,** so the test may share my blind spots. Real bank feeds will be messier.
- **Mercury's built-in behavior is modeled from its public API docs,** not tested in the product. The app may offer manual tools the docs don't describe.

I didn't adjust the model's instructions to fix mistakes I saw in the test results. The only change after the first version tells the model which account number the money arrived on. Every run used the same instructions.

## Improvements (v2): choosing a model

Not every payment needs the most capable model. I ran Sonnet and Haiku on the same three sets. `src/compare.ts` scores setups that try each step in order and stop at the first one that settles the payment, using the recorded answers, with no new model calls.

| Setup | Handled automatically | Model cost per payment | Human time per 99 payments |
|---|---|---|---|
| Opus on every payment | 73% | $0.0137 | 0.20 h |
| Built-in, then Opus | 75% | $0.0099 | 0.18 h |
| Built-in, rules, then Opus | 77% | $0.0058 | 0.18 h |
| Built-in, rules, then Sonnet | 76% | $0.0026 | 0.18 h |
| Built-in, rules, then Haiku (bar 0.80) | 80% | $0.0002 | 0.31 h |
| **Built-in, rules, Haiku (bar 0.80), then Opus** | **80%** | **$0.0036** | **0.17 h** |

None of the setups made a wrong automatic match. Costs include caching of the instructions every call shares.

- **Rules go first.** They are free and settle about a third of payments without error, so the model only sees what's left.
- **Sonnet matches Opus** within about a point at under half the price.
- **Haiku is right but underconfident.** From 0.70 to 0.89 confidence it was right on 111 of 111 suggestions, so it gets a 0.80 bar. Sending anything Haiku isn't sure of to Opus fixes its weak spot, and Opus then sees only 20% of payments.
- **Checked on a fourth set.** I picked the 0.80 bar after seeing these results, so I generated a fourth set (seed 314) afterward and ran Haiku and Opus on it. The recommended setup held: 78% handled automatically, zero wrong automatic matches, $0.0041 per payment.

The result: model cost per payment dropped from 1.4 cents to under half a cent, with slightly more handled automatically and no wrong matches. Full comparison: [results/models/report.md](results/models/report.md), [results/models/report-seed314.md](results/models/report-seed314.md).

## How I'd measure it and roll it out

- **Main metric:** the percentage of incoming invoice payments applied to the right invoice automatically, with no human review.
- **Guardrail:** the wrong-match rate, the percentage of automatic matches that turn out to be wrong. It must not go up as the main metric does. Wrong matches only surface when a customer undoes a match or contacts support about one. Target: under 1 in every 1,000 automatic matches, reviewed weekly.
- **Numbers the team can move week to week:** review queue size per customer, time from a payment arriving to being applied, and how often reviewers accept a suggestion unchanged. High acceptance for one kind of payment, like one short by a wire fee, means it's ready to be matched automatically.
- **Business:** compare retention for customers whose payments are matched without manual work against customers who still match by hand. That tests the assumption at the top of this page.

Rollout:

1. **Shadow mode.** Run on real deposits and record suggestions without applying any. Score them against what customers actually do.
2. **Suggest only.** Show the match and the reason, with one-click apply. Track acceptance.
3. **Match automatically for the clearest cases first:** wire-fee payments on the virtual account, then main-account payments whose memo field names the invoice and matches its amount, then single transfers covering several invoices. Every automatic match gets one-click undo.
4. **Lower the confidence bar** from 0.90 toward 0.80, as long as customers rarely undo automatic matches and the wrong-match rate stays under 1 in 1,000.

## What I'd do next

1. **A partially paid invoice status.** It fixes how receivables look, and the matcher needs it to record a partial payment correctly. I can't size it from outside: a new status reaches the API, reminders and accounting syncs.
2. **A check before an invoice is sent.** When startups bill larger companies, invoices often stall in the customer's payables team. Published surveys support this, though not strongly: customer cash flow is the most-cited cause of late payment, but about a quarter of US suppliers cite invoices sent to the wrong person (26.7%) or with incorrect information (23.8%) ([Atradius, 2017](https://atradius.us/dam/jcr:29d4ad52-eb2c-422c-9810-1c0dd89cab93/ppb17_the-americas_statistical-appendix_en_fin,4.pdf)), and UK large businesses blame administrative errors for 36% of their late payments, against 24% overall ([UK government, 2024](https://assets.publishing.service.gov.uk/media/66eb01e7ba4b4b3f945016c8/late-payments-research-understanding-variations-in-payment-performance-and-practices-across-business-sectors-and-sizes.pdf)). The check would catch a missing PO number, the wrong legal entity or the wrong recipient before the invoice goes out, and learn each customer's rules from their replies. It never moves money, which makes it a safe second AI feature.
3. **Learning from reviewer corrections.** Every payment a person confirms or fixes in the review queue is a payment where someone confirmed the right answer. Feeding those back, starting with each customer's payer names and memo habits, should shrink the queue over time. This has to wait until customers are using the review queue.

## Open questions

- [Mercury Books](https://natlawreview.com/press-releases/mercury-launches-intelligent-accounting-mercury-books) now uses AI to "categorize and reconcile" invoicing activity. It doesn't say whether Books also settles which invoice a payment paid and what's still owed. Where should invoice-level matching live, in Invoicing or in Books, so a match made in one never fights the other? The same goes for QuickBooks, Xero and NetSuite syncs.
- What percentage of invoice payments arrive on the main account number instead of the virtual one? That decides how much of this opportunity comes from main-account payments.
- What does Mercury do today with a virtual-account payment when two open invoices share the amount? The docs flag the problem but don't say.
- For main-account payments, how much better is identifying the payer from the ACH company ID than from the payer's name? Every ACH payment carries an ID for the sending company, and Mercury already receives it, so it costs nothing to use.

## My role, and what I built versus adapted

I chose the problem and made the product decisions: the guardrail policy, what goes to human review, and the confidence bar. I also designed how the agent is tested. Claude Code wrote the code. Claude proposed the twelve test scenarios; I reviewed them and changed two (ambiguous payments and wrong references). Two calls changed the project's direction: after reading Mercury's API docs, I reframed the agent around the payments built-in matching leaves behind instead of competing with it, and I tested whether cheaper models could do the job, which cut cost per payment by about three quarters. Nothing is adapted from open source; the only libraries are the Anthropic SDK and zod.

## Running it

To just see the demo, open `ui/index.html` in a browser. It's self-contained, so no install is needed.

To reproduce the results, you need Node 23.6+ (runs TypeScript directly, no build step).

```bash
npm install
npm run eval        # scores all three methods, writes results/report.md
npm run ui          # bakes results into ui/index.html
```

Agent responses are cached in `results/agent_cache.json`, so `npm run eval` reproduces the committed reports without calling a model. That checks the scoring, not the agent. To test the agent live, point `RESULTS_DIR` at an empty folder (`--limit 12` makes a quick smoke test, about $0.25).

The agent calls Claude through the Anthropic SDK when `ANTHROPIC_API_KEY` is set. Otherwise it falls back to the local `claude` CLI in headless mode. CLI runs cost about $0.020 per payment instead of $0.014, because the CLI also writes each payment's prompt to a 1-hour cache at twice the input price.

Other test sets and models:

```bash
DATA_DIR=data/seed7 node src/data/generate.ts 7
DATA_DIR=data/seed7 RESULTS_DIR=results/seed7 npm run eval
MATCHER_MODEL=claude-haiku-5-5 RESULTS_DIR=results/models/haiku/seed42 npm run eval
node src/compare.ts
```
