---
name: pm-stakeholder-management
description: "Manage stakeholders using RACI, Minto Pyramid, and Reverse-Z review process. Communicate decisions, manage up, and build alignment across functions."
user-invocable: true
argument-hint: "[stakeholder situation or communication challenge]"
---

# Stakeholder Management

Help the user navigate cross-functional alignment, executive communication, and organizational influence as a PM.

## When to Use

- Presenting a roadmap or strategy to leadership
- Navigating disagreement between stakeholders
- Building buy-in for a controversial decision
- Structuring communication for different audiences
- Managing up to your manager or skip-level

## Step 1: Map Stakeholders

### Power/Interest Grid
```
              High Interest
                   │
    MANAGE CLOSELY │ KEEP SATISFIED
    (collaborate)  │ (meet their needs)
                   │
   ────────────────┼────────────────
                   │
    MONITOR        │ KEEP INFORMED
    (minimal       │ (regular updates)
     effort)       │
                   │
              Low Interest
    Low Power            High Power
```

**Template:**
```
| Stakeholder | Power | Interest | Strategy | Update Cadence |
|-------------|-------|----------|----------|----------------|
| [VP Product] | High | High | Manage closely — weekly 1:1, early input on decisions | Weekly |
| [CTO] | High | Medium | Keep satisfied — share technical decisions, ask for input | Bi-weekly |
| [Sales Lead] | Medium | High | Manage closely — share roadmap, gather field intel | Weekly |
| [Finance] | High | Low | Keep informed — quarterly business reviews | Monthly |
```

## Step 2: Communicate with Minto Pyramid

Structure all executive communication top-down:

```
Level 1: CONCLUSION (start here)
"We should invest in self-serve onboarding for mid-market."

Level 2: SUPPORTING ARGUMENTS (2-3 reasons)
"Because:
  A. 60% of mid-market trials fail at onboarding (data)
  B. Self-serve reduces CAC by 40% vs sales-assisted (model)
  C. Competitors are already doing this (competitive intel)"

Level 3: EVIDENCE (only if asked)
"Supporting data for each argument..."
```

### Why It Works
Executives have limited time. Bottom-up communication (data → arguments → conclusion) wastes it. Start with the answer.

### Format Templates
- **Slack:** Decision needed → Recommendation → Key reasons (2-3 bullets) → Timeline
- **Email:** Subject with one-line summary → Recommendation in first sentence → Why (2 reasons) → Next step
- **Presentation:** Slide 1: Recommendation → Slides 2-4: Supporting arguments → Slide 5: Ask → Appendix: data

## Step 3: Use RACI for Decision Clarity

| Role | Definition | Rule |
|------|-----------|------|
| **R**esponsible | Does the work | Can be multiple people |
| **A**ccountable | Final decision authority | ONE person only |
| **C**onsulted | Provides input before decision | Two-way communication |
| **I**nformed | Notified after decision | One-way communication |

### RACI Template
```
| Decision/Task | PM | Eng Lead | Design | Marketing | Exec |
|---------------|-----|----------|--------|-----------|------|
| Feature spec | R/A | C | C | I | I |
| Technical architecture | C | R/A | I | I | I |
| Launch messaging | C | I | C | R/A | C |
| Pricing decision | R | I | I | C | A |
| Roadmap priorities | R/A | C | C | C | C |
```

**Key rule:** If there are two A's for one decision, there are zero A's. One Accountable person, always.

## Step 4: Build Buy-In with Reverse-Z

### The Problem
Every roadmap starts as a rough draft. Showing a rough draft to the wrong audience destroys credibility.

### Reverse-Z Review Process
```
Round 1: Coworkers / trusted peers (share explicitly as "rough draft")
  → Low cost of mistake, easy to get time
  → Incorporate feedback, refine

Round 2: Your manager (2nd or 3rd version)
  → Get strategic direction alignment
  → Incorporate feedback

Round 3: Cross-functional peers (refined version)
  → Sales, marketing, engineering leads
  → Test for organizational feasibility

Round 4: Executives (polished version)
  → Present with confidence
  → Data-backed, alternatives considered
```

### Rules
- Never show a first draft to executives
- Each round should genuinely improve the document
- Ask each reviewer: "What's missing? What would you push back on?"
- Track which feedback you incorporated and which you didn't (and why)

## Step 5: Manage Up Effectively

### Understanding Your Manager's World
```
Questions to answer:
1. What are their top 3 priorities this quarter?
2. What metrics are they evaluated on?
3. What worries them? (upcoming board meeting, competitor, team health)
4. How do they prefer to receive information? (Slack, email, 1:1, doc)
5. What surprises would damage trust?
```

### Proactive Communication Template
```
Weekly update (3-5 bullets max):
- 🟢 On track: [Key initiative + metric]
- 🟡 Needs attention: [Issue + what you're doing about it]
- 🔴 Blocked: [Blocker + specific ask]
- FYI: [Context they should know but no action needed]
```

### Managing Disagreement
```
"I see this differently because [reason].
The data suggests [evidence].
I recommend [alternative] because [rationale].
Happy to proceed either way — what's your preference?"
```

**Never:** Surprise your manager in a meeting. Disagree privately first.

## Step 6: Reduce Cognitive Load

### Three Types of Cognitive Load (CLT)

| Type | Definition | PM Application |
|------|-----------|----------------|
| **Intrinsic** | Complexity of the material | Simplify the concept before presenting |
| **Extraneous** | How material is presented | Use Minto Pyramid, clean visuals |
| **Germane** | Effort to build understanding | Use analogies: "Uber for X" triggers instant understanding |

### Practical Tips
- **One message per communication.** Don't combine a decision request with an FYI update.
- **Use visuals.** A metric chart says more than a paragraph of numbers.
- **Anchor to known concepts.** "This works like Slack's channel model, but for customers."
- **Pre-read before meetings.** Send the document 24h before. Use meeting time for questions, not reading.

## Common Scenarios

- **Feature request not on roadmap:** Listen for the "why" → Acknowledge → Share strategic context → Offer lighter alternative or future quarter → Follow up in writing
- **Two stakeholders disagree:** Meet separately → Identify real conflict (usually priorities) → Frame with data and options → Escalate only if needed → Document

## Common Mistakes

1. **Consensus seeking** — Trying to make everyone happy produces mediocre outcomes. Seek input, make a decision, commit.
2. **Presenting drafts to executives** — Use Reverse-Z. First drafts go to trusted peers.
3. **Bottom-up communication** — Starting with background context bores executives. Lead with the conclusion (Minto Pyramid).
4. **Surprising your manager** — Bad news should never be a surprise. Flag issues early, even if you don't have a solution yet.
5. **No RACI for decisions** — Without clear roles, decisions either don't get made or get relitigated.
6. **Over-communicating** — Daily status emails create noise. Match communication cadence to stakeholder power/interest.
