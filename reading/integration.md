# Data and Enterprise Integration

Half of real FDE work is getting systems to talk to each other without lying. Interviews test this in two ways:

- **Data integration:** "Sync these two systems so we see one person once."
- **Enterprise integration:** "Connect our AI assistant to the vendor system, email and our identity provider. Securely."

---

## Part 1: Two messy systems, one trustworthy record

### Start with who reads the result

Before matching rules, ask: who reads the merged record, and what do they do with it?

- Access control needs **precision**: a wrong merge gives someone the wrong door badge.
- Reporting can tolerate some noise but needs **consistent counts**.

This decides how strict matching should be.

### The five design moves

| Move | What to say |
|---|---|
| **1. Own the id** | Every merged record gets your own stable id. Source ids are stored as attributes, never as the primary key. |
| **2. Match on strong evidence** | Match on the strongest shared key first (employee number, verified email). Weaker signals (name + birth date) only raise a candidate for review. |
| **3. Safe default** | When unsure, **don't merge**. A duplicate is annoying; a wrong merge is a security or compliance incident. |
| **4. Winner per field** | Pick a source of truth per field, not per record. HR owns job title; the badge system owns last access. |
| **5. Safe to repeat** | Every run is idempotent: running it twice gives the same result. Use upserts keyed on your id and a high-water mark for incremental loads. |

### A sketch you can draw in the interview

```
HR system ──┐                      ┌─> Access control
            ├─> Staging ─> Match ─> Golden record ─┤
Scheduling ─┘     (raw)   (rules +  (own id,        └─> Reporting
                           review    field-level
                           queue)    winners)
```

### Questions you should expect

- *What happens when a person changes their name?* Name is not the key; the merged id is stable.
- *Two sources disagree on department.* Field-level winner, plus an audit log of the overwritten value.
- *A merge was wrong. How do you undo it?* Keep source links and merge history so you can split.
- *Incremental updates?* Change timestamps or change data capture where available; a periodic full reconcile to catch drift.
- *Deletes?* Soft-delete with a reason. Never hard-delete from a sync.

---

## Part 2: Enterprise integration

The classic prompt: an AI assistant must read from and write to a vendor system, send email and respect the company's identity provider.

### Draw the data flows first

For each connection, answer:

| Question | Example answer |
|---|---|
| What data moves, which direction? | Read shipment status; write a note on the shipment |
| Who does this connection **act as**? | The signed-in dispatcher, not a shared admin |
| How does it authenticate? | OAuth with delegated, scoped permissions via the company identity provider |
| What's the smallest permission set? | Read shipments, write notes. No delete, no billing. |
| How do we revoke it? | Central revoke in the identity provider; short-lived tokens |

### Acting as the user, safely

- Prefer **delegated access** (the assistant acts with the user's permissions) over a service account with broad rights.
- If a service account is unavoidable, scope it narrowly and log every action with the human who triggered it.
- Never let the model choose whose identity to use. That decision lives in code.

### Failures that say OK

The worst integration bugs return success while doing nothing useful:

- An API returns 200 with an empty body or an error inside the JSON.
- A webhook is acknowledged but the handler crashes later.
- An email "sends" to a suppressed address.
- A paginated call silently stops at the first page.

Defenses:

- Validate responses against a schema, not just the status code.
- Reconcile: compare counts between source and destination on a schedule.
- Dead-letter queue for anything you could not process, with an alert.
- Retries with backoff and idempotency keys, so a retry can't double-write.

### Security lead questions

- Where does data live, and does any leave the country or region?
- What gets logged, and does any log contain personal data?
- How are secrets stored and rotated?
- What is the blast radius if the assistant's token leaks?

Answer with specifics, and say what you'd confirm with their team.

---

## Watch

- [Two Messy Systems, One Record](https://www.loom.com/share/b9e15692383f43ec86abfe539c53672e)
- [Model Answer, the Sync Question](https://www.loom.com/share/3a4458096be740eea5ac01b44088062b)
- [Acting as the User, Safely](https://www.loom.com/share/bfab9fc4536f41c283ce58ac8f071a57)
- [Failures That Say OK](https://www.loom.com/share/788203d6f0e64df596203dc3d3534c3f)

## Practice

- Coach: [FDE Coach · Data Integration](https://app.toughtongueai.com/run/fde-coach-data-integration-6ae9dc4724bf67e8b0107e7a/)
- Mock: [FDE Mock · Data Integration](https://app.toughtongueai.com/run/fde-mock-data-integration-6ae99c53dc55b99ef89603cb/) · [FDE Mock · Enterprise Integration](https://app.toughtongueai.com/run/fde-mock-enterprise-integration-6b17030e534501cac5a80368/)
- Company style: [FDE Mock · Cloud Room](https://app.toughtongueai.com/run/fde-mock-cloud-room-6ae99d928bc7ec8ee5168b19/)
