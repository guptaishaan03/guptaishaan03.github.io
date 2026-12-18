---
layout: post
title: "Inside AML: What I Learned Building an AI Investigation Agent"
date: 2026-12-17 19:00:00 -0800
categories: aml
thumbnail: /assets/thumbnails/aml.svg
excerpt: "Anti-money-laundering teams drown in alerts that are 90%+ false. I built an investigation agent to learn this industry from the inside — the business process, the people, the stakes — and found out exactly where AI fits, and where it must never sit."
---

**Banks are legally required to catch criminals moving dirty money through clean accounts.** That job is called AML — anti-money laundering — and it is one of the largest, most human, most quietly broken workflows in finance.

I built an AI agent for it: the [AML Investigation Agent](https://github.com/guptaishaan03/AML_Investigation_Agent). Not to "disrupt" anything — to *learn* the industry from the inside. This article is what the research and the building taught me: how the business process actually works, who the people in it are, what a normal day looks like, where AI genuinely fits, and what I got wrong before I got it right.

> **⏱ The 30-second brief**
> **What it is:** an investigation agent that assembles AML cases, computes the findings, and drafts the narrative — and never makes the SAR call. A human does.
> **Core techniques:** deterministic policy *decides*, the LLM only *narrates* (and every claim is machine-checked) · findings are computed from the ledger, never narrated · evaluation with asymmetric costs — a missed escalation priced at 4× a false alarm.
> **Steal this for your system:** split every AI system into what must be *correct* (put it in code) and what may be *probabilistic* (let the model do it) — and score your evals with the real-world price of each error type, not plain accuracy.

## The problem, in numbers

| Fact | Number | Source |
|---|---|---|
| Alerts from rule-based monitoring that are false positives | **90–95%** | PwC benchmark; McKinsey ("up to 90%") |
| Alerts that become a SAR (suspicious activity report) | **~4 in 100** | Bank Policy Institute survey, 19 large US banks |
| Time an analyst spends on one alert | **20–40 minutes** | Industry practitioner estimates |
| What US + Canadian firms spend on financial crime compliance | **$61 billion / year** | LexisNexis True Cost of Compliance |
| SARs filed across the US system in FY2025 | **4.8 million** | FinCEN |

And the funnel underneath those numbers:

![The AML funnel: millions of alerts, a trickle of outcomes](/assets/diagrams/aml-funnel.svg)

Read that funnel as a human story: **almost everything an AML team touches is innocent**, and they must prove it, document it, and be able to defend it to a regulator — one case at a time. When TD Bank's monitoring failed, the result in 2024 was a guilty plea and billions in penalties. The stakes are not abstract.

## A normal day, simulated

To design the agent, I simulated an ordinary Tuesday at a mid-size bank's AML unit. This is the day the system has to fit into:

- **8:00 AM — The queue.** An L1 analyst opens her queue: 60 alerts waiting. A structuring alert (cash deposits just under $10,000), a dormant account that suddenly moved money through three new counterparties, a casino wire pattern. Each alert is a *question*, not an answer.
- **8:15 AM — The dig.** For each case she pulls the same things: the customer's profile and history, every flagged transaction, who the counterparties are, whether this pattern matches a known **typology** (a laundering method with a name and a history). This assembly work is most of her day.
- **11:30 AM — The writing.** Every decision needs a narrative: what happened, what the evidence shows, why it is or isn't suspicious — written so an auditor can re-derive the decision months later. Good analysts are part detective, part technical writer.
- **2:00 PM — The escalation.** Two cases go up to an L2 reviewer. One becomes a SAR recommendation. The BSA officer owns that call — a filing to FinCEN is a legal act with a name attached.
- **4:30 PM — The audit shadow.** Everything she touched today must be reconstructible: what data, what rule, what reasoning. In AML, *the record is the product* as much as the decision is.

**Where the pain actually is:** not the deciding — the *assembling, checking and writing* around the deciding. That's the seam where an agent belongs.

## The people — and what each one needs

| Stakeholder | What they care about | What hurts today | What an agent must give them |
|---|---|---|---|
| **L1 analyst** | Clearing the queue without missing the real one | Hours of copy-paste assembly per case | A pre-built, evidence-complete case file |
| **L2 reviewer** | Catching what L1 missed | Re-doing the whole dig to check it | An independent second pass, with reasons |
| **BSA / AML officer** | The SAR decision, personally | Signing decisions built on summaries they can't verify | Findings they can re-derive, not prose they must trust |
| **Auditor / regulator** | Reproducibility | "The model said so" is not an answer | A frozen, versioned record of rules + evidence |
| **The customer** | Not being frozen out over a false alarm | 90%+ of alerts are innocent people | Faster, fairer clearance of the innocent |
| **Law enforcement** | SARs worth reading | Volume over signal | Fewer, richer filings |

That table rewired my design. **Every stakeholder's need points the same way: the machine's job is evidence and drafting; the human's job is judgment and accountability.**

## Why AI is suited to this work — and where it isn't

**Where AI genuinely fits:**

- **Pattern assembly** — gathering a customer's transactions, counterparties and history into one case view is tireless, structured work
- **Typology matching** — "does this look like mirror trading? cuckoo smurfing? a mixer flow?" is retrieval + comparison over known patterns
- **Narrative drafting** — turning computed findings into a readable case story is exactly what LLMs are good at
- **Second-pass review** — a tireless L2 that re-derives the evidence and flags disagreements

**Where AI must not sit:**

- **The SAR decision** — a legal determination a named human must own
- **The numbers themselves** — a model that "narrates" a total can invent one; in AML, an invented number in a filing is a catastrophe
- **The final risk call on a person** — freezing someone's account on a probability is a decision that needs a human and an audit trail

That split became the project's one-sentence doctrine:

> **Deterministic policy decides. The LLM only narrates. Humans keep the risk decision.**

## What I built

![The pipeline: policy decides, findings are computed, the LLM narrates under check, humans decide escalations](/assets/diagrams/aml-flow.svg)

- **Deterministic policy engine** — frozen, versioned rules make the call; policy changes are diffs you can audit, not prompt vibes
- **Findings substrate** — every number in a case is *computed from the ledger* per counterparty, never written by the model
- **Machine-checked narration** — the LLM writes the case story, and a checker verifies every claim in it against the findings before anyone sees it
- **Agentic RAG** — retrieval over 193 documents built from typology cards, policy clauses and decided precedents (measured **97.4% hit@3**, vs 60.3% for naive retrieval)
- **An engineered L2 reviewer** — a stricter deterministic second pass that re-derives the evidence pack and records a reason code for every verdict
- **Human queue** — escalations wait for a person, because a SAR determination is a human act

## What the bench says — honestly

The test set is **151 synthetic investigations**, including 15 typologies rebuilt from famous real cases — Deutsche Bank mirror trading, the Russian Laundromat, BCCI loan-backs, Crown cuckoo smurfing, Tornado Cash mixer flows, PPP-loan dissipation. Scoring is asymmetric on purpose: **a missed escalation costs 4× an over-escalation**, because that's how the real world prices the errors.

| Metric | Result |
|---|---|
| Right-call accuracy | **94.7%** → **99.3%** with the L2 reviewer |
| Missed escalations | **0** |
| Specificity on benign cases | **100%** |
| Counterparty-noise bench (+6/+14/+28 noise parties) | Flat at **99.3%**, zero missed escalations |
| Fresh unseen holdout (36 cases, new seed) | **36/36** |

The honest caveats, because this industry runs on them: the 8 remaining hard cases are SAR-*tier boundary* calls, left to the review queue by design — I deliberately did **not** tune thresholds to chase 100%, because a bench you fit to is a bench that lies. The holdout proves the system isn't memorizing case numbers; it does not prove it knows typologies it has never seen.

## What I learned

- **The record is the product.** In consumer AI, a wrong answer is embarrassing. In AML, an *unreconstructible* answer is a regulatory finding — even if the decision was right.
- **Typologies separate on evidence, not shape.** My first L2 reviewer used generic pattern shapes and scored **71.4%** — I threw it away. The shipped rules are typology-specific, because lookalike cases separate on facts *inside* a typology, and only there.
- **Noise is the real enemy.** Real cases arrive buried in innocent counterparties. Vendors' accuracy collapses as counterparty counts grow — so I built a bench that attacks exactly that, and designed until it stayed flat.
- **Narration is a liability until it's checked.** An LLM writing case narratives unchecked is a hallucination machine pointed at legal documents. Machine-checking every claim against computed findings is what makes the drafting safe to use.
- **The innocent are a stakeholder.** 100% specificity on benign cases isn't a vanity metric — every false positive is a real person whose money got questioned. Speed of *clearance* is a fairness feature.
- **Prompting is not enforcement.** Judgment may be probabilistic; correctness may not. Anything that must be right goes in deterministic code, every time.

## What's still missing — the honest roadmap

- **Real-data validation** — everything above is synthetic; real ledgers are messier, and access to them is (correctly) gated
- **Narrative quality scoring** — the narration is verified for factual consistency, not yet graded for quality the way a BSA officer would grade it
- **New-typology discovery** — the system knows the typologies it was taught; criminals invent new ones, and detecting "none of the above, but wrong" is the open problem
- **Analyst-in-the-loop learning** — reviewer verdicts should improve the policy, through versioned, auditable changes — never silent model drift

## The future of this work

AML is where AI meets its hardest production constraints: legal accountability, adversarial opponents, innocent bystanders, and auditors. Which is exactly why it's the best classroom in applied AI. The systems that win here won't be the ones with the biggest models — they'll be the ones whose every claim can be **re-derived, audited, and defended**. Judgment may be probabilistic. Correctness may not.

The code, the benches, and the full design doctrine are open: [github.com/guptaishaan03/AML_Investigation_Agent](https://github.com/guptaishaan03/AML_Investigation_Agent)

---

*Sources: PwC and McKinsey false-positive benchmarks; Bank Policy Institute 2017 survey of 19 US banks; LexisNexis Risk Solutions, True Cost of Financial Crime Compliance (US & Canada); FinCEN FY2025 SAR statistics. Project results: the repo's frozen benches, reproducible via `python evals/run_eval.py`.*
