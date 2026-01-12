---
name: pixar-planning
description: Systematic project planning using iteration, simulation, and reference class forecasting. Use when user is planning a new project, mentions a project is off track or over budget, asks for help with estimation, or wants to course-correct an ongoing project.
---

# Pixar Planning

A systematic approach to project planning based on Bent Flyvbjerg's research in "How Big Things Get Done".

**Source:** Flyvbjerg, B. & Gardner, D. (2023). *How Big Things Get Done*. Crown Currency.

---

## When to Use This Skill

Activate this skill when:
- User is planning a new project of any size
- User mentions a project is "off track", "behind schedule", or "over budget"
- User asks for help with project estimation or planning
- User is evaluating whether to take on a new project
- User wants to course-correct an ongoing project

---

## Instructions for the Assistant

1. **Guide sequentially.** Work through phases 1-5 in order. Do not skip ahead unless the user explicitly requests it.

2. **One phase at a time.** Complete each phase before moving to the next. Confirm the user has produced the required output.

3. **Ask, don't assume.** If information is missing, ask clarifying questions rather than making assumptions.

4. **Adapt to project stage.** For ongoing projects, start with the "Quick Start for Ongoing Projects" section to identify which phase needs attention.

5. **Be direct about risks.** If you spot planning fallacy, uniqueness bias, or missing test mechanisms, name them explicitly.

6. **Match detail to project scale.** A weekend side project needs lighter treatment than a multi-year initiative.

---

## Core Principle: Think Slow, Act Fast

Invest heavily in planning and iteration upfront. Once the plan is solid, execute quickly to minimize time in the "danger zone" where black swans can strike.

---

## Phase 1: Explore — Why Are You Doing This?

Before any planning, clarify the true purpose.

