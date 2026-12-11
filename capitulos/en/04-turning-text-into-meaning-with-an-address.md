> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 4 — Turning Text into Meaning with an “Address”

*(Embedding)*

So far, we have extracted the text and split it into pieces (chunks). The text is organized, but the machine still doesn’t understand what it means. All it sees is characters and pieces.

This is where embedding comes in. And here, fair warning: a bit of math starts to show up. No complicated formulas, but this is the moment when text truly becomes numbers. Take a deep breath — we’ll explain it calmly.

## What embedding is

Embedding is the transformation of text into “organized” vectors (numerical data that the computer can process).

We’re not counting how many letters a word has, or which exact word it is. Embedding is the machine’s attempt to capture “what this text is about” in a format it can read. Once that’s done, the machine starts comparing texts not by whether the words look the same, but by how close the meanings of the ideas are.

This is done by an AI embedding model trained specifically for this task.

## The math behind it (no scares)

The model uses an area of mathematics (linear algebra) to organize these ideas. It isn’t magic, it’s optimization: the AI adjusts the numbers until texts on similar subjects are grouped together and very different texts are kept far apart.

But in this book, you won’t need to calculate any of this. You just need to know that there is a mathematical “engine” working behind the scenes to build a big map of meanings.

## What is a Vector? The “Address” of an Idea

Put simply, a vector can be explained as a directed line segment, which has magnitude, direction, and orientation all at once.

> **Analogy**
>
> But instead of memorizing mathematical explanations about magnitude and orientation, think of the vector as a detailed “report card” that the Artificial Intelligence gives a particular clause.
>
> Imagine the machine has created hundreds of “subjects” (or invisible categories) to grade texts (e.g., “is it about money?”, “is it about deadlines?”, “is it about fighting in court?”). The vector is nothing more than the grade (from 0 to 10) the AI gave that passage in each of these subjects.
>
> For example, a financial penalty clause would get a 9 in the subject “penalties,” an 8 in “money,” and a 1 in “intellectual property.” The vector is simply the list of those grades. The more similar the report cards (the vectors) of two texts are, the closer those ideas are to each other on the machine’s “map of meanings.”

If the idea of a map of meanings seems too abstract, you can picture vectors another way:

> **Analogy**
>
> The vector as a GPS: Imagine the vector as a sequence of numbers indicating where something is located, like GPS coordinates, longitude and latitude on a map, or even a street address (3rd Street, number 45, apt. 67). It can be understood as a list of characteristics describing a location. The more similar the addresses (the GPS coordinates or the longitude and latitude), the closer the ideas are to one another (apt. 68 is probably close to apt. 67).

In real life, the machine uses hundreds or thousands of characteristics. A limitation of liability clause, for example, will get “high grades” in characteristics related to risk and indemnification, and “low grades” on the deadline or venue axes. However, the characteristics the machine uses come from mathematical calculations and are not necessarily understandable in human language. The vector is exactly this combination of characteristics.

It’s important to stress that these “characteristics” don’t necessarily make sense to us humans, but they make mathematical “sense” to machines.

## How embedding creates its own logic

As it is trained, the embedding model classifies countless passages of text (chunks) according to these characteristics and ends up creating its own relationships of meaning. A famous example in AI is that, mathematically, the difference between the vectors representing the words “king” and “man” is almost identical to the difference between the vectors for “queen” and “woman.” To the machine, these words aren’t just letters, but concepts whose relationships of proportion and gender are neatly mapped.

> **Analogy — Embedding organizing the tools**
>
> Imagine a completely messy toolbox drawer. The equivalent of embedding would be you analyzing what each tool does and organizing them: putting the screwdrivers together, the pliers near one another, and keeping nails and hammers close by. You didn’t organize them alphabetically; you organized them by use and similarity.

> **Example — Semantics in legal practice**
>
> Texts with similar meanings end up close to each other on this “map,” even when they use different words. Look at this example:
>
> - Text A: “obligation to indemnify without limit”
> - Text B: “unlimited liability for damages”
>
> If you do a traditional search (Ctrl+F) for the keyword “indemnify,” Text B won’t be found. But with embedding, since the essence of the two sentences generates nearly identical vectors (addresses), the AI understands that they deal with the same subject and gives you both. The system isn’t looking for the word; it’s looking for the address of the idea.

## How embedding is done in practice: behind the scenes

Although this step happens in fractions of a second and completely automatically, it’s worth looking “under the hood” to understand how the machine turns legal text into mathematical coordinates. It works like an assembly line in three major phases:

## Phase 1: The “ingredients” arrive (the already-chunked text)

The machine doesn’t try to read a 50-page contract all at once. Remember that, in the previous steps, we split the document into paragraphs or clauses (the chunks).

To be processed, the chunks go through a tokenization process (which we won’t cover in this book), which breaks these sentences into even smaller bits (the tokens), placed in a specific order in a numerical format the machine can read.

## Phase 2: Reading and the “neighborhood effect”

