# System Design Questions (the FDE Way)

**What this round tests:** The same design skills as any system design round, with an FDE twist: the system usually lives inside a customer's environment, touches their data and identity, and often includes an LLM or agent. Requirements, data flow and trade-offs matter more than drawing every box.

Guides: [reading/rag-for-fdes.md](../reading/rag-for-fdes.md) · [reading/agents-and-tool-use.md](../reading/agents-and-tool-use.md) · [reading/integration.md](../reading/integration.md)

## Answer framework

| Step | Time | FDE twist |
|---|---|---|
| Requirements | 5–8 min | Who the customer's users are, data residency, identity provider, systems you must integrate with |
| Sizing | 3–5 min | Requests, documents, tokens per request, cost per month |
| High-level design | 10–15 min | Data flow from customer systems to users, where the model sits |
| Deep dive | 10–15 min | The riskiest part: retrieval quality, tool safety, sync correctness |
| Trade-offs and rollout | 5 min | What ships first, how you'd know it works, what you'd change at 10x |

---

## Questions

### Warm-up

1. Design a URL shortener, then tell me what changes if a bank wants it deployed in their own cloud account.
2. Design a notification service that sends emails and SMS for a customer's app.
3. How would you design an API so a customer's systems can push events to you reliably?

### Core

4. Design ChatGPT: a chat assistant with streaming answers, conversation history and file uploads.
5. Design an assistant that answers employee questions over 50,000 internal documents, with per-department access rules.
6. Design an enterprise agent that reads a freight forwarder's shipment emails, updates their system and drafts replies.
7. Design a system that syncs customer records nightly from three SaaS tools into one warehouse.
8. Design an eval platform that runs a customer's test set on every prompt change and blocks bad releases.
9. Design a multi-tenant deployment of an AI assistant where each customer's data must stay isolated.
10. Design a pipeline that moves a retailer's nightly reports from an on-premises database to the cloud, with data staying in the country.

### Hard

11. Design a voice assistant for a call center that looks up account information during the call. Where does latency go?
12. Design rate limiting and fair GPU usage for an assistant shared by 200 enterprise customers.
13. A customer requires that no data ever leaves their network, but wants a modern LLM assistant. What are your options?
14. Design the audit trail for an agent that can make account changes at a bank.

---

## Worked example: Q5, the internal document assistant

**Requirements:** 10,000 employees, ~500 questions an hour at peak, answers with citations, department-level access, documents updated daily, company SSO.

**Sizing:** 50,000 documents × ~20 chunks ≈ 1M chunks. Each question: ~5 chunks × ~400 tokens + question + answer ≈ 3,000 tokens.

**Design**

```
SSO -> API gateway -> Question service
                          |-> Retrieval (keyword + vector index, filtered by user's groups)
                          |-> Reranker
                          |-> LLM (answer with citations)
                          |-> Checks (citation present, scope)
Doc sources -> Ingestion (parse, chunk, label with access groups, version) -> Indexes
```

**Deep dive: access control.** Group membership comes from the identity provider at query time. Every chunk carries its access groups. Filtering happens inside the retrieval query, before ranking, so restricted text never reaches the model. Cache group lookups for a few minutes; re-sync on change.

**Trade-offs:** hybrid search adds a second index but fixes exact-term misses. Reranking adds latency; skip it for short, high-confidence queries.

**Rollout:** one department, a 100-question eval set, thumbs-down feedback, then widen.

---

**Practice this live:** [SD Coach · The System Design Interview](https://app.toughtongueai.com/run/sd-coach-the-system-design-interview-6ae5eb5aa813091933093c98/) · [SD Coach · Agentic AI](https://app.toughtongueai.com/run/sd-coach-agentic-ai-6ae5ebf559cfb2ce2aea46c7/) · [SD Mock · Design ChatGPT](https://app.toughtongueai.com/run/sd-mock-design-chatgpt-6ab965e611ad3a77fcfea79f/) · [Google FDE Agentic System Design](https://app.toughtongueai.com/run/google-fde-agentic-system-design-6b16f4067225fc638dbc3eaa/) · [FDE Mock · Cloud Room](https://app.toughtongueai.com/run/fde-mock-cloud-room-6ae99d928bc7ec8ee5168b19/)
