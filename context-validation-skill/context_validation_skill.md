# Skill: Context Validation & Iteration

## What this skill is

Writing context is the first half of the work. The second half is knowing whether it is working — and if not, why not and how to fix it.

This skill covers how to test AI agent context quality systematically, measure alignment against expert judgment, classify failure modes so you can fix the right thing, and manage context versions so improvements are traceable and reversible.

---

## The core principle

**Validate against expert judgment, not model confidence.**

A model that produces high-confidence outputs is not necessarily producing correct outputs. Confidence measures how certain the model is given its context. It does not measure whether the context is right.

The only reliable validation signal is agreement with a domain expert who has scored the same cases independently. Everything else — output consistency, response fluency, internal logical coherence — is a proxy that can mislead you.

---

## Step 1: Build a validation set before you run production data

A validation set is a curated collection of real cases with known correct answers. The expert has already scored these cases and explained their reasoning. You use this set to measure how well your context reproduces expert judgment.

**Minimum viable validation set: 15-25 cases**

The set should include:
- Clear high-fit cases (5-8): cases the expert scores confidently in one direction
- Clear low-fit cases (5-8): cases the expert scores confidently in the other direction
- Ambiguous cases (5-8): cases where the expert acknowledges genuine uncertainty or conflict

If your validation set only contains clear cases, you will not discover the failure modes that matter most — the edge cases where the context breaks down.

**How to build it:**

Sit with the expert and review real accounts together. Ask them to score each one and explain their reasoning out loud. For ambiguous cases, ask them what additional information would change their score. Record everything. The explanations are as valuable as the scores — they tell you what the expert is actually looking at.

---

## Step 2: Define your alignment metric before you run the test

Decide in advance how you will measure alignment. The most useful metric depends on your output format.

**For scored outputs (e.g., 1-5 scale):**

Exact match rate: percentage of cases where the agent's score matches the expert's score exactly.
Adjacent match rate: percentage of cases where the agent's score is within one point of the expert's score.
Directional alignment: percentage of cases where agent and expert agree on direction (high vs. low fit) even if the exact score differs.

**For binary outputs (e.g., qualified / not qualified):**

Agreement rate: percentage of cases where agent and expert make the same binary call.
False positive rate: cases the agent qualifies that the expert would not.
False negative rate: cases the agent does not qualify that the expert would.

Decide your target alignment threshold before testing. A useful starting point: exact match on clear cases should be above 80% before you run any ambiguous cases. If you are below that on clear cases, the context has a structural problem that needs to be fixed first.

---

## Step 3: Run the validation set and read every output

Do not skim. Read every explanation the agent produces for every case in your validation set.

You are looking for three things:

**1. Score misalignment**
Cases where the agent's score does not match the expert's. Mark each one and note the direction of the error — did the agent score too high or too low?

**2. Correct score, wrong reasoning**
Cases where the agent's score matches the expert's but the explanation cites the wrong signals. This is a dangerous failure mode because it looks like success. If the agent is arriving at the right answer for the wrong reasons, it will fail unpredictably on cases that look similar but have different underlying signals.

**3. Unexplained confidence**
Cases where the agent expresses high confidence but the evidence in the explanation is thin or circular. Look for explanations that restate the score without actually citing evidence, or that cite signals not present in the input data.

---

## Step 4: Classify every failure before fixing anything

For each case where the agent failed, classify the failure type before changing the context. Fixing the wrong thing is worse than fixing nothing — it can introduce new failure modes while masking the original one.

**Failure mode taxonomy:**

| Type | Description | Fix location |
|---|---|---|
| Missing signal | Agent does not have access to information needed to score correctly | Data layer — add the signal to the input |
| Misweighted signal | Agent has the right signals but weights them incorrectly | Layer 2 of context — add explicit prioritization |
| Missing failure mode guidance | Agent makes an error you anticipated but did not write guidance for | Layer 3 of context — add explicit failure mode instruction |
| Vocabulary mismatch | Agent interprets a domain term differently than the expert intends | Layer 1 of context — add explicit definition |
| Scope error | Agent considers information outside its defined job | Job definition and Layer 3 — tighten scope |
| Structural context error | Agent's output structure does not match the required format | Layer 3 of context — clarify output requirements |

Do not write a new version of the context until you have classified every failure from the current version. This prevents the most common iteration mistake: changing multiple things at once and not knowing which change fixed which problem.

---

## Step 5: Fix one failure mode at a time

Change one thing per version. Test the full validation set after each change. Record the results.

This discipline is slower than making multiple changes at once but produces far more reliable contexts over time because you know exactly what each change did.

**Version log format:**

```
Version: v2
Change: Added explicit failure mode guidance for absence-of-pain cases
Rationale: v1 was systematically downscoring high-fit accounts with low visible pain signals
Exact match (clear cases): 71% → 84%
Adjacent match (all cases): 78% → 86%
Remaining failures: [list]
```

Keep this log in the repository. It is the institutional memory of what the context has learned.

---

## Step 6: Re-run expert alignment after every major model or context change

Context that was well-calibrated against one model version may not be calibrated against a newer version. The model's interpretation of the same context can shift meaningfully across versions.

When to re-run validation:

- When the underlying model version changes
- When you make a substantive change to Layer 1 (domain framing) of the context
- When you add or remove a major signal source from the input data
- When the expert updates their scoring criteria for any reason

Re-validation is not a sign that something went wrong. It is standard operating procedure for any production AI system.

---

## Common iteration mistakes

**Making changes based on a single failure case.** One bad output is not a pattern. Classify failures across the full validation set before changing anything.

**Removing context to fix a specific error.** If the agent is making a specific error, the instinct is to remove the context element that seems responsible. This often makes things worse. The error is usually caused by missing guidance, not by too much guidance. Add the right instruction rather than removing the wrong one.

**Not reading the explanations.** Scores without explanations tell you what the agent decided. Explanations tell you why. The why is where the diagnostic information lives.

**Chasing 100% alignment.** Perfect alignment with expert judgment is not a realistic target and not the right target. Experts disagree with themselves on edge cases. A context that reaches 85-90% exact alignment on clear cases and 75-80% on ambiguous cases is performing well. The remaining gap is often irreducible without more information in the input data.

**Skipping re-validation after model updates.** This is the most common production failure. A context that was working last month may not be working today if the underlying model has changed. Build re-validation into your routine.

---

## What good looks like

A mature, well-validated context has:

- A version log with at least 3-5 iterations showing measurable improvement
- Alignment rates documented for each version across clear and ambiguous cases
- A classified failure log that names the specific failure modes that have been addressed
- Explicit failure mode guidance in the context for every failure type that has appeared more than once
- A re-validation schedule tied to model updates and data changes

When you can show this to a stakeholder — expert, product manager, or executive — they can see the work. They can see that the system was not just shipped and left alone. They can see that someone is responsible for its quality.

That visibility is how AI systems earn trust.

---

## See also

- [Context Writing for AI Agents](../context-writing-skill/) — the methodology for writing context before you test it
