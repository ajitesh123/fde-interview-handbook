# Coding Questions: Build, Extend, Debug, AI-Assisted

**What this round tests:** Practical engineering on messy input. Clarifying before typing, working code with tests, reading someone else's code, debugging from facts, and (in some loops) driving an AI coding agent with judgment.

Guide: [reading/coding-rounds.md](../reading/coding-rounds.md)

## Answer framework

| Phase | Build new | Extend / debug | AI-assisted |
|---|---|---|---|
| Before code | Who uses it, inputs/outputs, messy cases, time plan | Read entry point, model, tests; run tests | Define done and write tests first |
| During | Happy path, run, then a test per edge case | Find the seam, smallest change | Small asks, read every diff |
| After | Complexity and what you'd do at 100x | Regression test, run everything | Say what you accepted, rejected and why |

---

## Questions

### Warm-up (build new)

1. Write a link checker for a docs site: given a list of pages, report broken links per page.
2. Given a log file of requests, return the top 10 endpoints by error rate.
3. Parse a CSV of transactions where some rows are malformed. Return totals per account and a list of bad rows.
4. Given support-desk shifts for a week, find every period when nobody is on shift.
5. Implement a function that merges overlapping time ranges and returns total covered minutes.
6. Given a list of events with user ids and timestamps, compute daily active users.

### Core (integration-flavored)

7. Build a webhook receiver for carrier shipment updates. Webhooks retry and can arrive out of order. Return each shipment's current status.
8. Fetch all delay reports from a paginated API. Some reports are re-sent, some are voided, and a page can come back empty. Return total delay minutes per route.
9. Build a service that receives payment events that may arrive twice and out of order. Keep a correct balance per account.
10. Merge track closures into total closed minutes per rail segment, given overlapping closures.
11. Build a small eval results tracker: record results per run, compare two runs, slice by label. Then add flaky-case detection.
12. Write a no-show report for a group of clinics: no-show rate per clinic per week, from an appointments export.
13. Implement a rate limiter for an API: N requests per minute per API key.
14. Write a function that deduplicates customer records from two sources using an email and a fuzzy name match. What's your safe default?

### Extend and debug

15. Add a per-customer rate limit to an existing service without breaking its tests. Walk through how you'd read the code first.
16. A loyalty points service is giving some customers points twice. You have logs and a trace. How do you find the cause?
17. A booking service shows fewer free slots than it should, and it gets worse as the day goes on. Patients can't book right after another appointment. Debug it.
18. A retrieval-based assistant sometimes says it can't find an answer that's plainly in the documents. You have the retrieval code. Find the bug.
19. A nightly job that used to take 20 minutes now takes 3 hours. Nothing was deployed. What do you check?
20. Read the docs of an unfamiliar library, explain what it guarantees, predict what happens at its edge, then add a new operation safely.

### AI-assisted

21. You can use a coding agent to add CSV export to an existing app. Walk through your first three prompts and how you'd verify each result.
22. The agent's diff passes your tests but adds a new dependency you didn't ask for. What do you do?
23. The agent keeps producing code that misses the same edge case. When do you stop prompting and type it yourself?
24. Halfway through an AI-assisted build, the interviewer changes the requirement. How do you steer the agent without losing working code?

---

## Worked example: Q7, the webhook receiver

**Clarify**

- What identifies an update? → `shipment_id`, `event_id`, `status`, `occurred_at`.
- Can two events share an `occurred_at`? → Assume yes; break ties with a sequence number if one exists.
- What does the consumer need? → Current status per shipment and a history.

**Design**

- Validate input against a schema; reject malformed events with a clear error, but return success for duplicates so the sender stops retrying.
- Idempotency: store processed `event_id`s; skip repeats.
- Ordering: store events per shipment; current status = latest by `occurred_at` (then sequence), not latest received.
- Return 2xx only after the event is durably stored.

**Tests to write first**

- Same event twice → stored once.
- Events arrive in reverse order → status is still the latest by time.
- Malformed event → rejected, nothing stored.
- Unknown shipment → created.

**Follow-ups to expect:** scale (partition by shipment id), late events after delivery (keep history, don't regress status unless the business allows it), and what to alert on (dead-letter queue growth).

## Worked example: Q16, double points

1. **Scope:** How many customers? Since when? Which transaction types? → 3% of purchases since Tuesday, only card payments.
2. **What changed:** A payment-provider timeout setting changed Tuesday.
3. **Hypotheses:** (a) provider retries the webhook after a timeout and the handler isn't idempotent; (b) a client double-submits; (c) a batch job reprocesses events.
4. **Cheapest test:** Look in the trace for two `award_points` calls with the same payment id. → Found, 30 s apart, matching the provider retry window.
5. **Trigger vs cause:** The timeout change is the trigger. The cause is the missing idempotency key on the award step.
6. **Fix:** Key the award on payment id; add a regression test; backfill a correction for affected accounts with customer-support sign-off.
7. **Protect users first:** Pause auto-award for card payments if the damage is ongoing.

---

**Practice this live:** [FDE Mock · Build a New Project](https://app.toughtongueai.com/run/fde-mock-build-a-new-project-6ae99bf98bc7ec8ee5168a23/) · [FDE Mock · Extend and Debug](https://app.toughtongueai.com/run/fde-mock-extend-and-debug-6ae99c1d073a01869c9e7830/) · [FDE Mock · AI-Assisted Coding](https://app.toughtongueai.com/run/fde-mock-ai-assisted-coding-6ae99c3e073a01869c9e7846/) · [OpenAI FDE Coding Round](https://app.toughtongueai.com/run/openai-fde-coding-round-6b16f2d3534501cac5a80355/) · [Palantir FDE Technical Screen](https://app.toughtongueai.com/run/palantir-fde-technical-screen-6b16f316af6df5de7bc84461/) · [Palantir FDE Re-engineering Round](https://app.toughtongueai.com/run/palantir-fde-re-engineering-round-6b16f431b7ab0496bd8aa7f3/) · [Anthropic FDE Multi-Level Coding](https://app.toughtongueai.com/run/anthropic-fde-multi-level-coding-6b16f3a681eeffd2ba064285/) · Drill: [Debug First Moves](https://app.toughtongueai.com/run/fde-drill-debug-first-moves-6ae9dc73fb89777af74478d4/)
