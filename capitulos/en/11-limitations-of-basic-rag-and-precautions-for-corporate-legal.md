> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 11 — Limitations of Basic RAG and Precautions for Corporate Legal

Basic RAG (Naive RAG) is powerful, but it isn’t magic. It does a good job of solving the problem of “consulting the documents before answering,” but it comes with clear limitations. Knowing them prevents frustration and, above all, prevents risk.

Used in its simple form, it is technically outdated, since there are evolutions of RAG itself and other, more efficient methodologies that produce better results.

Even so, understanding how the basic RAG mechanism works is essential to better understanding these improved methodologies.

## The quality of extraction and chunking determines almost everything

If extraction comes out poorly (crooked OCR, destroyed tables, cut-off text) or if chunking cuts clauses in half, the rest of the system works with defective material.

It’s like handing the intern a case file with missing pages and illegible text. No matter how smart they are, the analysis will be compromised.

In practice: if the answers seem odd or incomplete, the first place to look is the quality of the text that went in and how it was split up.

## An outdated or messy collection leads to poor search

A vector database is only as good as what was put into it.

- If the new amendment wasn’t included, the AI will answer based on the old contract.
- If there are three versions of the same contract and nobody marked which one is in force, it may pull the wrong one.
- If the knowledge base is full of working drafts, discarded versions, and old emails, the noise increases.

A direct analogy: it’s the outdated card file. The index works, but it points to the wrong document.

## The embedding model

The embedding model also doesn’t guarantee that the generated vector captures all the semantic nuances of the texts, which can hurt the retrieval of relevant passages.

## Similarity isn’t perfect

Cosine similarity measures closeness of meaning, but it isn’t infallible.

It may bring back:

- A very similar clause, but from a different contract.
- A passage on the same topic, but with the opposite rule.
- Material that is semantically close but legally irrelevant to that question.

That’s why citing the source is indispensable. Without it, you can’t quickly notice that the system pulled the clause from the wrong contract.

## You are still responsible for validating

RAG reduces fabrication and speeds up search, but it doesn’t transfer responsibility.

The final answer still needs to be checked by a human, especially when:

- The decision has a financial or risk impact.
- The citation seems too good to be true.
- The topic is sensitive (liability, termination, confidentiality, personal data, etc.).

Think of RAG as a very fast, organized intern. It brings the material and even writes a first draft. But you are still the one who signs the legal opinion.

## Privacy and access control

In corporate legal, this is critical.

- Not everyone can see every contract.
- Information about M&A, strategic litigation, or personal data must not leak to people who don’t have access.
- The vector database must respect the same permission rules as the original collection.

If the RAG system doesn’t have well-implemented access control, it may retrieve (and display) a document the user shouldn’t see. That’s as serious as leaving the folder open in the hallway.

## RAG does not eliminate the need for human validation.

Practical day-to-day precautions:

- Keep the knowledge base clean and up to date, with only the current version in force.
- Prefer quality over quantity when adding documents.
- Always ask for (and check) the source citation.
- Treat the answer as a draft, not as the final version.
- Make sure access permissions are respected.
- When the answer seems odd, look at the pieces that were retrieved before “blaming the AI.”

Basic RAG is an excellent tool for corporate legal — as long as it’s used with the same care we already take with interns, shared folders, and drafts. It speeds things up and organizes them. But it doesn’t replace human judgment or control over the collection.

> **Test — A quick test you can run**
>
> Take a clause you know well (e.g., limitation of liability or venue).
>
> Ask three different questions about the same subject:
>
> - using the exact words of the clause;
> - using synonyms (“cap on damages,” “how much could we be required to pay”);
> - asking a broader question (“what are the financial risks of this contract?”).
>
> Check whether the system retrieves the right clause and whether it cites the source correctly. If it doesn’t retrieve it, the problem is almost always in extraction, chunking, or the quality of the knowledge base — not in “the AI” itself.

## A word about how the technology is evolving

RAG was born in 2020 as a way to make language models consult external documents before answering. Since then, it has evolved considerably: the ways of splitting documents, measuring similarity, ranking results, and combining multiple sources have all improved. Today there are more sophisticated versions (with agents that decide what to search for, with knowledge graphs, with automatic verification, etc.).

These more advanced versions are interesting, but they are beyond the scope of this book. Here we will stick to basic RAG, done well — the kind that already solves most of the everyday problems of corporate legal. Once you master this foundation, it becomes much easier to understand (and evaluate) whatever evolutions come next.

## Evolutions of RAG

The RAG we have seen so far is just the foundation of the technology. The market is moving fast, and our “virtual intern” is already gaining new skills to handle more complex legal scenarios. One of these evolutions is RAG with Agents (Agentic RAG), in which the tool gains the autonomy to reason: instead of just delivering the first clause it found, it evaluates its own research, notices whether the initial search was incomplete, cross-checks new data, and only then formulates the final answer.

Another important advance is RAG with Graphs (GraphRAG), which turns the AI into a true investigator. With it, the system maps web-like connections between documents and can understand, for example, that the company named in one contract has the same attorney-in-fact as a completely different agreement.

Knowing these new terms serves only to reassure you that the specific limitations of basic RAG are not the end of the line, but rather the starting point for increasingly sophisticated tools.

## Technologies that complement or, in some scenarios, reduce reliance on classic RAG

- Very large context windows — make it possible to put many documents directly into the prompt.
- Reasoning models — think better before answering and hallucinate less on some tasks.
- Fine-tuning / Continual Pre-training — “teaches” the model with the company’s documents (more expensive and less flexible than RAG).
- Long-term memory / Memory systems — systems that store and retrieve information from conversations and documents over time.
- Knowledge Graphs + LLMs — structured knowledge graphs combined with language models.
- Retrieval-Augmented Fine-Tuning (RAFT) and hybrid techniques — combine fine-tuning with retrieval.
