# Eval Plan Template for an AI Deployment

A one-page plan for measuring whether an LLM assistant or agent is good enough to ship, and keeping it that way. Use it to structure your answer in an evals round, or copy it into a real project.

---

## Template

```markdown
# Eval plan: <assistant name>

**Owner:** <name>  ·  **Customer reviewer:** <name>  ·  **Last updated:** <date>

## 1. What "good" means
- Task: <what the assistant does, in one sentence>
- A good answer is: <correct, cited, in scope, right format, under N seconds>
- A bad answer costs: <what happens when it's wrong>

## 2. Test set
| Field             | Detail                                             |
|-------------------|----------------------------------------------------|
| Size              | <e.g. 150 cases to start>                          |
| Sources           | <real user questions, past tickets, reported failures> |
| Labels            | <expected answer / required source / should refuse> |
| Labeled by        | <customer subject-matter expert + FDE>             |
| Slices            | <question type, team, document set, language>      |
| Held out?         | <a part never used while tuning prompts>           |

## 3. Metrics
| Metric                         | How it's graded                  | Target |
|--------------------------------|----------------------------------|--------|
| Retrieval hit rate (top k)     | Exact: expected source in top k  |        |
| Answer correct                 | Rubric; model grader + human spot check |  |
| Citation supports answer       | Model grader, checked on a sample |       |
| Correct refusal                | Exact: refused when it should    |        |
| Latency p95                    | Measured                         |        |
| Cost per request               | Measured                         |        |

## 4. Release gate
- Run the full set on every prompt, model or retrieval change.
- Block release if: overall drops, any critical slice drops, or any
  "must never" case fails.
- Record results with the change that caused them.

## 5. Grader checks
- Compare the model grader to human labels on <N> cases each month.
- If agreement falls below <X%>, fix the rubric before trusting scores.

## 6. Production monitoring
| Signal                   | Threshold         | Action              |
|--------------------------|-------------------|---------------------|
| Thumbs-down rate         | > <X%> per day    | Review sample       |
| "Not found" rate         | Jumps > <Y> points| Check ingestion     |
| Out-of-scope requests    | Trend up          | Update routing      |
| Cost per request         | > budget          | Check prompt size   |

## 7. Feedback loop
- Every confirmed production failure becomes a test case within a week.
- Weekly 30-minute review with the customer reviewer.

## 8. Autonomy
| Category        | Today            | Next step when                  |
|-----------------|------------------|---------------------------------|
| <Low risk>      | <Drafts only>    | <Slice score ≥ X for 4 weeks>   |
| <High risk>     | <Always a person>| <Not planned>                   |
```

---

## Tips

- Start small and real. 50 real questions beat 1,000 synthetic ones.
- Write down the "must never" cases first (wrong amounts, medical advice, leaked data). These are pass/fail, not averages.
- Report by slice. An overall score can rise while one team's experience gets worse.
- Keep a held-out part of the set you never look at while tuning, so you know you're not just fitting the test.
- Pair every cost cut with a full eval run.

**Practice defending a plan like this:** [FDE Mock · Evals and Safety](https://app.toughtongueai.com/run/fde-mock-evals-and-safety-6ae99b7c073a01869c9e7711/) · [OpenAI FDE Case Study Presentation](https://app.toughtongueai.com/run/openai-fde-case-study-presentation-6b16f3a0534501cac5a80359/) · Guide: [reading/evals-safety-cost.md](../reading/evals-safety-cost.md)
