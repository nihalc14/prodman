---
name: pm-metrics-frameworks
description: "Define and structure product metrics using North Star, AARRR, metric trees, and Growth Levers Diagrams. Measure what matters and avoid vanity metrics."
user-invocable: true
argument-hint: "[product context or metrics challenge]"
---

# Metrics Frameworks

Help the user define the right metrics, build metric trees, and create dashboards that drive decisions.

## When to Use

- Defining the North Star Metric for a product or team
- Building a metric tree that connects daily work to business outcomes
- Setting up AARRR funnel metrics for a startup
- Diagnosing a metric drop (root cause analysis via GLD)
- Designing a product health dashboard

## Step 1: Define the North Star Metric

A single metric that captures the core value your product delivers. Use these 6 criteria:

| Criterion | Question | Bad Example | Good Example |
|-----------|----------|-------------|-------------|
| Customer value | Does it reflect value users receive? | Revenue | Nights booked (Airbnb) |
| Leading indicator | Does it predict future business outcomes? | Total signups | Weekly active users |
| Measurable | Can you accurately track it? | "User happiness" | NPS score |
| Right frequency | Does it match your product's natural cadence? | Annual metric for daily product | DAU for social app |
| Clear meaning | Can everyone understand it? | Composite score of 5 metrics | Messages sent (Slack) |
| Hard to game | Does gaming it still create value? | Page views (inflatable) | Qualified conversations |

### NSM by Product Type

| Product Type | Value Type | NSM Examples |
|-------------|-----------|-------------|
| **Attention** (social, media) | Time & engagement | DAU, time spent, content consumed |
| **Transaction** (marketplace, ecommerce) | Transactions completed | GMV, bookings, orders |
| **Productivity** (tools, SaaS) | Tasks completed | Projects created, documents shared |

### Template
```
Our North Star Metric is [metric name].
It measures [what it captures].
We chose it because [connects to customer value + business outcomes].
Our current baseline is [number] and our target is [number] by [date].
```

## Step 2: Build a Metric Tree (Growth Levers Diagram)

Decompose the NSM into actionable component levers:

### Process
1. Start with NSM at the top
2. Break into multiplicative components
3. Keep decomposing until you reach directly actionable levers
4. Consider all functions: Product, Marketing, Sales, Support

### Example: E-commerce GMV
```
GMV (NSM)
├── # Buyers
│   ├── New Buyers
│   │   ├── Visitors (marketing, SEO, ads)
│   │   └── Visitor → Buyer conversion (onboarding, UX)
│   └── Returning Buyers
│       ├── D30 retention rate (engagement, habit)
│       └── Reactivated buyers (email, push, incentives)
└── Revenue per Buyer
    ├── Orders per Buyer
    │   ├── Purchase frequency (habit loops, triggers)
    │   └── Cross-category adoption (recommendations)
    └── Average Order Value
        ├── Items per order (bundles, upsells)
        └── Price per item (pricing, mix shift)
```

### Example: SaaS Product
```
Monthly Active Accounts (NSM)
├── New Accounts Activated
│   ├── Signups (acquisition channels)
│   └── Signup → Activation rate (onboarding, TTV)
├── Retained Accounts
│   ├── M1 retention (initial value delivery)
│   └── M6+ retention (habit, switching costs)
└── Reactivated Accounts
    └── Win-back campaigns (email, in-app)
```

## Step 3: Structure with AARRR (Pirate Metrics)

Track the customer lifecycle through 5 stages:

| Stage | Question | Example Metric | Counter-Metric |
|-------|----------|---------------|----------------|
| **Acquisition** | How do users find us? | Signups per channel | CAC per channel |
| **Activation** | Do they have a great first experience? | % completing core action in Day 1 | Time to value |
| **Retention** | Do they come back? | D7, D30 retention | Churn rate |
| **Revenue** | Do they pay? | Conversion to paid, ARPU | LTV:CAC ratio |
| **Referral** | Do they tell others? | Invite rate, viral coefficient | Referral quality |

