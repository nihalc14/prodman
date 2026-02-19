---
name: pm-jobs-to-be-done
description: "Apply Jobs-to-be-Done framework: JTBD interviews, Forces of Progress, switch interviews, and outcome-driven innovation to understand why customers hire products."
user-invocable: true
argument-hint: "[product or customer situation to analyze]"
---

# Jobs-to-be-Done (JTBD)

Help the user understand customer motivation by identifying the "job" customers hire a product to do, then use that insight for innovation and positioning.

## When to Use

- Defining or refining product vision — what job does your product do?
- Understanding why customers switch to or from your product
- Finding new market opportunities by identifying underserved jobs
- Improving positioning by anchoring to the customer's desired outcome
- Segmenting users by job rather than demographics

## Step 1: Understand the JTBD Formula

```
Job = Mindset(Context) → Functional Outcome → Emotional Outcome
```

- **Mindset/Context**: The circumstance that triggers the need ("When I'm commuting alone...")
- **Functional Outcome**: The practical progress desired ("...I want something to make the drive less boring...")
- **Emotional Outcome**: How the customer wants to feel ("...so I feel entertained and arrive in a good mood")

**Key Principles:**
- Jobs are stable over time — technologies change, jobs don't
- The same person can have different jobs in different contexts
- Jobs have functional, social, and emotional dimensions
- Customers "hire" products and "fire" them when they stop doing the job

## Step 2: Map the Forces of Progress

When a customer considers switching to a new solution, four forces compete:

```
          SWITCHING FORCES
    ┌─────────────────────────────┐
    │  Push of Current Situation  │──► Drives change
    │  Pull of New Solution       │──► Drives change
    ├─────────────────────────────┤
    │  Anxiety of New Solution    │──► Resists change
    │  Habit of the Present       │──► Resists change
    └─────────────────────────────┘
```

**For switching to happen:** Push + Pull > Anxiety + Habit

**Template — map each force for your product:**
```
PUSH: What frustrates users about their current solution?
  - [Pain point 1]
  - [Pain point 2]

PULL: What attracts users to your product?
  - [Benefit 1]
  - [Benefit 2]

ANXIETY: What scares users about switching?
  - [Fear 1: e.g., data migration risk]
  - [Fear 2: e.g., learning curve]

HABIT: What keeps users on their current solution?
  - [Habit 1: e.g., team already trained on it]
  - [Habit 2: e.g., existing integrations]
```

**Action:** Increase push/pull, reduce anxiety/habit. Most teams only work on pull — the biggest wins often come from reducing anxiety.

## Step 3: Conduct Switch Interviews

Interview recent customers who switched TO your product (or FROM it). Focus on the timeline of their decision.

**Switch Interview Template:**
```
1. "When did you first start thinking about switching?"
2. "What was going on in your life/work at that point?" (Context)
3. "What was frustrating about your old solution?" (Push)
4. "How did you first hear about [product]?" (Discovery)
5. "What made you think it might work for you?" (Pull)
6. "What almost stopped you from switching?" (Anxiety)
7. "What did you do right before you signed up?" (Trigger)
8. "What would have to happen for you to switch back?" (Habit/Switching cost)
```

**Interview 8-10 recent switchers** — look for patterns in the timeline and forces.

## Step 4: Write Job Statements

A good job statement follows this format:

```
When [context/situation],
I want to [functional outcome],
so I can [emotional/social outcome].
```

**Examples:**
- "When I'm preparing for a board meeting, I want to quickly find the right data to support my recommendation, so I can feel confident and appear credible."
- "When I've just shipped a feature, I want to see how users are reacting in real-time, so I can feel reassured and catch problems early."

**Write 3-5 job statements** per product, one per major context/situation.

## Step 5: Identify Competing Solutions

JTBD reveals your real competition — it's not who you think:

| Your Product | Obvious Competitor | Real Competition (same job) |
|-------------|-------------------|----------------------------|
| Spotify | Apple Music | Podcasts, audiobooks, radio, silence |
| Slack | Teams | Email, walking to someone's desk, meetings |
| Notion | Confluence | Spreadsheets, docs, sticky notes, memory |

**Exercise:** List all the ways your target users currently "do the job" — include non-digital and do-nothing alternatives.

## Step 6: Find Innovation Opportunities

### Outcome-Driven Innovation (ODI)

1. List all desired outcomes for each step of the job
2. Survey users: "How important is this outcome?" and "How satisfied are you currently?"
3. Plot on an Importance vs Satisfaction matrix:

```
High Importance + Low Satisfaction = UNDERSERVED (Innovate here!)
High Importance + High Satisfaction = TABLE STAKES (Must maintain)
Low Importance + Low Satisfaction = DON'T BOTHER
Low Importance + High Satisfaction = OVERSERVED (Potential to simplify/cut cost)
```

## Which Framework to Choose

| Situation | Framework | Output |
|-----------|-----------|--------|
| New product, unclear market | Full JTBD interviews + Forces mapping | Job statements + competitive map |
| Existing product, low retention | Switch interviews (churned users) | Why users leave + what to fix |
| Positioning unclear | Job statements + competing solutions | Sharp positioning anchored to the job |
| Feature prioritization | ODI importance/satisfaction survey | Underserved outcomes to build for |
| New market entry | Forces of Progress analysis | Where push/pull > anxiety/habit |

## Common Mistakes

1. **Confusing jobs with tasks** — "Send an email" is a task. "Keep my team aligned on priorities" is a job. Go higher.
2. **Demographic segmentation** — "25-34 year old males" is not a job. Segment by the job and context instead.
3. **Ignoring the emotional dimension** — Functional outcomes are table stakes. The emotional outcome is where differentiation lives.
4. **Assuming one job per product** — Your product likely serves 2-4 distinct jobs across different contexts. Map them all.
5. **Skipping the Forces analysis** — Understanding why people DON'T switch is as valuable as why they do. Anxiety and habit are powerful.
6. **Static analysis** — Jobs evolve as context changes. Revisit your JTBD map quarterly.

## Worked Example: Project Management Tool

**Job Statement:** "When I'm leading a cross-functional project with unclear dependencies, I want to see who's blocked and what's at risk, so I can feel in control and keep my reputation as a reliable PM."

**Forces for a team switching from spreadsheets to your tool:**
- **Push:** Spreadsheet is out of date within hours, no notifications, version conflicts
- **Pull:** Real-time updates, automated alerts, visual timeline
- **Anxiety:** "Will my team actually use it? What if migration breaks our workflow?"
- **Habit:** "Everyone knows how spreadsheets work. Our templates are already set up."

**Implication:** Don't just market features (pull). Offer a migration wizard and a 2-week side-by-side trial to reduce anxiety and habit.
