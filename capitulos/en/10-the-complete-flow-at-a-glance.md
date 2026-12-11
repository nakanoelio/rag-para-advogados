> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 10 — The Complete Flow at a Glance

*(Basic RAG from Start to Finish)*

It’s time to put it all together. So far, we have looked at each piece separately. Now let’s follow the entire path, from the raw document to the final answer, using as an example a firm’s or company’s Code of Ethics — the kind of document lawyers consult all the time to know what they can and cannot do.

## The documents’ path (preparation)

1. Documents: The Code of Ethics PDF enters the system.
2. Extraction: The useful text is pulled from the file. Repeated headers, page numbers, and any stamps are left aside. What remains is the content of the rules.
3. Chunking: The code is split into coherent pieces — preferably by article, item, or section (“Duties,” “Prohibitions,” “Conflicts of Interest”).
4. Embedding: Each article or passage is turned into a vector — which represents the “address of meaning” of that rule.
5. Storage in the vector database: The text of the article + the vector + the metadata (e.g., “Code of Ethics, Article 12, Conflicts Section”) are stored in the smart index.

> **Analogy**
>
> Office analogy: it’s like receiving the Code of Ethics, picking out the useful articles, turning each one into an index card with a code indicating the rule’s topic, and filing everything in a card file organized by subject.

## The question’s path (query)

1. Question: The lawyer asks, for example: “Can I accept a gift from a client in an active case?”
2. Embedding the question: The question goes through the same tokenization and embedding process and becomes a vector (with semantic weight).
3. Similarity comparison (cosine): The system checks which articles of the code point in the direction most similar to the question, using cosine similarity (the higher the cosine similarity, the greater the semantic resemblance).
4. Retrieving the pieces: The closest articles are brought back (for example, those dealing with gifts, benefits, and conflicts of interest).
5. Assembling the context: The question + the retrieved articles + the instruction (“answer only based on the passages below and cite the article”) are put together.
6. Generating the answer: The AI writes an answer grounded in the retrieved articles of the Code of Ethics.

> **Analogy**
>
> Office analogy: the lawyer describes the question, the system locates the articles of the code that deal with that topic, delivers those articles along with the question, and asks: “answer based only on this and indicate the article.”

> **Example — A Practical Example – Supply Agreement**
>
> 1. Document: The Supplier Agreement X PDF enters the system.
> 2. Extraction: The text of the clause is copied cleanly (no header or stamp).
> 3. Chunking: The entire clause 7.2 becomes a single piece.
> 4. Embedding: The piece becomes a vector (an “address of meaning”).
> 5. Storage: Text + vector + metadata (Supplier Agreement X, Clause 7.2, page 14, version in force) go into the vector database.
> 6. Question: You ask: “Is there a cap on damages in the contract with Company X?”
> 7. Embedding the question: The question also becomes a vector.
> 8. Similarity: The system compares and finds clause 7.2 to be the closest.
> 9. Retrieval: It retrieves the text of the similar vector + metadata.
> 10. Context: It assembles the context with the instruction “answer only based on the passages and cite the source.”
> 11. Answer: The AI generates an answer that is already grounded and cites the clause.

## What can go wrong at each step (and how to notice)

- Poor extraction: an article comes out cut off or illegible.  
  How to notice: the answer leaves out a rule you know exists in the code.
- Poor chunking: it cuts an article in half or lumps together rules on different topics.  
  How to notice: the answer mixes subjects or brings back incomplete passages.
- Weak embedding: it doesn’t bring related questions and articles close enough together.  
  How to notice: the question about gifts doesn’t retrieve the article that covers exactly that.
- Outdated knowledge base: the code was revised and the new version wasn’t added.  
  How to notice: the answer cites an old rule that has already been changed.
- Weak retrieval: it brings back barely relevant articles or leaves out the main one.  
  How to notice: the answer is generic or says it found nothing when the rule exists.
- Poorly assembled context: it doesn’t ask for the article to be cited or doesn’t restrict the answer to the material provided.  
  How to notice: the answer invents a rule or doesn’t say where it came from.

When something doesn’t work, you can almost always identify which step the problem occurred in. Understanding the complete flow turns RAG from a black box into a process you can follow and question — which is especially important when the knowledge base is a Code of Ethics that guides professional conduct.
