---
name: pm-design-thinking
description: "Apply design thinking: Double Diamond, empathy maps, customer journey maps, How Might We questions, and design sprints to solve the right problems."
user-invocable: true
argument-hint: "[problem space or product challenge to explore]"
---

# Design Thinking for Product Managers

Help the user explore problem spaces, map user experiences, and generate solutions using structured design thinking methods.

## When to Use

- Exploring a new problem space before committing to a solution
- Mapping the end-to-end user experience to find pain points
- Generating multiple solution ideas instead of jumping to the first one
- Running a structured design sprint for a specific challenge
- Building empathy with users before writing requirements

## Step 1: Apply the Double Diamond

Two phases of divergent and convergent thinking:

```
    DISCOVER          DEFINE           DEVELOP          DELIVER
    (Diverge)        (Converge)       (Diverge)        (Converge)
       ╱╲               ╱╲               ╱╲               ╱╲
      ╱  ╲             ╱  ╲             ╱  ╲             ╱  ╲
     ╱    ╲           ╱    ╲           ╱    ╲           ╱    ╲
    ╱      ╲         ╱      ╲         ╱      ╲         ╱      ╲

  Explore the      Focus on the    Generate many    Test and
  problem space    right problem   possible         converge on
  broadly          to solve        solutions        best solution
```

| Phase | Goal | Methods | Output |
|-------|------|---------|--------|
| Discover | Understand users and context | Interviews, observation, data analysis | Raw insights |
| Define | Frame the right problem | Empathy maps, journey maps, HMW questions | Problem statement |
| Develop | Generate solutions | Brainstorming, sketching, prototyping | Solution concepts |
| Deliver | Test and refine | Usability testing, A/B tests, pilots | Validated solution |

**Key insight:** Most teams skip Discover/Define and jump to Develop. This is how you build the wrong thing well.

## Step 2: Build Empathy Maps

Map what you learn about users across four quadrants:

```
┌─────────────────────┬─────────────────────┐
│       SAYS          │       THINKS        │
│                     │                     │
│ Direct quotes from  │ What they believe   │
│ interviews/surveys  │ but may not say     │
│                     │ aloud               │
│ "I just need it to  │ "This tool is way   │
│  work faster"       │  too complex for    │
│                     │  what I need"       │
├─────────────────────┼─────────────────────┤
│       DOES          │       FEELS         │
│                     │                     │
│ Observable actions  │ Emotional state     │
│ and behaviors       │ and frustrations    │
│                     │                     │
│ Exports data to     │ Anxious about       │
│ spreadsheet instead │ presenting wrong    │
│ of using dashboard  │ numbers to execs    │
└─────────────────────┴─────────────────────┘
```

### How to Fill It In
1. Interview 6-8 users from your target segment
2. Extract quotes (Says), observed behaviors (Does), inferred beliefs (Thinks), and emotional reactions (Feels)
3. Look for contradictions — Says vs Does gaps are where the real insights live

**Example gap:** User SAYS "I love the dashboard" but DOES export to Excel every time → the dashboard isn't actually serving their needs.

## Step 3: Map the Customer Journey

### Journey Map Template
```
## Journey: [User Persona] doing [Job/Task]

| Stage | Action | Touchpoint | Thought | Emotion | Pain Point | Opportunity |
|-------|--------|-----------|---------|---------|-----------|-------------|
| Awareness | [What they do] | [Where] | [What they think] | [😊😐😤] | [Friction] | [How to improve] |
| Consideration | ... | ... | ... | ... | ... | ... |
| Decision | ... | ... | ... | ... | ... | ... |
| Onboarding | ... | ... | ... | ... | ... | ... |
| Regular Use | ... | ... | ... | ... | ... | ... |
| Renewal/Churn | ... | ... | ... | ... | ... | ... |
```

### Emotion Curve
Plot the user's emotional state across the journey. Dips = pain points to address. Peaks = moments to amplify.

