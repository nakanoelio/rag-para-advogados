# Context instruction, context engineering (en-US edition)

Source: *RAG for Lawyers*, Elio Nakano, ch. 9 ("Putting the answer together with the retrieved material").

## What it is
Taking three things and combining them into a single message: (1) your original question; (2) the retrieved pieces of text; (3) clear instructions on how the AI should behave. That message is the **context (or enriched prompt)**.

## Typical basic structure (from the book)
```
Instruction: Answer the question below using only the information contained in the passages provided.
Cite the source of each piece of information (document name and clause or page).
If the answer is not in the passages, say clearly that you did not find the information.
Do not make anything up and do not use outside knowledge.

Question: [insert the text of the question here]

Retrieved passages: [chunk 1 + metadata] [chunk 2 + metadata] [chunk 3 + metadata]
```
"This structure alone solves most everyday problems."

## The book's example
```
Instruction: Answer the question below using only the information contained in the passages provided.
Cite the source (contract name, clause, and page). If the answer is not in the passages, say that you did not find it. Do not make anything up.

Question: Is there any limit on how much we could be required to pay under the contract with Company X?

Retrieved passages: Supplier Agreement X, Clause 7.2, Page 14
"The Contractor's liability is limited to the total amount paid in the last 12 months."
```
Expected answer: "Yes. Under Clause 7.2 of Supplier Agreement X (page 14), the Contractor's liability is limited to the total amount paid in the last 12 months."

## Intern-with-the-case-file analogy
You hand over the question in writing; hand over only the relevant pages of the case file (already pulled out); and say clearly: "Answer based only on these pages. Indicate which page each piece of information came from. If it's not here, say you didn't find it. Don't guess." The chance of the intern making something up drops sharply, and context engineering does exactly that with the AI.

## Key points
- Without this assembly the AI would receive only the bare question and answer from memory.
- Prompt engineering = how you ask; context engineering = what the system delivers along with the request so the AI has a real basis. In RAG they complement each other.
- It reduces fabrication drastically but doesn't eliminate 100% of the risk. Especially important: "if you don't know, say you didn't find it."
- Ideal result: an answer with citations (Contract X, Clause 7.2, page 14) so you can check quickly.
- If retrieval fails or the instruction is vague, quality drops.
