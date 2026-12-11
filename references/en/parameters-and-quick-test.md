# Basic RAG parameters and the quick test (en-US edition)

Source: *RAG for Lawyers*, Elio Nakano (chs. 3, 4, 6, 8 and 11). The book has no audit checklists; this is a synthesis of the adjustments and the test it describes.

## A. Parameters and decisions (what someone has to adjust)
There is no "magic number": it depends on the document type and use.
- **Chunking** (ch. 3): chunk size (too small loses context; too large brings back the original problem); overlap; respecting the structure (cut at the end of a clause, not mid-clause); what to keep together (section heading attached to each piece). In contracts, respect the numbering; standardized documents split better than chaotic contracts full of tacked-on amendments.
- **Metadata** (chs. 3, 4, 5): source document, page, section or clause, date, type (contract, policy, legal opinion), version. They sit alongside the vector and do not enter its math; if the document's name should influence the meaning of the search, it must be in the piece's text.
- **Embedding model** (chs. 4, 6): the same one for documents and questions. A vector is static: if the text changes, generate the embedding again.
- **How many pieces and the cutoff criterion** (chs. 7, 8): usually 3 to 10 (top 3, top 5, top 10). Cut by quantity (e.g., top 5), by minimum score (e.g., above 0.75; if none reaches it, the system can report that it found nothing relevant), or a combination. Too loose = noise; too strict = nothing may come back. Golden rule: better a few good pieces than many mediocre ones.
- **Context instruction** (ch. 9): see `context-instruction.md`.
- **Curating the knowledge base** (chs. 2, 11): choose what goes in; remove old versions or mark the one in force; separate confidential material from what everyone can consult; update when an amendment, new policy or legal opinion comes out; quality over quantity.

## B. A quick test you can run (ch. 11)
1. Take a clause you know well (e.g., limitation of liability or venue).
2. Ask three different questions about the same subject:
   - using the exact words of the clause;
   - using synonyms ("cap on damages," "how much could we be required to pay");
   - asking a broader question ("what are the financial risks of this contract?").
3. Check whether the system retrieves the right clause and whether it cites the source correctly.
4. If it doesn't retrieve it, the problem is almost always in extraction, chunking or the quality of the knowledge base, not in "the AI" itself. Identify the step with `failure-diagnosis.md`.

## C. Evolutions and alternatives (ch. 11; context only, the book doesn't go deep)
- Basic RAG (Naive RAG) "is technically outdated" given evolutions and other more efficient methodologies, but understanding the basic mechanism is essential to understand the improved ones. RAG was born in 2020; ways of splitting documents, measuring similarity, ranking results and combining sources have all improved.
- **RAG with Agents (Agentic RAG):** the tool evaluates its own research, notices whether the initial search was incomplete, cross-checks new data, and only then formulates the final answer.
- **RAG with Graphs (GraphRAG):** maps web-like connections between documents (e.g., the company in one contract has the same attorney-in-fact as a different agreement).
- Technologies that complement or, in some scenarios, reduce reliance on classic RAG: very large context windows; reasoning models; fine-tuning / continual pre-training (more expensive and less flexible than RAG); long-term memory systems; Knowledge Graphs + LLMs; Retrieval-Augmented Fine-Tuning (RAFT) and hybrid techniques.
- Book message: the specific limitations of basic RAG "are not the end of the line, but rather the starting point" for increasingly sophisticated tools.