### Rules
- Base it on research, not assumptions
- Include pre-product and post-product stages
- Map the CURRENT experience, then design the IDEAL experience
- Focus on one persona at a time

## Step 4: Write How Might We (HMW) Questions

Convert pain points into opportunity statements:

### Template
```
Pain Point → HMW Question

"Users abandon the report builder because there are too many options."
→ "How might we help users create their first report without feeling overwhelmed?"

"New users don't understand what the product does until day 3."
→ "How might we demonstrate core value within the first 5 minutes?"
```

### HMW Rules
- Broad enough to allow multiple solutions
- Narrow enough to be actionable
- Start with "How might we..." not "How should we..." (opens possibilities)
- One HMW per pain point (don't combine)

### HMW Calibration
```
TOO BROAD: "How might we make users happier?"
TOO NARROW: "How might we add a tooltip to the export button?"
JUST RIGHT: "How might we help users export data in the format
             their stakeholders expect?"
```

## Step 5: Generate Solutions

### Brainstorming Methods

**Crazy 8s:** 8 minutes, 8 sketches. Force rapid ideation — quantity over quality.

**SCAMPER:**
- **S**ubstitute: What if we replaced [X] with [Y]?
- **C**ombine: What if we merged [feature A] and [feature B]?
- **A**dapt: How does [industry X] solve this? Can we adapt it?
- **M**odify: What if we made it 10x bigger/smaller/faster?
- **P**ut to other use: Can existing feature serve this new job?
- **E**liminate: What if we removed [feature]? Would users care?
- **R**everse: What if we flipped the order?

**Affinity Mapping:** After brainstorming, cluster ideas by theme. Vote on clusters, not individual ideas.

## Step 6: Run a Design Sprint (Google Ventures)

When you have a specific, bounded problem to solve quickly:

| Day | Activity | Output |
|-----|----------|--------|
| Monday | Understand: Map the problem, pick a target | Problem map + target area |
| Tuesday | Sketch: Individual solution sketches | Solution concepts |
| Wednesday | Decide: Vote on best concepts, create storyboard | Storyboard for prototype |
| Thursday | Prototype: Build a realistic facade | Testable prototype |
| Friday | Test: Show to 5 target users, observe | Validated/invalidated concept |

### When to Use a Design Sprint
- High-stakes decision with multiple possible approaches
- Team disagrees on the solution direction
- Need to move fast — can't afford months of research
- Cross-functional input needed (design, eng, PM, business)

### When NOT to Use
- Problem is well-understood and solution is clear
- You just need to fix a bug or make an incremental improvement
- Stakeholder alignment is the real issue, not the solution

## Which Framework to Choose

| Situation | Start With | Output |
|-----------|-----------|--------|
| New problem space, no insights yet | Empathy maps + interviews | User understanding |
| Have insights, need to frame the problem | Journey map + HMW questions | Focused problem statement |
| Have problem, need solution ideas | SCAMPER + Crazy 8s + Affinity mapping | Prioritized solution concepts |
| Urgent, high-stakes problem | Full design sprint (5 days) | Validated prototype |
| Optimizing existing experience | Journey map current vs ideal | Gap analysis + improvement plan |

## Common Mistakes

1. **Skipping Discover/Define** — Jumping to solutions without understanding the problem leads to building the wrong thing. Spend at least 30% of time in problem space.
2. **Empathy maps from assumptions** — An empathy map based on what you THINK users feel is fiction. Base it on actual interviews.
3. **Journey maps as decoration** — A journey map that hangs on the wall but doesn't drive decisions is waste. Every pain point should map to a product opportunity.
4. **HMW too broad or too narrow** — "How might we make things better?" doesn't help. "How might we add a blue button?" is a solution disguised as a question.
5. **Brainstorming without constraints** — "What should we build?" produces vague ideas. "How might we help new users create their first report in under 2 minutes?" produces actionable concepts.
6. **Design sprints for everything** — Reserve sprints for genuinely uncertain, high-stakes problems. Don't sprint on well-understood improvements.
