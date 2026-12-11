> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 3 — Splitting Documents into Useful Pieces

*(Chunking)*

You now have the clean text of the contracts and policies. Here comes the practical question: do we hand the AI the entire 40-page contract all at once?

Most of the time, no.

## Why don’t we feed in the whole contract at once?

AI has an “attention” limit. That limit is called the context window: the amount of text it can take into account at the same time while answering.

If you cram a huge contract + the internal policy + three old legal opinions into a single question, two bad things can happen:

1. It simply can’t fit it all.
2. Even if it fits, it gets lost. It pays more attention to the beginning and the end and treats the middle with less care (just like us when we skim a giant email in a hurry).

That’s why we split things up. Instead of handing over the entire case file, we hand over the passages that really matter for that question.

## What chunking is

Chunking (or fragmentation) is dividing long text into smaller, coherent pieces (“chunks”).

These pieces can be:

- A block of text of controlled size (for example, roughly X characters)
- A whole sentence.
- A whole clause
- A paragraph or set of paragraphs dealing with the same subject
- A section

The goal is for each piece to make some sense on its own. If someone reads only that card, they still understand what it is about.

## How chunking is done in practice (step by step)

1. The system receives the text, already extracted and cleaned.
2. It groups the text according to a set cutting criterion (number of characters, paragraph break, clause heading, change of section, numbering, etc.).
3. When it gets close to the chunk size limit, it cuts and starts a new piece.
4. Optionally, it repeats a little bit of the end of the previous piece at the start of the next one (overlap).
5. At the end, it stores each piece separately, usually with some extra information (which document it came from, page number, clause name, etc.).

It’s mechanical, but the decisions about “where to cut” make a big difference.

## Chunking parameters (the decisions someone has to make)

The main settings are:

- Chunk size: pieces that are too small lose context (“the penalty shall be 10%” — 10% of what?). Pieces that are too large bring back the original problem.
- Overlap: repeating a bit of text between one piece and the next so as not to cut an idea in half.
- Respecting the structure: preferring to cut at the end of a clause rather than in the middle of it.
- What to keep together: sometimes it’s worth keeping the section heading attached to every piece of that section.

There is no magic number. It depends on the type of document and how it will be used.

> **Analogy — The index card analogy**
>
> Imagine you take a legal opinion and have to put the whole thing into a slide presentation.
>
> You have to decide how to divide the text of the opinion to fit it across the various slides of the presentation.
>
> Each slide can have:
>
> - A sentence or paragraph (or a coherent passage)
> - A heading or reference.
> - Enough text for someone to understand the idea without needing the whole contract
>
> And each slide has a maximum amount of space, which limits how much text it can hold.

> **Example — How chunks are usually formatted**
>
> Each piece usually looks more or less like this (conceptually):
>
> - Identification: Supplier Agreement X – Clause 5.3
> - Text: “The Contractor shall be liable for proven direct damages, limited to the amount paid in the last 12 months…”
> - Metadata (extra information): page 14, section “Liability,” contract date, etc.
>
> Chunking doesn’t produce a PDF, a Word file, or any “pretty” file. It produces pieces of text.

## What actually comes out

What actually comes out after chunking?

Chunking doesn’t produce a pretty PDF. It produces structured data. At the end of the process, each piece of the contract is saved as a little “package” containing:

- The Text: The piece of the clause itself (e.g., “The penalty shall be 10%”).
- The Metadata (the label): Where that text came from (e.g., Contract X, Page 4, Clause 5).
- For the system (behind the scenes), this is usually stored in data formats that programmers call JSON or arrays, but for you, the lawyer, just think of it as a library catalog card with the text on the front and the source on the back.

## Simple practical decisions that make a difference

- Prefer to cut at the end of the clause or paragraph, not in the middle of a sentence.
- Use moderate overlap (a bit of the end of the previous piece shows up in the next one) so you don’t lose the thread.
- In contracts, respect the numbering. Clauses 4.1 and 4.2 can stay together if they are short and deal with the same topic; don’t mix “Purpose” with “Venue” in the same piece.
- Highly standardized documents (always with the same sections) are easier to split well than chaotic contracts full of amendments tacked on.

## The result of this step

In the end, you have many pieces of text, each relatively self-contained and of controlled size. They are not “smart” yet. They are just ready for the next phase: being turned into maps of meaning so the system can find the ones most similar to the user’s question.

Chunking well is tedious, but it’s what separates a RAG that returns the right clause from a RAG that returns a generic, useless passage.