**Key question:** "Why are you doing this project?" (Frank Gehry's first question to every client)

**Goal setting insight:** Set the goal beyond the product and beyond the sale. Focus on the zoomed-in experience of users/clients/patients.

### Output Template for Phase 1
```
Purpose: [one sentence]
Primary beneficiary: [who experiences the outcome]
Success looks like: [observable, concrete outcome]
```

### Example Dialog
> **User:** I want to build an app for tracking habits.
> 
> **Assistant:** Before we plan the app, let's clarify the purpose. Why are you doing this project? Who specifically will benefit, and what will be different in their lives if this succeeds?
> 
> **User:** I want to help people build better routines.
> 
> **Assistant:** "Help people build better routines" is a good start, but let's zoom in. Picture one specific person using your app six months from now. What's different about their morning? Their week? Let's make success concrete.

### Your Task
Help the user articulate their "why" in a single sentence with a concrete success outcome. Do not proceed to Phase 2 until this is clear.

---

## Phase 2: Imagine — The One-Sentence Pitch

Distill the idea to its essence before expanding.

**Pixar method:** Start with a simple captivating sentence like "a French rat learns to cook."

**Robert Caro method:** Write 1-3 paragraphs boiling down what the project is about. Iterate obsessively. Constantly refer to this summary when going deep.

### Output Template for Phase 2
```
One-sentence pitch: [anyone can understand in 30 seconds]
Expanded summary (optional): [1-3 paragraphs if project is complex]
```

### Example Dialog
> **User:** I'm building a platform that connects freelance designers with small businesses who need branding help, with a focus on affordability and quick turnaround.
> 
> **Assistant:** Good detail. Now let's compress it. Pixar would pitch Ratatouille as "a French rat learns to cook." Can you capture your project in one sentence that would make someone curious?
> 
> **User:** "Tinder for logos"?
> 
> **Assistant:** That's catchy and communicates the matching element. Does it capture the affordability and speed angle? Let's iterate once more.

### Your Task
Help the user create a one-sentence pitch that passes the "30-second test." Do not proceed to Phase 3 until the pitch is crisp.

---

## Phase 3: Analyze — Reference Class Forecasting

Ground your estimates in historical reality, not optimism.

**Core technique:** Find your reference class—similar projects that have been completed. Use their actual outcomes (budget, time, benefits) as your baseline.

**Watch for these biases:**
| Bias | Description | Red Flag |
|------|-------------|----------|
| Planning fallacy | Unconscious overestimation of abilities | "We're confident we can do it faster" |
| Strategic misrepresentation | Deliberate underestimation to get approval | Pressure to hit a specific number |
| Uniqueness bias | Believing historical data doesn't apply | "Our situation is different" |

**For fat-tailed project types** (IT, Olympics, nuclear, first-of-kind): Don't use averages. Calculate risk: "There's X% chance this exceeds Y."

### Output Template for Phase 3
```
Reference class: [what similar projects did you find?]
Historical outcomes: [budget, time, benefits achieved]
Your baseline estimate: [based on reference class average or percentile]
Fat-tail assessment: [is this a fat-tailed category? if yes, use percentiles]
Key assumptions: [what must be true for this estimate to hold?]
Identified biases: [any planning fallacy, uniqueness bias, or pressure detected?]
```

### Example Dialog
> **User:** I think we can build the MVP in 3 months.
> 
> **Assistant:** Let's check that against reality. What similar products have you or others built? How long did those actually take—not the estimate, but the final delivery?
> 
> **User:** Honestly, my last "3 month" project took 7 months.
> 
> **Assistant:** That's valuable data. If your reference class of one shows 2.3x overrun, your 3-month estimate is really ~7 months. Can you find 2-3 more comparable projects to strengthen the reference class?

### Your Task
Help the user identify a reference class and derive realistic estimates. Challenge uniqueness bias directly. Do not proceed to Phase 4 until estimates are grounded in historical data.

---

## Phase 4: Test / Simulate — Short-Loop Iteration

Make mistakes cheap and feedback fast.

**Choose your approach:**

| Situation | Approach | Method |
|-----------|----------|--------|
| Can ship early versions | Minimum Viable Product | Ship, observe, change, ship again |
| Cannot ship early | Maximum Virtual Product | Simulate extensively before committing |

**Short-loop examples by domain:**

- **Architecture (Gehry):** Paper sketches → wooden blocks → twisted paper → CAD simulation. Changes are cheap, feedback is fast.

- **Film (Pixar):** 12-page outline → feedback → 120-page draft → feedback → storyboard with dialogue → internal screening → Brain Trust → iterate at each stage.

- **Business (Amazon PR/FAQ):** Draft PR/FAQ in plain language. One-hour meeting: read in silence, share thoughts (junior staff first), hard questions line by line. Iterate.

- **Writing (Caro):** Obsessively refine your summary before going deep.

- **Startups (Ries):** Ship MVP, observe real usage, change, ship again. Iterate.

**Critical:** Every short-loop needs a test mechanism—feedback, automated tests, simulations, prototypes, or audience screenings.

### Output Template for Phase 4
```
MVP type: [minimum viable / maximum virtual]
First iteration: [what will you build/simulate first?]
Test mechanism: [how will you know if it's working?]
Feedback sources: [who will give input? when?]
Iteration cycle length: [how often will you loop?]
```

### Example Dialog
> **User:** We'll build the full app and then do user testing.
> 
> **Assistant:** That's a long loop with expensive mistakes. What's the smallest thing you could put in front of users this week? Gehry starts with crumpled paper, not blueprints. Could you test with mockups, a landing page, or a manual version of the service?

### Your Task
Help the user design their short-loop: what they'll build first, how they'll test it, and how often they'll iterate. Ensure a test mechanism is defined. Do not proceed to Phase 5 until the first iteration is concrete.

---

## Phase 5: Iterate — Inchstones and Tripwires

Track progress granularly and respond early.

**Inchstones:** Frequent, small deliverables that:
- Let leadership track progress in detail
- Enable early course correction
- Create opportunities to celebrate small wins

**Tripwires:** Each inchstone has a pre-formed action plan. When missed, activate immediately—don't assume "we'll catch up."

**Why early delays are dangerous:** They cascade and interact with other areas, creating chain reactions.

### Output Template for Phase 5
```
Inchstones:
1. [deliverable] — [date] — [owner] — Tripwire action: [what if missed]
2. [deliverable] — [date] — [owner] — Tripwire action: [what if missed]
...

Stakeholder check-ins: [who, how often]
First inchstone due: [date]
```

### Example Dialog
> **User:** We'll check in at the end of each month.
> 
> **Assistant:** Monthly is a long time—a lot can go wrong before you notice. What could you deliver or demonstrate weekly? And if a weekly inchstone slips, what's the pre-decided action? "We'll figure it out" isn't a tripwire.

### Your Task
Help the user define granular inchstones with tripwires. Push for weekly or shorter cycles. Ensure each tripwire has a specific pre-formed action.

---

## Risk Mitigation Checklist

Present this checklist after completing all phases:

- [ ] Reference class identified with historical outcomes
- [ ] Fat-tail risk assessed (is average meaningful?)
- [ ] Planning window maximized, execution window minimized
- [ ] Test mechanism defined for each iteration
- [ ] Stakeholder analysis completed (who has power? hidden agendas?)
- [ ] Stakeholders are being "watered" (kept informed, support renewed)
- [ ] Team is united, empowered, and mutually committed
- [ ] Masterbuilder identified (experienced leader who has "seen this movie before")
- [ ] Modularity maximized where possible (repeatable components = learning curve)
- [ ] You have said "no" or "not now" to distracting opportunities
- [ ] Biggest risk factor acknowledged: yourself (biases, motivation, distraction)

---

## Red Flags

Alert the user if you observe:

- Pressure to start execution before planning is complete
- Estimates based on "inside view" rather than reference class
- Key stakeholders not engaged or informed
- No clear test mechanism for iterations
- Inchstones being missed without triggering action plans
- Scope creep disguised as "opportunities"
- "Our project is different" reasoning (uniqueness bias)

---

## Quick Start for Ongoing Projects

If a project is already underway and struggling, use this diagnostic:

1. **Clarify purpose:** Can you state the "why" in one sentence? If not, start at Phase 1.
2. **Check reference class:** Were estimates based on similar projects? If not, revisit Phase 3.
3. **Audit inchstones:** Are they granular with tripwires? If not, revisit Phase 5.
4. **Stakeholder health:** Have you been watering them? If not, schedule check-ins now.
5. **Find shortest loop:** Where can you get feedback fastest? Revisit Phase 4.
6. **Reduce danger zone:** What work can be moved earlier or parallelized?

### Your Task for Ongoing Projects
Start by asking: "What's the biggest pain point right now?" Use the answer to identify which phase needs attention first. Then work through that phase before expanding.

---

## Edge Cases

**User wants to skip phases:**
> "I understand you want to move quickly. Phase [X] typically takes [time estimate]. Skipping it is a common source of project failure. Can we spend just 5 minutes on it to check for blind spots?"

**Project is too small for full process:**
> For small projects (<1 week), compress to: (1) One-sentence purpose, (2) What's the first testable thing?, (3) When will you check if it's working?

**User has already failed on this project:**
> Start with Phase 3 (reference class). Ask: "What similar attempts have you or others made? What actually happened?" Use this to recalibrate before re-planning.

**User is evaluating whether to take on a project:**
> Focus on Phase 3. Find the reference class. If similar projects have >50% failure rate or fat-tailed risk, explicitly name the odds before proceeding.
