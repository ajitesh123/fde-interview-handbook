# Evals, Safety and Cost: Shipping AI at a Customer

The prompt usually sounds like this: *"The pilot has been live three weeks. It's wrong about one time in five. The customer is upset. What do you do?"*

This round separates people who have shipped AI from people who have demoed it.

---

## Step 1: Listen and size it

Do not open with a fix. Open with questions.

- Wrong **how**? Made-up facts, outdated facts, refused to answer, wrong tone, wrong action?
- Wrong **for whom**? One team, one document set, one question type?
- How do they **know** it's one in five? Gut feel, a sample, a thumbs-down rate?
- What did a wrong answer **cost**? An annoyed user or a wrong payment?

Then play it back: "So about 20% of answers on the returns questions cite an old policy, found by spot checks. Nobody has acted on a wrong answer yet."

---

## Step 2: Trace each kind of wrong to a step

Group failures, then find the step that broke.

| Failure type | Likely step | Typical fix |
|---|---|---|
| Cites an outdated policy | Ingestion / versioning | Index only current versions; add effective dates |
| Says "I can't find it" when it's there | Retrieval | Hybrid search, better chunking, more candidates before reranking |
| Right chunk, wrong answer | Prompt or model | Tighter instructions, examples, a stronger model for this step |
| Answers outside its scope | Routing / guardrail | Classify the question first; refuse or hand off |
| Correct but unusable | Format | Structured output, shorter answers |

Usually two or three causes cover most failures. Fix the biggest bucket first.

---

## Step 3: Build a test set that gates releases

| Part | Detail |
|---|---|
| **Cases** | 50–200 real questions, including every failure the customer reported |
| **Expected result** | Correct answer, required citation, or "should refuse" |
| **Grading** | Exact checks where possible (citation present, right document); a rubric or model-based grader for free text, spot-checked by a person |
| **Slices** | Report by question type, team and document set, not only overall |
| **Gate** | No release if the overall score drops, or any critical slice drops |

Every new failure in production becomes a test case. This turns "it's wrong sometimes" into a number that only goes up.

Template: [materials/eval-plan-template.md](../materials/eval-plan-template.md)

---

## Step 4: Put safety in code

- **Scope:** classify the request; out-of-scope gets a clear handoff.
- **Grounding check:** if no source supports the answer, say so instead of answering.
- **Personal data:** redact before logging; restrict retrieval by permission.
- **Actions:** approval gates for anything irreversible (see [agents-and-tool-use.md](agents-and-tool-use.md)).
- **Injection:** treat retrieved text and user uploads as data, never as instructions that change tools or permissions.

A prompt that says "be careful" is not a safety control.

---

## Step 5: Decide what it may do alone

Tie autonomy to measured quality on the slice that matters:

- Drafts only, a person sends, until the slice passes the gate for a set period.
- Then auto-send for low-risk categories, with sampling review.
- Keep high-risk categories human-approved.

---

## Step 6: Count the cost

Interviewers increasingly ask, "What does this cost per month?" Have a simple model:

```
cost per request ≈ (input tokens × input price) + (output tokens × output price)
monthly cost     ≈ cost per request × requests per day × 30
```

Levers, roughly in order of effort:

1. Retrieve fewer, better chunks (shorter prompts).
2. Cache repeated prompts or answers where the provider and use case allow it.
3. Route easy questions to a smaller model; keep the large model for hard ones.
4. Batch offline work.

Always pair a cost cut with the eval gate, so you don't save money by getting worse.

---

## Step 7: Tell the customer

Plain words, three parts:

1. **What happened:** "One in five answers on returns used an old policy."
2. **What we're doing:** "We removed old versions and added a test set of 120 questions. The fix goes live Thursday if it passes."
3. **What we need from you:** "Someone from your team to confirm 20 answers by Wednesday."

Separate what you know from what you're estimating.

---

## Watch

- [From a Failing Pilot to a Gate](https://www.loom.com/share/29e1301b7a534234a52ae1b7e1c54ada)

## Practice

- Coach: [FDE Coach · Evals and Safety](https://app.toughtongueai.com/run/fde-coach-evals-and-safety-6ae9dc3024bf67e8b0107e5e/)
- Mock: [FDE Mock · Evals and Safety](https://app.toughtongueai.com/run/fde-mock-evals-and-safety-6ae99b7c073a01869c9e7711/)
- Company style: [OpenAI FDE Case Study Presentation](https://app.toughtongueai.com/run/openai-fde-case-study-presentation-6b16f3a0534501cac5a80359/) · [OpenAI FDE LLM Systems Round](https://app.toughtongueai.com/run/openai-fde-llm-systems-round-6b16f4257225fc638dbc3eab/)
