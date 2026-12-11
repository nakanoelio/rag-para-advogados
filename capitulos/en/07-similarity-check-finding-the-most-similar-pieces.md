> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 7 — Similarity Check – Finding the Most Similar Pieces

*(Similarity)*

Now that the question has also become a vector, the moment of truth arrives: the system needs to compare this vector with all the vectors stored in the vector database and decide which pieces of text are most similar to what you asked.

This is where search by meaning really happens.

## What happens in this step

The system takes the vector of your question (the question vector) and compares it with the vectors of the document pieces already stored (the lookup vectors).

Remember: these vectors don’t store the words. They store a representation of the meaning. So the comparison isn’t “are the words the same?” It’s “are the meanings close?”

At the end, it picks the pieces whose vectors are closest to the question’s vector and hands those texts to the next step.

## Comparison methods

We should remember that vectors are numerical representations. Vectors are often depicted graphically as “arrows” pointing in a certain direction with a certain length.

There are several ways to compare vectors with one another. One of them, which we will use here for teaching purposes, is cosine similarity (or, analogously, cosine distance). There are many other methods, such as Euclidean distance, the dot product, Manhattan distance, and Jaccard similarity, among others, which won’t be covered here.

In RAG, the most widely used is cosine similarity. Not because it’s the only option, but because it works very well for comparing meaning and is relatively easy to calculate.

There are other ways to measure similarity, but they are beyond the scope of this e-book.

## How does the machine compare meanings? (Cosine Similarity)

In the world of AI (and RAG), the best-known method for figuring out whether two texts are talking about the same thing is called cosine similarity. You don’t need to calculate anything, or even remember your high school trigonometry classes.

Think of it as an “Alignment Meter.” The machine takes the vector of your question and compares it with the vectors of the stored contracts.

If your question and the clause deal with exactly the same subjects, they are fully aligned. The system gives the top score (similarity close to 1).

If your question is about a “Forum Selection Clause” and the clause deals with “Termination Without Cause,” they are looking in completely different directions. The system gives a low score (similarity close to 0).

When using this meter, the system ignores whether one clause is enormous and the other is just a single line. What matters to it isn’t the length of the text, but whether the central ideas (the topics) are pointing to the same place.

To the machine, vectors (the mathematical “addresses” of ideas) work like arrows pointing to a destination on a big map of meanings. Cosine similarity is used simply because it focuses on the direction those arrows point in, ignoring the length of the original text.

The logic is quite visual:

- If your question and a contract clause deal with exactly the same subject, the two arrows point in the same direction. The angle between them is very small. In math, when the angle is small, the value of the “cosine” is “high” (close to 1). This tells the system that the texts have very similar meanings.
- On the other hand, if your question is about a “contractual penalty” and the clause is about “forum selection,” the arrows point in completely different directions. The angle between them becomes large. As the angle grows, the value of the cosine drops (getting close to 0 or even negative), signaling to the machine that those ideas are unrelated.

The system uses this measure because, in contract analysis, it doesn’t matter whether one clause runs five pages and another is only one line long (the length of the arrow). What determines whether they are the right answer to your search is solely whether the central ideas are aligned and pointing to the same place.

> **Analogy — The library map analogy**
>
> Imagine you have a map of the library. The librarian has organized all the books by subject and assigned each subject a code, so that similar subjects have similar codes.
>
> When you need a book on indirect taxes, you look in the index and find the code 341.39 Tax Law (which is why many tax law books are shelved under 341.39).
>
> You look at the map and see where the shelf with that code is located. Now, if you look for Administrative Law, with the code 341.3, its shelf should be in a direction similar to that of Tax Law (341.39). After all, the two subjects are quite similar: both are areas of law.
>
> However, if you look for Trigonometry, the code will be 516.24, and the map will point to a shelf in a very different direction from the law books.
>
> So what happens in RAG is this:
>
> - Your question also becomes an arrow.
> - The system looks at all the document arrows and asks: “which of these arrows are pointing more or less to the same place as the question’s arrow?”
>
> The arrows that are most closely aligned are the most relevant clauses. The ones pointing elsewhere are ignored.
>
> It doesn’t matter whether the clause’s arrow is a little longer or shorter. What matters is the direction.

> **Example — A legal example**
>
> You ask:
>
> > “Is there any limit on how much we could be required to pay?”
>
> The system turns this into a vector.
>
> Among others, the collection contains these two clauses:
>
> 1. “The Contractor’s liability is limited to the total amount paid in the last 12 months.”
> 2. “The courts of the Judicial District of São Paulo shall have jurisdiction to settle any disputes.”
>
> The first clause has a vector pointing in a direction very similar to your question’s (liability + limit + amount). The second points elsewhere (venue + location).
>
> The cosine between the question and the first clause is high (close to 1). Between the question and the second, it is low. The system returns the first and sets the second aside.

## The result of this step

The system compares the question’s vector with all the vectors in the vector database and returns a list of the vectors that are semantically closest (with the highest cosine similarity) to your question’s vector, usually already sorted from most similar to least similar.

Each piece comes with its metadata (which document it came from, page, clause name, etc.). That way, later on, the answer can cite the source.

It usually doesn’t return just one. It returns the top 3, top 5, or top 10, depending on the configuration. The idea is to provide enough context without overdoing it.

## No formulas

You won’t see the cosine formula in this book. You don’t need it.

What’s worth remembering is the idea:

The system measures how well the meaning of your question and the meaning of each piece of text are aligned. The more aligned they are, the more relevant that piece is.

It’s the similarity check that turns the map of meanings into something useful. Without it, we would have a bunch of stored vectors and no smart way to choose which ones to hand to the AI when it’s time to answer.

With it, search stops being “find the word” and becomes “find the closest idea.” And that’s exactly what a lawyer needs when asking about a contract without remembering the exact wording of the clause.
