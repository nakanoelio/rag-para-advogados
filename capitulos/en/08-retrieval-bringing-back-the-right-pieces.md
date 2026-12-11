> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 8 — Retrieval – Bringing Back the Right Pieces

*(Retrieval)*

The similarity check has already ranked the pieces. Now comes the retrieval step: taking the best ones and handing them to the AI to use in the answer.

This is the moment when the system stops comparing and starts selecting what will actually be used.

## What retrieval is

Retrieval is simply selecting the pieces of text most similar to the question and preparing them for the next step.

It isn’t the final answer yet. It’s the delivery of the supporting material. It’s like picking out the documents that go on the desk before you start drafting the legal opinion.

The system takes the vectors that ended up closest to the question, retrieves the original text of those pieces (plus the metadata), and puts together a package with that material.

## How many pieces to bring back

Usually just a few. The most relevant ones.

Bringing back 50 pieces doesn’t help. AI has an attention limit (the context window), and the more irrelevant text you throw at it, the greater the chance it gets lost or gives weight to things that don’t matter.

In practice, most systems bring back between 3 and 10 pieces. Sometimes fewer, sometimes a few more, depending on the chunk size and the complexity of the question.

The golden rule is: better a few good pieces than many mediocre ones.

## Decision criterion and cutoff criterion

The main criterion is similarity (usually measured by the cosine). The pieces are ranked from most similar to least similar.

The cutoff criterion can be:

- By quantity: take only the top 5, for example.
- By minimum score: only bring back pieces whose similarity is above a certain value (e.g., above 0.75). If none reaches that score, the system can report that it found nothing relevant.
- A combination of both: take at most 5, but only if they are above a certain similarity.

These numbers aren’t magic. They are settings that someone adjusts depending on the type of document and how strict you want to be.

## How this works in practice

1. The question has already become a vector.
2. The vector database returns the ranked list of the closest pieces, with the similarity score for each one.
3. The system applies the cutoff criterion (quantity and/or minimum score).
4. It retrieves the full text and metadata of the selected pieces.
5. It puts the package together and hands it to the next step (context assembly).

All of this happens in a fraction of a second.

> **Analogy — The intern analogy**
>
> You ask the intern:
>
> > “Bring me what we have on limitation of liability in the contract with Company X.”
>
> A bad intern brings the whole 40-page contract and says “there you go.”
>
> A good intern comes back with 3 or 4 printed clauses, already highlighted, and says: “These are the ones that deal with it. The most direct one is 7.2, on page 14.”
>
> Retrieval is that good intern. It doesn’t dump the whole case file on the desk. It brings only the passages that really relate to what you asked.

> **Example — In practice, with the liability clause**
>
> After the comparison, the system delivers a small package, something like this:
>
> - Text: “The Contractor’s liability is limited to the total amount paid in the last 12 months.”
> - Metadata: Supplier Agreement X – Clause 7.2 – Page 14 – Version in force (signed on March 15, 2024)
> - Similarity: high (close to 1)
>
> It doesn’t send the whole 40-page contract. It sends only the passages that really deal with what you asked, already indicating where they came from.

## Simple precautions

If retrieval brings back weak or irrelevant material, the final answer suffers.

- If the pieces come back with low similarity, the AI may make things up or generalize.
- If pieces come from outdated documents or the wrong version of the contract, the answer ends up on the wrong footing.
- If the cutoff criterion is too loose, noise gets in. If it’s too strict, nothing may come back.

That’s why well-built systems can show the sources and the similarity scores. That way you (or the user) can see whether the retrieved material is any good before trusting the answer.

Retrieval is the bridge between the map of meanings and the final answer. If it delivers the right pieces, the AI has something to work with. If it delivers junk, no amount of prompt engineering will save the result.
