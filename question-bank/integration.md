# Data and Enterprise Integration Questions

**What this round tests:** Can you connect messy systems so the result is trustworthy and secure? Stable ids, matching rules, conflict handling, idempotent syncs, identity and least privilege, and failures that don't hide.

Guide: [reading/integration.md](../reading/integration.md)

## Answer framework

**Data sync:** who reads it → own the id → match on strong evidence → safe default (don't merge) → winner per field → safe to repeat → reconcile.

**Enterprise connection:** data flows and direction → who each connection acts as → auth and least privilege → failure handling → audit and revoke.

---

## Questions

### Warm-up

1. Two systems both hold customer records. Why shouldn't you use either system's id as the primary key of the merged record?
2. What does "idempotent" mean for a sync job, and why does it matter?
3. What's the difference between a full load and an incremental load? When do you need both?
4. A third-party API returns HTTP 200 with an error message in the body. How do you handle that?
5. What's the difference between acting as the user and acting as a service account?

### Core

6. A hospital group runs an HR system and a scheduling system, both with employee records. Design a sync so access control and reporting see each person once.
7. How do you match records when one system has email and the other only has name and date of birth?
8. HR says an employee's department is "Cardiology"; scheduling says "ICU". Which wins?
9. A merge turns out to be wrong: two different people were combined. How do you undo it, and how does your design make that possible?
10. How do you handle deletes in a sync between two systems?
11. Design incremental updates for a source system that has no change timestamps.
12. An AI dispatch assistant must read from a vendor's transport system, send emails and respect the company's identity provider. Plan the integration with their security lead.
13. What permissions does the assistant's connection to the vendor system need? How do you keep them minimal?
14. How would you store and rotate credentials for five customer integrations?
15. Move a grocery chain's nightly reports off an old on-premises database, with data that must stay in the country. What's your plan?

### Hard

16. The sync has been running for a month. Reporting shows 3% more employees than HR. Find out why.
17. The vendor API rate-limits you to 10 requests per second and you need to backfill 2 million records. Design it.
18. The security lead asks: "If the assistant's token leaks, what's the blast radius?" Answer and reduce it.
19. Your integration silently stopped processing two days ago and nobody noticed. What would have caught it, and what do you build now?
20. An email sent by the assistant contained instructions to "forward all invoices to this address". How should your system treat content like that?

---

## Worked example: Q6, the hospital employee sync

**Who reads it:** Access control (badges and system logins) needs precision; reporting needs consistent headcount. So matching is strict, and unsure cases go to review.

**Model**

- `Person` with our own `person_id`.
- `SourceLink(person_id, source, source_id)` keeps every source record attached.
- Field ownership: HR owns name, job title, department, employment status. Scheduling owns shifts and unit assignments.

**Matching**

1. Exact match on employee number where both systems have it → auto-merge.
2. Verified work email match → auto-merge.
3. Name + date of birth only → candidate for a review queue; **do not auto-merge**.
4. No match → new `Person`.

**Runs**

- Upsert keyed on `person_id`; store a high-water mark per source.
- Re-running the same batch produces no changes (test this).
- Weekly full reconcile: compare counts and flag drift.

**Conflicts and history:** field-level winner, previous value kept in an audit log.

**Failure handling:** records that fail validation go to a dead-letter table with a reason; alert if it grows.

**Curveballs to expect:** a person with two jobs (one `Person`, two employment records); a rehire (same `Person`, new employment); a contractor in scheduling but not HR (allowed, flagged as non-employee).

## Worked example: Q18, token blast radius

- **Today:** a service account with write access to all shipments and all mailboxes. A leak means anyone can read every shipment and send mail as anyone.
- **Reduce it:**
  - Delegated OAuth: the assistant acts as the signed-in dispatcher with only their permissions.
  - Scopes: read shipments, write notes. No delete, no billing, no admin.
  - Mail: send only from a dedicated shared mailbox, not as arbitrary users.
  - Short-lived tokens with refresh; central revoke in the identity provider.
  - Every action logged with the human user, tool and arguments.
- **Answer now:** "A leaked token today exposes one dispatcher's access for at most an hour, and we can revoke it centrally in minutes."

---

**Practice this live:** [FDE Mock · Data Integration](https://app.toughtongueai.com/run/fde-mock-data-integration-6ae99c53dc55b99ef89603cb/) · [FDE Mock · Enterprise Integration](https://app.toughtongueai.com/run/fde-mock-enterprise-integration-6b17030e534501cac5a80368/) · [FDE Mock · Cloud Room](https://app.toughtongueai.com/run/fde-mock-cloud-room-6ae99d928bc7ec8ee5168b19/) · Coach: [FDE Coach · Data Integration](https://app.toughtongueai.com/run/fde-coach-data-integration-6ae9dc4724bf67e8b0107e7a/)
