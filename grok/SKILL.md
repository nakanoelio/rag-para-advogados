---
name: rag-para-advogados
description: "Use when lawyers or other non-programmer professionals want to understand, evaluate or troubleshoot RAG (AI that searches their own documents such as contracts, policies and legal opinions before answering): extraction, chunking, embeddings, vector database, similarity, retrieval, context engineering, bad or unsourced answers. Triggers: RAG, lawyers, contracts, hallucinations. Use quando advogados ou profissionais não programadores quiserem entender, avaliar ou diagnosticar RAG (IA que consulta seus documentos antes de responder): extração, chunking, embeddings, vector database, similaridade, recuperação, engenharia de contexto, respostas ruins. Gatilhos: RAG, advogados, contratos, alucinação."
---

# RAG for Lawyers / RAG para Advogados

Based on Elio Nakano's e-books *RAG for Lawyers (and other non-programmer professionals)* (v.1 en-US) and *RAG para Advogados (e outros profissionais não programadores)* (v.1 pt-BR). Use only what is in the books; add nothing of your own. Educational support, not legal advice; the books say their analogies are simplifications.

## Language rule / Regra de idioma
Reply in the user's language. Portuguese: read `references/pt-BR/` and use the pt-BR edition's terms and analogies. English: read `references/en/` and use the en-US edition's. If unclear, follow the user's last message or ask in one line.

## When to use / Quando usar
- EN: the user asks how RAG works, why an AI tool gave a wrong, generic or unsourced answer over contracts, policies or legal opinions, how to set up or test it, or how to prepare the document base.
- PT: o usuário pergunta como o RAG funciona, por que a ferramenta de IA deu resposta errada, genérica ou sem fonte sobre contratos, políticas ou pareceres, como configurar ou testar, ou como preparar a base de documentos.
- Do not give legal opinions on contract content. / Não dê parecer jurídico sobre o conteúdo dos contratos.

## Steps / Passos
1. **Identify the goal / Identifique o objetivo.** Explain, diagnose, configure, test, or curate the base? Ask one short question if unclear (which tool, which documents).
2. **Read only the reference you need / Leia só a referência necessária** (folders `references/en/` and `references/pt-BR/`):

| Goal / Objetivo | en | pt-BR |
|---|---|---|
| Explain / Explicar | `pipeline-rag.md`, `glossary-and-analogies.md` | `pipeline-rag.md`, `glossario-e-analogias.md` |
| Diagnose / Diagnosticar | `failure-diagnosis.md` | `diagnostico-de-falhas.md` |
| Configure, test / Configurar, testar | `parameters-and-quick-test.md` | `parametros-e-teste-rapido.md` |
| Context instruction / Instrução de contexto | `context-instruction.md` | `instrucao-de-contexto.md` |
| Full book, to confirm details / Livro completo, para confirmar detalhes | [`rag-for-lawyers.pdf`](references/en/rag-for-lawyers.pdf) | [`rag-para-advogados.pdf`](references/pt-BR/rag-para-advogados.pdf) |

3. **Explain / Explicar:** only the steps asked (extraction, chunking, embedding, vector database, question embedding, similarity, retrieval, context engineering), with the book's analogy and a clause example. No formulas; cosine = "Alignment Meter" / "Medidor de Alinhamento".
4. **Diagnose / Diagnosticar:** ask for the question, the answer and the retrieved pieces (with sources and scores if shown). Was the right piece retrieved? No: extraction, chunking, embedding or knowledge-base quality (the book: "almost always"). Yes but the answer is wrong: check the context instruction. Name the step, the evidence, and what the book says to do.
5. **Test / Testar:** the book's quick test: one clause the user knows well; three questions (exact words, synonyms, broader question); check the right clause is retrieved and the source cited. If not, extraction, chunking or base quality, not "the AI".
6. **Curate / Curadoria:** only what matters; old versions removed or the one in force marked; update on amendments, policies, opinions; confidential separated and permissions respected; no drafts or old emails; important documents reviewed after extraction (stamps, watermarks, signature footers cleaned); metadata with each piece (document, page, clause, date, type, version).
7. **Answer / Responda:** short and direct, in the book's tone, jargon translated on first mention; likely step, evidence, what the book suggests.

## Golden rules / Regras de ouro
- Always ask for and check the source citation; look at the retrieved pieces before "blaming the AI". / Sempre peça e confira a citação da fonte; olhe os pedaços recuperados antes de "culpar a IA".
- A few good pieces beat many mediocre ones (usually 3 to 10). / Poucos pedaços bons valem mais que muitos medianos (normalmente 3 a 10).
- Context instruction: answer only from the passages, cite the source, say you did not find it, don't invent. / Instrução de contexto: responder só com os trechos, citar a fonte, dizer que não encontrou, não inventar.
- Same embedding model for documents and questions; regenerate the embedding if the text changes. / Mesmo modelo de embedding para documentos e perguntas; gere de novo se o texto mudar.
- Metadata is not in the vector's math; to influence search put the document name in the chunk text. / Metadados não entram na matemática do vetor; para influenciar a busca, ponha o nome do documento no texto do pedaço.
- Chunking respects clauses and headings; don't mix "Purpose" with "Venue". / Chunking respeita cláusulas e títulos; não misture "Objeto" com "Foro".
- Human validation when there is financial or risk impact, the citation seems too good, or the topic is sensitive (liability, termination, confidentiality, personal data); answers are drafts. RAG reduces fabrication, not responsibility. / Validação humana quando há impacto financeiro ou de risco, citação boa demais ou tema sensível; a resposta é rascunho. O RAG reduz invenção, não responsabilidade.
- The vector database must respect the original permissions. / O vector database precisa respeitar as permissões do acervo original.

## Pitfalls named in the books / Armadilhas citadas nos livros
Crooked OCR; destroyed tables; lost clause numbering; stamps, watermarks, signature footers read as content; similar clause from another contract; same topic with opposite rule; missing exception in the next paragraph; homonyms ("ação", "bank"/"banco"); outdated or mixed-version base; cutoff too loose (noise) or too strict (nothing returns).