### Where to Focus by Stage

| Company Stage | Primary Focus | Why |
|--------------|--------------|-----|
| Pre-PMF | Retention | If users don't stay, nothing else matters |
| Early growth | Activation | Biggest drop-off is usually signup → value |
| Growth | Acquisition + Revenue | Scale what's already working |
| Scale | Revenue + Referral | Optimize unit economics and viral loops |

## Step 4: Set Counter-Metrics

Every primary metric needs a guardrail to prevent gaming:

| Primary Metric | Counter-Metric | Why |
|---------------|----------------|-----|
| Signup conversion | Activation rate | Don't remove friction that qualifies users |
| DAU | Session quality (actions/session) | Don't inflate DAU with empty visits |
| Feature adoption | Task completion rate | Don't push users to features that confuse them |
| Revenue per user | Churn rate | Don't extract value at the cost of retention |
| Support ticket resolution time | CSAT per ticket | Don't rush closures at cost of quality |

## Step 5: Diagnose Metric Drops (RCA via GLD)

When a metric drops, use the metric tree to find the root cause:

### Process
1. Identify which top-level metric dropped
2. Walk down the metric tree — which branch dipped?
3. Keep drilling until you find the specific lever
4. Verify with data (not assumptions)
5. Check for external factors (seasonality, competitor launch, outage)

### Worked Example
```
Problem: Weekly Active Users dropped 12% this month.

WAU
├── New Users: ✅ Flat (no acquisition problem)
├── Returning Users: ❌ Down 15%
│   ├── D7 Retention: ❌ Down from 45% → 38%
│   │   ├── Onboarding completion: ✅ Stable
│   │   └── Core action in D2-D7: ❌ Down 20%
│   │       └── Root cause: New update moved core action behind
│   │           an extra click. Engagement dropped because Ability
│   │           decreased (B=MAT framework).
│   └── D30 Retention: ✅ Stable (long-term users unaffected)
└── Reactivated Users: ✅ Flat

Action: Revert the UI change; test alternative with A/B.
```

## Step 6: Build the Dashboard

### Product Health Dashboard Template
```
## Real-Time (check daily)
- NSM current value + trend
- Error rate / uptime
- Support ticket volume

## Weekly Review
- AARRR funnel metrics (with week-over-week change)
- Top 3 GLD levers (with trends)
- Feature adoption for recent launches
- Counter-metrics

## Monthly Review
- Cohort retention curves
- Revenue metrics (MRR, ARPU, expansion/contraction)
- NPS/CSAT trends
- Experiment results summary
```

### CMGR Formula (Compound Monthly Growth Rate)
```
CMGR = (Last Month / First Month)^(1/n) - 1
```
Use to normalize growth rates across different time periods.

## Which Framework to Choose

| Situation | Framework | Output |
|-----------|-----------|--------|
| Need one guiding metric | North Star (6 criteria) | Single aligned metric |
| Need full funnel visibility | AARRR | 5-stage dashboard |
| Need to decompose for teams | Metric Tree / GLD | Team-specific levers |
| Metric dropped, need diagnosis | RCA via GLD | Root cause + fix |
| Setting team OKRs | NSM + GLD levers as Key Results | Aligned OKRs |

## Common Mistakes

1. **Vanity metrics** — Total signups, page views, and app downloads only go up. They tell you nothing about health. Use active, retention-based metrics.
2. **Too many metrics** — If your dashboard has 30 metrics, you have no focus. 5-7 key metrics is the sweet spot.
3. **No counter-metrics** — Optimizing signup conversion without tracking activation leads to low-quality users.
4. **Composite metrics** — A "health score" combining 5 metrics into one number obscures what's actually changing. Track components separately.
5. **Metric without baseline** — You can't set a target without knowing the current state. Measure baseline for 2-4 weeks first.
6. **Confusing correlation with causation** — Feature X launched and metric Y went up. But did X cause Y? Check with an A/B test, not a time series.
