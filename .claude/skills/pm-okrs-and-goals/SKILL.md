---
name: pm-okrs-and-goals
description: "Write and cascade OKRs that connect product strategy to measurable outcomes. Avoid common anti-patterns and align teams from vision to execution."
user-invocable: true
argument-hint: "[product/team context or OKR challenge]"
---

# OKRs & Goal Setting

Help the user write effective OKRs, cascade them across teams, and avoid the anti-patterns that make OKRs useless.

## When to Use

- Setting quarterly or annual product goals
- Aligning team OKRs to company strategy
- Reviewing and grading OKRs at end of quarter
- Translating product strategy into measurable outcomes
- Diagnosing why current goal-setting isn't working

## Step 1: Understand OKR Anatomy

### Objectives (Qualitative)
What you want to achieve. Inspiring, directional, memorable.

**Good:** "Make onboarding so smooth that new users get value in their first session."
**Bad:** "Increase activation rate by 15%." (That's a Key Result, not an Objective.)

### Key Results (Quantitative)
How you'll measure progress. Specific, measurable, time-bound.

**Good:** "Increase Day 1 activation rate from 32% to 45% by end of Q2."
**Bad:** "Improve onboarding." (That's an Objective, not a Key Result.)

### Template
```
Objective: [Inspiring, qualitative goal — 1 sentence]

KR1: [Metric] from [current baseline] to [target] by [date]
KR2: [Metric] from [current baseline] to [target] by [date]
KR3: [Metric] from [current baseline] to [target] by [date]
```

**Constraints:**
- 2-5 Key Results per Objective
- 2-4 Objectives per team per quarter
- Each KR has a baseline and a target (not just a target)

## Step 2: Write OKRs That Work

### Good vs Bad Key Results

| Bad KR (Task-Based) | Good KR (Outcome-Based) |
|---------------------|------------------------|
| "Launch new onboarding flow" | "Increase D1 activation from 32% to 45%" |
| "Ship 3 integrations" | "Increase integration adoption from 15% to 35% of active users" |
| "Write 10 blog posts" | "Increase organic signups from 200/week to 500/week" |
| "Reduce page load time" | "Reduce P95 page load from 4.2s to 1.5s" |
| "Hire 2 engineers" | "Increase team deployment velocity from 2/week to 5/week" |

### The Output vs Outcome Test
Ask: "If we accomplish this KR but the product doesn't improve, would we still be happy?"
- If yes → it's an output. Rewrite as an outcome.
- If no → it's an outcome. Keep it.

## Step 3: Connect Strategy to OKRs

### The Alignment Chain
```
Mission/Vision (why we exist)
    ↓
Company Strategy (where to play, how to win)
    ↓
Company OKRs (annual/quarterly)
    ↓
Team OKRs (quarterly)
    ↓
Individual OKRs (quarterly — optional)
    ↓
Roadmap & Sprint Goals (weekly execution)
```

### Cascading Template
```
COMPANY OBJECTIVE: Become the preferred analytics tool for mid-market SaaS

  PRODUCT TEAM OKR:
  Objective: Make first-time setup effortless
  KR1: Reduce median time-to-first-insight from 45 min to 10 min
  KR2: Increase 7-day retention from 40% to 55%
  KR3: Achieve NPS > 50 among users in first month

  ENGINEERING TEAM OKR:
  Objective: Build the fastest data pipeline in our category
  KR1: Reduce data sync latency from 15 min to <1 min
  KR2: Achieve 99.9% uptime (from 99.5%)

  MARKETING TEAM OKR:
  Objective: Own the "easy analytics" narrative
  KR1: Increase organic traffic from 50K to 100K monthly visitors
  KR2: Publish 3 customer case studies showing <10 min setup
```

### Alignment Check
For each team OKR, ask: "If we achieve this, does it directly contribute to the company OKR?" If the connection requires mental gymnastics, the OKR isn't aligned.

## Step 4: Set the Right Ambition Level

### Committed vs Aspirational

| Type | Expected Achievement | Scoring | When to Use |
|------|---------------------|---------|-------------|
| **Committed** | Must hit 100% | 1.0 = success, <1.0 = failure | Revenue targets, compliance, must-do |
| **Aspirational** | Expect to hit 60-70% | 0.7 = great, 1.0 = sandbagged | Growth, innovation, stretch goals |

**Google's guideline:** 70% achievement on aspirational OKRs = good performance. If you consistently hit 100%, you're sandbagging.

### Calibration Questions
- "Would achieving 70% of this KR still represent meaningful progress?" → If yes, it's a well-calibrated aspirational KR.
- "Is this KR achievable with our current approach, or does it require new thinking?" → Aspirational KRs should require new approaches.

## Step 5: Run the OKR Cadence

### Quarterly Cycle
```
Week 1-2: Draft OKRs (PM + team leads)
Week 2-3: Align with cross-functional partners
Week 3: Present to leadership, finalize
Weeks 4-12: Execute, with weekly check-ins
Week 13: Grade + retrospective

Weekly Check-in Template:
- Confidence level for each KR: [On track / At risk / Off track]
- What changed this week?
- What's blocking progress?
- Any KRs to adjust? (Mid-quarter adjustment is OK with justification)
```

### Grading Template
```
## Q[X] OKR Retrospective

Objective: [Statement]

| Key Result | Target | Actual | Score | Notes |
|-----------|--------|--------|-------|-------|
| KR1 | [target] | [actual] | [0.0-1.0] | [context] |
| KR2 | [target] | [actual] | [0.0-1.0] | [context] |
| KR3 | [target] | [actual] | [0.0-1.0] | [context] |

Overall Objective Score: [average of KR scores]

What Worked:
- [Insight]

What Didn't Work:
- [Insight]

Carry Forward to Next Quarter:
- [Unfinished KR or new objective]
```

## Step 6: Align OKRs to Product Stage

| Product Stage | OKR Focus | Example Objective |
|--------------|-----------|-------------------|
| Pre-PMF | PMF signals, retention | "Validate that [segment] loves our core workflow" |
| Early Growth | Activation, habit formation | "Make the first-run experience so good that users come back on Day 7" |
| Growth | Scalable acquisition, expansion | "Build a self-serve growth engine that compounds monthly" |
| Scale | Efficiency, revenue, moats | "Increase net revenue retention to 120%+ through expansion" |

## OKRs vs KPIs

| | OKRs | KPIs |
|--|------|------|
| Purpose | Drive change and improvement | Monitor ongoing health |
| Timeframe | Quarterly (time-bound) | Continuous (always-on) |
| Ambition | Stretch goals (70% = good) | Thresholds (maintain above X) |
| Example | "Increase D7 retention from 40% to 55%" | "D7 retention stays above 35%" |

**Use both:** KPIs as guardrails (health metrics), OKRs as accelerators (improvement targets).

## Common Anti-Patterns

1. **Task-based KRs** — "Ship feature X" is a task, not a result. Ask "what changes when we ship X?" and measure that.
2. **Too many OKRs** — 8 objectives with 5 KRs each = 40 metrics to track = no focus. Max 3-4 objectives, 2-4 KRs each.
3. **Sandbagging** — Teams set easy targets to look good. If you always hit 100%, targets aren't ambitious enough.
4. **OKRs as performance reviews** — Using OKR scores for bonuses/promotions incentivizes sandbagging. Keep OKRs separate from evaluation.
5. **No baseline** — "Increase activation" to what? From what? Every KR needs a current baseline measured before the quarter starts.
6. **Set and forget** — OKRs without weekly check-ins are just a document. Review confidence weekly, adjust if needed.
7. **Individual OKRs for everything** — Not every person needs individual OKRs. Team OKRs are often sufficient and encourage collaboration.
