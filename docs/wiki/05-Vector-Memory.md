# 5. Add Vector Memory

Without memory, every invocation starts from the current state only.
`src/tutorielIAAgentique/masWithMemory.py` lets later questions reuse relevant
earlier answers from the same process.

## How memory works

`AgentMemory` uses a Hugging Face sentence-transformer to embed text and FAISS
to search those embeddings.

After the Synthesizer produces an answer, `store` creates a document containing
the question and answer. Before new research begins, `retrieve` performs a
similarity search using the new question and formats the closest interactions as
context.

The Researcher receives that context with instructions to deepen the earlier
work instead of merely repeating it.

## Run the memory example

```bash
python src/tutorielIAAgentique/masWithMemory.py
```

The script submits three related questions. Watch the `MEMORY CONTEXT` debug
blocks: the first question has no memory, the second can retrieve the first
answer, and the third can retrieve earlier relevant answers.

The first run may download the embedding model. Later runs normally reuse the
local model cache.

## Memory lifetime

Despite the class name, the tutorial's FAISS store is created in memory and is
not written to disk. It persists across questions handled by the same Python
process, but disappears when that process exits.

For durable production memory, serialize the FAISS index and metadata or use a
managed vector database. Define retention, deletion, tenancy, and access-control
policies before storing user conversations.

## Context limits

Retrieved memory and web results are truncated before being inserted into the
prompt. This trades completeness for predictable token use. In a larger system,
prefer token-aware limits, document-level ranking, and summaries over raw
character truncation.

## Experiment

- Ask three questions on unrelated topics and inspect whether retrieval stays
  relevant.
- Increase or decrease the number of retrieved documents.
- Store source metadata and surface it in the final response.
- Add disk persistence, restart the process, and confirm retrieval still works.

Next: [Add self-reflection and Python execution](06-Self-Reflection-and-Python).
