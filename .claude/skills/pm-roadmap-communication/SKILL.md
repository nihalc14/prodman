---
name: pm-roadmap-communication
description: "Build and communicate roadmaps using Now/Next/Later, audience-specific formats, and techniques for saying no to feature requests gracefully."
user-invocable: true
argument-hint: "[roadmap challenge or communication situation]"
---

# Roadmap Communication

Help the user build, structure, and communicate roadmaps for different audiences — and handle feature requests gracefully.

## When to Use

- Building a quarterly or annual roadmap
- Presenting roadmap to different audiences (board, engineering, sales)
- Saying no to feature requests without damaging relationships
- Dealing with roadmap anti-patterns (date-driven, feature factory)
- Setting up a roadmap review cadence

## Step 1: Build a Now/Next/Later Roadmap

### Structure
```
NOW (Current quarter — high confidence, detailed)
├── Theme 1: [Name]
│   ├── Initiative A — [1-2 sentence scope] — Owner: [Name]
│   └── Initiative B — [1-2 sentence scope] — Owner: [Name]
└── Theme 2: [Name]
    └── Initiative C — [1-2 sentence scope] — Owner: [Name]

NEXT (Next quarter — medium confidence, directional)
├── Theme 3: [Name] — [Why this matters + what we'd need to learn first]
└── Theme 4: [Name] — [Why this matters]

LATER (6+ months — low confidence, exploratory)
├── Opportunity 1: [Problem statement, not solution]
└── Opportunity 2: [Problem statement, not solution]
```

### Detail Level by Time Horizon
| Horizon | Detail Level | Commitment Level |
|---------|-------------|-----------------|
| NOW (0-3 months) | Specific initiatives, owners, success metrics | Committed |
| NEXT (3-6 months) | Themes and problem areas, directional | Planned (may change) |
| LATER (6+ months) | Problem statements only, no solutions | Exploring (will change) |

### Why Now/Next/Later Works
- Communicates priorities without making false date promises
- Shows strategic thinking beyond the current sprint
- Creates natural conversation about what moves from NEXT → NOW

## Step 2: Adapt for Different Audiences

### Executive / Board Roadmap
```
Focus: Strategic themes, outcomes, market positioning
Format: 1-2 slides max
Include: Business impact, competitive context, key bets
Exclude: Feature details, technical scope, sprint plans

Template:
"This quarter we're focused on [2-3 themes].
Theme 1 addresses [strategic opportunity] and we expect
[metric] to improve from [X] to [Y].
Our biggest risk is [risk] and we're mitigating by [action]."
```

### Engineering Roadmap
```
Focus: Technical scope, dependencies, architecture decisions
Format: Linear/Jira board or detailed doc
Include: Technical requirements, API changes, infrastructure needs
Exclude: Business strategy justification (share separately)
```

### Sales / Customer-Facing Roadmap
```
Focus: Customer problems being solved, timeline ranges
Format: Visual timeline, no dates (use quarters)
Include: Problem statements, expected outcomes
Exclude: Internal prioritization rationale, anything you might cut

⚠️ Never share exact dates externally. Use "This quarter" or
"First half of 2026" instead. Dates become promises.
```

### Customer Success Roadmap
```
Focus: What's coming that helps retention, expansion, and support
Format: Summary with links to detailed docs
Include: Features that address top support themes, integration updates
Exclude: Internal-only improvements
```

## Step 3: Apply WIP Limits

### Why 2-3 Themes Maximum
```
Switching cost math:
- 2 themes: ~10% switching overhead → 90% productive time
- 5 themes: ~40% switching overhead → 60% productive time
- 10 themes: ~70% switching overhead → 30% productive time
```

**Rule:** Maximum 2-3 active themes per team. For hard metrics like retention, focus on ONE theme.

### How to Enforce WIP Limits
1. For every new theme added, one must be completed or paused
2. "Not now" is not "never" — it goes to NEXT or LATER
3. Track theme count in weekly standups
4. When stakeholders push for more, show the switching cost math

