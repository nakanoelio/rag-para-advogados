# rag-para-advogados / rag-for-lawyers

## E-BOOKS

<img src="ebooks/rag-for-lawyers-cover.png" alt="RAG for Lawyers – cover" width="200">

- *RAG for Lawyers (and other non-programmer professionals)*, v.1 en-US: [PDF](ebooks/rag-for-lawyers.pdf).

<img src="ebooks/rag-para-advogados-capa.png" alt="RAG para Advogados – capa" width="200">

- *RAG para Advogados (e outros profissionais não programadores)*, v.1 pt-BR: [PDF](ebooks/rag-para-advogados.pdf).

**English | [Português](#português)**

## English

An installable skill (one folder, works in English and Portuguese) that helps lawyers and other non-programmer professionals **understand and troubleshoot RAG** (retrieval-augmented generation: AI that consults your own documents such as contracts, policies and legal opinions before answering).

**One line:** know when to trust, when to be suspicious, and what to ask IT or the vendor when using AI over legal documents.

### Chapters
The books' chapters in Markdown (faithful text, English edition). Index of both languages: [`capitulos/README.md`](capitulos/README.md).

- [Disclaimer](capitulos/en/00-disclaimer.md)
- [Chapter 1 — Why We Need to Understand the RAG “Engine” (and Not Just Push the Button)](capitulos/en/01-why-we-need-to-understand-the-rag-engine.md)
- [Chapter 2 — Data Extraction – Getting the Text Out of the Documents](capitulos/en/02-data-extraction-getting-the-text-out-of-the-documents.md)
- [Chapter 3 — Splitting Documents into Useful Pieces](capitulos/en/03-splitting-documents-into-useful-pieces.md)
- [Chapter 4 — Turning Text into Meaning with an “Address”](capitulos/en/04-turning-text-into-meaning-with-an-address.md)
- [Chapter 5 — Storing the Meanings](capitulos/en/05-storing-the-meanings.md)
- [Chapter 6 — The User’s Question Becomes an Embedding Too](capitulos/en/06-the-users-question-becomes-an-embedding-too.md)
- [Chapter 7 — Similarity Check – Finding the Most Similar Pieces](capitulos/en/07-similarity-check-finding-the-most-similar-pieces.md)
- [Chapter 8 — Retrieval – Bringing Back the Right Pieces](capitulos/en/08-retrieval-bringing-back-the-right-pieces.md)
- [Chapter 9 — Putting the Answer Together with the Retrieved Material](capitulos/en/09-putting-the-answer-together-with-the-retrieved-material.md)
- [Chapter 10 — The Complete Flow at a Glance](capitulos/en/10-the-complete-flow-at-a-glance.md)
- [Chapter 11 — Limitations of Basic RAG and Precautions for Corporate Legal](capitulos/en/11-limitations-of-basic-rag-and-precautions-for-corporate-legal.md)

### Purpose
This skill is an **educational and diagnostic aid**: it helps you understand what RAG is and how it fails in legal AI tools (wrong, generic or unsourced answers, outdated documents, poor extraction or chunking). It **does not generate or build a RAG**; it only helps you understand what a RAG is, how each step works and where things can go wrong.

### What it covers
- The basic RAG pipeline in plain language: extraction, chunking, embedding, vector database, question embedding, similarity, retrieval and context engineering.
- Failures by step and how to notice them; human validation.
- Parameters of basic RAG (chunk size, overlap, metadata, top-k, minimum score) and the book's quick test.
- The book's context-engineering instruction and example.
- Checklist for reviewing the document base; glossary and analogies; evolutions of RAG (context only).

### Source
Both editions are free e-books by **Elio Nakano**:
- *RAG for Lawyers (and other non-programmer professionals)*, v.1 en-US, 70 pages, 11 modules: [PDF](ebooks/rag-for-lawyers.pdf).
- *RAG para Advogados (e outros profissionais não programadores)*, v.1 pt-BR, 71 pages, 11 modules: [PDF](ebooks/rag-para-advogados.pdf).

The chapters in Markdown are in [`capitulos/`](capitulos/README.md). The full PDFs and their covers are in [`ebooks/`](ebooks/), which is kept in the repository but is not part of the installed skill.

The books state that their style is informal, that analogies and simplifications are didactic, that they are not technical manuals and are not legal advice, and that they were prepared with AI assistance. The `SKILL.md` and the files in `references/` are a distilled summary with actionable instructions; they do not reproduce the books and add no recommendations beyond them.

### How the languages work
The skill replies in the user's language. In Portuguese it reads `references/pt-BR/` (terms and analogies of the pt-BR edition); in English it reads `references/en/` (the en-US edition).

### Structure
```
rag-para-advogados/
├── README.md
├── LICENSE
├── SKILL.md
├── capitulos/
│   ├── README.md
│   ├── en/
│   │   ├── 00-disclaimer.md
│   │   ├── 01-why-we-need-to-understand-the-rag-engine.md
│   │   ├── 02-data-extraction-getting-the-text-out-of-the-documents.md
│   │   ├── 03-splitting-documents-into-useful-pieces.md
│   │   ├── 04-turning-text-into-meaning-with-an-address.md
│   │   ├── 05-storing-the-meanings.md
│   │   ├── 06-the-users-question-becomes-an-embedding-too.md
│   │   ├── 07-similarity-check-finding-the-most-similar-pieces.md
│   │   ├── 08-retrieval-bringing-back-the-right-pieces.md
│   │   ├── 09-putting-the-answer-together-with-the-retrieved-material.md
│   │   ├── 10-the-complete-flow-at-a-glance.md
│   │   └── 11-limitations-of-basic-rag-and-precautions-for-corporate-legal.md
│   └── pt-BR/
│       ├── 00-disclaimer.md
│       ├── 01-por-que-precisamos-entender-o-motor-do-rag.md
│       ├── 02-extracao-dos-dados-tirando-o-texto-dos-documentos.md
│       ├── 03-fatiar-os-documentos-em-pedacos-uteis.md
│       ├── 04-transformando-texto-em-significado-com-endereco.md
│       ├── 05-armazenando-os-significados.md
│       ├── 06-a-pergunta-do-usuario-tambem-vira-embedding.md
│       ├── 07-verificacao-de-similaridade-encontrando-os-pedacos-mais-parecidos.md
│       ├── 08-recuperacao-trazendo-os-pedacos-certos.md
│       ├── 09-montando-a-resposta-com-o-material-recuperado.md
│       ├── 10-o-fluxo-completo-em-uma-visao-so.md
│       └── 11-limitacoes-do-rag-basico-e-cuidados-no-juridico-corporativo.md
├── references/
    ├── en/
    │   ├── context-instruction.md
    │   ├── failure-diagnosis.md
    │   ├── glossary-and-analogies.md
    │   ├── parameters-and-quick-test.md
    │   └── pipeline-rag.md
    └── pt-BR/
        ├── diagnostico-de-falhas.md
        ├── glossario-e-analogias.md
        ├── instrucao-de-contexto.md
        ├── parametros-e-teste-rapido.md
        └── pipeline-rag.md
└── ebooks/
    ├── rag-for-lawyers.pdf
    ├── rag-for-lawyers-cover.png
    ├── rag-para-advogados.pdf
    └── rag-para-advogados-capa.png
```

### How to install
There is a single skill folder: `rag-para-advogados/`, with `SKILL.md` at its root.

**Recommended:** download `rag-para-advogados.zip` from the [latest GitHub Release](https://github.com/nakanoelio/rag-para-advogados/releases/latest). It contains only the skill (`SKILL.md`, `references/`, `capitulos/` and `LICENSE`) without the PDFs, ready to use.

**Claude**
- *Claude.ai:* upload `rag-para-advogados.zip` directly in *Settings > Capabilities > Skills*.
- *Claude Code / on-disk Agent Skills:* unzip it and copy the `rag-para-advogados/` folder to `~/.claude/skills/rag-para-advogados/` (the folder name must equal `name` in `SKILL.md`). On Windows: `%USERPROFILE%\.claude\skills\rag-para-advogados\`.

**Grok (Grok Bot)**
Send `rag-para-advogados.zip` (or the unzipped `rag-para-advogados/` folder, with `SKILL.md`, `references/` and `capitulos/`) to your Grok Bot and ask it to install it as the skill `rag-para-advogados`.

### Notice
Educational content. It is not legal advice and does not replace human validation of any tool's results.

### License
This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution-NonCommercial-ShareAlike 4.0 International). Copyright (c) 2026 Nakano Elio (Elio Nakano). You may copy, adapt and redistribute it, giving credit to Elio Nakano and the source books, not using it commercially, and distributing derivatives under the same license. Full text in `LICENSE`.

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

---

## Português

Uma skill instalável (uma única pasta, funciona em inglês e em português) que ajuda advogados e outros profissionais não programadores a **entender e diagnosticar RAG** (retrieval-augmented generation: IA que consulta seus próprios documentos, como contratos, políticas e pareceres, antes de responder).

**Em uma linha:** saber quando confiar, quando desconfiar e o que pedir à TI ou ao fornecedor ao usar IA sobre documentos jurídicos.

### Capítulos
Os capítulos dos livros em Markdown (texto fiel, edição em português). Índice dos dois idiomas: [`capitulos/README.md`](capitulos/README.md).

- [Disclaimer](capitulos/pt-BR/00-disclaimer.md)
- [Capítulo 1 — Por que precisamos entender o “motor” do RAG (e não só apertar o botão)](capitulos/pt-BR/01-por-que-precisamos-entender-o-motor-do-rag.md)
- [Capítulo 2 — Extração dos dados – tirando o texto dos documentos](capitulos/pt-BR/02-extracao-dos-dados-tirando-o-texto-dos-documentos.md)
- [Capítulo 3 — Fatiar os documentos em pedaços úteis](capitulos/pt-BR/03-fatiar-os-documentos-em-pedacos-uteis.md)
- [Capítulo 4 — Transformando texto em significado com “endereço”](capitulos/pt-BR/04-transformando-texto-em-significado-com-endereco.md)
- [Capítulo 5 — Armazenando os significados](capitulos/pt-BR/05-armazenando-os-significados.md)
- [Capítulo 6 — A pergunta do usuário também vira embedding](capitulos/pt-BR/06-a-pergunta-do-usuario-tambem-vira-embedding.md)
- [Capítulo 7 — Verificação de similaridade – encontrando os pedaços mais parecidos](capitulos/pt-BR/07-verificacao-de-similaridade-encontrando-os-pedacos-mais-parecidos.md)
- [Capítulo 8 — Recuperação – trazendo os pedaços certos](capitulos/pt-BR/08-recuperacao-trazendo-os-pedacos-certos.md)
- [Capítulo 9 — Montando a resposta com o material recuperado](capitulos/pt-BR/09-montando-a-resposta-com-o-material-recuperado.md)
- [Capítulo 10 — O fluxo completo em uma visão só](capitulos/pt-BR/10-o-fluxo-completo-em-uma-visao-so.md)
- [Capítulo 11 — Limitações do RAG básico e cuidados no jurídico corporativo](capitulos/pt-BR/11-limitacoes-do-rag-basico-e-cuidados-no-juridico-corporativo.md)

### Objetivo
Esta skill é um **auxílio educacional e de diagnóstico**: ajuda você a entender o que é RAG e como ele falha em ferramentas jurídicas de IA (respostas erradas, genéricas ou sem fonte, documentos desatualizados, extração ou chunking ruins). Ela **não gera nem constrói um RAG**; apenas ajuda a entender o que é um RAG, como cada etapa funciona e onde as coisas podem dar errado.

### O que cobre
- O pipeline do RAG básico em linguagem simples: extração, chunking, embedding, vector database, embedding da pergunta, similaridade, recuperação e engenharia de contexto.
- Falhas por etapa e como notá-las; validação humana.
- Parâmetros do RAG básico (tamanho do chunk, sobreposição, metadados, top-k, nota mínima) e o teste rápido do livro.
- A instrução de engenharia de contexto do livro e o exemplo.
- Checklist para revisar a base de documentos; glossário e analogias; evoluções do RAG (só contexto).

### Fonte
As duas edições são e-books gratuitos de **Elio Nakano**:
- *RAG for Lawyers (and other non-programmer professionals)*, v.1 en-US, 70 páginas, 11 módulos: [PDF](ebooks/rag-for-lawyers.pdf).
- *RAG para Advogados (e outros profissionais não programadores)*, v.1 pt-BR, 71 páginas, 11 módulos: [PDF](ebooks/rag-para-advogados.pdf).

Os capítulos em Markdown estão em [`capitulos/`](capitulos/README.md). Os PDFs completos e suas capas estão em [`ebooks/`](ebooks/), que fica no repositório, mas não faz parte da skill instalada.

Os livros informam que o estilo é informal, que analogias e simplificações são didáticas, que não são manuais técnicos nem aconselhamento jurídico e que foram elaborados com a assistência de IA. O `SKILL.md` e os arquivos de `references/` são um resumo destilado com instruções acionáveis; não reproduzem os livros e não acrescentam recomendações além deles.

### Como funcionam os idiomas
A skill responde no idioma do usuário. Em português lê `references/pt-BR/` (termos e analogias da edição pt-BR); em inglês lê `references/en/` (edição en-US).

### Estrutura
```
rag-para-advogados/
├── README.md
├── LICENSE
├── SKILL.md
├── capitulos/
│   ├── README.md
│   ├── en/
│   │   ├── 00-disclaimer.md
│   │   ├── 01-why-we-need-to-understand-the-rag-engine.md
│   │   ├── 02-data-extraction-getting-the-text-out-of-the-documents.md
│   │   ├── 03-splitting-documents-into-useful-pieces.md
│   │   ├── 04-turning-text-into-meaning-with-an-address.md
│   │   ├── 05-storing-the-meanings.md
│   │   ├── 06-the-users-question-becomes-an-embedding-too.md
│   │   ├── 07-similarity-check-finding-the-most-similar-pieces.md
│   │   ├── 08-retrieval-bringing-back-the-right-pieces.md
│   │   ├── 09-putting-the-answer-together-with-the-retrieved-material.md
│   │   ├── 10-the-complete-flow-at-a-glance.md
│   │   └── 11-limitations-of-basic-rag-and-precautions-for-corporate-legal.md
│   └── pt-BR/
│       ├── 00-disclaimer.md
│       ├── 01-por-que-precisamos-entender-o-motor-do-rag.md
│       ├── 02-extracao-dos-dados-tirando-o-texto-dos-documentos.md
│       ├── 03-fatiar-os-documentos-em-pedacos-uteis.md
│       ├── 04-transformando-texto-em-significado-com-endereco.md
│       ├── 05-armazenando-os-significados.md
│       ├── 06-a-pergunta-do-usuario-tambem-vira-embedding.md
│       ├── 07-verificacao-de-similaridade-encontrando-os-pedacos-mais-parecidos.md
│       ├── 08-recuperacao-trazendo-os-pedacos-certos.md
│       ├── 09-montando-a-resposta-com-o-material-recuperado.md
│       ├── 10-o-fluxo-completo-em-uma-visao-so.md
│       └── 11-limitacoes-do-rag-basico-e-cuidados-no-juridico-corporativo.md
├── references/
    ├── en/
    │   ├── context-instruction.md
    │   ├── failure-diagnosis.md
    │   ├── glossary-and-analogies.md
    │   ├── parameters-and-quick-test.md
    │   └── pipeline-rag.md
    └── pt-BR/
        ├── diagnostico-de-falhas.md
        ├── glossario-e-analogias.md
        ├── instrucao-de-contexto.md
        ├── parametros-e-teste-rapido.md
        └── pipeline-rag.md
└── ebooks/
    ├── rag-for-lawyers.pdf
    ├── rag-for-lawyers-cover.png
    ├── rag-para-advogados.pdf
    └── rag-para-advogados-capa.png
```

### Como instalar
Há uma única pasta de skill: `rag-para-advogados/`, com o `SKILL.md` na raiz.

**Recomendado:** baixe o `rag-para-advogados.zip` do [Release mais recente no GitHub](https://github.com/nakanoelio/rag-para-advogados/releases/latest). Ele contém apenas a skill (`SKILL.md`, `references/`, `capitulos/` e `LICENSE`), sem os PDFs, pronto para usar.

**Claude**
- *Claude.ai:* envie o `rag-para-advogados.zip` diretamente em *Settings > Capabilities > Skills*.
- *Claude Code / Agent Skills em disco:* descompacte e copie a pasta `rag-para-advogados/` para `~/.claude/skills/rag-para-advogados/` (o nome da pasta deve ser igual ao `name` do `SKILL.md`). No Windows: `%USERPROFILE%\.claude\skills\rag-para-advogados\`.

**Grok (Grok Bot)**
Envie o `rag-para-advogados.zip` (ou a pasta `rag-para-advogados/` descompactada, com `SKILL.md`, `references/` e `capitulos/`) para o seu Grok Bot e peça que ele a instale como a skill `rag-para-advogados`.

### Aviso
Conteúdo educacional. Não é aconselhamento jurídico nem substitui a validação humana dos resultados de qualquer ferramenta.

### Licença
Este trabalho é licenciado sob a [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br) (Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional). Copyright (c) 2026 Nakano Elio (Elio Nakano). Você pode copiar, adaptar e redistribuir, dando crédito a Elio Nakano e aos livros de origem, sem uso comercial e distribuindo as derivações sob a mesma licença. Texto completo em `LICENSE`.

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

Este trabalho está licenciado sob a
[Licença Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

[nakanoelio.ia.br](https://nakanoelio.ia.br)

