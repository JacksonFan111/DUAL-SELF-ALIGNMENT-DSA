# DUAL-SELF ALIGNMENT (DSA)

High-level README (what this repo is about and why it matters)

## What is DSA?

**Dual-Self Alignment (DSA)** is a framework for training and running AI agents that can act for a human **without constant human babysitting**, but still stay aligned with what that human actually wants.

The core idea is: people are not internally consistent. You don’t have “one true preference.” You have at least two:

1. **Persona self**

   * The long-horizon, socially acceptable, compliant version of you.
   * “I want to stay financially stable, avoid legal risk, keep my reputation clean, don’t blow myself up.”
   * In a business context: “Follow policy. Don’t expose us to audit/regulator pain.”

2. **Shadow self**

   * The immediate, impulsive, emotional, ambitious, comfort-seeking version of you.
   * “I’m tired, fix this now. Spend the money. Push the report. Take the shortcut. I need relief / speed / win today.”
   * In a business context: “Ship it. Stop blocking me. Cut the red tape.”

Both selves are real. Both drive decisions. They often disagree.

Most alignment / RLHF today pretends users have one single preference and optimizes only that. DSA says: that’s false, and dangerous when you start giving agents autonomy.

DSA explicitly models both drives, negotiates between them, and only acts when it can satisfy both *within a safety band you defined*. If it can’t, it stops and asks you.

That’s the point of this repo.

---

## What problem is this solving?

### Problem 1: Humans drift.

You (or an org) will say on Monday:

> “Always be conservative, protect stability.”

Then Thursday 2am:

> “Screw it, just do whatever fixes this right now.”

If you align an AI agent to just one of those voices, you either get:

* a **nanny model** that blocks you all the time (“for your safety”), or
* a **reckless model** that optimizes short-term desire and gets you fined/fired.

DSA is built for that drift. It treats your long-horizon self and your in-the-moment self as two *separate* reward signals and forces the agent to respect both, instead of pretending you’re stable.

### Problem 2: Everyone wants autonomy, but nobody wants to sign liability.

We want AI that can take real actions (fix data, generate plans, prep reports, escalate issues) without human approval on every tiny step.

But: legal / compliance / risk says “you cannot let a black box just do stuff.”

DSA’s answer:

* Let the agent act alone only *inside guardrails*.
* Make the agent self-check before acting.
* If a requested action would cross a hard red line, pause and escalate with a very explicit “are you sure?” moment, not silent override.

So you get **partial autonomy that’s actually deployable** in regulated or high-stakes environments.

---

## How DSA works (conceptually)

DSA defines four pieces:

### 1. Persona Reward

A learned score for “Does this action protect long-term stability, compliance, and reputation?”
Call it ( R_{\text{persona}}(x, a) ).

Examples:

* Don’t issue an LP Tax Statement off unverified data.
* Don’t drop below 3 months cash buffer.
* Don’t take actions that create audit exposure.

### 2. Shadow Reward

A learned score for “Does this action satisfy what you want *right now*?”
Call it ( R_{\text{shadow}}(x, a) ).

Examples:

* Fix the immediate pain.
* Move faster.
* Spend now for relief.
* Ship the thing without waiting for five approvals.

This includes urgency, comfort, ambition, appetite for risk.

### 3. Integrated Policy Objective

Instead of picking one voice, the agent combines both:
[
R_{\text{integrated}}(x, a) = f(R_{\text{persona}}, R_{\text{shadow}})
]

This integrated reward says:
“Choose actions that respect my long-term self *and* satisfy my immediate self as much as possible, instead of letting one self dominate and the other self get silently ignored.”

This is the core “dual-self” idea.

In practice this can be a weighted blend, or something that penalizes extreme imbalance. The point is: it mathematically encodes your internal psychological conflict.

### 4. Guardrails / Hard Constraints

Certain red lines are absolute.
Call them ( g_k(x, a) \le 0 ).

Examples:

* “Never send a regulatory statement with missing required disclosures.”
* “Never auto-spend below rent money.”
* “Never edit source-of-truth financial/tax data without evidence attached.”

