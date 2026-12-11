# Diagnosis: where RAG can fail and how to notice (en-US edition)

Source: *RAG for Lawyers*, Elio Nakano, ch. 10 ("What can go wrong at each step (and how to notice)") and ch. 11 ("Limitations of basic RAG and precautions for corporate legal").

Book principle: "When something doesn't work, you can almost always identify which step the problem occurred in." Understanding the complete flow turns RAG from a black box into a process you can follow and question. And: when the answer seems odd, **look at the pieces that were retrieved before "blaming the AI."**

## Failures by step and how to notice

| Step | What goes wrong | How to notice (book) |
|---|---|---|
| Extraction | An article comes out cut off or illegible; crooked OCR, destroyed tables, cut-off text | The answer leaves out a rule you know exists |
| Chunking | Cuts an article/clause in half or lumps together rules on different topics | The answer mixes subjects or brings back incomplete passages |
| Embedding | Weak model: doesn't bring related questions and articles close enough; misses semantic nuances; homonyms ("ação," "bank") | A question about gifts doesn't retrieve the article that covers exactly that |
| Knowledge base | The code/contract was revised and the new version wasn't added; amendment not included; three versions with none marked in force; base full of working drafts, discarded versions and old emails | The answer cites an old rule that has already been changed; answers from the old contract; more noise |
| Similarity / retrieval | Brings a very similar clause from a different contract; a passage on the same topic with the opposite rule; material semantically close but legally irrelevant; misses the exception in the next paragraph; loose cutoff (noise) or strict cutoff (nothing may come back) | The answer is generic or says it found nothing when the rule exists; citation points to the wrong contract |
| Poorly assembled context | Doesn't ask for the article to be cited or doesn't restrict the answer to the material provided | The answer invents a rule or doesn't say where it came from |
| Access control | Without well-implemented access control, it may retrieve (and display) a document the user shouldn't see ("as serious as leaving the folder open in the hallway") | A user sees restricted content (M&A, strategic litigation, personal data) |

## What the book says to do (by problem)
- **Poor extraction:** many people manually clean up the most important documents and review the extracted text for important contracts. If answers seem odd or incomplete, "the first place to look is the quality of the text that went in and how it was split up."
- **Chunking:** prefer cutting at the end of a clause or paragraph; moderate overlap; respect numbering; keep the section heading with its pieces.
- **An outdated or messy collection leads to poor search:** "a vector database is only as good as what was put into it" (the outdated card file: the index works but points to the wrong document). Keep the base clean and up to date, with only the current version in force; prefer quality over quantity when adding documents.
- **Citing the source is indispensable:** without it you can't quickly notice the system pulled the clause from the wrong contract. Always ask for (and check) the citation.
- **Well-built systems** can show the sources and the similarity scores, so you can see whether the retrieved material is any good before trusting the answer.
- **Access:** the vector database must respect the same permission rules as the original collection; make sure access permissions are respected.

## Diagnostic procedure (from the book)
1. Look at the question asked and the answer received.
2. Look at the pieces that were retrieved (and the sources/scores, if the tool shows them).
3. Was the right piece retrieved? If not, the problem is almost always in extraction, chunking or the quality of the knowledge base, "not in the AI itself." Use the table above to identify the step.
4. Did the right piece come back but the answer is wrong or has no source? Check whether the context instruction asks for citations and restricts the answer to the provided material (`context-instruction.md`).
5. Are the pieces from the right contract/version? If not, it's a knowledge-base curation problem.

## The book's quick test
See `parameters-and-quick-test.md`.

## Human validation (ch. 11)
RAG reduces fabrication and speeds up search, but **it doesn't transfer responsibility.** The final answer still needs to be checked by a human, especially when: the decision has a financial or risk impact; the citation seems too good to be true; the topic is sensitive (liability, termination, confidentiality, personal data, etc.). Treat the answer as a draft, not as the final version. Analogy: a very fast, organized intern who brings the material and even writes a first draft, "but you are still the one who signs the legal opinion."
