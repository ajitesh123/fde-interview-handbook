# Evals, Safety and Cost Questions

**What this round tests:** What you do when an AI deployment is wrong in production. Sizing the problem, tracing failures to a step, gating releases on a test set, putting safety in code, estimating cost, and telling the customer.

Guide: [reading/evals-safety-cost.md](../reading/evals-safety-cost.md)

## Answer framework: SIZE → TRACE → GATE → GUARD → COST → TELL

| Step | Do |
|---|---|
| Size | How wrong, for whom, measured how, costing what |
| Trace | Group failures, find the failing step for each group |
| Gate | Test set with slices; no release if a critical slice drops |
| Guard | Scope checks, grounding checks, approvals, all in code |
| Cost | Tokens × price × volume; levers that don't hurt quality |
| Tell | What happened, what we're doing, what we need |

---

## Questions

### Warm-up

1. What is an eval set, and how is it different from a unit test?
2. Name three ways to grade a free-text answer automatically. What are the weaknesses of each?
3. What's a guardrail? Give one that lives in code and one that lives in the prompt. Which do you trust more?
4. Roughly how would you estimate the monthly cost of an assistant that handles 5,000 questions a day?

### Core

5. A freight company's assistant has been in a pilot for three weeks. It's wrong about one time in five, and the customer is upset. What do you do?
6. How do you build an eval set for a customer who has never labeled anything?
7. Your overall score went up 4 points after a change, but complaints from one team doubled. What happened, and how do you prevent it?
8. When is it acceptable to use a model to grade another model's answers? How do you check the grader?
9. Design a release gate for a document assistant that ships prompt changes weekly.
10. The assistant must never give medical advice. How do you enforce that?
11. How do you handle personal data in logs and traces for an AI assistant?
12. Costs are three times the estimate. Where do you look first?
13. A property manager ran an offline trial and some checks failed. Present a recommendation: launch, fix, or stop?

### Hard

14. The customer wants the assistant to auto-send replies. What evidence would you need first, and how would you roll it out?
15. A new model version is cheaper and scores 1 point lower overall. Do you switch?
16. Your grader and your human reviewers disagree on 25% of cases. What now?
17. A customer asks you to guarantee "zero hallucinations". How do you respond?
18. Design monitoring for an AI assistant in production: what do you measure daily, and what triggers an alert?

---

## Worked example: Q5, the failing pilot

**Size**

- Ask: wrong how? Sample 100 flagged answers with the customer's ops lead.
- Result (assume): 45% cite outdated rates, 30% "can't find" when the answer exists, 15% answer questions outside scope, 10% correct but rejected for format.

**Trace**

- Outdated rates → ingestion keeps old versions → index current only, filter by effective date.
- "Can't find" → retrieval misses route codes → add keyword search alongside embeddings.
- Out of scope → no routing → classify first, hand off to a person.

**Gate:** 150 cases from real traffic, including all 100 failures, sliced by question type. No release if overall or any slice drops.

**Guard:** scope classifier in code; answer only with a citation from the current version, otherwise "I don't know, here's who to ask".

**Cost:** check that hybrid retrieval and the classifier don't blow the budget; route the classifier to a small model.

**Tell (to the VP):** "About one answer in five was wrong, mostly because the assistant was reading last quarter's rate sheets. We've fixed that and the two other main causes in a test version that gets 94% on 150 of your real questions. If your team checks 20 answers by Wednesday, it goes live Thursday."

## Worked example: Q17, "zero hallucinations"

- Don't promise it. Say why in plain words: the model predicts text; it can be wrong.
- Offer what you can promise: every answer cites a source a person can click; if no source supports it, the assistant says so; we measure the error rate weekly on your questions and share it.
- Offer the control: high-risk categories always go to a person.
- Close with a number: "Today it's 6% on your test set. Here's the plan to get under 2%, and here's what we do with the rest."

---

**Practice this live:** [FDE Mock · Evals and Safety](https://app.toughtongueai.com/run/fde-mock-evals-and-safety-6ae99b7c073a01869c9e7711/) · [OpenAI FDE Case Study Presentation](https://app.toughtongueai.com/run/openai-fde-case-study-presentation-6b16f3a0534501cac5a80359/) · [OpenAI FDE LLM Systems Round](https://app.toughtongueai.com/run/openai-fde-llm-systems-round-6b16f4257225fc638dbc3eab/) · Coach: [FDE Coach · Evals and Safety](https://app.toughtongueai.com/run/fde-coach-evals-and-safety-6ae9dc3024bf67e8b0107e5e/)
