# The FDE Interview Loop, Round by Round

A forward deployed engineer (FDE) ships working software inside a customer's world: their data, their systems, their people, their deadlines. The loop tests exactly that. Most rounds are a mix of engineering and judgment, and almost every round has a customer in it, even the coding ones.

> Loops differ by company, team and year. Everything below is what candidates commonly report, not any company's official process. Confirm the format with your recruiter before you prepare.

**On this page**

- [The typical loop](#the-typical-loop)
- [Round by round](#round-by-round)
- [Company by company](#company-by-company)
- [What every round scores](#what-every-round-scores)
- [Practice the whole loop](#practice-the-whole-loop)

---

## The typical loop

| Stage | Round | Typical length | Who you talk to | Practice |
|---|---|---|---|---|
| Screen | Recruiter call | 20–30 min | Recruiter | Your two-minute story ([deep dive guide](reading/project-deep-dive.md)) |
| Screen | Hiring-manager screen | 25–45 min | FDE manager | [FDE Mock · Hiring-Manager Screen](https://app.toughtongueai.com/run/fde-mock-hiring-manager-screen-6ae99bc8dc55b99ef8960367/) |
| Screen | Technical screen (coding) | 40–60 min | FDE or engineer | [FDE Mock · Build a New Project](https://app.toughtongueai.com/run/fde-mock-build-a-new-project-6ae99bf98bc7ec8ee5168a23/) |
| Take-home (some loops) | Build + present | A few hours, then 45 min | Two engineers | [FDE Mock · Take-Home Presentation](https://app.toughtongueai.com/run/fde-mock-take-home-presentation-6ae99b5e073a01869c9e770f/) |
| Onsite | Decomposition | 45–60 min | Senior FDE playing the customer | [FDE Mock · Decompose, Ship and Roll Out](https://app.toughtongueai.com/run/fde-mock-decompose-ship-and-roll-out-6ae99ba9dc55b99ef8960366/) |
| Onsite | Practical coding (build, extend or debug) | 45–60 min | Engineer | [FDE Mock · Extend and Debug](https://app.toughtongueai.com/run/fde-mock-extend-and-debug-6ae99c1d073a01869c9e7830/) |
| Onsite | AI deployment (RAG, agents, evals) | 45–60 min | FDE or applied AI engineer | [FDE Mock · LLMs and RAG](https://app.toughtongueai.com/run/fde-mock-llms-and-rag-6ae99b2a8bc7ec8ee5168a1a/) |
| Onsite | Integration and security | 45 min | FDE or solutions architect | [FDE Mock · Enterprise Integration](https://app.toughtongueai.com/run/fde-mock-enterprise-integration-6b17030e534501cac5a80368/) |
| Onsite | Customer room | 30–45 min | Manager or deployment lead | [FDE Mock · Customer Room: Scope Push](https://app.toughtongueai.com/run/fde-mock-customer-room-scope-push-6ae99c2d073a01869c9e783c/) |
| Onsite | Project deep dive | 45 min | Senior engineer | [FDE Mock · Project Deep Dive](https://app.toughtongueai.com/run/fde-mock-project-deep-dive-6ae99b42dc55b99ef896035f/) |
| Onsite | Behavioral / values | 30–45 min | Manager or cross-functional partner | [Interview Coach: STAR Method](https://app.toughtongueai.com/run/interview-coach-star-method-679c5fcaa2e8b61e2103254c/) |

Not every loop has every round. AI labs lean on the AI deployment and system design rounds. Data-platform companies lean on decomposition. Cloud providers often add a behavioral round with role-knowledge questions.

---

## Round by round

### 1. Hiring-manager screen

- **Format:** About you, why FDE, one project, then a short customer moment or a small open problem.
- **What they score:** Do you want to sit with customers? Can you tell a project with your own part in it? Do you ask before you answer?
- **Common failure modes:**
  - "Why FDE" that sounds like "I want to be a software engineer but with travel".
  - A project story with "we" in every sentence and no numbers.
  - Solving the open problem in the first 30 seconds without a single question.
- **Practice:** [FDE Mock · Hiring-Manager Screen](https://app.toughtongueai.com/run/fde-mock-hiring-manager-screen-6ae99bc8dc55b99ef8960367/) · [OpenAI FDE Hiring Manager Screen](https://app.toughtongueai.com/run/openai-fde-hiring-manager-screen-6b16f329bcfa2d04eb143dba/)

### 2. Decomposition (the signature FDE round)

- **Format:** The interviewer plays a customer with a vague ask ("cut traffic congestion", "help our analysts"). You clarify, break it into parts, cut an MVP, and plan a rollout. Expect a curveball halfway through.
- **What they score:** Questions before solutions. A clear model of the entities and the workflow. A first slice small enough to ship. A way to know it worked.
- **Common failure modes:**
  - Jumping to architecture (Kafka, vector DB) before knowing who the user is.
  - A decomposition with no owner per step and no data source per fact.
  - An MVP that is really the whole product.
  - Ignoring the curveball, or restarting from scratch when it lands.
- **Practice:** [FDE Mock · Clarify the Vague Ask](https://app.toughtongueai.com/run/fde-mock-clarify-the-vague-ask-6ae99b18dc55b99ef896035e/) → [FDE Mock · Break It Down](https://app.toughtongueai.com/run/fde-mock-break-it-down-6ae99b888bc7ec8ee5168a1c/) → [FDE Mock · Decompose, Ship and Roll Out](https://app.toughtongueai.com/run/fde-mock-decompose-ship-and-roll-out-6ae99ba9dc55b99ef8960366/)
- **Read:** [reading/decomposition.md](reading/decomposition.md)

### 3. Practical coding: build something new

- **Format:** A vague ticket and an empty file. Often practical (a link checker, a webhook receiver, a scheduler) rather than a puzzle. Some loops ban AI help; some require it.
- **What they score:** Clarifying before typing, a plan with time boxes, working code with tests, handling messy input, and talking while you work.
- **Common failure modes:** Silent coding. No tests until the end. Over-building abstractions. Missing the obvious edge case (duplicates, retries, empty pages).
- **Practice:** [FDE Mock · Build a New Project](https://app.toughtongueai.com/run/fde-mock-build-a-new-project-6ae99bf98bc7ec8ee5168a23/)
- **Read:** [reading/coding-rounds.md](reading/coding-rounds.md)

### 4. Practical coding: extend and debug

- **Format:** Someone else's codebase. Add a feature without breaking it, then chase a production bug from symptoms, logs and a trace.
- **What they score:** Reading before editing, running the old tests first, the smallest safe change, and hypothesis-driven debugging.
- **Common failure modes:** Rewriting the module. Guessing the cause without asking for data. Fixing the trigger but not the root cause.
- **Practice:** [FDE Mock · Extend and Debug](https://app.toughtongueai.com/run/fde-mock-extend-and-debug-6ae99c1d073a01869c9e7830/) · [FDE Drill · Debug First Moves](https://app.toughtongueai.com/run/fde-drill-debug-first-moves-6ae9dc73fb89777af74478d4/)

### 5. AI-assisted coding

- **Format:** You drive an AI coding agent (or your own tool) to build a feature. The interviewer watches how you prompt, read and verify.
- **What they score:** Defining "done" before prompting, small asks, reading the whole diff, tests as the contract, knowing when to type it yourself.
- **Common failure modes:** Pasting the whole problem in one prompt. Accepting a diff you did not read. No tests, so no way to know the agent was wrong.
- **Practice:** [FDE Mock · AI-Assisted Coding](https://app.toughtongueai.com/run/fde-mock-ai-assisted-coding-6ae99c3e073a01869c9e7846/)

### 6. AI deployment: LLMs, RAG and agents

- **Format:** "A bank wants an assistant over its policy documents" or "an insurer wants an agent that processes claims". You design it end to end and defend each choice.
- **What they score:** When to use retrieval vs a better prompt vs fine-tuning, chunking and citations, tool design, where a person approves, identity and permissions.
- **Common failure modes:** Naming tools instead of reasoning. No plan for wrong answers. An agent that can take irreversible actions with no human gate.
- **Practice:** [FDE Mock · LLMs and RAG](https://app.toughtongueai.com/run/fde-mock-llms-and-rag-6ae99b2a8bc7ec8ee5168a1a/) · [FDE Mock · Agents and Tool Use](https://app.toughtongueai.com/run/fde-mock-agents-and-tool-use-6b1703b19920b6d47482b5f8/)
- **Read:** [reading/rag-for-fdes.md](reading/rag-for-fdes.md) · [reading/agents-and-tool-use.md](reading/agents-and-tool-use.md)

### 7. Evals, safety and cost

- **Format:** Often the second half of the AI round. "The pilot is wrong one time in five and the customer is upset. What do you do?"
- **What they score:** Sizing the problem with data, tracing failures to a step, a test set that gates releases, guardrails in code, and a cost estimate.
- **Common failure modes:** "We'll fine-tune it." Promising a fix date before knowing the cause. Safety rules that live only in the prompt.
- **Practice:** [FDE Mock · Evals and Safety](https://app.toughtongueai.com/run/fde-mock-evals-and-safety-6ae99b7c073a01869c9e7711/)
- **Read:** [reading/evals-safety-cost.md](reading/evals-safety-cost.md)

### 8. Data and enterprise integration

- **Format:** Sync two messy systems into one trustworthy record, or connect an AI assistant to a vendor system, email and an identity provider.
- **What they score:** Stable ids, matching rules with a safe default, conflict rules per field, idempotent runs, auth that acts as the right identity, and failure handling.
- **Common failure modes:** Matching on name only. No answer to "what happens when the sync runs twice?". A service account with admin rights to everything.
- **Practice:** [FDE Mock · Data Integration](https://app.toughtongueai.com/run/fde-mock-data-integration-6ae99c53dc55b99ef89603cb/) · [FDE Mock · Enterprise Integration](https://app.toughtongueai.com/run/fde-mock-enterprise-integration-6b17030e534501cac5a80368/)
- **Read:** [reading/integration.md](reading/integration.md)

### 9. Customer room

- **Format:** A role-play with an executive. They want three more features by the same date, or a rollout slipped and you have two minutes to explain it.
- **What they score:** Finding the goal behind the ask, saying no with a path to yes, separating promises from estimates, plain words.
- **Common failure modes:** Saying yes to everything. Saying no with no alternative. Jargon. Hiding the bad news in paragraph three.
- **Practice:** [FDE Mock · Customer Room: Scope Push](https://app.toughtongueai.com/run/fde-mock-customer-room-scope-push-6ae99c2d073a01869c9e783c/) · [FDE Mock · Customer Room: Explain It to the COO](https://app.toughtongueai.com/run/fde-mock-customer-room-explain-it-to-the-coo-6ae99c11dc55b99ef896038f/)
- **Read:** [reading/customer-room.md](reading/customer-room.md)

### 10. Project deep dive

- **Format:** You pick one real project. Two-minute overview, then 40 minutes of "why this, not that", "what broke", "what did *you* do".
- **What they score:** Ownership, depth, honest trade-offs, numbers, customer impact.
- **Common failure modes:** Picking a project you only watched. No numbers. Cannot say what you would do differently.
- **Practice:** [FDE Mock · Project Deep Dive](https://app.toughtongueai.com/run/fde-mock-project-deep-dive-6ae99b42dc55b99ef896035f/)
- **Read:** [reading/project-deep-dive.md](reading/project-deep-dive.md)

### 11. Take-home and live extension

- **Format:** A time-boxed build (a semantic search prototype, a small report), then a presentation and often a live change to your own code.
- **What they score:** Scoping, a thin working path, one honest number against a baseline, how you used and checked AI tools, and calm live edits.
- **Common failure modes:** Over-building past the time box. A README that buries the result. Breaking your own tests during the live extension.
- **Practice:** [FDE Mock · Take-Home Presentation](https://app.toughtongueai.com/run/fde-mock-take-home-presentation-6ae99b5e073a01869c9e770f/) · [FDE Mock · Take-Home Live Extension](https://app.toughtongueai.com/run/fde-mock-take-home-live-extension-6b1703187225fc638dbc3eca/)

### 12. System design and behavioral

- **Format:** A system design round, often agentic or LLM-shaped, and a values round with STAR stories about ambiguity, ownership and conflict.
- **What they score:** Requirements first, a clear data flow, trade-offs. For behavioral: specific stories with your decisions in them.
- **Practice:** [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/) · [SD Mock · Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) · [Interview Coach: STAR Method](https://app.toughtongueai.com/run/interview-coach-star-method-679c5fcaa2e8b61e2103254c/)

---

## Company by company

The course has a full mock set for four companies, built from what candidates publicly report. Each mock is a practice room in the *style* of that loop, not a copy of any company's real questions. Lengths below are the mock lengths.

| Company | Round (as practiced in the course) | Mock length | What it stresses | Mock |
|---|---|---|---|---|
| **Anthropic** | Technical use case screen | 30 min | Clarify a document-heavy job, design the MCP tools Claude calls, commit to a small first version | [Anthropic FDE Technical Use Case Screen](https://app.toughtongueai.com/run/anthropic-fde-technical-use-case-screen-6b16f31c4380019eb45efc8c/) |
| | Multi-level coding | 45 min | One small system that grows over four levels; clean code that survives new requirements | [Anthropic FDE Multi-Level Coding](https://app.toughtongueai.com/run/anthropic-fde-multi-level-coding-6b16f3a681eeffd2ba064285/) |
| | Live debugging | 30 min | Reproduce and fix a retrieval bug from code and a trace | [Anthropic FDE Live Debugging](https://app.toughtongueai.com/run/anthropic-fde-live-debugging-6b16f4329c64f370d0672180/) |
| | Final panel solution design | 45 min | An agent that answers and acts, with guardrails and data residency | [Anthropic FDE Final Panel](https://app.toughtongueai.com/run/anthropic-fde-final-panel-6b16f4acb7ab0496bd8aa7f5/) |
| **OpenAI** | Hiring manager screen | 25 min | Why this role, one project end to end with numbers, a hard customer moment | [OpenAI FDE Hiring Manager Screen](https://app.toughtongueai.com/run/openai-fde-hiring-manager-screen-6b16f329bcfa2d04eb143dba/) |
| | Coding round (no AI help) | 40 min | A small integration problem: retried, out-of-order webhooks | [OpenAI FDE Coding Round](https://app.toughtongueai.com/run/openai-fde-coding-round-6b16f2d3534501cac5a80355/) |
| | Case study presentation | 40 min | Short prep, then a recommendation backed by a failed offline trial | [OpenAI FDE Case Study Presentation](https://app.toughtongueai.com/run/openai-fde-case-study-presentation-6b16f3a0534501cac5a80359/) |
| | LLM systems round | 40 min | Trace one request through identity, access, retrieval, drafting and validation | [OpenAI FDE LLM Systems Round](https://app.toughtongueai.com/run/openai-fde-llm-systems-round-6b16f4257225fc638dbc3eab/) |
| **Google (Cloud)** | Coding round | 40 min | Practical code with tests, then follow-ups that change the requirement | [Google FDE Coding Round](https://app.toughtongueai.com/run/google-fde-coding-round-6b16f2e0dcaddf68cd10fe2a/) |
| | Vibe coding session | 45 min | Build with your own AI coding tool, narrate each prompt, adapt mid-way | [Google FDE Vibe Coding Session](https://app.toughtongueai.com/run/google-fde-vibe-coding-session-6b16f397b7ab0496bd8aa7f2/) |
| | Agentic system design | 45 min | Enterprise agent: tools, grounding, identity, evaluation | [Google FDE Agentic System Design](https://app.toughtongueai.com/run/google-fde-agentic-system-design-6b16f4067225fc638dbc3eaa/) |
| | Googleyness and role knowledge | 30 min | Stories on ambiguity and ownership, then quick questions on agents and AI security | [Google FDE Googleyness and Role Knowledge](https://app.toughtongueai.com/run/google-fde-googleyness-and-role-knowledge-6b16f4654380019eb45efc91/) |
| **Palantir** | Technical screen (no AI help) | 45 min | Two data tasks with messy input: overlaps, re-sent reports, empty pages | [Palantir FDE Technical Screen](https://app.toughtongueai.com/run/palantir-fde-technical-screen-6b16f316af6df5de7bc84461/) |
| | Decomposition | ~43 min, two rounds | Vague real-world problems, played by the interviewer as customer | [Palantir FDE Decomposition](https://app.toughtongueai.com/run/palantir-fde-decomposition-6ae99cd68bc7ec8ee5168aa6/) |
| | Learning round | 40 min | Read unfamiliar docs, explain them back, extend the library safely | [Palantir FDE Learning Round](https://app.toughtongueai.com/run/palantir-fde-learning-round-6b16f39b4380019eb45efc8f/) |
| | Re-engineering round | 40 min | Reproduce and fix a subtle bug against a written contract | [Palantir FDE Re-engineering Round](https://app.toughtongueai.com/run/palantir-fde-re-engineering-round-6b16f431b7ab0496bd8aa7f3/) |

**Two general rooms** for loops not listed above:

| Room | Shape | Mock |
|---|---|---|
| Startup | Two rounds, ~43 min: a payment-event service with duplicates and out-of-order events, then a customer-facing round | [FDE Mock · Startup Room](https://app.toughtongueai.com/run/fde-mock-startup-room-6ae99d71dc55b99ef896044a/) |
| Cloud provider | Two rounds, ~43 min: migrate a nightly report job off an old database with in-country data rules, then more | [FDE Mock · Cloud Room](https://app.toughtongueai.com/run/fde-mock-cloud-room-6ae99d928bc7ec8ee5168b19/) |

**Loop videos:** [Anthropic's Loop, Four Stations](https://www.loom.com/share/3a7ff0405438485b85be04a0809d1333) · [OpenAI's Loop, Four Stations](https://www.loom.com/share/a77d086f8caf4d629fb76c650c30315f) · [Google's Loop, Station by Station](https://www.loom.com/share/10c5a57da98a4137b51b6a7951c9505d) · [Palantir's Loop, Stop by Stop](https://www.loom.com/share/7539cfd6664b432298fc7fadaea7af51) · [Four Rooms, One Spine](https://www.loom.com/share/4d83ab1ce63e431c913b569201b12a67)

**Company write-ups:** [Anthropic FDE interview](https://www.toughtongueai.com/blog/anthropic-forward-deployed-engineer-interview) · [OpenAI FDE interview](https://www.toughtongueai.com/blog/openai-forward-deployed-engineer-interview) · [Google FDE interview](https://www.toughtongueai.com/blog/google-forward-deployed-engineer-interview)

---

## What every round scores

Five signals run through the whole loop. If you remember nothing else, remember these.

| Signal | What it looks like | What kills it |
|---|---|---|
| **Clarify first** | Two to five sharp questions before any design | Solving the wrong problem fast |
| **Structure** | Entities, workflow, owners, data sources, in that order | A list of technologies |
| **Ship small** | A slice one team can use in two weeks, with a metric | A roadmap with no first step |
| **Engineering depth** | Working code, tests, failure handling, honest trade-offs | Hand-waving at "we'd add caching" |
| **Customer sense** | Plain words, a clear ask, no surprises | Jargon, over-promising, hiding bad news |

The [FDE Diagnostic](https://app.toughtongueai.com/run/fde-diagnostic-6ae99ba2073a01869c9e7716/) scores you on five signals in 20 minutes. Take it first, then re-take it at the end with the [FDE Diagnostic · Re-take](https://app.toughtongueai.com/run/fde-diagnostic-re-take-6ae99bf4dc55b99ef896036d/).

---

## Practice the whole loop

- [FDE Mock · Full Loop](https://app.toughtongueai.com/run/fde-mock-full-loop-6ae99db98bc7ec8ee5168b55/): a compressed onsite in one 45-minute call. Decomposition, a coding talk-through, a customer moment and a deep dive.
- [The Loop, Round by Round](https://www.loom.com/share/bf73fab08f0a4d898e30557a8af10ae0) (video).
- The full course: [FDE Interview Prep: AI Coach Edition](https://app.toughtongueai.com/collections/6ae9df2524bf67e8b0108029/?utm_source=github&utm_medium=readme&utm_campaign=fde-interview-handbook).
