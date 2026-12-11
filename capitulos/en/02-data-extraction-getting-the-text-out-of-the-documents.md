> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 2 — Data Extraction – Getting the Text Out of the Documents

*(Extraction)*

Before any magic can happen, the AI has to be able to read what’s in your files. And “read” here doesn’t mean opening the PDF and admiring the nice formatting. It means taking the useful text inside it and turning it into something clean, with no frills.

It’s the most tedious step and, at the same time, one of the most important. If this part is done poorly, the whole rest of RAG suffers.

## What extraction is in practice

Extraction is simply taking the content that matters from a document and throwing away (or ignoring) whatever doesn’t help.

It could be a contract PDF, a draft in Word, an email with an attachment, a spreadsheet with a price table, or a legal opinion saved as a PDF (or in some other format). The system opens the file, pulls out the text, and tries to keep only what is relevant: clauses, paragraphs, important tables, the names of the parties, etc.

In practice, it’s as if someone opened the document and copied the substance, leaving aside whatever is just deco ration.

## How extraction is done in practice (the operational step by step)

In theory it sounds simple: “grab the text from the document.” In practice, the system or program follows a sequence roughly like this (using a PDF file as an example):

1. The file arrives: a PDF that someone uploaded to the tool, or that sits in a shared folder, in an email attachment, etc. The system receives the raw file.
2. It tries to open it and identify the type: first, the program opens the file and checks whether it is a “real” PDF (with selectable text) or just a scanned image.
3. Raw text extraction
  - If the PDF already has text, it copies the content almost as if you had pressed Ctrl+A and Ctrl+C.
  - If it is an image or a scan, it triggers OCR (optical character recognition): the system “looks” at the page and tries to recognize the letters, as if it were typing what it sees.
4. Trying to preserve what matters. Good systems try to keep the paragraphs in order and, when possible, recognize that a table is a table (instead of mixing everything together), and even extract text and information from images. They don’t always succeed. That’s why, for important contracts, many people still review the extracted text.
5. The clean text is handed off to the next step. In the end, you have a block of running text (or several blocks) ready to be split up. It isn’t smart yet. It’s just readable.

> **Analogy — Quick office analogy:**
>
> It’s like asking the intern: “Open this PDF, copy just the text of the contract, paste it into a clean document, and give it to me.”
>
> If the PDF was scanned crooked, the intern will get some words wrong. If it has a complicated table, they may scramble the columns. That’s why human review still makes a difference for critical documents.

That’s the operational side of extraction. It isn’t glamorous, but if it fails, the whole rest of RAG works with bad information.

## Common pitfalls (where things usually go wrong)

Not every document cooperates. Some are real villains:

- Scanned PDF or photo of a document: the text doesn’t really exist; it’s just an image. That’s where OCR (optical character recognition) comes in, trying to “read” the image and turn it into text. It works well when the scan is good. When it’s crooked, blurry, or in doctor’s handwriting, it turns into a festival of errors.
- Tables of clauses or amounts: many tools destroy the table during extraction. What used to be a neat column becomes confusing running text (“amount 100,000 term 30 days penalty 10%” all jumbled together).
- Formatting that disappears: bold, underlining, clause numbering, and bullets sometimes vanish. Clause 5.2 becomes just a stray paragraph in the middle of the text.
- Really bad documents: password-protected PDFs, corrupted files, Word documents full of floating text boxes, or a contract saved as an image inside a PDF. In these cases, extraction can backfire.

That’s why, in the real world, many people manually clean up the most important documents before feeding everything into the system.

> **Real case — Extraction “Hell”: The Reality of Brazilian Legal Documents**
>
> Unlike the idealized, perfect PDFs, Brazilian legal reality is overrun by “digital junk”: court watermarks, filing stamps overlaid on the text, crooked property registry records, and digital-signature footers repeated on every page. To the AI, these visual elements are not transparent; they are read and may get scrambled together with the content of the clauses. If the document is handed to the system raw, the machine will try to interpret stamps and certifications as if they were part of the argument, resulting in confusing, incomplete, or hallucinated answers. That’s why extraction is not the simple mechanical act of opening a file, but a rigorous job of cleaning things up beforehand to keep this noise from contaminating your entire knowledge base.

## The result of this step

At the end of extraction, you have a lot of clean text (or as clean as possible). It isn’t split up or intelligently organized yet. It’s just the raw content, ready for the next step: being cut into smaller pieces.

Think of it as the stack of pages you pulled from the case file and placed on your desk, already without the staples and the useless cover sheets. Now you can work with it.

## Curating and updating the source documents

Extracting everything haphazardly won’t do any good. Someone has to decide what goes into the knowledge base.

This includes:

- Choosing which contracts, policies, and legal opinions really matter.
- Removing old and outdated versions (or clearly marking which one is in force).
- Separating what is confidential from what the whole team can consult.
- Updating the knowledge base when an amendment, a new policy, or an important legal opinion comes out.

Without this curation, the system may end up retrieving the 2021 draft instead of the contract signed in 2024. And then the “right” answer is actually wrong.

## More advanced techniques (which we won’t go into here)

There are more sophisticated forms of extraction that automatically identify chapters, sections, page numbers, clause headings, and even the logical structure of the document. Some tools can tell that “CLAUSE FIVE – TERMINATION” is a heading and not an ordinary paragraph.

These techniques improve quality considerably, but they go beyond the basics we are covering. For now, the important thing is to understand that good extraction is the kind that delivers clean text, faithful to the original. If this step is done well, the next ones become much easier. If it’s done poorly, no advanced search technique will save the result.
