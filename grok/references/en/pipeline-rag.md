# The basic RAG pipeline, step by step (en-US edition)

Source: *RAG for Lawyers (and other non-programmer professionals)*, Elio Nakano, v.1 en-US. Didactic text with intentional analogies and simplifications; not a technical manual.

**The RAG flow in one sentence (ch. 1):** we turn documents into chunks, turn the chunks into "maps of meaning" (it looks like magic, but it's math), store those maps, and, when a question comes in, look up the most similar chunks before answering.

Concepts covered: Extraction, Chunking, Embedding, Vector Databases, Similarity, Retrieval and Context. The book deliberately does NOT go into: math/formulas, how models are trained, advanced RAG architectures (agents, graphs, multi-step systems), or anything requiring programming.

## Part A: preparing the knowledge base (before any question)

### 1. Extraction: getting the text out of the documents (ch. 2)
- "The most tedious step and, at the same time, one of the most important." If done poorly, the whole rest of RAG suffers.
- Extraction = taking the content that matters (clauses, paragraphs, important tables, names of the parties) from a contract PDF, a Word draft, an email with an attachment, a price spreadsheet or a legal opinion, and throwing away (or ignoring) whatever doesn't help.
- Operational step by step (PDF example): (1) the file arrives (upload, shared folder, email attachment); (2) the program opens it and identifies the type: a "real" PDF (selectable text) or just a scanned image; (3) raw text extraction: if there is text, it copies the content almost as if you pressed Ctrl+A and Ctrl+C; if it's an image or scan, it triggers OCR (optical character recognition); (4) trying to preserve what matters: paragraph order, recognizing a table as a table, even extracting information from images. They don't always succeed, which is why for important contracts many people still review the extracted text; (5) the clean text is handed off (a block of running text: "not smart yet, just readable").
- Common pitfalls ("some documents are real villains"):
  - Scanned PDF or photo: the text doesn't really exist; OCR works well on a good scan and becomes "a festival of errors" when crooked, blurry or in "doctor's handwriting".
  - Tables of clauses or amounts: many tools destroy the table; a neat column becomes confusing running text ("amount 100,000 term 30 days penalty 10%" all jumbled).
  - Formatting that disappears: bold, underlining, clause numbering and bullets; clause 5.2 becomes a stray paragraph.
  - Really bad documents: password-protected PDFs, corrupted files, Word files full of floating text boxes, a contract saved as an image inside a PDF; extraction "can backfire".
  - So many people manually clean up the most important documents before feeding everything into the system.
- Real case from the book, "Extraction Hell: the reality of Brazilian legal documents": court watermarks, filing stamps overlaid on the text, crooked property registry records, and digital-signature footers repeated on every page. To the AI these visual elements are not transparent: they are read and can get scrambled with the clauses, producing confusing, incomplete or hallucinated answers. Extraction is a rigorous job of cleaning up beforehand so this noise doesn't contaminate the whole knowledge base.
- Curating and updating the source documents (ch. 2): someone must decide what goes in. This includes choosing which contracts, policies and legal opinions really matter; removing old and outdated versions (or clearly marking which one is in force); separating what is confidential from what the whole team can consult; updating the base when an amendment, a new policy or an important legal opinion comes out. Without curation the system may retrieve the 2021 draft instead of the contract signed in 2024, and the "right" answer is actually wrong.
- More advanced techniques (not detailed in the book): automatically identifying chapters, sections, page numbers, clause headings and logical structure (knowing "CLAUSE FIVE – TERMINATION" is a heading, not an ordinary paragraph).
- Result: lots of clean text, not yet split. Good extraction = clean text faithful to the original. If poorly done, "no advanced search technique will save the result."

### 2. Chunking: splitting documents into useful pieces (ch. 3)
- Why not feed in the whole contract: the context window (the amount of text the AI can consider at once) is limited. With a huge contract + internal policy + old opinions in one question: (1) it simply can't fit it all; (2) even if it fits, it gets lost: it pays more attention to the beginning and the end and treats the middle with less care. So instead of the entire case file, we hand over the passages that matter for that question.
- Chunking (fragmentation) = dividing long text into smaller, coherent pieces ("chunks"). A piece can be: a block of controlled size, a sentence, a clause, a paragraph or set of paragraphs on the same subject, a section. Goal: each piece makes some sense on its own.
- Step by step: the system receives the extracted, cleaned text; groups it by a cutting criterion (number of characters, paragraph break, clause heading, change of section, numbering); near the size limit it cuts and starts a new piece; optionally repeats a bit of the end of the previous piece at the start of the next (overlap); stores each piece separately, usually with extra information (source document, page number, clause name).
- Parameters (decisions someone has to make; "there is no magic number," it depends on document type and use):
  - Chunk size: too small loses context ("the penalty shall be 10%": 10% of what?); too large brings back the original problem.
  - Overlap: repeating a bit of text between pieces so as not to cut an idea in half.
  - Respecting the structure: prefer cutting at the end of a clause rather than in the middle.
  - What to keep together: sometimes worth keeping the section heading attached to every piece of that section.
- In contracts: respect the numbering. Clauses 4.1 and 4.2 can stay together if short and on the same topic; don't mix "Purpose" with "Venue" in the same piece. Highly standardized documents are easier to split well than chaotic contracts full of amendments tacked on.
- Output: not a pretty PDF but structured data (usually JSON or arrays behind the scenes). Each piece is a little "package": identification (e.g., Supplier Agreement X, Clause 5.3), text, metadata (page 14, section "Liability," contract date). Analogy: a library catalog card with the text on the front and the source on the back.
- Index card analogy: fitting a legal opinion into slides; each slide has a maximum amount of space and can hold a sentence or paragraph, a heading or reference, and enough text to understand the idea without the whole contract.
- "Chunking well is tedious, but it's what separates a RAG that returns the right clause from a RAG that returns a generic, useless passage."

## Part B: turning into meaning and storing

### 3. Embedding: turning text into meaning with an "address" (ch. 4)
- The machine only sees characters and pieces. Embedding is the transformation of text into "organized" vectors (numerical data the computer can process). It doesn't count letters or look for the exact word: it tries to capture "what this text is about" and compares texts by how close the meanings are. Done by an AI embedding model trained specifically for this. The book warns that here "a bit of math starts to show up."
- The math "without scares": linear algebra; it's optimization: the AI adjusts the numbers until texts on similar subjects are grouped together and very different texts kept far apart. You won't calculate anything.
- Vector: put simply, a directed line segment (magnitude, direction, orientation). **Report card analogy:** the machine has created hundreds of invisible "subjects" ("is it about money?", "is it about deadlines?", "is it about fighting in court?"); the vector is the list of grades (0 to 10) the AI gave the passage in each. A financial penalty clause gets a 9 in "penalties," an 8 in "money," a 1 in "intellectual property." Similar report cards = close ideas on the map of meanings. In real life it's hundreds or thousands of characteristics that come from mathematical calculations and aren't necessarily understandable in human language.
- **GPS analogy:** a sequence of numbers indicating where something is (coordinates, latitude/longitude, a street address); similar addresses = close ideas (apt. 68 is close to apt. 67).
- Its own logic: famous example: the difference between the vectors for "king" and "man" is almost identical to the difference between "queen" and "woman."
- **Toolbox drawer analogy:** organizing by use and similarity, not alphabetically.
- Legal example: Text A "obligation to indemnify without limit" and Text B "unlimited liability for damages." Ctrl+F for "indemnify" won't find B; with embedding the two generate nearly identical vectors and the AI gives you both. "The system isn't looking for the word; it's looking for the address of the idea."
- How it works (an assembly line in three phases):
  1. The "ingredients" arrive: chunks go through tokenization (not covered in the book): broken into tokens, in a specific order, in numerical format.
  2. Reading and the **"neighborhood effect"**: context analysis. "Ação" in Portuguese can mean a lawsuit or a share of stock. Next to "labor," "deadline," "claimant" the meaning shifts toward litigation; surrounded by "stock exchange," "dividends," "S.A." it shifts toward corporate law. The model weighs word order and relationships until it "understands" the essence of the clause.
  3. The **final stamp**: generates the vector, the definitive "address" of that text on the big map of ideas (e.g., [0.88, 0.03, 0.67, ...], up to thousands of numbers; each position would be a characteristic such as financial risk, governing venue, criminal law).
- What is stored: the original text, the vector, and the metadata (contract name, page, date). **Note:** metadata does not go into the vector's math; it is stored "alongside" the text. If you want the document's name to influence the mathematical meaning of the search, that information has to be written into the clause text itself. Typical format: JSON or directly in a vector database; structure is always text + vector + extra information.
- Why it's necessary: computers understand numbers, not words. Without embedding the machine could only search for identical words.
- Concrete example: "The Contractor's liability is limited to the total amount paid in the last 12 months." becomes a vector ("limited liability + amount paid + 12-month period"). "Is there a cap on damages?" or "how much could we be required to pay?" generate a similar vector. Stored together: text, vector, metadata (Supplier Agreement X, Clause 7.2, page 14, version in force).
- Points to watch: an embedding is only as good as the model that generated it ("bad models produce bad maps"); it isn't perfect (brings together things that aren't that similar, pushes apart things that are); homonyms ("ação," "bank") can receive a similar vector even with different meanings, and the model can't always separate them from the chunk's context alone; the internal logic of the "categories" isn't always intuitive; once generated a vector is **static**: if the text changes, the embedding has to be generated again.

