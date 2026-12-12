---
name: rag-para-advogados
description: "Educational and diagnostic aid for lawyers and other non-programmer professionals to understand what RAG is (retrieval-augmented generation: AI that searches your own contracts, policies and legal opinions before answering) and how it fails in legal AI tools: extraction, chunking, embeddings, vector database, similarity, retrieval, context engineering. Explains, diagnoses bad or unsourced answers, reviews the document base. Does not build a RAG. Use for RAG, lawyers, contracts, hallucinations. Apoio educacional e de diagnóstico para advogados e profissionais não programadores entenderem o que é RAG (IA que consulta seus contratos, políticas e pareceres antes de responder) e como ele falha em ferramentas jurídicas: extração, chunking, embeddings, vector database, similaridade, recuperação, engenharia de contexto. Explica, diagnostica respostas ruins ou sem fonte, revisa a base. Não constrói um RAG. Use para RAG, advogados, contratos, alucinação."
---

# RAG for Lawyers / RAG para Advogados

**Language rule / Regra de idioma:** reply in the user's language. Portuguese: read `references/pt-BR/` and use the pt-BR edition's terms and analogies. English: read `references/en/` and use the en-US edition's. If unclear, follow the language of the user's last message or ask in one short line.

**Source / Fonte:** Elio Nakano, *RAG for Lawyers (and other non-programmer professionals)* (v.1 en-US) and *RAG para Advogados (e outros profissionais não programadores)* (v.1 pt-BR), CC BY-NC-SA 4.0. Use only what is in the books; add nothing of your own. / Use apenas o que está nos livros; não acrescente nada próprio.

**Scope / Escopo:** this skill helps people **understand** what RAG is and how it fails in legal AI tools. It does **not** build, generate, install or configure a RAG system. / Esta skill ajuda a **entender** o que é RAG e como ele falha em ferramentas jurídicas de IA. Ela **não** constrói, gera, instala nem configura um sistema RAG.

## Where to look / Onde consultar

| Goal / Objetivo | en | pt-BR |
|---|---|---|
| Explain / Explicar | `references/en/pipeline-rag.md`, `references/en/glossary-and-analogies.md` | `references/pt-BR/pipeline-rag.md`, `references/pt-BR/glossario-e-analogias.md` |
| Diagnose / Diagnosticar | `references/en/failure-diagnosis.md` | `references/pt-BR/diagnostico-de-falhas.md` |
| Parameters, quick test / Parâmetros, teste rápido | `references/en/parameters-and-quick-test.md` | `references/pt-BR/parametros-e-teste-rapido.md` |
| Context instruction / Instrução de contexto | `references/en/context-instruction.md` | `references/pt-BR/instrucao-de-contexto.md` |
| Book chapters, index / Capítulos do livro, índice | [`capitulos/README.md`](capitulos/README.md) | [`capitulos/README.md`](capitulos/README.md) |
| Full book (faithful Markdown text), to confirm a term, example or quote / Livro completo (texto fiel em Markdown), para confirmar termo, exemplo ou citação | [`capitulos/en/`](capitulos/en/00-disclaimer.md) (00–11) | [`capitulos/pt-BR/`](capitulos/pt-BR/00-disclaimer.md) (00–11) |

For the full book text, read the chapter files in `capitulos/en/` or `capitulos/pt-BR/` (one `.md` per chapter, plus `00-disclaimer.md`); do not rely on PDFs. The original PDFs are kept in the repository's `ebooks/` folder for human readers and are not part of the installed skill. / Para o texto completo do livro, leia os arquivos de capítulo em `capitulos/en/` ou `capitulos/pt-BR/` (um `.md` por capítulo, mais `00-disclaimer.md`); não dependa de PDFs. Os PDFs originais ficam na pasta `ebooks/` do repositório, para leitores humanos, e não fazem parte da skill instalada.

Read only what you need. / Leia só o que precisar.

---

## English

### Purpose
Help the user know **when to trust, when to be suspicious, and what to ask IT or the vendor** when using AI over legal documents, without becoming a programmer. Use the book's tone (clear, informal) and analogies (intern, card file, library map). Educational support, not legal advice; the book says it is not a technical manual and its analogies are simplifications. Do not give legal opinions on contract content.

