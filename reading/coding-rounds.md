# Coding Rounds: Build, Extend, Debug and Drive an Agent

FDE coding rounds are practical. You are more likely to write a webhook receiver than invert a binary tree. The interviewer wants to see how you would behave on day three at a customer: unclear ticket, someone else's code, a bug in production, and maybe an AI coding tool.

Four flavors show up:

| Flavor | You start with | The trap |
|---|---|---|
| Build new | A vague ticket and an empty file | Coding before clarifying |
| Extend | A working service you did not write | Rewriting instead of reading |
| Debug | A symptom, logs and a trace | Guessing instead of narrowing |
| AI-assisted | A feature and a coding agent | Trusting output you did not read |

---

## Build new: the first five minutes

Before typing, say four things:

1. **Who uses it, and what does "done" look like?** "Docs team runs it nightly and gets a list of broken links per page."
2. **Inputs and outputs.** Write the function signature and one example.
3. **The messy cases.** Duplicates, retries, out-of-order events, empty pages, timeouts, huge inputs.
4. **The plan with a clock.** "Ten minutes for the happy path, ten for edge cases, five for cleanup."

Then:

- Get the happy path working and run it.
- Write a test for each edge case **before** you fix it.
- Count cost before you optimize: "This is O(n) over links; fine for thousands, I'd batch requests past that."

### Patterns that come up again and again

| Pattern | Typical prompt | Core idea |
|---|---|---|
| Idempotency | Webhooks retry | Store a processed-event id; skip repeats |
| Ordering | Events arrive out of order | Keep a version or timestamp; apply only newer |
| Pagination | Paginated API, some pages empty | Loop on a cursor, not on "page has items" |
| Interval merge | Overlapping closures or shifts | Sort by start, merge overlaps, then sum |
| Dedup with voids | Reports re-sent, some cancelled | Key by report id, last write wins, drop voids |
| Rate limit | Add a limit to a service | Token bucket or fixed window per key |

---

## Extend: find the seam

1. **Read first.** Skim the entry point, the data model and the tests. Say what you see.
2. **Run the existing tests** before changing anything. Now you know your baseline.
3. **Find the seam:** the one place the new behavior plugs in with the least disturbance.
4. **Make the smallest change** and add a test for it.
5. **Run everything again.**

Say why you are not refactoring: "There's duplication here, but cleaning it up isn't the ask and adds risk. I'd note it for later."

---

## Debug: facts before fixes

A useful order of questions for any production bug:

| Ask | Example |
|---|---|
| How many? | 2% of accounts, or all of them? |
| Since when? | Started Tuesday 14:00 |
| What changed? | A deploy, a config, a data source, traffic |
| What's the pattern? | Only retries? Only one region? Only late in the day? |

Then:

- Form two or three hypotheses.
- Pick the **cheapest one to test** first, not the most likely.
- Use the trace like a story: read it in time order and find where reality diverges from the expected path.
- Separate the **trigger** (the retry) from the **cause** (the handler isn't idempotent).
- Protect users before the full fix if the damage is ongoing (feature flag, pause the job).
- Write the regression test.

---

## AI-assisted coding: driving the agent

Interviewers who allow AI want to see judgment, not typing speed.

- **Define done first.** Write or describe the tests before the first prompt.
- **Small asks.** "Add the parser for this one format", not "build the feature".
- **Read the whole diff.** Say what you check: imports, edge cases, invented APIs.
- **Tests are the contract.** If it passes your tests and you've read it, accept. If not, say why.
- **Take the keyboard back** when explaining the fix to the agent would take longer than writing it.
- **Narrate.** "I'm asking for X because Y. It gave me Z; this part is wrong because..."

Loops differ: some ban AI tools in a round, some require them. Ask your recruiter, and practice both ways.

---

## Talk while you code

Silence is the most common coding-round failure. A simple rhythm:

- Before a block: what you're about to write and why.
- After a block: what you'll test.
- When stuck: what you know, what you don't, what you'll try.

---

## Watch

- [The First Five Minutes of a Build Round](https://www.loom.com/share/92d58f7ee30b40de996c4ada2920502b)
- [Find the Seam](https://www.loom.com/share/6e503e1ad34d4bdeba5ffa037a3aec23)
- [Read a Trace Like a Story](https://www.loom.com/share/ad967852ef0b45af8771e014f61397f7)
- [Driving the Agent](https://www.loom.com/share/e638f585116c403bac314b84abc1c715)

## Practice

- Coach: [FDE Coach · Build a New Project](https://app.toughtongueai.com/run/fde-coach-build-a-new-project-6ae9dc736f92857717c906b4/) · [FDE Coach · Extend and Debug](https://app.toughtongueai.com/run/fde-coach-extend-and-debug-6ae9dccdfb89777af7447900/) · [FDE Coach · AI-Assisted Coding](https://app.toughtongueai.com/run/fde-coach-ai-assisted-coding-6ae9dcfafb89777af7447924/)
- Mock: [FDE Mock · Build a New Project](https://app.toughtongueai.com/run/fde-mock-build-a-new-project-6ae99bf98bc7ec8ee5168a23/) · [FDE Mock · Extend and Debug](https://app.toughtongueai.com/run/fde-mock-extend-and-debug-6ae99c1d073a01869c9e7830/) · [FDE Mock · AI-Assisted Coding](https://app.toughtongueai.com/run/fde-mock-ai-assisted-coding-6ae99c3e073a01869c9e7846/)
- Company style: [OpenAI FDE Coding Round](https://app.toughtongueai.com/run/openai-fde-coding-round-6b16f2d3534501cac5a80355/) · [Palantir FDE Technical Screen](https://app.toughtongueai.com/run/palantir-fde-technical-screen-6b16f316af6df5de7bc84461/) · [Google FDE Vibe Coding Session](https://app.toughtongueai.com/run/google-fde-vibe-coding-session-6b16f397b7ab0496bd8aa7f2/)
- Drill: [FDE Drill · Debug First Moves](https://app.toughtongueai.com/run/fde-drill-debug-first-moves-6ae9dc73fb89777af74478d4/)
