# Skill: Writing AI Agent Context

## What this skill is

Agent context is the structured information you give an AI agent before it performs any task. It defines the lens through which the agent evaluates everything — what it should care about, how it should reason, what good looks like, and what to ignore.

Most context failures are not model failures. They are context failures. The model is doing exactly what the context tells it to do. The problem is that the context told it the wrong thing, or told it in the wrong way, or left out something the model needed in order to be right.

This skill is a step-by-step methodology for writing context that is precise, testable, and durable — context that produces reliable outputs rather than confident-sounding noise.

---

## The core principle

**Context is a precision instrument, not a prompt.**

A prompt asks the model to do something. Context teaches the model how to think about a domain before it does anything. The distinction matters because:

- A weak prompt with strong context will outperform a strong prompt with weak context almost every time.
- Context errors compound — every output the agent produces inherits the context's blind spots.
- You cannot fix a context problem by improving your prompt. You have to go back to the context.

---

## Step 1: Define the agent's job in one sentence

Before writing a single line of context, write one sentence that answers: *what is this agent being asked to decide or produce, and what does a correct output look like?*

If you cannot write that sentence clearly, you are not ready to write context. The sentence forces precision about the task boundary — what is inside the agent's responsibility and what is not.

**Example of a weak job definition:**
> "The agent evaluates accounts."

**Example of a strong job definition:**
> "The agent evaluates whether a given account is a high-fit prospect for our product, producing a score from 1-5 and a plain-language explanation of the primary fit signals and disqualifiers observed."

The strong version names the output format, the evaluation criteria, and the reasoning requirement. Everything in the context should serve that definition.

---

## Step 2: Identify the signal sources

List every data source or signal type the agent will have access to when making its evaluation. For each source, write one sentence about what it tells you and what it does not tell you.

This step forces you to think about the information asymmetry the agent is operating under. What can it see? What can it not see? What signals are reliable? What signals are proxies that require interpretation?

**Format:**

| Signal | What it tells you | What it does not tell you |
|---|---|---|
| Job postings | Hiring priorities and technology investments | Whether the initiative is funded or approved |
| Recent funding | Growth trajectory | Whether the problem your product solves is on their roadmap |
| Product reviews | User sentiment about specific pain points | Decision-maker awareness of those pain points |

Writing this table before writing context prevents a common failure: treating all signals as equally reliable and letting noisy signals override meaningful ones.

---

## Step 3: Define what good looks like — from the expert, not the model

Find the human who knows this domain best. Ask them to score 10-15 real examples and explain their reasoning out loud. Record or take detailed notes.

What you are listening for:

- The vocabulary they use to describe fit signals (use their words, not your assumptions)
- The distinctions they make that you would not have anticipated
- The signals they explicitly downweight or ignore
- The failure modes they have seen — cases where something looked like a fit signal but was not

This step is not optional. Context written without grounding in expert judgment produces confident-sounding outputs that reflect the writer's assumptions rather than the domain's reality. The model will faithfully execute whatever the context tells it. Make sure the context reflects what an expert would tell it.

---

## Step 4: Write the context in layers

Structure your context in three layers, in this order:

**Layer 1: Domain framing**
What world is this agent operating in? What are the fundamental concepts it needs to understand to reason correctly? This is not a product pitch or a company description — it is a domain orientation that gives the agent the conceptual vocabulary it needs.

Keep this concise. Aim for 150-300 words. If it is longer, you are probably including information that belongs in Layer 2 or Layer 3.

**Layer 2: Evaluation criteria**
What should the agent be looking for? List the primary fit signals, the disqualifying signals, and the nuances that distinguish strong signals from weak proxies. Be explicit about priority: which criteria matter most, which are secondary, and which are nice-to-have.

Use your expert interview notes here. If the expert said something specific and precise, use their framing — it is more reliable than paraphrasing.

**Layer 3: Output requirements**
What should the agent produce, and in what format? Be specific about structure, length, required fields, and what should appear in the reasoning explanation. If you want the agent to cite specific evidence for its score, say so explicitly. If you want it to identify the single most important signal, say so.

---

## Step 5: Write explicit failure mode guidance

For every common error pattern you identified in the expert interview, write a short explicit instruction that addresses it directly.

**Examples of failure mode guidance:**

> "Do not interpret the absence of visible pain signals as evidence of low fit. Many high-fit accounts have not yet publicly articulated the problem. Evaluate presence of fit signals, not absence of pain."

> "Do not award high scores based on company size alone. A large company with no signals of relevant initiative is not a high-fit prospect — it is a large company."

> "If you observe conflicting signals — for example, a job posting that suggests relevant initiative alongside a recent leadership change that might reset priorities — note the conflict explicitly rather than resolving it in one direction."

Failure mode guidance is the difference between a context that produces reliable outputs and one that produces confident outputs. The model will not surface these ambiguities on its own unless you tell it to.

---

## Step 6: Review for these common context errors before testing

**Redundancy without hierarchy.** Repeating the same information in multiple places without establishing which version takes priority. The model may weight redundant content differently than you intend. If something is important, say it once clearly and mark it as primary.

**Abstract criteria.** Evaluation criteria that sound meaningful but give the model no basis for a concrete judgment. "Strong market position" is abstract. "Category leader by revenue in their primary vertical, with documented customer expansion beyond their founding geography" is concrete.

**Missing vocabulary.** Domain-specific terms the model may not interpret correctly without definition. If your domain uses terms that have a specific meaning different from their general usage, define them explicitly.

**Scope creep.** Context that asks the agent to consider things outside the job definition written in Step 1. Every sentence in the context should serve that job definition. Remove anything that does not.

**Implicit prioritization.** Context that lists criteria without indicating which ones matter most. The model will make its own prioritization decisions if you do not make them for it. Be explicit.

---

## What to do before you ship

Write three test cases before running the context on real data:

1. A clear high-fit case — an account that should score high by any reasonable interpretation
2. A clear low-fit case — an account that should score low by any reasonable interpretation
3. An ambiguous case — an account where a reasonable expert might disagree

Run all three. Read the outputs and explanations carefully. If the agent gets the clear cases wrong, the context has a structural problem. If it handles the clear cases correctly but produces a poor explanation on the ambiguous case, the failure mode guidance in Step 5 needs more work.

Do not run the context on a large dataset until it handles all three test cases correctly.

---

## See also

- [Context Validation & Iteration](../context-validation-skill/) — how to test systematically, measure alignment against expert judgment, and manage context versions
