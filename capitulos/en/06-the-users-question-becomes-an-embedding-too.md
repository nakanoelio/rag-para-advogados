> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 6 — The User’s Question Becomes an Embedding Too

So far, we have prepared the collection: extracted it, split it up, generated the embeddings, and stored everything in the vector database.

Now comes the moment when you ask your favorite AI a question. And the question has to become numbers too.

## When you ask the question

The moment you type something like:

- “What is the limitation of liability in the contract with Company X?”

The system doesn’t go hunting for those words in the documents. First, it turns your question into the same kind of “meaning code” that was used for the pieces of text. In other words: the question also becomes a vector.

It’s the same embedding process, only now applied to the question (or instruction) you gave the AI.

One crucial point is that the embedding model used for the question must be the same one used for the original documents, because each model organizes “meanings” differently, and that makes comparison difficult.

## Why do this

Because I need to compare the meaning of your question with some part of the text extracted from the original document.

To make that comparison, the RAG methodology requires that the texts being compared be processed through embedding and generate vectors, which are numerical representations of those texts that carry their meaning. If the question remains just text, the system has no way to make this comparison, which is done by measuring the “distance” between the vectors, as we will see in the next chapter. In theory, the smaller this “distance,” the more similar the vectors are.

Without turning the question into a vector, search by meaning doesn’t work.

## What if the question is very complex or long?

Sometimes a person writes a huge block of text, full of context, or asks several questions at once. In these cases, some tools use the AI itself to first extract the main topics of the question.

> **Example**
>
> Example: you paste in a long email from a client and ask, “how does this affect our contracts?” The system can ask the AI to summarize the main points and only then generate the embedding of those points. This helps keep the search more focused.

It’s not mandatory, but it’s a useful feature when the question comes in messy.

> **Analogy — The address analogy**
>
> Imagine you walk into the library and tell the librarian:
>
> > “I’m looking for clauses that limit the liability of a company’s officers.”
>
> The librarian doesn’t run off chasing the word “limit.” They translate what you said into “corporate law books,” then take the code for corporate law books and go to the shelves where the books with similar codes are.
>
> That’s exactly it. You describe what you are looking for (in plain language). The system generates the address of that description and compares it with the addresses of the pieces already stored.

## Why this matters

Because search stops being about identical words and becomes about similar meaning: when the embedding process is carried out (using the same embedding model), the vectors come to carry semantic weight and can be compared to check how similar they are.

If you ask “is there a cap on damages?” and the contract says “liability is limited to the amount of the last twelve months,” the system can still find it, because the two texts end up with nearby addresses on the map.

If it were just a keyword search, that clause would probably slip right by.

## In practice

1. You write the question.
2. The embedding of the question — its vector — is generated.
3. That vector is taken to the vector database.
4. The question’s vector is compared with the stored vectors.

From there, the real retrieval begins. But the step of turning the question into an address is what makes everything prepared earlier make sense.

Without this embedding of the question, the documents’ map of meanings would look nice but be unusable. With it, your question enters the same map, and search by meaning starts to work.
