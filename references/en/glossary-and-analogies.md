# Glossary and analogies (en-US edition)

Source: *RAG for Lawyers (and other non-programmer professionals)*, Elio Nakano, v.1 en-US (free e-book, 70 pages, 11 modules). The book is intentionally informal; analogies and simplifications are didactic and may not reflect exactly how RAG works.

## The book's disclaimer
Not a technical manual, does not replace the official documentation of any tool, does not constitute legal advice, and should not be the sole basis for implementation, auditing, or technical or legal decision-making. The reader should validate the concepts, test the tools in their own environment, and consult qualified professionals. The e-book was prepared with the assistance of AI.

## Why understand the RAG "engine" (ch. 1)
Not to become a tech expert: to stop treating the tool as a magic black box and understand what it does with your documents, so you know **when to trust it, when to be suspicious, and what to ask the IT team (or the vendor) for** when something doesn't work right. When an answer comes out wrong you don't know whether it was the tool, the way you asked, or the AI "coming up with" a clause that didn't exist.

## Prerequisites (the book doesn't explain each)
AI; generative AI; LLMs (Large Language Models); hallucinations; bias in AI models; the context window; prompt engineering; human in the loop; main risks of using AI in a professional setting (especially data leaks and lack of reliability); AI governance and compliance.

## The problem RAG solves in legal (ch. 1)
Generic AI doesn't know your contracts, your company's approval authority policy, that you don't accept unlimited indemnification in software contracts, the law firm's opinion on the change-of-control clause, or the firm's standard template. It answers from what it "saw out there" in training: sometimes right, often a generic, convincing made-up version. In corporate legal the right answer is almost always inside the company's own documents, not in the market average. Even with better models RAG is still needed: the AI hasn't read the contract signed yesterday, last week's amendment, or which policy version is in force.
RAG also has flaws: it depends on extraction and splitting; an outdated, messy or mixed-version base returns bad material with confidence; similarity search can bring a similar clause from the wrong contract or miss the exception in the next paragraph; noise can enter the context. The answer still needs human validation: "RAG reduces fabrication, but it doesn't eliminate responsibility."

## Guiding analogy
The legal department's files (contracts, standard templates, policies, legal opinions, playbooks, minutes) as a folder someone must open, read and remember: "a good intern does that; a hurried intern guesses." RAG is a **smart index**: "the intern who never forgets to open the folder, and who opens the right one."

## Terms (as in the book)
- **RAG (Retrieval Augmented Generation):** consulting your documents before answering.
- **Extraction:** getting the useful text out of the file; OCR for images/scans.
- **Chunking (fragmentation); chunk:** dividing long text into coherent pieces.
- **Overlap:** repeating a bit of the end of the previous piece at the start of the next.
- **Metadata:** the piece's "label" (where it came from: contract, page, clause, date). "Library catalog card: text on the front, source on the back."
- **Token:** an even smaller bit of text in numerical format (tokenization isn't covered).
- **Embedding:** turning text into a vector; "address of meaning."
- **Vector:** a list of numbers; "report card" with grades in hundreds of invisible "subjects"; "GPS coordinates."
- **Neighborhood effect:** a token's meaning depends on who is next to it ("ação" + "labor, deadline, claimant" vs. "stock exchange, dividends, S.A.").
- **Vector database:** stores vector + text + metadata; "smart card file."
- **Cosine similarity / Alignment Meter:** compares the direction of arrows; close to 1 = same topic.
- **Retrieval:** choosing the best pieces (top 3, 5 or 10; minimum score); the good intern who brings 3 or 4 highlighted clauses.
- **Cutoff criterion:** by quantity, by minimum score, or a combination.
- **Context engineering:** question + retrieved pieces + instructions = context (enriched prompt).
- **Context window:** the amount of text the AI can consider at once ("attention limit"); pays more attention to the beginning and the end.
- **Hallucination:** an answer that makes up something that looks real.
- **Basic RAG (Naive RAG):** the simple flow in the book; technically outdated by evolutions, but the foundation for understanding them.

## Analogies quick reference
Intern (good vs. hurried; with the case file in hand); index cards; library catalog card; report card; GPS/address; toolbox drawer organized by use; library map (341.39 Tax Law, 341.3 Administrative Law, 516.24 Trigonometry); arrows and the Alignment Meter; librarian translating the request into a code; shoebox vs. professional card file; the outdated card file; the folder left open in the hallway.
