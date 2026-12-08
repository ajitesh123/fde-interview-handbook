# Agents and Tool Use: Letting a Model Take Actions

An assistant that answers questions is one thing. An agent that **changes** a customer's systems (updates a claim, sends an email, moves money) is a different risk class. FDE interviews test whether you can tell the two apart and design the guardrails.

---

## Do you need an agent at all?

| Shape | Use when | Example |
|---|---|---|
| Single call | One input, one output, no actions | Summarize a lease |
| Fixed workflow | Steps are known; the model fills in each | Extract fields, validate, draft a letter |
| Agent (model picks the next step) | The path varies per case and needs tools | Investigate a claim across three systems |

Start with the simplest shape that works. Many "agent" asks are a fixed workflow with one or two model calls. Saying so is a strong signal.

---

## One tool call, end to end

```
User request
   -> Model sees: instructions + tool definitions + context
   -> Model returns: "call get_policy(policy_id=123)"
   -> Your code: checks permissions, validates args, calls the API
   -> Result goes back to the model
   -> Model answers or calls the next tool
```

Key point: **the model proposes, your code executes.** Everything between "model returns a call" and "API is hit" is yours to control.

### Designing a good tool

- **One clear job** per tool: `get_claim`, `get_policy`, `draft_decision`. Not `do_claims_stuff`.
- **Typed, narrow inputs** with validation.
- **Descriptions written for the model**: when to use it, when not to.
- **Read tools and write tools separated**, so you can gate writes.
- **Return compact results**, not a 2 MB JSON blob.

### When does an MCP server earn its place?

The Model Context Protocol (MCP) standardizes how tools and data are exposed to models. It earns its place when the same tools will be reused across several assistants or clients, or when a customer's team should own and update the tools themselves. For a single assistant with three tools, plain function definitions may be enough. Give the trade-off, not a slogan.

---

## Guardrails live in code

| Risk | Guardrail |
|---|---|
| Irreversible action (payment, deletion, sending) | Human approval step, enforced in code |
| Over-broad permissions | Tools act as the signed-in user, with scoped tokens |
| Prompt injection from documents or emails | Treat retrieved text as data; never let it change which tools run or with what identity |
| Runaway loops | Max steps, max tokens, timeout per task |
| Wrong amount or field | Validate against business rules before writing |
| Silent failure | Every tool call traced with inputs, outputs and the user |

A rule like "never refund more than $500 without approval" must be an `if` statement, not a sentence in the prompt.

### Decide autonomy by cost of error

| Cost of a wrong action | Autonomy |
|---|---|
| Low and reversible (draft, internal note) | Model acts alone, logged |
| Medium (customer-facing message) | Model drafts, person sends |
| High or irreversible (money, account changes) | Person approves each action |

Raise autonomy only after the eval data supports it.

---

## Traces

You cannot debug an agent from its final answer. Log each step: the prompt, the tool chosen, arguments, results, latency, cost. In an interview, say how you'd find "the step that went wrong" from a trace.

---

## One agent or many?

- **One agent** with good tools is easier to test and debug. Default to it.
- **Several agents** make sense when sub-tasks need very different instructions, tools or permissions (for example, a read-only researcher and a gated writer), or when work can run in parallel.
- Every extra agent adds handoffs, cost and new failure modes. Name them.

---

## A worked outline: the claims agent

1. **Clarify:** Which claims? What does a wrong decision cost? Who signs off today?
2. **Workflow:** read claim → fetch policy → check coverage rules → draft decision → handler approves → update claims system.
3. **Tools:** `get_claim`, `get_policy`, `check_coverage` (deterministic code), `draft_decision`, `update_claim_status` (gated).
4. **Guardrails:** approvals on every status change at first; amount limits in code; full trace.
5. **Evals:** a set of past claims with known outcomes; measure agreement and the cost of disagreements.
6. **Rollout:** shadow mode on one claim type; widen when agreement is high and stable.

---

## Watch

- [One Tool Call, End to End](https://www.loom.com/share/4d15335b2d2f4b3391b28355bdd75353)
- [Guardrails, Traces, One or Many](https://www.loom.com/share/6226d70515454f60a66383d733d2581f)

## Practice

- Coach: [FDE Coach · Agents and Tool Use](https://app.toughtongueai.com/run/fde-coach-agents-and-tool-use-6b170d4138ded352fa9f2ea1/) · [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/)
- Mock: [FDE Mock · Agents and Tool Use](https://app.toughtongueai.com/run/fde-mock-agents-and-tool-use-6b1703b19920b6d47482b5f8/)
- Company style: [Anthropic FDE Final Panel](https://app.toughtongueai.com/run/anthropic-fde-final-panel-6b16f4acb7ab0496bd8aa7f5/) · [Google FDE Agentic System Design](https://app.toughtongueai.com/run/google-fde-agentic-system-design-6b16f4067225fc638dbc3eaa/)
