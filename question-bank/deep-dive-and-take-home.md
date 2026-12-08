# Project Deep Dive and Take-Home Questions

**What this round tests:** Ownership and depth on work you've done. In the deep dive: what you personally decided, why, what broke and what the numbers were. In the take-home review: how you scoped, how you proved it works, how you used AI tools, and how calmly you change your own code live.

Guide: [reading/project-deep-dive.md](../reading/project-deep-dive.md)

## Answer framework

**Two-minute overview:** user and problem → what we built → what *I* did → result with a baseline → what was hard.

**Every follow-up:** the options → what I chose → why → what it cost → would I choose it again.

**Take-home:** scope page first → thin working path → one honest number → how I used and checked AI → what's next.

---

## Questions

### Deep dive: warm-up

1. Give me a two-minute overview of a project you're proud of.
2. Who were the users, and what did they do before your project existed?
3. What exactly did you do, versus the rest of the team?
4. Draw the architecture as a flow of data.

### Deep dive: core

5. What's the weakest point in that architecture?
6. Tell me about a decision where you chose one option over a reasonable alternative. Would you choose the same today?
7. What was the hardest bug, and how did you find it?
8. What numbers did you track? What were they before and after?
9. What did the customer or stakeholder say about it? Are they still using it?
10. What would you do differently with twice the time? With half?
11. If load went up ten times tomorrow, what breaks first?
12. Who runs it now? What did you do to hand it over?
13. Tell me about a time a project you owned failed or missed its date.

### Take-home: presentation

14. Walk me through how you scoped the time box.
15. Why did you choose this embedding model, library or data store?
16. How do you know your search results are any good? What's your baseline?
17. Where did you use AI tools, and how did you check their output?
18. What did you deliberately leave out?
19. What would break first if a real support team used this tomorrow?

### Take-home: live extension

20. The customer now wants results filtered by date. Make the change.
21. Before you change anything, show me the current behavior is correct.
22. One of your tests fails after the change. Talk me through what you do.

### Behavioral (common in FDE loops)

23. Tell me about a time you had to lead without authority.
24. Tell me about a time you worked with very little information or a vague goal.
25. Tell me about a time you disagreed with a customer or a senior colleague.
26. Tell me about a time you owned a mistake.

---

## Worked example: Q1, two-minute overview

> **User and problem:** "Claims handlers at a mid-size insurer spent about 40 minutes per claim pulling documents from four systems before they could even start."
>
> **What we built:** "A claims workspace that pulls the policy, photos, prior claims and notes into one view, with an AI summary of the file. It reads from the four systems through their existing APIs."
>
> **What I did:** "I led the integration layer: I designed the matching between policy and claim records across two systems, built the sync, and ran the pilot with the first team of 12 handlers."
>
> **Result:** "Prep time dropped from about 40 minutes to about 12 in the pilot team, measured from system timestamps over six weeks."
>
> **What was hard:** "Two of the systems used different policy numbers for the same policy, and getting matching right without merging the wrong records took most of the first month."

This invites the obvious next question (matching), which you've prepared.

## Worked example: Q16, take-home quality

- **Baseline:** keyword search (BM25-style) over the same support articles.
- **Test set:** 25 real-looking support questions I wrote before building, each with the article that should answer it.
- **Metric:** right article in the top 3.
- **Result:** keyword 14/25, my hybrid search 21/25.
- **Honest limits:** 25 queries is small; I wrote them myself, so they may be easier than real traffic. Next step: 100 queries from real tickets.

---

**Practice this live:** [FDE Mock · Project Deep Dive](https://app.toughtongueai.com/run/fde-mock-project-deep-dive-6ae99b42dc55b99ef896035f/) · [FDE Mock · Take-Home Presentation](https://app.toughtongueai.com/run/fde-mock-take-home-presentation-6ae99b5e073a01869c9e770f/) · [FDE Mock · Take-Home Live Extension](https://app.toughtongueai.com/run/fde-mock-take-home-live-extension-6b1703187225fc638dbc3eca/) · [Google FDE Googleyness and Role Knowledge](https://app.toughtongueai.com/run/google-fde-googleyness-and-role-knowledge-6b16f4654380019eb45efc91/) · [Interview Coach: STAR Method](https://app.toughtongueai.com/run/interview-coach-star-method-679c5fcaa2e8b61e2103254c/)