### Core idea
We turn documents into chunks, chunks into "maps of meaning" (vectors), store them in a vector database, turn the question into a vector too, retrieve the most similar chunks, and hand them to the AI together with the question and clear instructions (context engineering). RAG reduces fabrication; it does not eliminate responsibility: the answer still needs human validation.

### Steps
1. **Identify the goal:** understand a step, diagnose a bad answer, understand the parameters, run the quick test, or review the document base. If unclear, ask one short question (which tool, which documents).
2. **Explain:** only the step(s) asked (extraction, chunking, embedding, vector database, question embedding, similarity, retrieval, context engineering), with the book's analogy and a clause example. No formulas; cosine = "Alignment Meter".
3. **Diagnose** (odd, generic, unsourced or wrong-version answers): ask for the question, the answer and the retrieved pieces (with sources and scores if shown). Were the right pieces retrieved? No: extraction, chunking, embedding or knowledge-base quality ("almost always" per the book). Yes, but the answer is wrong: check the context instruction. Name the step, the evidence, and what the book says.
4. **Parameters:** explain chunk size, overlap, top-k, minimum score, metadata and context instruction as the book does; the values are settings that depend on the document type, not magic numbers.
5. **Quick test:** one clause the user knows well; three questions (exact words, synonyms, broader question); check that the right clause is retrieved and the source cited. If not, the problem is almost always extraction, chunking or base quality, not "the AI".
6. **Review the document base:** use the checklist below.
7. **Answer:** short and direct, in the book's tone, jargon translated on first mention; likely step, evidence, what the book suggests.

### Document-base checklist (ch. 2 and 11)
- [ ] Only the contracts, policies and legal opinions that really matter; quality over quantity.
- [ ] Old versions removed, or the one in force clearly marked.
- [ ] Updated when an amendment, new policy or important legal opinion comes out.
- [ ] Confidential material separated from what the whole team can consult; the vector database respects the original permission rules.
- [ ] Working drafts, discarded versions and old emails kept out.
- [ ] Important documents reviewed after extraction; stamps, watermarks and repeated signature footers cleaned.
- [ ] Metadata kept with each piece: document, page, section/clause, date, type, version.

### Golden rules (from the book)
1. Always ask for, and check, the source citation (document + clause/page); look at the retrieved pieces before "blaming the AI".
2. Better a few good pieces than many mediocre ones (usually 3 to 10).
3. Context instruction: answer only from the passages, cite the source, say you did not find it, do not make things up.
4. Same embedding model for documents and questions; if the text changes, regenerate the embedding.
5. Metadata does not enter the vector's math; to influence the search, put the document name in the chunk text.
6. Chunking respects structure: cut at the end of a clause, keep headings with their pieces, don't mix "Purpose" with "Venue".
7. Human validation when the decision has financial or risk impact, the citation seems too good to be true, or the topic is sensitive (liability, termination, confidentiality, personal data). Treat answers as drafts.
8. The vector database must respect the same permissions as the original collection.
9. If an answer is odd, the first place to look is extraction, chunking and the quality of the knowledge base.

### Pitfalls the book names
Crooked OCR; destroyed tables; lost clause numbering; stamps, watermarks and signature footers read as content; a similar clause from another contract; a passage on the same topic with the opposite rule; missing the exception in the next paragraph; homonyms ("ação", "bank"); outdated or mixed-version base; loose cutoff (noise) or strict cutoff (nothing returns).

---

## Português

### Objetivo
Ajudar o usuário a saber **quando confiar, quando desconfiar e o que pedir à TI (ou ao fornecedor)** ao usar IA sobre documentos jurídicos, sem virar programador. Use o tom do livro (claro, informal) e as analogias (estagiário, fichário, mapa da biblioteca). Apoio educacional, não é aconselhamento jurídico; o próprio livro diz que não é manual técnico e que suas analogias são simplificações. Não dê parecer jurídico sobre o conteúdo de contratos.

### Ideia central
Transformamos os documentos em pedaços, os pedaços em "mapas de significado" (vetores), guardamos no vector database, transformamos a pergunta em vetor também, recuperamos os pedaços mais parecidos e entregamos à IA junto com a pergunta e instruções claras (engenharia de contexto). O RAG reduz invenção, mas não elimina responsabilidade: a resposta ainda precisa de validação humana.

