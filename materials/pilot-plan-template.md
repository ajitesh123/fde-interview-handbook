# One-Page Pilot and Rollout Plan

A template for the plan you'd share with a customer after discovery. In an interview, walking through these headings is a strong way to close a decomposition round. On the job, it keeps everyone honest about scope and dates.

Keep it to one page. If it grows, you've scoped too much.

---

## Template

```markdown
# Pilot plan: <project name>

**Customer:** <company>  ·  **Sponsor:** <name, role>  ·  **FDE lead:** <name>
**Dates:** <start> to <end> (<N> weeks)  ·  **Last updated:** <date>

## Goal
<One sentence: who, what changes, by how much.>
Example: Cut median time-to-assign for fraud alerts on Queue A from 4 hours to 1 hour.

## First users
<One team or site, how many people, why them.>

## What the first version does
- <The one job>
- <Where it shows up (existing tool if possible)>

## What it does not do (yet)
- <Cut 1, and why>
- <Cut 2, and why>

## How we'll know it worked
| Type        | Metric                        | Baseline | Target |
|-------------|-------------------------------|----------|--------|
| Outcome     | <main number>                 | <today>  | <goal> |
| Guardrail   | <what must not get worse>     | <today>  | <=     |
| Adoption    | <share of cases using it>     | 0%       | <goal> |

## Rollout
| Week | Stage                  | Who                 | Exit check                     |
|------|------------------------|---------------------|--------------------------------|
| 1–2  | Build + test on history| FDE team            | Passes test set                |
| 3    | Shadow mode            | Pilot team          | Suggestions reviewed daily     |
| 4–5  | Live, person decides   | Pilot team          | Outcome trending to target     |
| 6    | Review                 | Sponsor + team leads| Go / adjust / stop decision    |

## Risks and what we'll do
| Risk                         | Early sign             | Plan                     |
|------------------------------|------------------------|--------------------------|
| <Data access late>           | <No sample by day 3>   | <Escalate to sponsor>    |
| <Users don't adopt>          | <Low use in week 3>    | <Sit with the team>      |

## What we need from you
- <Access to X> by <date>, owner <name>
- <Two hours a week from a pilot team lead>
- <Decision on Y> by <date>

## Promises vs estimates
- **We commit to:** <things fully in our control>
- **We estimate:** <things that depend on others>
```

---

## Filled example (short)

> **Goal:** Cut median time-to-assign for fraud alerts on Queue A from 4 hours to 1 hour.
> **First users:** Queue A, 9 analysts, because their lead asked for help and their backlog is the worst.
> **Does:** Suggests an analyst for each new alert based on skills and current load, shown in the existing case tool.
> **Doesn't (yet):** Learn from outcomes (need 3 months of data), cover other queues (different rules), mobile.
> **Proof:** time-to-assign (outcome), reassignment rate does not rise (guardrail), share of suggestions accepted (adoption).
> **Need from you:** read access to the alerts table by the 5th (owner: data platform lead).

---

## Checklist before you send it

- [ ] Goal has a number and a baseline.
- [ ] One team, not "everyone".
- [ ] At least two things explicitly cut.
- [ ] Every "need from you" has an owner and a date.
- [ ] Promises and estimates are labeled.

**Practice presenting a plan like this:** [FDE Drill · MVP Cut](https://app.toughtongueai.com/run/fde-drill-mvp-cut-6ae9dc37fb89777af744787e/) · [FDE Mock · Decompose, Ship and Roll Out](https://app.toughtongueai.com/run/fde-mock-decompose-ship-and-roll-out-6ae99ba9dc55b99ef8960366/) · [FDE Mock · Customer Room: Scope Push](https://app.toughtongueai.com/run/fde-mock-customer-room-scope-push-6ae99c2d073a01869c9e783c/)
