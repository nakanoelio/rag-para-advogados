> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 9 — Putting the Answer Together with the Retrieved Material

*(Context Engineering)*

We have reached the last step of the basic flow. The right pieces have been retrieved. Now it’s time to hand all of this to the AI in an organized way and ask it to answer.

This step is called context engineering. It’s the moment when we assemble the complete instruction the AI will receive. This often happens behind the scenes, without you seeing what is going on.

## What context engineering is

It’s taking three things and combining them into a single message:

1. Your original question
2. The pieces of text that were retrieved
3. Clear instructions on how the AI should behave

This complete message is what we call the context (or enriched prompt). It’s on the basis of this message that the AI will generate the final answer.

Without this careful assembly, the AI would receive only the bare question and would go back to answering from memory. With it, the AI is forced to look at the actual material before writing.

The difference between prompt engineering and context engineering is that the former deals with how you ask the AI for things and question it, while context engineering deals with what the “system” delivers along with the request so the AI has a real basis before answering. In RAG, the two complement each other, but context engineering is what ties the answer to the company’s documents.

> **Structure — A typical basic structure**
>
> A very simple context engineering instruction usually looks more or less like this:
>
> Instruction: Answer the question below using only the information contained in the passages provided. Cite the source of each piece of information (document name and clause or page). If the answer is not in the passages, say clearly that you did not find the information. Do not make anything up and do not use outside knowledge.
>
> Question: [insert the text of the question here]
>
> Retrieved passages: [chunk 1 + metadata][chunk 2 + metadata][chunk 3 + metadata]
>
> This structure alone solves most everyday problems.

> **Analogy — The analogy of the intern with the case file in hand**
>
> Imagine you call in the intern and do the following:
>
> - Hand over the question in writing.
> - Hand over only the relevant pages of the case file (already pulled out).
> - Say clearly: “Answer based only on these pages. Indicate which page each piece of information came from. If it’s not here, say you didn’t find it. Don’t guess.”
>
> The intern may be brilliant, but with these instructions and with only that limited material in front of them, the chance of them making something up drops sharply.
>
> Context engineering does exactly that with the AI.

> **Example — How the package reaches the AI (a real example)**
>
> Instruction: Answer the question below using only the information contained in the passages provided. Cite the source (contract name, clause, and page). If the answer is not in the passages, say that you did not find it. Do not make anything up.
>
> Question: Is there any limit on how much we could be required to pay under the contract with Company X?
>
> Retrieved passages: [Supplier Agreement X – Clause 7.2 – Page 14] “The Contractor’s liability is limited to the total amount paid in the last 12 months.”
>
> With this material in hand, the AI will tend to answer something like:
>
> > “Yes. Under Clause 7.2 of Supplier Agreement X (page 14), the Contractor’s liability is limited to the total amount paid in the last 12 months.”

## Why this reduces fabrication

Generative AI, on its own, likes to complete text convincingly. If you just ask the question, it uses everything it “remembers” from training and may invent a clause that looks real (hallucinations).

When you put the actual passages in front of it and give the explicit instruction to use only that material, you change the game. It now has a concrete basis and a clear order not to stray from it.

It doesn’t eliminate 100% of the risk (no technique does), but it reduces it drastically. Especially when the instruction includes “if you don’t know, say you didn’t find it.”

## The final result

At the end of this step, the AI generates the answer based on the company’s documents.

Ideally, the answer comes with citations (Contract X, Clause 7.2, page 14). That way you can quickly check whether what it said is really there.

If the retrieved pieces are good and the instruction is clear, the answer tends to be useful and well-grounded. If retrieval failed or the instruction is vague, quality drops — which is why the earlier steps matter so much.

## Closing the loop

Context engineering is what completes basic RAG:

- The documents were prepared and turned into maps of meaning.
- The question also became a map.
- The closest pieces were retrieved.
- And now all of this is delivered in an organized way so the AI can answer with solid backing.

It’s the difference between asking an AI that answers from memory and asking an AI that has the case file open on the desk. In legal, we prefer the second option.
