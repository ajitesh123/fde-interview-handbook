# Decomposition Questions

**What this round tests:** Can you take a vague customer problem, ask the right questions, model it, cut a first slice and prove it worked? The interviewer usually plays the customer and throws a curveball halfway through.

Guide: [reading/decomposition.md](../reading/decomposition.md)

## Answer framework: C-B-S

| Step | Time | Do |
|---|---|---|
| **Clarify** | 5–10 min | Who uses it, what outcome counts (as a number), what data exists, what limits apply, cost of a wrong answer |
| **Break down** | 15 min | Entities and workflow (nouns and verbs), owner per step, source per fact, the one central decision, workstreams riskiest first |
| **Ship** | 10–15 min | Two-week slice for one team, what you cut, shadow-mode rollout, outcome metric + guardrail + adoption, with a baseline |

Keep 5 minutes for the curveball. Adjust the part it breaks; don't restart.

---

## Questions

### Warm-up

1. A city wants to reduce traffic congestion. Where do you start?
2. A retailer wants to know which of its stores are "in trouble". What do you ask first?
3. A hospital wants to cut patient wait times in the emergency department. Clarify the ask.
4. A school district wants to "use AI to help teachers". What questions narrow this down?
5. A manufacturer says its machines break down too often. What does success look like, and how would you measure it?
6. A food bank network wants to get more food to people who need it. Who is the user here?
7. A logistics company wants a "control tower" for its shipments. What is the first thing you'd build?

### Core

8. A bank's compliance team wants the right analyst on the right investigation. Break the problem down.
9. A water utility loses about a fifth of its water to leaks. Decompose the problem and propose a first slice.
10. A university wants a class-scheduling app. Take it from clarification to a two-week MVP.
11. An airline has too many passengers missing connections. Decompose the problem and name the central decision.
12. A charity wants to match volunteers to shifts. Model the entities and the workflow.
13. An insurer wants to detect fraudulent claims earlier. What data do you need, and what's the first version?
14. A grocery chain wants to cut food waste. What would you ship in two weeks?
15. A government agency wants to process permit applications faster. Where's the bottleneck and how would you find it?
16. A wind farm operator wants to predict turbine failures. What do you build before any model?
17. A hospital group wants to staff nurses better across five sites. Break it down into workstreams.
18. A sales team wants "a dashboard of everything". How do you turn that into something useful?

### Hard (with curveballs)

19. You've designed a leak-detection workflow for the utility. Now the customer says sensor data only covers 30% of pipes. What changes?
20. For the compliance team, the lead now tells you the assignment rules change every week. How do you adjust?
21. Your class-scheduling MVP is ready, but the second department refuses to use it. What do you do?
22. Two stakeholders at the airline disagree: operations wants fewer missed connections, finance wants fewer rebookings. How do you choose a metric?
23. The customer wants everything in the first release. Defend your two-week slice.
24. After two weeks of shadow mode, the system's suggestions match the humans only 55% of the time. Ship, fix, or stop?
25. Decompose a problem where the data you need lives in a system the customer can't give you access to for three months.

---

## Worked example: Q9, the water utility

**Clarify (sample questions and assumed answers)**

- Who acts on this? → Field crews dispatched by a central operations team.
- What outcome counts? → Water lost per month; target a 5-point drop in a year.
- What data exists? → Flow meters per district, pressure sensors on some mains, repair tickets, customer complaints.
- Limits? → Small field team; can't dig everywhere.
- Cost of a wrong answer? → A wasted crew visit, roughly half a day.

Play back: "The goal is to send the limited crews to the leaks that lose the most water first."

**Break down**

- Nouns: District, Pipe segment, Meter reading, Sensor reading, Complaint, Repair ticket, Crew.
- Verbs: measure flow → estimate loss per district → rank districts → narrow to segments → dispatch crew → confirm repair → re-measure.
- Central decision: **which district or segment to send a crew to next**.
- Workstreams: (A) clean flow-meter data per district, (B) loss estimate and ranking, (C) a ranked list in the dispatchers' existing tool.

**Ship**

- Slice: a weekly ranked list of the top 10 districts by estimated night-time loss (when demand is low and leaks stand out), for one operations team.
- Cut: segment-level prediction, sensor fusion, a new app.
- Rollout: dispatchers use it for two weeks alongside their usual judgment.
- Proof: water lost in ranked districts before and after repair; crew visits that found a leak (hit rate) versus the old baseline.

**Curveball (Q19):** with sensors on only 30% of pipes, stay at district level using flow meters, which cover everything, and use sensors only to narrow within covered districts.

## Worked example: Q23, defending the slice

- Restate their goal: "You want the whole team using it by quarter end."
- Explain the risk in their words: "If we build all six features, the first time anyone uses it is week eight, and we learn what's wrong in week nine."
- Offer the slice: "In two weeks, one team gets the assignment suggestions. If it saves them time, the next four features are easy to justify. If it doesn't, we've lost two weeks, not eight."
- Offer a path to yes: "I'll show you a dated plan for the rest today."

---

**Practice this live:** [FDE Mock · Clarify the Vague Ask](https://app.toughtongueai.com/run/fde-mock-clarify-the-vague-ask-6ae99b18dc55b99ef896035e/) · [FDE Mock · Break It Down](https://app.toughtongueai.com/run/fde-mock-break-it-down-6ae99b888bc7ec8ee5168a1c/) · [FDE Mock · Decompose, Ship and Roll Out](https://app.toughtongueai.com/run/fde-mock-decompose-ship-and-roll-out-6ae99ba9dc55b99ef8960366/) · [Palantir FDE Decomposition](https://app.toughtongueai.com/run/palantir-fde-decomposition-6ae99cd68bc7ec8ee5168aa6/) · Drills: [Clarify](https://app.toughtongueai.com/run/fde-drill-clarify-6ae9dbe1fb89777af7447875/), [Decompose](https://app.toughtongueai.com/run/fde-drill-decompose-6ae9dc9424bf67e8b0107eb2/), [MVP Cut](https://app.toughtongueai.com/run/fde-drill-mvp-cut-6ae9dc37fb89777af744787e/)
