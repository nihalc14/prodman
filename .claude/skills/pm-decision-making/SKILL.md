---
name: pm-decision-making
description: "Make better product decisions using One-Way/Two-Way Doors, SPADE, 5 Whys, and RAPID. Match decision rigor to decision reversibility."
user-invocable: true
argument-hint: "[decision to make or problem to diagnose]"
---

# Decision Making Frameworks

Help the user classify, structure, and make high-quality product decisions with appropriate rigor.

## When to Use

- Facing a consequential product decision with multiple options
- Team is stuck in analysis paralysis or endless debate
- Need to diagnose root cause of a problem before deciding
- Want to establish a decision-making process for the team
- Post-decision: need to document and communicate rationale

## Step 1: Classify the Decision

### One-Way vs Two-Way Doors (Jeff Bezos)

```
TWO-WAY DOOR (Type 2)              ONE-WAY DOOR (Type 1)
─────────────────────               ─────────────────────
Reversible                          Irreversible or very costly to reverse
Decide quickly                      Decide carefully
Individual or small group           Broad stakeholder input
Bias toward action                  Bias toward analysis
80% confidence is enough            Seek 90%+ confidence

Examples:                           Examples:
- UI copy changes                   - Pricing model overhaul
- A/B test variants                 - Platform architecture choice
- New dashboard feature             - Acquiring a company
- Hiring a contractor               - Killing a product line
- Changing onboarding flow          - Signing exclusive partnership
```

**Default:** Treat every decision as a Two-Way Door unless there's clear evidence it's a One-Way Door. Most teams over-index on rigor for reversible decisions.

## Step 2: Choose a Framework

### For Quick Decisions (Two-Way Doors)

**The 10/10/10 Rule:**
Ask yourself: How will I feel about this decision in 10 minutes? 10 months? 10 years?

**70% Rule:**
If you have 70% of the information you wish you had, decide. Waiting for 90% means you're too slow. Use for most operational and product decisions.

### For Complex Decisions: SPADE Framework

**S — Setting:** Define the context.
```
- What decision needs to be made?
- By when?
- What constraints exist? (timeline, budget, resources, dependencies)
- What happens if we don't decide? (cost of delay)
```

**P — People:** Assign clear roles.
```
- Approver: [Name] — Has final authority, one person only
- Responsible: [Name] — Drives the process, makes recommendation
- Consulted: [Names] — Provide input, not a vote
- Informed: [Names] — Need to know the outcome
```

**A — Alternatives:** List all options including "do nothing."
```
| Option | Pros | Cons | Reversibility | Cost |
|--------|------|------|---------------|------|
| Option A | ... | ... | High/Low | ... |
| Option B | ... | ... | High/Low | ... |
| Do nothing | ... | ... | N/A | ... |
```

**D — Decide:** Make the call.
- The Responsible person presents their recommendation with rationale
- Consulted parties provide input
- The Approver makes the final decision
- Once decided, everyone commits (disagree and commit)

**E — Explain:** Document and communicate.
```
## Decision Record
- **Decision:** [What was decided]
- **Date:** [When]
- **Approver:** [Who]
- **Context:** [Why this decision was needed]
- **Options Considered:** [Brief list]
- **Rationale:** [Why this option won]
- **Expected Outcome:** [What success looks like]
- **Review Date:** [When to revisit]
```

### For Root Cause Analysis: 5 Whys

Start with the problem and ask "why" repeatedly:

```
Problem: Conversion rate dropped 15% last week.
Why? → Fewer users completing the checkout flow.
Why? → Users are abandoning at the payment step.
Why? → A new payment provider integration is returning errors for 8% of cards.
Why? → The integration wasn't tested with international card types.
Why? → Our test suite only covers US card formats.

Root cause: Test coverage gap for international payments.
Action: Add international card test cases; roll back to previous provider.
```

**Rules:**
- Go at least 5 levels deep
- Stay factual — each "why" must be verifiable
- Branch when there are multiple causes at any level
- Stop when you reach something you can directly fix

### For Organizational Decisions: RAPID

| Role | Responsibility |
|------|---------------|
| **R**ecommend | Proposes a course of action with analysis |
| **A**gree | Must agree for the decision to proceed (has veto power) |
| **P**erform | Executes the decision once made |
| **I**nput | Provides information and analysis (but no vote) |
| **D**ecide | Has final authority; makes the call |

**Key:** Only ONE person should be the Decider. Multiple Deciders = no decision.

## Step 3: Address Cognitive Biases

| Bias | How It Distorts Decisions | Mitigation |
|------|--------------------------|------------|
| Sunk cost fallacy | "We've invested too much to stop" | Ask: "If we started from scratch today, would we make this choice?" |
| Anchoring | First number/option disproportionately influences | Present options simultaneously, not sequentially |
| Confirmation bias | Seeking evidence that supports your preference | Assign someone to argue the opposing case |
| Status quo bias | Preferring the current state because change is scary | Explicitly evaluate "do nothing" as an option |
| Groupthink | Team converges on consensus to avoid conflict | Have people write positions independently before discussion |
| Recency bias | Over-weighting recent events | Look at 6-12 month trends, not last week |

## Step 4: Disagree and Commit

After a decision is made:
1. Document the decision and rationale (SPADE "Explain" step)
2. Everyone commits to execution — even those who disagreed
3. Set a review date to revisit the decision with data
4. If new evidence emerges that changes the picture, reopen explicitly

**Template for disagreeing on record:**
```
"I disagree with this approach because [reason].
I believe [alternative] would be better because [evidence].
However, I commit to making [chosen approach] succeed.
Let's revisit on [date] to evaluate the outcome."
```

## Which Framework to Choose

| Situation | Framework | Time Required |
|-----------|-----------|--------------|
| Quick, reversible decision | 10/10/10 or 70% Rule | 5 minutes |
| Strategic decision with multiple stakeholders | SPADE | 1-2 hours |
| Problem diagnosis | 5 Whys | 30 minutes |
| Organizational decision with unclear authority | RAPID | 1 hour to set up |
| Deciding between two options | Pros/Cons + Reversibility check | 15 minutes |
| Bet sizing for new feature | Shape Up appetite | 30 minutes |

## Common Mistakes

1. **Treating Two-Way Doors as One-Way** — Most product decisions are reversible. Bias toward speed.
2. **Decision by committee** — "Let's get everyone's buy-in" is how decisions never get made. One Decider, always.
3. **No documentation** — If you don't write it down, you'll relitigate it in 3 months. Keep decision records.
4. **Shallow root cause analysis** — Stopping at the first "why" leads to treating symptoms, not causes.
5. **Consensus seeking** — Aiming for unanimous agreement delays decisions and produces mediocre compromises. Seek input, make a call, commit.
6. **Not setting review dates** — Every significant decision should have a "check back on [date]" to evaluate with real data.
7. **Analysis paralysis** — At 70% information, decide. The cost of delay usually exceeds the cost of being slightly wrong.
