---
name: pm-product-launch
description: "Plan and execute product launches using launch tiers, beta strategies, and cross-functional playbooks. From MVP validation to coordinated rollout."
user-invocable: true
argument-hint: "[product/feature to launch or launch challenge]"
---

# Product Launch

Help the user plan, execute, and measure product launches — from tier classification through coordinated rollout to post-launch iteration.

## When to Use

- Planning a new product or major feature launch
- Defining MVP scope and validation strategy
- Coordinating cross-functional launch execution
- Building a beta program or early access strategy
- Post-launch: evaluating results and planning iteration

## Step 1: Classify Launch Tier

Not all launches deserve the same effort. Classify first:

| Tier | What It Is | Marketing Effort | Examples |
|------|-----------|-----------------|---------|
| **Tier 1** | New product or strategic shift | Full campaign: press, blog, email, social, events | New product line, platform redesign, new market entry |
| **Tier 2** | Significant feature | Blog post, in-app announcement, email to relevant segment | Major feature, new integration, pricing change |
| **Tier 3** | Improvement or minor feature | Release notes, changelog, in-app tooltip | Bug fix, UI improvement, performance upgrade |

**Decision template:**
```
Feature: [Name]
Revenue impact: [High/Medium/Low]
User behavior change: [Significant/Moderate/Minimal]
External visibility: [Press-worthy/Blog-worthy/Changelog-only]
→ Launch Tier: [1/2/3]
```

## Step 2: Define the MVP

### MVP Formula
```
MVP = Sharpness(positioning) x Min(risk) x Max(value) x Min(time, cost)
```

An MVP is NOT a scope-reduced feature. It's the smallest thing that tests the riskiest hypothesis.

### Rank Your Risks

| Risk Category | Question | Validation Method |
|--------------|----------|-------------------|
| Problem risk | Does this problem exist? | User interviews |
| Segment risk | Do enough people have it? | Survey, market sizing |
| Value risk | Is our solution better than alternatives? | Prototype testing |
| Feasibility risk | Can we actually build it? | Technical spike |
| Advantage risk | Can competitors copy us easily? | Moat analysis |
| Growth risk | Can we acquire users profitably? | Landing page test |
| Business model risk | Will people pay enough? | Pre-commitment, WTP survey |

**Test the RISKIEST hypothesis first.** Don't build the whole product to discover nobody has the problem.

### 5 Validation Methods

| Method | Best For | Time | Cost |
|--------|---------|------|------|
| Working prototype | Usability risk | 1-2 weeks | Low (AI-built) |
| Landing page | Demand risk (new ideas) | 2-3 days | Very low |
| Fake door test | Feature demand (existing product) | 1-2 days | Minimal |
| Wizard of Oz | Complex/AI products | 2-4 weeks | Medium |
| Pre-commitment | Hardware, high-investment products | 2-4 weeks | Low |

## Step 3: Build the Beta Strategy

### Beta Program Design
```
Beta Type: [Closed/Open/Invite-only]
Size: [Number of users] (aim for 50-200 for qualitative + quantitative signal)
Duration: [2-6 weeks typical]
Selection Criteria: [Power users / target segment / diverse mix]

Feedback Channels:
- In-app feedback widget: [Yes/No]
- Weekly survey: [Yes/No]
- Interview slots: [N users/week]
- Bug reporting: [Channel]

Success Criteria to Exit Beta:
- [ ] Core flow completion rate > [X%]
- [ ] No P0 bugs for [N] consecutive days
- [ ] NPS/CSAT above [threshold]
- [ ] [N] users successfully completed [key action]
```

## Step 4: Create the Launch Plan

### Launch Plan Template

```
## Launch Overview
- **Feature:** [Name]
- **Tier:** [1/2/3]
- **Launch Date:** [Date]
- **Owner:** [PM Name]
- **Goal:** [Specific, measurable goal]

## Positioning & Messaging
- **One-liner:** [What it is in one sentence]
- **Key benefit:** [Primary value for target user]
- **Target audience:** [Specific segment]
- **NOT for:** [Who this isn't aimed at]

## Launch Checklist

### Pre-Launch (T-2 weeks)
- [ ] Feature complete and QA'd
- [ ] Beta feedback incorporated
- [ ] Support documentation written
- [ ] Sales team briefed (if B2B)
- [ ] Marketing materials ready (blog, email, social)
- [ ] Analytics and tracking verified
- [ ] Rollback plan documented

### Launch Day (T-0)
- [ ] Feature flag flipped / deploy completed
- [ ] Blog post published
- [ ] Email sent to [segment]
- [ ] Social media posts scheduled
- [ ] In-app announcement enabled
- [ ] War room / monitoring channel active

### Post-Launch (T+1 to T+4 weeks)
- [ ] Daily metric monitoring (first week)
- [ ] User feedback collection
- [ ] Bug triage and hotfix process
- [ ] Week 1 launch report
- [ ] Month 1 launch retrospective
```

## Step 5: Coordinate Cross-Functionally

### RACI for Launch

| Task | PM | Eng | Design | Marketing | Sales | Support |
|------|-----|-----|--------|-----------|-------|---------|
| Feature readiness | A | R | C | I | I | I |
| Marketing materials | C | I | C | R | I | I |
| Sales enablement | A | I | I | C | R | I |
| Support documentation | C | C | I | I | I | R |
| Launch decision | R/A | C | C | C | C | C |
| Metric monitoring | R | C | I | C | I | I |

R = Responsible, A = Accountable, C = Consulted, I = Informed

## Step 6: Measure Launch Success

### Launch Metrics by Tier
- **Tier 1:** Awareness (press, traffic), Adoption (signups, activation), Revenue (ARR, upgrades)
- **Tier 2:** Feature adoption rate, retention impact, in-context NPS
- **Tier 3:** Usage rate, support ticket reduction

### Launch Report Template
```
Feature: [Name] | Launch Date: [Date] | Goal: [Goal] | Result: [Result]
Key Metrics: [Metric → Target → Actual → Hit/Miss]
What Worked: [...] | What Didn't: [...] | Next Steps: [...]
```

## Which Framework to Choose

| Situation | Approach |
|-----------|----------|
| Brand new product | Full MVP validation → Beta → Tier 1 launch |
| Major feature for existing product | Beta with power users → Tier 2 launch |
| Incremental improvement | No beta needed → Tier 3 launch |
| High-risk feature (new market) | Fake door test → Wizard of Oz → Beta → Launch |
| Enterprise B2B feature | Sales enablement focus → Controlled rollout → Tier 2 |

## Common Mistakes

1. **Launching without a hypothesis** — Every launch should test a belief about user behavior. Define success before shipping.
2. **Same playbook for every launch** — A Tier 3 doesn't need a press release. A Tier 1 shouldn't be "just ship it."
3. **Ignoring support and sales** — Features that surprise support teams create bad customer experiences. Brief them early.
4. **Big bang launches** — Progressive rollout (10% → 50% → 100%) catches issues before they affect everyone.
5. **No rollback plan** — Before launching, document exactly how to undo the change if things go wrong.
6. **Declaring victory too early** — Week 1 metrics are often inflated by novelty. Wait for the retention curve to flatten (4-6 weeks).