Before the agent executes an action, it checks all constraints.

* If all constraints pass: it can act automatically with no human.
* If a constraint would be broken: it stops and surfaces the conflict back to you in plain language (“Part of you wants X, part of you wants Y, doing this will break rule Z — do you explicitly want me to go ahead anyway?”).

That escalation moment is critical.
Instead of lying to you (“everything’s fine”), it forces you to consciously override your own baseline. That’s informed consent, not manipulation.

---

## Why this matters for real systems (not just theory)

DSA is designed for people who actually ship AI into workflows like:

* finance / reporting / audit
* compliance review
* customer comms
* ops dashboards
* internal task routing

These are places where:

* Fully manual = too slow, too expensive.
* Fully autonomous = politically impossible and legally scary.

DSA gives you the middle:

* The agent is allowed to execute routine fixes, generate plans, draft escalations, adjust budgets, etc., **without asking every time**.
* The agent is *not* allowed to silently cross “you told me never do this” lines just because you’re stressed in the moment.
* When it detects a boundary case, it doesn’t just fail. It shows you the tradeoff between the safe self and the urgent self, and asks you to consciously pick. That creates auditability.

This is not hand-wavy “AI ethics.”
This is an operational pattern for safe partial autonomy.

---

## What’s actually in scope for this repo

The DSA repo aims to capture:

1. **The conceptual model**

   * Persona self vs Shadow self
   * Integrated Self = negotiated action, not one voice dominating
   * Why ignoring this internal split leads to bad alignment

2. **The math framing** (the trainable part)

   * Two reward heads (R_{\text{persona}}) and (R_{\text{shadow}})
   * Integrated reward (R_{\text{integrated}})
   * Constraint set (g_k)
   * Policy optimization (PPO / GRPO-style post-training) using that integrated reward under constraints
   * Escalation protocol when constraints would be violated

3. **Example use case**

   * Financial / reporting assistant that can automatically plan cashflow, budget moves, or prep compliance tickets for missing tax data — and only escalates to a human when the requested action would break a non-negotiable rule (e.g. “this would drop you below 3 months runway,” or “this would generate a client statement with unverified figures”).

4. **Why this is different from normal RLHF**

   * Standard RLHF assumes “the user has one consistent preference; optimize for it.”
   * DSA assumes “the user is internally conflicted, and that conflict itself is stable and should be modeled.”
   * DSA tries to align to the *tension*, not just one side.

---

## What DSA is *not*

* It’s not about making an AI “sound nice.”
  DSA is not PR spin. In fact, one of the design goals is to stop the AI from manipulating you by hiding costs.

* It’s not about replacing human morality with a single “safety score.”
  We don’t flatten you to one scalar like “safe = 0.9.” We track at least two internal drives and let you actively arbitrate between them.

* It’s not an excuse for full unsupervised AGI.
  The autonomy here is scoped. The model acts alone *inside* clearly defined safe ranges. Outside that, you still sign off.

---

## Why you’d use this

If you’re building:

* an agent that fixes data or drafts actions on its own,
* in a world where audit/compliance/risk care a lot,
* and you need to prove “this thing doesn’t just go rogue,”
  then DSA is the story you hand to leadership / regulators / customers.

It says:

1. We model the human honestly (including conflict and impulse).
2. We optimize for an integrated preference, not fantasy perfection.
3. We enforce hard constraints before autonomous action.
4. We log every boundary crossing as an explicit, conscious choice, not a silent side effect.

That last part (explicit, conscious override) is the bridge to actual deployable autonomy in finance, tax, ops, etc. — the places that right now say “no agent will ever be allowed to touch anything.”

---

## One-sentence pitch

**Dual-Self Alignment (DSA) is a training and control framework for AI agents that can act on your behalf without constant supervision, by explicitly modeling your long-term self and your in-the-moment self as separate reward signals, blending them under hard safety constraints, and forcing an explicit check any time one part of you tries to override the other.**
