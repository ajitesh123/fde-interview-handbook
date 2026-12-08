# Project Deep Dive and Take-Home

Two rounds that are about **your** work. The deep dive digs into something you built before. The take-home digs into something you built for them. Both test ownership, depth and honesty.

---

## Part 1: The project deep dive

### Pick the right project

| Good pick | Weak pick |
|---|---|
| You made the key decisions | You were one of twelve contributors |
| Real users, real numbers | A demo nobody used |
| Something broke and you fixed it | Everything went to plan |
| Customer or stakeholder contact | Pure internal refactor |
| You can draw the architecture from memory | You'd need to check the wiki |

### The two-minute overview

Use this shape. Time it out loud.

1. **The user and their problem** (20 s): "Claims handlers at a mid-size insurer spent 40 minutes per claim pulling documents from four systems."
2. **What we built** (30 s): one sentence of what, one of how.
3. **What I did** (30 s): your part, with "I", not "we".
4. **The result** (20 s): a number and a baseline.
5. **What was hard** (20 s): the hook for the interviewer's first question.

### The architecture as a flow of data

Draw it as data moving: where it enters, where it changes, where it ends up. Then point to the **weakest point** yourself: "This queue is the single point of failure; here's why we accepted it."

### Hard calls

Prepare two decisions where you chose one option over another. For each:

- The options you considered.
- What you chose, and the reason.
- What it cost you.
- Whether you'd choose the same today.

### What broke

Have one honest failure. Interviewers trust candidates who can say, "I got this wrong, here's how we found out, here's what I changed."

### Questions to rehearse

- What exactly did you do versus your team?
- Why this database, model or framework and not the obvious alternative?
- What was the biggest bug, and how did you find it?
- What did the customer say? Did they keep using it?
- What would you do with twice the time? Half the time?
- If it had ten times the load tomorrow, what breaks first?

---

## Part 2: The take-home

### Scope the time box first

Before writing code, write half a page:

- What the reviewer must see working.
- What you'll deliberately skip, and why.
- How you'll prove it works (one number against a baseline).
- How you'll split the hours.

Put this page at the top of your README.

### Build a thin path

One complete path from input to output beats three half-built features. Every choice should have a one-line reason in the README.

### One honest number

For a semantic search prototype: "On 25 hand-labeled queries, the right document was in the top 3 for 21 of them, versus 14 for keyword search alone." Small, honest and with a baseline beats a big unverified claim.

### Say how you used AI

Many companies now expect AI tools. Say which ones, for what, and how you checked the output. "I used an assistant to scaffold the API and wrote the ranking logic and tests myself."

### README order

1. Result (the number, a screenshot).
2. How to run it (one command if possible).
3. Scope: what's in, what's out.
4. Design choices and trade-offs.
5. What you'd do next.

### The live extension

Many loops follow up with a live change to your submission:

1. Clarify the change.
2. Run your existing tests first to show they pass.
3. Find the seam, make the smallest change, add a test.
4. Run everything again.

Know your own code cold. Re-read it the night before.

---

## Watch

- [The Shape of Forty-Five Minutes](https://www.loom.com/share/341871e99f344e38aaba29e92ff1e093)
- [Scope the Time Box First](https://www.loom.com/share/42943d98a19a43a7a1e1f617c93a6bc9)
- [The Live Extension](https://www.loom.com/share/5d7c3a56a51b4a94abcaa2fc1dd33bab)

## Practice

- Coach: [FDE Coach · Project Deep Dive](https://app.toughtongueai.com/run/fde-coach-project-deep-dive-6ae99d6a8bc7ec8ee5168b0f/) · [FDE Coach · Take-Home](https://app.toughtongueai.com/run/fde-coach-take-home-6ae99d9edc55b99ef896044b/)
- Mock: [FDE Mock · Project Deep Dive](https://app.toughtongueai.com/run/fde-mock-project-deep-dive-6ae99b42dc55b99ef896035f/) · [FDE Mock · Take-Home Presentation](https://app.toughtongueai.com/run/fde-mock-take-home-presentation-6ae99b5e073a01869c9e770f/) · [FDE Mock · Take-Home Live Extension](https://app.toughtongueai.com/run/fde-mock-take-home-live-extension-6b1703187225fc638dbc3eca/)
- Company style: [OpenAI FDE Hiring Manager Screen](https://app.toughtongueai.com/run/openai-fde-hiring-manager-screen-6b16f329bcfa2d04eb143dba/)