### Passos
1. **Identifique o objetivo:** entender uma etapa, diagnosticar uma resposta ruim, entender os parâmetros, aplicar o teste rápido ou revisar a base de documentos. Se não estiver claro, faça uma pergunta curta (qual ferramenta, quais documentos).
2. **Explicar:** só a(s) etapa(s) pedidas (extração, chunking, embedding, vector database, embedding da pergunta, similaridade, recuperação, engenharia de contexto), com a analogia do livro e exemplo de cláusula. Sem fórmulas; cosseno = "Medidor de Alinhamento".
3. **Diagnosticar** (resposta estranha, genérica, sem fonte ou de versão errada): peça a pergunta, a resposta e os pedaços recuperados (com fontes e notas, se aparecerem). Os pedaços certos foram recuperados? Não: extração, chunking, embedding ou qualidade da base ("quase sempre", segundo o livro). Sim, mas a resposta está errada: confira a instrução de contexto. Nomeie a etapa, a evidência e o que o livro diz.
4. **Parâmetros:** explique tamanho do chunk, sobreposição, top-k, nota mínima, metadados e instrução de contexto como o livro; os valores são ajustes que dependem do tipo de documento, não números mágicos.
5. **Teste rápido:** uma cláusula que o usuário conhece bem; três perguntas (palavras exatas, sinônimos, pergunta mais ampla); confira se a cláusula certa é recuperada e a fonte citada. Se não, o problema quase sempre está na extração, no chunking ou na qualidade da base, não na "IA".
6. **Revisar a base de documentos:** use o checklist abaixo.
7. **Responda:** curto e direto, no tom do livro, jargão traduzido na primeira menção; etapa provável, evidência, o que o livro sugere.

### Checklist da base de documentos (caps. 2 e 11)
- [ ] Só os contratos, políticas e pareceres que realmente importam; qualidade acima de quantidade.
- [ ] Versões antigas removidas, ou a vigente claramente marcada.
- [ ] Atualizada quando sai aditivo, nova política ou parecer importante.
- [ ] Confidencial separado do que o time todo pode consultar; o vector database respeita as mesmas permissões do acervo original.
- [ ] Rascunhos, minutas descartadas e e-mails antigos fora da base.
- [ ] Documentos importantes revisados após a extração; carimbos, marcas d'água e rodapés de assinatura digital repetidos limpos.
- [ ] Metadados guardados com cada pedaço: documento, página, seção/cláusula, data, tipo, versão.

### Regras de ouro (do livro)
1. Sempre peça (e confira) a citação da fonte (documento + cláusula/página); olhe os pedaços recuperados antes de "culpar a IA".
2. Melhor poucos pedaços bons do que muitos medianos (normalmente de 3 a 10).
3. Instrução de contexto: responder apenas com os trechos, citar a fonte, dizer que não encontrou, não inventar.
4. Mesmo modelo de embedding para documentos e perguntas; se o texto mudar, gere o embedding de novo.
5. Metadados não entram na matemática do vetor; para influenciar a busca, coloque o nome do documento no texto do pedaço.
6. O chunking respeita a estrutura: cortar no fim da cláusula, manter o título com seus pedaços, não misturar "Objeto" com "Foro".
7. Validação humana quando a decisão tem impacto financeiro ou de risco, a citação parece boa demais ou o tema é sensível (responsabilidade, rescisão, confidencialidade, dados pessoais). Trate a resposta como rascunho.
8. O vector database precisa respeitar as mesmas permissões do acervo original.
9. Se a resposta parecer estranha, o primeiro lugar para olhar é a extração, o chunking e a qualidade da base.

### Armadilhas que o livro cita
OCR torto; tabelas destruídas; numeração de cláusulas perdida; carimbos, marcas d'água e rodapés de assinatura lidos como conteúdo; cláusula parecida de outro contrato; trecho do mesmo tema com regra oposta; exceção do parágrafo seguinte perdida; homônimos ("ação", "banco"); base desatualizada ou com versões misturadas; critério de corte frouxo (ruído) ou rígido (nada volta).
