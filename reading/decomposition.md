# Decomposition: From a Vague Ask to a Shipped Slice

The decomposition round is the one most loops treat as the heart of the FDE job. The interviewer plays a customer with a fuzzy problem. You have 45 minutes to turn it into something a small team could start on Monday.

There are three phases. Spend roughly a third of the time on each.

```
Clarify  ->  Break it down  ->  Ship it
(who, outcome, data)  (entities, workflow, owners)  (slice, rollout, proof)
```

---

## Phase 1: Clarify

You are not stalling. You are finding out which of ten possible products the customer actually needs.

Five questions cover most asks:

| # | Question | Why it matters |
|---|---|---|
| 1 | **Who** uses the result, and what do they do today? | Defines the user and the baseline you must beat |
| 2 | **What outcome** counts as success, in a number? | Turns "better" into something you can measure |
| 3 | **What data** exists, where, and how fresh is it? | Decides what is buildable this month |
| 4 | **What limits** apply (privacy, budget, deadline, systems we can't touch)? | Rules out designs early |
| 5 | **What happens** when the answer is wrong? | Sets how careful the design must be |

Good habits:

- Ask in batches of two or three, not a 20-question interrogation.
- Play back what you heard in one sentence before moving on: "So the real goal is fewer missed connections for the evening bank, measured as rebooked passengers per day."
- If the customer does not know an answer, propose an assumption and say you'll confirm it.

Bad habits:

- "What tech stack do you use?" as question one.
- Asking questions you never use later.
- Never stopping. After five to eight minutes, commit.

---

## Phase 2: Break it down

Now make the problem concrete enough that three engineers could start in parallel.

### Nouns and verbs

Write the **nouns** (entities) and the **verbs** (steps in the workflow).

Example: a bank's compliance team wants the right analyst on each investigation.

| Nouns (entities) | Verbs (workflow) |
|---|---|
| Alert, Investigation, Analyst, Skill, Queue, Case outcome | Alert fires → triage → assign → investigate → decide → close |

Then for each verb, name:

- **Owner:** a person, a rule, or a model?
- **Input facts:** which system each fact comes from.
- **Join key:** what links records across systems (an id, not a name).

### Find the one central call

Most workflows have one decision that matters most. Here it is *assign*. Everything else is plumbing. Say so out loud: "The hard part is the assignment rule. Ingestion and the UI are known problems."

### Split into workstreams

| Workstream | Owner | Risk | Start first? |
|---|---|---|---|
| Data feed: alerts + analyst skills | Engineer A | Medium: skills data may not exist | Yes, check this week |
| Assignment logic (rules first) | Engineer B | High: the central call | Yes |
| Analyst-facing queue view | Engineer C | Low | After the logic has a first version |

Riskiest first. If the skills data does not exist, the whole design changes, so you want to know on day two, not day ten.

---

## Phase 3: Ship it

### Cut the two-week slice

Ask: what is the **one job** the first version does for **one team**?

- In: rules-based assignment for one queue, shown in the existing tool.
- Out: learning from outcomes, cross-team routing, a new UI, mobile.

Say what you cut and why. "Cut" is a strength signal, not a weakness.

### Roll out to one group

- Pick a friendly team with a real pain.
- Run shadow mode first: the system suggests, a person decides, you compare.
- Set a review date with the customer in the room.

### Prove it worked

| Type | Example |
|---|---|
| Outcome metric | Median time from alert to first action |
| Quality guardrail | Reassignment rate does not rise |
| Adoption | Share of assignments where the suggestion was accepted |

Name the baseline. "Down 30%" means nothing without "from what".

---

## Handling the curveball

Every good decomposition mock throws one: the data is thinner than promised, the rules keep changing, a stakeholder disagrees.

1. Acknowledge it in one line.
2. Say which part of your plan it breaks.
3. Adjust that part only. Do not restart.

> "If the rules change weekly, hard-coding them is wrong. I'd move them into a table the compliance lead can edit, with a change log. The rest of the plan stands."

---

## Common mistakes

- Architecture in minute two.
- A decomposition with no owner per step.
- An MVP that serves every team.
- No metric, or a metric with no baseline.
- Treating the interviewer as an examiner instead of a customer.

---

## Watch

- [Five Questions Before Any Solution](https://www.loom.com/share/9b82f80b2af645fb87ee4bc9803f44b2)
- [Nouns and Verbs](https://www.loom.com/share/1d251474aa7643a7bf567c82aeba7837)
- [The Two-Week Slice](https://www.loom.com/share/99a52213807a402783de39027e877b5d)
- [Model Answer, a Strong Decomposition](https://www.loom.com/share/9827024639bf444b97b229b47079c3b5)

## Practice

- Drills (6 min each): [Clarify](https://app.toughtongueai.com/run/fde-drill-clarify-6ae9dbe1fb89777af7447875/) · [Decompose](https://app.toughtongueai.com/run/fde-drill-decompose-6ae9dc9424bf67e8b0107eb2/) · [MVP Cut](https://app.toughtongueai.com/run/fde-drill-mvp-cut-6ae9dc37fb89777af744787e/)
- Coach: [FDE Coach · Decomposition: Clarify the Vague Ask](https://app.toughtongueai.com/run/fde-coach-decomposition-clarify-the-vague-ask-6ae9dc6e6f92857717c906b3/) · [Break It Down](https://app.toughtongueai.com/run/fde-coach-decomposition-break-it-down-6ae9dca0fb89777af74478e6/) · [MVP, Rollout and Measure](https://app.toughtongueai.com/run/fde-coach-decomposition-mvp-rollout-and-measure-6ae9dcd2fb89777af7447905/)
- Mock: [FDE Mock · Decompose, Ship and Roll Out](https://app.toughtongueai.com/run/fde-mock-decompose-ship-and-roll-out-6ae99ba9dc55b99ef8960366/) · [Palantir FDE Decomposition](https://app.toughtongueai.com/run/palantir-fde-decomposition-6ae99cd68bc7ec8ee5168aa6/)
- Template: [materials/discovery-call-checklist.md](../materials/discovery-call-checklist.md) · [materials/pilot-plan-template.md](../materials/pilot-plan-template.md)
