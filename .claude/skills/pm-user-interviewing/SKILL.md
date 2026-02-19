---
name: pm-user-interviewing
description: "Run effective user interviews using Mom Test, Five Questions, and Superhuman PMF Survey. Avoid bias, uncover real needs, and synthesize actionable insights."
user-invocable: true
argument-hint: "[interview goal or product context]"
---

# User Interviewing

Help the user plan, conduct, and synthesize user interviews that uncover real needs instead of collecting polite lies.

## When to Use

- Exploring a new problem space or market before building
- Validating whether a pain point is real and frequent
- Measuring product-market fit with existing users
- Understanding why users churn or don't activate
- Informing positioning, messaging, or pricing decisions

## Step 1: Define the Research Goal (GAPS Framework)

Ask the user for their research context, then structure using GAPS:

1. **Goal** — Use Bloom's Taxonomy verbs: Evaluate, Analyze, Describe, Identify. NOT "understand" or "explore." Max 3-5 goals.
2. **Approach** — Select method:
   - **Interviews**: Best for exploratory and evaluative research
   - **Surveys**: Best for validation and quantification (NOT for problem-finding)
   - **Usability testing**: Tests whether designs fit user mental models
3. **Preparation** — Define scope, plan interviews, determine sample size (6-8 per segment for saturation), recruit participants, set timeline.
4. **Synthesis** — Plan how you'll analyze and present findings.

## Step 2: Design Interview Questions

### The Mom Test (Rob Fitzpatrick)

Rules — ask about their life, not your idea:
- Talk about their life, not your idea
- Ask about specifics in the past, not opinions about the future
- Talk less, listen more

**Template:**
```
1. "Tell me about the last time you [did the thing you're exploring]."
2. "What was the hardest part about that?"
3. "Why was that hard?"
4. "What, if anything, have you done to try to solve this?"
5. "What don't you love about the solutions you've tried?"
```

### Bad vs Good Questions

| Bad (Leading/Speculative) | Good (Behavioral/Past) |
|---------------------------|----------------------|
| "Would you use an app that does X?" | "Have you ever searched for a solution to X?" |
| "How much would you pay for this?" | "What do you currently spend on solving this?" |
| "Do you think this is a good idea?" | "Tell me about the last time this problem cost you time or money." |
| "Would you recommend this to friends?" | "Have you ever told anyone about a tool you use for this?" |

### Five Useful Follow-ups
1. "Can you walk me through that step by step?"
2. "What happened next?"
3. "How did that make you feel?"
4. "If you could wave a magic wand, what would change?"
5. "Is there anything else I should have asked?"

## Step 3: Measure Product-Market Fit

### Superhuman PMF Survey (Sean Ellis)

Ask existing users: **"How would you feel if you could no longer use [product]?"**
- Very disappointed
- Somewhat disappointed
- Not disappointed

**Benchmark:** 40%+ "very disappointed" = strong PMF signal.

**What each answer tells you:**
- Q1 (disappointment): How far from PMF
- Q2 (who benefits): Potential new segments
- Q3 (what they love): What to double down on
- Q4 (how to improve): What to build next

**Pre-PMF action:** If below 40%, segment responses — find the sub-group with highest "very disappointed" and retarget to attract more users like them. Fastest path is retargeting, not feature building.

## Step 4: Avoid Bias

| Bias | Description | Mitigation |
|------|-------------|------------|
| Sampling bias | Non-representative sample | Recruit across segments proportionally |
| Survivorship bias | Only studying active users | Include churned/dropped users |
| Hawthorne effect | Behavior changes when observed | Use anonymous surveys where possible |
| Social desirability | Users give polite answers | Use Mom Test behavioral questions |
| Leading questions | Questions suggest the answer | Keep questions open-ended and neutral |
| Confirmation bias | Hearing what you want to hear | Have a neutral interviewer; separate research from pitch |

## Step 5: Synthesize Findings

### Atomic Research Method
1. Break each interview into individual observations ("nuggets")
2. Tag each nugget: segment, theme, sentiment, confidence
3. Cluster nuggets into themes using affinity mapping
4. Identify patterns: What themes appear across 3+ interviews?
5. Prioritize insights by frequency x severity

### Output Template
```
## Research Summary
- **Goal:** [What we set out to learn]
- **Method:** [N interviews across M segments]
- **Key Findings:**
  1. [Finding + supporting evidence + confidence level]
  2. [Finding + supporting evidence + confidence level]
  3. [Finding + supporting evidence + confidence level]
- **Implications for Product:** [What to build/change/stop]
- **Open Questions:** [What we still don't know]
```

## Which Method to Choose

| Situation | Method | Why |
|-----------|--------|-----|
| New problem space, no product | Mom Test interviews | Need to discover, not validate |
| Have product, measuring PMF | Sean Ellis survey + interviews | Quantify PMF, then dig into why |
| Testing a specific UI flow | Usability testing | Need to observe behavior, not opinions |
| Validating at scale after interviews | Survey with closed questions | Have hypotheses to quantify |
| Understanding churn | Exit interviews + behavioral data | Need both stated and observed reasons |

## Common Mistakes

1. **Pitching instead of listening** — If you talk more than 30% of the time, you're doing it wrong
2. **Asking hypotheticals** — "Would you use X?" tells you nothing. Ask about past behavior.
3. **Too small a sample** — 2-3 interviews isn't research. Aim for 6-8 per segment.
4. **Only interviewing fans** — Survivorship bias. Include churned users and non-adopters.
5. **No synthesis** — Raw notes are not insights. Cluster, pattern-match, and prioritize.
6. **Skipping the "why"** — Surface-level answers hide the real insight. Always follow up with "why was that hard?"