### 4. Storing the meanings: the vector database (ch. 5)
- A system built to store, together and tied to a single entry: (1) the vector for that piece; (2) the original piece of text; (3) the metadata (document name, page, clause number, date, type of contract, version, etc.).
- Why not a regular text file or spreadsheet: technically possible but gets ugly fast (search line by line, load everything into memory, giant slow files). A vector database locates entries quickly and scales to thousands or tens of thousands of pieces: shoebox of index cards vs. a professional card file.
- The book's table:

| Type of storage | What it does well | Main limitation |
|---|---|---|
| Regular folder (Drive, SharePoint) | Storing files and finding them by name | Doesn't understand meaning |
| Traditional database | Structured data and exact search ("contract no. 12345," "all contracts with Company X") | Not built to compare meaning |
| Vector database | Storing text + vector + metadata and enabling search by closeness of meaning | Doesn't replace the traditional database for structured data |

- In practice the two usually coexist: the traditional database handles contract numbers, parties, dates, status; the vector database handles the texts and their vectors.
- Is it necessary? For small volumes you can improvise (memory, simple files). With dozens or hundreds of contracts, policies and versions it makes a big difference in organization, speed and reliability.
- Result: the collection is no longer "a bunch of PDFs in folders"; it's the smart card file with the maps of meaning ready to be consulted.

