---
name: pm-growth-and-plg
description: "Build product-led growth engines using B=MAT, habit loops, PLG flywheel, retention curves, and engagement strategies. From activation to expansion revenue."
user-invocable: true
argument-hint: "[product context or growth challenge]"
---

# Growth & Product-Led Growth (PLG)

Help the user design growth loops, improve activation and retention, build habits, and create a self-serve growth engine.

## When to Use

- Designing or optimizing the new user activation flow
- Improving retention — users try the product but don't come back
- Building habit-forming product loops
- Transitioning from sales-led to product-led growth
- Diagnosing why growth has stalled

## Step 1: Diagnose with B=MAT

**Behavior = Motivation x Ability x Trigger**

Every user action requires all three. If any component is zero, the behavior doesn't happen.

### The Three Components
- **Motivation** — Sensation (pleasure/pain), Anticipation (hope/fear), Belonging (acceptance/rejection)
- **Ability** — 6 friction factors: Time, Money, Physical effort, Cognitive load, Social deviance, Non-routine behavior
- **Trigger** — Sparks (boost motivation), Facilitators (reduce friction), Signals (just remind)

### B=MAT Diagnostic Template
```
User action to diagnose: [e.g., "Complete onboarding"]

MOTIVATION assessment:
- Is the value proposition clear? [Yes/No]
- Does the user understand what they'll get? [Yes/No]
- Score: [High/Medium/Low]

ABILITY assessment:
- How many steps? [N]
- Time to complete? [Minutes]
- Cognitive load? [High/Medium/Low]
- Score: [High/Medium/Low]

TRIGGER assessment:
- What triggers this action? [List]
- Is the trigger well-timed? [Yes/No]
- Score: [High/Medium/Low]

Bottleneck: [Motivation / Ability / Trigger]
Intervention: [Specific change to fix the weakest component]
```

## Step 2: Design the Activation Flow

### Three Activation Stages
```
SETUP → CORE ACTION → AHA MOMENT
(Account creation,   (The primary      (User recognizes
 onboarding,          action that       the core value
 initial config)      delivers value)   of the product)
```

### Activation Metrics
```
Activation rate = Users who complete [core action] / Total signups
Time to value (TTV) = Time from signup to first [core action]

Targets:
- Day 1 activation: 30-50% (depends on product complexity)
- Time to value: <5 minutes for simple tools, <1 hour for complex
```

### Activation Checklist
- [ ] Signup form < 3 fields, skip optional steps
- [ ] Core action obvious within 60 seconds
- [ ] Pre-built templates/examples available
- [ ] Value visible before effort invested
- [ ] "Wow" moment surfaced early with success indicator

## Step 3: Build Habit Loops

### Cue → Routine → Reward
```
CUE: What triggers the behavior?
  5 categories: Time, Location, Emotional state, Other people, Preceding action

ROUTINE: What's the habitual action?
  The core product action that delivers value

REWARD: What does the user get?
  Variable rewards are stronger than predictable ones
```

### Habit Formation Strategies
1. **Continuous rewards first** → reward every instance to form the habit
2. **Transition to variable rewards** → unpredictable rewards strengthen existing habits
3. **Build investment** → user effort increases switching costs (data, profile, connections)
4. **Create cues** → external (notifications) and internal (boredom → open app)

### Habit Metric
Correlate specific actions at specific frequencies with long-term retention. Find the inflection point (r >= 0.4). Example: "Users who create 2+ projects in Week 1 have 3x higher D30 retention" → focus onboarding on getting to project #2.

Products with natural frequency >1 month risk the **Forgettable Zone** — solve adjacent, frequent problems to stay top of mind.

## Step 4: Design Growth Loops

### PLG Flywheel
```
Acquisition → Activation → Retention → Revenue → Referral → (back to Acquisition)
```
Each stage feeds the next. Referral closes the loop — users bring in new users.

### Loop Types
| Loop | How It Works | Example | Strength |
|------|-------------|---------|----------|
| **Viral loop** | Usage creates exposure to new users | Calendly link, Figma share | Strong |
| **Content loop** | Users create content that attracts new users | Pinterest pins, YouTube videos | Medium |
| **Data loop** | More users → better product → attracts more users | Waze, Netflix recommendations | Very strong |
| **Paid loop** | Revenue funds acquisition → more revenue | Most B2B SaaS | Moderate |

### Engagement Equation
```
Engagement = Frequency x Intensity
- Frequency: Number of sessions with core action
- Intensity: Depth per session (time, actions, value extracted)
```

### User Segments
- **Casual** (low freq) → Guide to core features | **Core** (regular) → Deepen engagement | **Power** (high freq) → Turn into advocates
- Focus on the transition with highest volume x retention impact

## Step 5: Improve Retention

Retention curve shapes: Flattening = PMF. Declining to zero = no PMF. Smile curve = strong PMF.

### 7 Engagement Improvement Strategies
1. **Move users to existing features** they haven't discovered
2. **Build new use cases** (same product, different JTBD)
3. **Build switching costs** (data, learning curve, social graph, workflows)
4. **Improve time fitment** — convert "rocks" (long content) to "sand" (snackable)
5. **Build virtuous loops** — data, content, or network loops
6. **Introduce variable rewards** — unpredictable positive surprises
7. **Build continuous experiences** — streaks, progress, ongoing narratives

### At-Risk User Detection
```
Signals of impending churn:
- Moving from Power → Core → Casual bucket
- Declining session frequency (below personal baseline)
- Reduced feature breadth (using fewer features)
- Increased support contacts
- Declining NPS/CSAT scores

Intervention: Remind users why they chose you, guide to different
use case, or surface switching costs.
```

## Step 6: Measure Growth

### Key PLG Metrics
```
- Activation rate: [target 30-50%]
- Time to value: [target <5 min for simple, <1 hour for complex]
- D1/D7/D30 retention: [benchmark by product type]
- Product Qualified Leads (PQLs): Users who hit activation threshold
- Expansion revenue: Revenue growth from existing users
- Net Revenue Retention: [target >100%, great at >120%]
- Viral coefficient (K): Average invites per user x conversion rate
  K > 1 = viral growth (rare), K > 0.5 = meaningful amplification
```

## Which Framework to Choose

| Problem | Start With | Then |
|---------|-----------|------|
| Users sign up but don't activate | B=MAT diagnostic on activation flow | Activation improvement checklist |
| Users activate but don't return | Habit metric calculation | Cue → Routine → Reward design |
| Growth has plateaued | Retention curve + user segmentation | 7 engagement improvement strategies |
| Want to go product-led | PLG flywheel design | Growth loop identification |
| Revenue not growing with users | Expansion revenue analysis | PLG pricing (see pm-pricing) |

## Common Mistakes

1. **Optimizing acquisition before retention** — If users don't stay, more users just means more churn. Fix retention first.
2. **One-size-fits-all onboarding** — Casual users and power users need different activation paths. Segment and personalize.
3. **Notification spam as "triggers"** — Bad triggers annoy users. Good triggers arrive at the right moment with relevant context.
4. **Ignoring the Ability component** — Most teams focus on Motivation (marketing) and Triggers (notifications). The biggest wins often come from reducing friction (Ability).
5. **No habit metric** — If you don't know which action at which frequency predicts retention, you're guessing at onboarding design.
6. **Vanity viral metrics** — Invites sent ≠ viral growth. Measure invites x acceptance rate x activation rate.
