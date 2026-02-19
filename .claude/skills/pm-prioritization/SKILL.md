---
name: pm-prioritization
description: "Prioritize product work using RICE, Kano, Value/Effort, and Shape Up appetite. Make defensible decisions about what to build next."
user-invocable: true
argument-hint: "[list of features/initiatives to prioritize or prioritization challenge]"
---

# Prioritization Frameworks

Help the user decide what to build next using structured, transparent frameworks that create alignment.

## When to Use

- Backlog is overflowing and the team needs focus
- Stakeholders disagree on what to build next
- Need a defensible rationale for roadmap decisions
- Evaluating whether a new opportunity is worth pursuing
- Quarterly or sprint planning sessions

## Step 1: Start with Value vs Effort

The simplest prioritization — plot initiatives on a 2x2:

```
        High Value
            │
   BIG BETS │ QUICK WINS ← Do first
            │
────────────┼────────────
            │
  AVOID     │ FILL-INS
            │
        Low Value
   High Effort    Low Effort
```

**Quick exercise:** List your top 10 ideas. Place each on the grid. Do Quick Wins first, plan Big Bets, fill gaps with Fill-ins, eliminate Avoid.

## Step 2: Score with RICE

For a more rigorous comparison, score each initiative:

**RICE Score = (Reach x Impact x Confidence) / Effort**

| Component | What It Measures | How to Score |
|-----------|-----------------|-------------|
| **Reach** | Users affected per quarter | Actual number (e.g., 5,000 users/quarter) |
| **Impact** | Degree of change per user | 3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal |
| **Confidence** | How sure are you? | 100% = high evidence, 80% = some data, 50% = gut feeling |
| **Effort** | Person-months to build | Estimated by engineering (e.g., 2 person-months) |

### Worked Example

| Initiative | Reach | Impact | Confidence | Effort | RICE Score |
|-----------|-------|--------|------------|--------|------------|
| Onboarding redesign | 8,000 | 2 | 80% | 3 | 4,267 |
| Dark mode | 2,000 | 0.5 | 100% | 1 | 1,000 |
| API v2 | 500 | 3 | 50% | 4 | 188 |
| Search filters | 6,000 | 1 | 80% | 2 | 2,400 |

**Priority order:** Onboarding redesign → Search filters → Dark mode → API v2

### Grounding Confidence (Best to Worst Sources)
1. User interviews (if done well)
2. A/B test results
3. Cohort analysis
4. Segmentation analysis
5. Case studies from competitors
6. Expert opinions (least reliable)

## Step 3: Assess Customer Delight with Kano

Categorize each feature by its impact on satisfaction:

| Category | If Present | If Absent | Example |
|----------|-----------|-----------|---------|
| **Must-Have** | No extra satisfaction | Dissatisfaction | Login works, data doesn't disappear |
| **Performance** | More = more satisfied | Less = less satisfied | Faster load times, more storage |
| **Delighter** | Unexpected joy | No disappointment | AI suggestions, delightful animations |

### Kano Survey Method
Ask users two questions per feature:
1. "How would you feel if [feature] existed?" (Functional)
2. "How would you feel if [feature] did NOT exist?" (Dysfunctional)

**Prioritize:** Must-haves first → Performance features → Strategic Delighters.

## Step 4: Size Bets with Shape Up Appetite

From Basecamp's Shape Up methodology:

Instead of estimating how long something takes, decide how much time it's WORTH:

```
Appetite: How much time is this idea worth?
- Small batch: 1-2 weeks (for well-understood improvements)
- Big batch: 6 weeks max (for meaningful new features)
- If it's not worth 6 weeks, either scope it down or drop it.
```

**Shaping process:**
1. Set the appetite: "This is worth at most [X weeks]"
2. Shape the solution to fit the appetite (not the other way around)
3. Identify rabbit holes: risks that could blow the budget
4. Define what's in and what's out (explicit boundaries)

**Key insight:** Don't ask "how long will this take?" Ask "how much is this worth to us?" Then shape the solution to fit.

## Step 5: Apply ReCURS for Strategic Initiatives

For org-level prioritization, use ReCURS (richer than RICE):

| Component | Question | Why It Matters |
|-----------|----------|---------------|
| **Re**ward | Does this add step-change to the org's key reward function? | Org-level impact, not personal |
| **C**ost | How much effort? (function of adjacency to existing value chain) | Total value chain cost |
| **U**rgency | Why now? Consumer/tech/regulation trends | Missing from RICE |
| **R**isk | Will people buy it? Can we build it? | Market + tech risk |
| **S**uccess | Why us? What's our right to win? | Competitive advantage |

## Which Framework to Choose

| Situation | Framework | Why |
|-----------|-----------|-----|
| Quick sprint planning | Value/Effort 2x2 | Fast, visual, gets team aligned |
| Comparing 10+ backlog items | RICE scoring | Quantitative, defensible, reduces bias |
| Deciding feature depth | Kano model | Distinguishes must-haves from delighters |
| Setting project scope | Shape Up appetite | Prevents scope creep, forces trade-offs |
| Strategic/org-level decisions | ReCURS | Captures urgency and right-to-win |
| Communicating to stakeholders | RICE + Value/Effort visual | Data + intuitive visual |

## Step 6: Communicate Decisions

### Saying No Gracefully
```
"Thank you for this suggestion. Here's how it scores against our current priorities:
- [Initiative]: RICE score [X] — addresses [Y users] with [Z impact]
- [Their suggestion]: RICE score [A] — addresses [B users] with [C impact]

We're prioritizing [initiative] this quarter because [reason].
We've added [their suggestion] to our backlog for [next review date]."
```

### Priority Stack Template
```
## Q[X] Priorities
### P0 — Must Ship (committed)
1. [Initiative] — [RICE: X] — [1-line rationale]

### P1 — Should Ship (planned)
2. [Initiative] — [RICE: X] — [1-line rationale]

### P2 — Could Ship (if capacity allows)
3. [Initiative] — [RICE: X] — [1-line rationale]

### Explicitly Not Doing
- [Declined idea] — [Why not now]
```

## Common Mistakes

1. **Prioritizing before scoping** — RICE scores change based on the solution. Scope first, prioritize after.
2. **Treating scores as absolute** — RICE is a conversation tool, not a decision machine. A score of 4,267 vs 4,200 is meaningless — they're tied.
3. **Only doing Quick Wins** — Teams that only do low-effort work never build anything transformative. Budget for Big Bets.
4. **HiPPO override** — If the Highest Paid Person's Opinion always wins, the framework is theater. Use data to challenge.
5. **Not re-evaluating** — Priorities change as you learn. Revisit quarterly at minimum.
6. **Prioritizing everything as P0** — If everything is high priority, nothing is. Max 2-3 P0 items per quarter.