## Part C: answering each question

### 5. The user's question becomes an embedding too (ch. 6)
- The question goes through the same process and becomes a vector. **The embedding model used for the question must be the same one used for the original documents**, because each model organizes meanings differently, which makes comparison difficult. Without a question vector, search by meaning doesn't work.
- Long or messy questions: some tools use the AI itself to first extract the main topics (optional). Example: pasting a long client email and asking "how does this affect our contracts?"; the system summarizes the main points and only then generates the embedding.
- Search stops being about identical words and becomes about similar meaning: "is there a cap on damages?" finds "liability is limited to the amount of the last twelve months."
- Address analogy: the librarian doesn't chase the word "limit"; translates the request into "corporate law books" and goes to the shelves with similar codes.
- In practice: (1) you write the question; (2) its vector is generated; (3) the vector goes to the vector database; (4) it is compared with the stored vectors.

### 6. Similarity check: finding the most similar pieces (ch. 7)
- The question vector is compared with the stored chunk vectors. The test is "are the meanings close?", not "are the words the same?".
- Teaching method: **cosine similarity** (or cosine distance), the most widely used in RAG because it works very well for meaning and is relatively easy to calculate. Others (Euclidean distance, dot product, Manhattan distance, Jaccard similarity) are not covered.
- **Alignment Meter:** vectors as arrows. Same subject = arrows in the same direction, small angle, high cosine (close to 1). Different subjects (e.g., question on a "Forum Selection Clause" vs. a clause on "Termination Without Cause," or "contractual penalty" vs. "forum selection") = different directions, large angle, cosine near 0 or negative. Text length is ignored; direction (the central topic) is what matters.
- Library map analogy: 341.39 Tax Law, 341.3 Administrative Law (similar direction), 516.24 Trigonometry (very different direction).
- Result: a list of the semantically closest vectors, sorted from most to least similar, each with its metadata (so the answer can cite the source). Usually the top 3, top 5 or top 10, depending on configuration.
- Legal example: question "Is there any limit on how much we could be required to pay?" Clause 1: "The Contractor's liability is limited to the total amount paid in the last 12 months." (high cosine). Clause 2: "The courts of the Judicial District of São Paulo shall have jurisdiction to settle any disputes." (low). Returns the first and sets the second aside.
- Without similarity the system would have stored vectors and no smart way to choose; with it, search becomes "find the closest idea."

