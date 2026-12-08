# LLMs and RAG for FDEs: An Assistant Over a Customer's Documents

"A bank wants an assistant over its policy documents" is one of the most common FDE design prompts. You are not being tested on the latest library. You are being tested on whether you can make it correct, explainable and shippable at a real customer.

---

## First: do they need retrieval at all?

| Option | Use when | Avoid when |
|---|---|---|
| **Better prompt** | The knowledge is small and stable, fits comfortably in context | Documents change often or are large |
| **Retrieval (RAG)** | Answers live in many documents that change; citations are needed | The task is style or format, not facts |
| **Fine-tuning** | You need a consistent format, tone or narrow skill at scale | You need fresh facts or citations |

Most enterprise document assistants start with retrieval plus a solid prompt. Say why in one sentence.

---

## The pipeline, with a reason for each box

```
Documents -> Parse -> Chunk + label -> Embed + index
                                            |
Question -> Rewrite (optional) -> Retrieve (keyword + meaning) -> Rerank
                                            |
                              Prompt with chunks -> Answer with citations -> Checks
```

| Step | Why it exists | What goes wrong |
|---|---|---|
| Parse | PDFs and scans are messy | Tables flattened, headers lost |
| Chunk | Models need focused passages | Chunks split a rule from its exception |
| Label | Filter by product, region, date, access level | Users see policies they shouldn't |
| Embed + index | Find passages by meaning | Misses exact terms like codes and ids |
| Keyword search | Finds exact terms | Misses paraphrases |
| Rerank | Puts the best few on top | Adds latency and cost |
| Prompt | Tells the model to answer only from sources | Model fills gaps from memory |
| Citations | Lets users verify | Citations that point to the wrong chunk |
| Checks | Catch unsupported answers | No check at all |

### Chunking that respects the document

- Split on structure (sections, headings), not a fixed character count alone.
- Keep the section title and document name with each chunk.
- Attach metadata: document, version, effective date, region, access group.

### Why meaning search needs keyword search beside it

Embeddings are good at "what is the travel reimbursement policy" and weak at "form TR-27" or an account code. Use both and merge the results (hybrid retrieval). Interviewers like hearing this because it shows you've hit the failure in practice.

### Access control belongs in retrieval

Filter chunks by the user's permissions **before** they reach the model. Never ask the model to "not mention" restricted content.

---

## When an answer is wrong: find the failing step

Walk backward through the pipeline:

1. **Was the right chunk retrieved?** If not: chunking, labels, or retrieval.
2. **Was it in the prompt?** If not: reranking cut it, or the context limit did.
3. **Did the model use it?** If not: prompt or model choice.
4. **Was the source itself out of date?** If so: ingestion and versioning.

Each answer points to a different fix. Saying this out loud is the single strongest signal in an LLM round.

---

## From first question to pilot

1. Collect 30–50 real questions from the users, with correct answers and source documents.
2. Build the thinnest pipeline that answers them with citations.
3. Measure: retrieval hit rate (right chunk in top k) and answer correctness.
4. Pilot with one team, with a thumbs-down button that captures the question and answer.
5. Review failures weekly; each one becomes a test case.

See [evals-safety-cost.md](evals-safety-cost.md) for the release gate.

---

## Words to use precisely

- **Context window:** how much text the model can read at once.
- **Embedding:** a vector that represents meaning; close vectors mean similar text.
- **Top k:** how many chunks you retrieve.
- **Grounding:** the answer is supported by the provided sources.
- **Hallucination:** a confident answer not supported by sources.

---

## Watch

- [How a Language Model Works](https://www.loom.com/share/2744da65959249a1b288961a97d341d4)
- [RAG, End to End](https://www.loom.com/share/282fff781fd84ba8be6a40198379fd7e)

## Practice

- Coach: [FDE Coach · LLMs and RAG](https://app.toughtongueai.com/run/fde-coach-llms-and-rag-6ae99d2edc55b99ef8960432/)
- Mock: [FDE Mock · LLMs and RAG](https://app.toughtongueai.com/run/fde-mock-llms-and-rag-6ae99b2a8bc7ec8ee5168a1a/)
- Company style: [Anthropic FDE Live Debugging](https://app.toughtongueai.com/run/anthropic-fde-live-debugging-6b16f4329c64f370d0672180/) · [OpenAI FDE LLM Systems Round](https://app.toughtongueai.com/run/openai-fde-llm-systems-round-6b16f4257225fc638dbc3eab/)