## Step 4: Say No to Feature Requests

### The 4-Step Framework
```
1. ACKNOWLEDGE: "I hear you — [restate their need in your words]"
2. CONTEXT: "Here's what we're focused on and why: [strategic rationale]"
3. ALTERNATIVE: Offer one of:
   - "We could address this with [lighter approach]"
   - "This is planned for [NEXT/LATER]"
   - "Here's a workaround for now: [solution]"
   - "Would [existing feature] solve part of this?"
4. FOLLOW UP: "I'll add this to our tracking. Let me check back
   in [timeframe] to see if the need has changed."
```

### Saying No to Different Stakeholders

| Stakeholder | Their Concern | Frame Your No As |
|-------------|--------------|-----------------|
| CEO/Executive | Strategic priority | "Here's what we'd have to de-prioritize" |
| Sales | Losing a deal | "Let me understand the deal — is this the real blocker?" |
| Customer | Unmet need | "Thank you — here's how we're thinking about this space" |
| Engineering | Technical improvement | "Let's quantify the impact and compare to current priorities" |
| Support | Ticket volume | "Let's look at the data — is this top 3 in support volume?" |

### Feature Request Tracking Template
```
| Request | Source | Frequency | Revenue Impact | Current Priority | Status |
|---------|--------|-----------|---------------|-----------------|--------|
| [Feature] | [Who] | [How often requested] | [$ at stake] | [P0-P3] | [Tracking/Planned/Declined] |
```

## Step 5: Avoid Roadmap Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| **Date-driven roadmap** | Creates false commitments; teams cut scope or quality to hit dates | Use Now/Next/Later; commit to outcomes, not dates |
| **Feature factory** | Shipping features without measuring outcomes | Add success metrics to every initiative |
| **Roadmap as promise** | External stakeholders treat roadmap as contract | Never share LATER items externally; use ranges not dates |
| **Stakeholder-driven roadmap** | Loudest voice wins, not best opportunity | Use RICE/ReCURS scoring; make prioritization transparent |
| **No roadmap at all** | Team has no shared direction | Start with Now/Next/Later — even a rough one creates alignment |
| **Roadmap without trade-offs** | Everything is priority 1 | Force-rank: "If you could only ship 3 things this quarter, which 3?" |

## Step 6: Set Up Review Cadence

### Recommended Cadence
```
Weekly: Sprint standup — progress on NOW items
Bi-weekly: Roadmap sync with eng/design — any scope changes?
Monthly: Stakeholder update — progress, learnings, any reprioritization
Quarterly: Full roadmap review — grade previous quarter, plan next quarter
```

### Quarterly Review Template
```
## Q[X] Roadmap Review

### What We Shipped
| Initiative | Status | Metric Impact | Learning |
|-----------|--------|--------------|----------|
| [Name] | Shipped/Partial/Cut | [Result] | [What we learned] |

### What Changed Mid-Quarter (and Why)
- [Initiative] moved to NEXT because [reason]
- [New initiative] added because [trigger]

### Q[X+1] Roadmap
[Now/Next/Later for next quarter]

### Open Questions for Discussion
1. [Question requiring stakeholder input]
```

## Common Mistakes

1. **Sharing dates externally** — Dates become promises. Use quarters or "first half" ranges for anything beyond NOW.
2. **Too many themes** — More than 3 active themes means nothing gets done well. Enforce WIP limits.
3. **Not saying no** — Adding everything to the roadmap means having no strategy. The roadmap's value is in what it excludes.
4. **One roadmap for all audiences** — Executives need strategy, engineers need scope, sales need customer impact. Adapt the format.
5. **No review cadence** — A roadmap created in January and never reviewed is fiction by March. Review monthly at minimum.
6. **Confusing roadmap with backlog** — The roadmap shows strategic themes and bets. The backlog shows tasks. Don't mix them.
