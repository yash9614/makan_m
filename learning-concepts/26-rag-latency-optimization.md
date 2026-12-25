# RAG Latency Optimization — Interview Notes

**Interview question (PwC-style):** Your RAG app takes 15 seconds (retrieve + rerank + generate) but users expect < 3 seconds. How do you optimize?

**Principle:** Latency is a budget. Measure every stage, then own each slice. Do not guess “use a faster model.”

---

## 1. Measure first
Trace: query rewrite, embedding, retrieval, rerank, prompt build, time-to-first-token, generation.
Fix the largest slice first. Typical breakdown: Retrieve 4s + Rerank 3s + Generate 8s = 15s.

## 2. Cut retrieval time
- ANN index (HNSW) with tuned `ef` / `ef_construction`.
- Metadata pre-filters before vector search.
- Parallel vector + keyword (hybrid) search.
- Rerank only top-20 (not top-100).

## 3. Shrink the prompt
Fewer, tighter chunks. Compress context. Generation cost scales with input + output tokens.

## 4. Cache aggressively
- Semantic cache for repeated / similar queries.
- Cache embeddings and prompt prefixes.

## 5. Speed up generation
- Route easy queries to a smaller / faster model.
- Cap max output tokens.
- Streaming (first token < 2s feels instant).

## 6. Additional levers
- Async / parallel stages where possible.
- Approximate results for non-critical paths.
- Hardware: GPU for embedding/rerank, connection pooling, index in memory.

---

## Interview answer structure
1. Instrument and measure every stage.
2. Attack the biggest time slices (retrieval → ANN + filter + smaller rerank; generation → stream + smaller model + shorter context).
3. Add caching and parallelization.
4. Set a latency budget per stage and own it.

**Target example:** Cache + ANN + rerank top-20 + stream → under 3s perceived.

---

*Added from Chandra Sekhar / PwC AI Engineer interview post. Cross-links: 02-why-rag.md, 14-hybrid-rag.md, 06-vector-dbs-chroma.md, 13-evaluation-ragas.md.*