### 7. Retrieval: bringing back the right pieces (ch. 8)
- Selecting the most similar pieces and preparing them (original text + metadata) as a package. Not the final answer yet: "picking out the documents that go on the desk."
- How many: usually just a few. 50 pieces doesn't help (the context window has a limit and more irrelevant text raises the chance the AI gets lost). Most systems bring 3 to 10. **Golden rule: better a few good pieces than many mediocre ones.**
- Decision criterion: similarity (usually cosine), ranked. Cutoff criterion: by quantity (top 5), by minimum score (e.g., above 0.75; if none reaches it, the system can report that it found nothing relevant), or a combination (at most 5, but only if above a certain similarity). Not magic numbers: someone adjusts them by document type and how strict you want to be.
- Flow: question vector → vector database returns the ranked list with scores → cutoff applied → full text and metadata retrieved → package handed to context assembly. A fraction of a second.
- Intern analogy: a bad intern brings the whole 40-page contract; a good one comes back with 3 or 4 highlighted clauses: "The most direct one is 7.2, on page 14."
- Example package: Text: "The Contractor's liability is limited to the total amount paid in the last 12 months." Metadata: Supplier Agreement X, Clause 7.2, Page 14, Version in force (signed on March 15, 2024). Similarity: high (close to 1).
- Precautions: weak material = weak answer; well-built systems can show the sources and similarity scores so you can see whether the retrieved material is any good before trusting the answer. Low similarity: the AI may make things up or generalize; outdated documents or wrong contract version: answer on the wrong footing; loose cutoff: noise; strict: nothing may come back. "If it delivers junk, no amount of prompt engineering will save the result."

### 8. Putting the answer together: context engineering (ch. 9)
- Combine in a single message: (1) your original question; (2) the retrieved pieces of text; (3) clear instructions on how the AI should behave. That message is the **context (or enriched prompt)**. It often happens behind the scenes. Without it the AI would answer from memory.
- Difference: prompt engineering = how you ask; context engineering = what the "system" delivers with the request so the AI has a real basis. In RAG they complement each other, but context engineering ties the answer to the company's documents.
- Typical structure and the book's full example: see `context-instruction.md`.
- Why it reduces fabrication: generative AI alone likes to complete text convincingly and may invent a real-looking clause (hallucinations). With the actual passages and an explicit order to use only that material, it has a concrete basis. It doesn't eliminate 100% of the risk, but reduces it drastically, especially with "if you don't know, say you didn't find it."
- Ideal result: an answer with citations (Contract X, Clause 7.2, page 14) so you can check quickly. If retrieval failed or the instruction is vague, quality drops.
- Intern with the case file in hand analogy; "asking an AI that answers from memory" vs. "an AI that has the case file open on the desk. In legal, we prefer the second option."

## The complete flow (ch. 10)
Book example: a firm's or company's Code of Ethics. **Documents** (PDF enters) → **extraction** (repeated headers, page numbers and stamps left aside) → **chunking** (by article, item or section: "Duties," "Prohibitions," "Conflicts of Interest") → **embedding** of each article → **storage** in the vector database (text + vector + metadata, e.g., "Code of Ethics, Article 12, Conflicts Section"). Query: **question** ("Can I accept a gift from a client in an active case?") → **question embedding** → **similarity (cosine)** → **retrieval** (articles on gifts, benefits, conflicts of interest) → **context assembly** (question + articles + instruction "answer only based on the passages below and cite the article") → **answer** grounded in the retrieved articles.
Second example, Supply Agreement: Supplier Agreement X enters; clause 7.2 becomes a single piece; question "Is there a cap on damages in the contract with Company X?"; similarity finds 7.2; answer cites the clause.
Failure modes per step are in `failure-diagnosis.md`.
