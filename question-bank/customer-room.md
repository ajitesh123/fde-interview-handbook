# Customer Room Questions

**What this round tests:** How you behave with a real customer under pressure. Finding the goal behind the ask, saying the trade-off in their words, saying no with a path to yes, separating promises from estimates, and explaining problems to executives in plain words.

Guide: [reading/customer-room.md](../reading/customer-room.md)

## Answer framework

| Situation | Moves |
|---|---|
| Scope push | Ask why → find the one that matters → options with costs → recommend → confirm in writing |
| Bad news | What happened → am I at risk (one number or date) → what I need from you → stop |
| Discovery | Who uses it → what success looks like in a number → who signs off → what systems → what happened last time |
| Conflict | Play back their concern → separate facts from feelings → propose a next step with a date |

---

## Questions

### Warm-up

1. Why forward deployed engineering, and not a product engineering role?
2. Tell me about a time you explained something technical to a non-technical person.
3. A customer asks for a feature that's not on the roadmap. What's your first response?
4. How do you run the first discovery call with a new customer?
5. What's the difference between a promise and an estimate? Give an example of each.

### Core

6. You're three weeks into a six-week rollout. The VP of Operations wants three more features by the same date. Handle it.
7. A records-sync rollout has slipped. The COO has two minutes and no patience for jargon. Brief her.
8. An insurer needs a file format your product doesn't support. They say it's a deal-breaker. What do you do?
9. The customer's IT team is blocking access to a system you need. Your sponsor is the business lead. How do you unblock it?
10. A customer's power user keeps going around you to the sales team with requests. How do you handle it?
11. Two departments at the customer want opposite things from the same tool. How do you decide?
12. Nobody is using the tool you deployed six weeks ago. Find out why.
13. Two numbers in a board report disagree, and one comes from your system. The CFO wants to know which is right by tomorrow.
14. The customer asks for an exact go-live date on day one. What do you say?
15. Explain to a non-technical head of support why the assistant sometimes gives wrong answers.

### Hard

16. Your sponsor at the customer is leaving the company next month, and the project isn't finished. What do you do?
17. The customer wants you to promise a feature your own product team hasn't committed to. How do you handle it without losing the deal?
18. You discover a bug that may have sent wrong data to the customer's regulator. Walk through the next 24 hours.
19. A customer exec says, in a meeting with their team, that your system "doesn't work". You believe it does. Respond.
20. Your own company wants to sell a bigger package; you think the customer needs something smaller. What do you do?

---

## Worked example: Q6, the scope push

**Find the goal**

> "Before I answer, help me understand what these three unlock. What happens on the 15th if they're not there?"

Assume: the export report is needed for a board meeting on the 16th. The other two (a mobile view and a new dashboard filter) came from a team lead's wish list.

**Trade-off in their words**

> "Building all three moves launch to the 29th. The export alone keeps the 15th."

**Options**

| Option | Gets | Costs |
|---|---|---|
| A | Export by the 15th; mobile and filter on the 29th | Nothing moves |
| B | All three on the 29th | Launch and board report slip |
| C | All three by the 15th | Drop the second warehouse from this phase |

**Recommend:** A. "You get the board report on time, and the team lead gets the other two two weeks later."

**Confirm:** "I'll send this as a one-page plan today, with dates, and I'll check in with the team lead on the mobile view requirements this week."

## Worked example: Q7, briefing the COO

> "The records sync is a week late. One of the five hospitals had duplicate staff ids we didn't expect, and fixing them safely takes time.
>
> Your go-live on the 3rd is safe if we launch with four hospitals and add the fifth on the 10th. Staff at the fifth keep using today's process for one more week. No patient data is affected.
>
> I need you to approve the split today so I can tell the site leads."

Then stop. Answer follow-ups with one number or one date each.

---

**Practice this live:** [FDE Mock · Customer Room: Scope Push](https://app.toughtongueai.com/run/fde-mock-customer-room-scope-push-6ae99c2d073a01869c9e783c/) · [FDE Mock · Customer Room: Explain It to the COO](https://app.toughtongueai.com/run/fde-mock-customer-room-explain-it-to-the-coo-6ae99c11dc55b99ef896038f/) · [FDE Mock · Hiring-Manager Screen](https://app.toughtongueai.com/run/fde-mock-hiring-manager-screen-6ae99bc8dc55b99ef8960367/) · Coach: [FDE Coach · The Customer Room](https://app.toughtongueai.com/run/fde-coach-the-customer-room-6ae9dc76fb89777af74478d7/) · Drill: [Explain It to an Exec](https://app.toughtongueai.com/run/fde-drill-explain-it-to-an-exec-6ae9dc5424bf67e8b0107e85/)