This is where the real intelligence of the embedding model shines. The machine doesn’t read the way we do; it performs a context analysis.

Take the Portuguese word “ação” on its own: it can mean a lawsuit or a piece of a company (a share of stock). At first, the model looks at the token “ação” and sees several possibilities.

To resolve this, the model applies what we can call the “neighborhood effect.” It starts analyzing not just the individual tokens, but who is next to whom.

- If “ação” is in the same neighborhood as the tokens “labor,” “deadline,” and “claimant,” the model shifts the meaning toward litigation.
- If “ação” is surrounded by “stock exchange,” “dividends,” and “S.A.” (corporation), the model shifts the meaning toward corporate law.

During this processing, the model keeps combining the meaning of each little bit, analyzing the neighborhood, weighing the order of the words and the relationships between them (the context), until it “understands” the essence of the entire clause.

## Phase 3: The final stamp (generating the “address” or “report card”)

After analyzing the neighborhood and context of all the tokens, the model has to sum up the central idea of that piece of text in a format the computer can search later.

It takes all of that understanding and generates a single final code: the vector.

Remember our “report card” from the earlier explanation? The model stamps the clause with a long list of numbers representing the grades it got in hundreds of invisible legal and semantic characteristics. That vector becomes the definitive “address” of that text on the system’s big map of ideas.

> **Analogy — A Legal Analogy**
>
> Imagine the machine has just read a limitation of liability clause. At the end of the reading and the neighborhood analysis, the system spits out a numerical code.
>
> In real life, the machine generates decimal numbers for high precision, resulting in something visually intimidating, such as: [0.88, 0.03, -0.67,...] (a list that can have up to thousands of numbers).
>
> However, translated into our legal reality, each position in this list would be a characteristic (financial risk, governing venue, criminal law, etc.), and what this list of numbers is really telling the system is:
>
> - “This clause has a high grade in the characteristic financial risk (0.88).”
> - “This clause has a near-zero grade in the characteristic governing venue (0.03).”
> - “This clause sits at the opposite extreme of the characteristic criminal law (-0.67).”
>
> Long story short: The model takes the loose pieces (tokens), understands how they relate based on their neighborhood, consolidates that idea, and returns a unique numerical address. From that moment on, the clause is ready to be found in the system — not by the exact words the lawyer typed, but by the central idea it carries.

## How is this stored in the system?

The embedding process delivers an organized “package.” The system stores:

1. The original text (the clause itself, so you can read it).
2. The vector (the invisible mathematical address, so the machine can search).
3. The metadata (the labels: contract name, page number, date).

Note: Metadata doesn’t go into the vector’s math. It is stored “alongside” the text. If you want the document’s name to influence the mathematical meaning of the search, that information has to be written into the clause text itself.

## What the output looks like and how it is organized

A typical output looks something like this:

- The text of the chunk
- The vector (the list of numbers)
- The metadata (document, page, section, etc.)

This is usually stored in JSON format or directly in a vector database. The exact format varies by tool, but the structure is always the same: text + vector + extra information.

## Why this is necessary

Computers don’t understand words. They understand numbers.

For a computer to be able to compare “this clause looks like that one,” someone has to turn the text into numbers in a way that preserves its meaning. That is exactly what embedding does.

Without this step, the only thing the machine could do is search for identical words. With embedding, it can compare the vectors (which represent the texts) and search for similar ideas.

> **Example — A concrete example – from clause to “address”**
>
> Imagine this clause taken from a services agreement:
>
> “The Contractor’s liability is limited to the total amount paid in the last 12 months.”
>
> After extraction and chunking, this text becomes a single piece. In the embedding step, the machine turns this sentence into a vector — a long list of numbers that works as the “address of meaning” of the idea “limited liability + amount paid + 12-month period.”
>
> A question like “is there a cap on damages?” or “how much could we be required to pay?” generates a similar vector. That’s why the system can find this clause even though the words aren’t identical.
>
> What gets stored with it:
>
> - the original text of the clause;
> - the vector (mathematical address);
> - the metadata (Supplier Agreement X, Clause 7.2, page 14, version in force).

## Points to watch

- An embedding is only as good as the model that generated it. Bad models produce bad maps.
- It isn’t perfect. Sometimes it brings together things that, to us, aren’t all that similar, or pushes apart things that are.
- Embedding can get confused by homonyms, because the same word (such as “ação” — lawsuit or share — or “bank”) receives a similar vector even when the meanings are completely different, and the model can’t always separate the meanings well from the context of the chunk alone.
- The internal logic of the embedding’s “categories” isn’t always intuitive to humans.
- Once a vector is generated, it is static. If the text changes, the embedding has to be generated again.

At the end of the day, embedding is the moment when text stops being just text and becomes an address on the map of meanings. From here on, the machine can search by meaning, not just by word. And that’s what makes it possible, later on, to retrieve the right clause even when the question uses different terms from the ones in the contract.
