# The Customer Room: Discovery, Scope, Dates and Plain Words

Many FDE loops include a role-play with a customer executive. It feels soft. It is not. A brilliant engineer who loses the customer's trust can sink a deployment, and interviewers know it.

Two common setups:

- **Scope push:** "We need three more features by the same date."
- **Bad news:** "The rollout slipped. You have two minutes with the COO."

---

## Five moves

### 1. Find the goal behind the ask

Customers ask for features. They need outcomes. Ask why before you answer.

> "Help me understand what these three features unlock for you. What happens on launch day if they're not there?"

Often one of the three matters, because a board meeting or a regulator needs it. The other two are nice-to-have.

### 2. Say the trade-off in their words

Not "that increases scope and risks the critical path". Instead:

> "If we add all three, the launch moves from the 15th to the 29th. If we add the export report only, we keep the 15th."

### 3. Say no with a path to yes

A bare "no" ends the conversation. A bare "yes" breaks the project. Offer options:

| Option | What they get | What it costs |
|---|---|---|
| A | Export report by the 15th; other two in phase 2 | Nothing moves |
| B | All three | Launch moves two weeks |
| C | All three by the 15th | Only if we drop the second site from the rollout |

Then recommend one, and say why.

### 4. Keep promises apart from guesses

| Promise (you control it) | Estimate (you don't fully control it) |
|---|---|
| "We'll have a fix in staging by Thursday." | "If their API team responds this week, production by the 20th." |

Say which is which. Never turn an estimate into a promise because the room got tense.

### 5. Plain words for executives

Executives want three things, in this order:

1. **What happened** (one sentence, no jargon).
2. **Am I at risk?** (yes or no, and how much, with one number or date).
3. **What do you need from me?** (a decision, a person, a deadline).

Then stop talking.

> "The records sync is a week late because one hospital's data had duplicate staff ids we didn't expect. Your go-live on the 3rd is safe if we launch with four hospitals and add the fifth on the 10th. I need you to approve that split today."

---

## Discovery calls

Before scope fights come discovery calls. The questions that matter most:

- Who uses this today, and what do they hate about it?
- What does success look like in 90 days, in a number?
- Who signs off, and who can block it?
- What systems does it touch, and who owns each?
- What happened last time someone tried this?

Full checklist: [materials/discovery-call-checklist.md](../materials/discovery-call-checklist.md)

---

## Phrases that help

| Situation | Try |
|---|---|
| Unclear ask | "What would you do with it on day one?" |
| Pressure for a date | "I'll give you a date I can keep by tomorrow noon." |
| Scope creep | "Yes, and here's what it moves." |
| Bad news | "Here's what happened, here's the impact, here's the plan." |
| Disagreement | "Let me check I've got your concern right..." |

## Anti-patterns

- Answering before understanding the goal.
- Defending your engineering choices instead of solving their problem.
- Jargon to an executive ("embedding drift", "idempotency").
- Burying the bad news after five minutes of context.
- Promising to "look into it" with no date.

---

## Watch

- [Model Answer, Saying No with a Path to Yes](https://www.loom.com/share/a2b6569aaf724a3c8c4f9efb577060e0)

## Practice

- Drill: [FDE Drill · Explain It to an Exec](https://app.toughtongueai.com/run/fde-drill-explain-it-to-an-exec-6ae9dc5424bf67e8b0107e85/)
- Coach: [FDE Coach · The Customer Room](https://app.toughtongueai.com/run/fde-coach-the-customer-room-6ae9dc76fb89777af74478d7/)
- Mock: [FDE Mock · Customer Room: Scope Push](https://app.toughtongueai.com/run/fde-mock-customer-room-scope-push-6ae99c2d073a01869c9e783c/) · [FDE Mock · Customer Room: Explain It to the COO](https://app.toughtongueai.com/run/fde-mock-customer-room-explain-it-to-the-coo-6ae99c11dc55b99ef896038f/)
