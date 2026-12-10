# rag-para-advogados

**English | [Português](#português)**

## English

An installable skill (one folder, works in English and Portuguese) that helps lawyers and other non-programmer professionals **understand, evaluate and troubleshoot RAG** (retrieval-augmented generation: AI that consults your own documents such as contracts, policies and legal opinions before answering).

**One line:** know when to trust, when to be suspicious, and what to ask IT or the vendor when using AI over legal documents.

### What it covers
- The basic RAG pipeline in plain language: extraction, chunking, embedding, vector database, question embedding, similarity, retrieval and context engineering.
- Failures by step and how to notice them; human validation.
- Parameters of basic RAG (chunk size, overlap, metadata, top-k, minimum score) and the book's quick test.
- The book's context-engineering instruction and example.
- Curation checklist for the knowledge base; glossary and analogies; evolutions of RAG (context only).

### Source
Both editions are free e-books by **Elio Nakano**:
- *RAG for Lawyers (and other non-programmer professionals)*, v.1 en-US, 70 pages, 11 modules: [PDF](claude/references/en/rag-for-lawyers.pdf).
- *RAG para Advogados (e outros profissionais não programadores)*, v.1 pt-BR, 71 pages, 11 módulos: [PDF](claude/references/pt-BR/rag-para-advogados.pdf).

The full PDFs are included in both versions (`claude/references/` and `grok/references/`), so each installed version is self-contained.

The books state that their style is informal, that analogies and simplifications are didactic, that they are not technical manuals and are not legal advice, and that they were prepared with AI assistance. This skill is a distilled summary with actionable instructions; it does not reproduce the books and adds no recommendations beyond them.

### How the languages work
The skill replies in the user's language. In Portuguese it reads `references/pt-BR/` (terms and analogies of the pt-BR edition); in English it reads `references/en/` (the en-US edition).

### License
This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution-NonCommercial-ShareAlike 4.0 International). Copyright (c) 2026 Nakano Elio (Elio Nakano). You may copy, adapt and redistribute it, giving credit to Elio Nakano and the source books, not using it commercially, and distributing derivatives under the same license. Full text in `LICENSE`.

### Structure
```
rag-para-advogados/
├── README.md
├── LICENSE
├── claude/
│   ├── SKILL.md
│   └── references/
│       ├── en/     (5 files)
│       └── pt-BR/  (5 files)
└── grok/
    ├── SKILL.md
    └── references/
        ├── en/     (5 files)
        └── pt-BR/  (5 files)
```

### Install
**Claude**
- *Claude Code / on-disk Agent Skills:* copy the `claude/` folder to `~/.claude/skills/rag-para-advogados/` (the folder name must equal `name` in `SKILL.md`). On Windows: `%USERPROFILE%\.claude\skills\rag-para-advogados\`.
- *Claude.ai:* zip a folder named `rag-para-advogados` containing `SKILL.md` and `references/` (the contents of `claude/`) and upload it in *Settings > Capabilities > Skills*.

**Grok (Grok Bot)**
Copy the contents of `grok/` (`SKILL.md` + `references/`) into your Grok Bot's skills folder as `rag-para-advogados`, or ask Grok Bot to create/import a skill from `grok/SKILL.md` and attach the references.

### Notice
Educational content. It is not legal advice and does not replace human validation of any tool's results.

---

## Português

Uma skill instalável (uma única pasta, funciona em inglês e em português) que ajuda advogados e outros profissionais não programadores a **entender, avaliar e diagnosticar RAG** (retrieval-augmented generation: IA que consulta seus próprios documentos, como contratos, políticas e pareceres, antes de responder).

**Em uma linha:** saber quando confiar, quando desconfiar e o que pedir à TI ou ao fornecedor ao usar IA sobre documentos jurídicos.

### O que cobre
- O pipeline do RAG básico em linguagem simples: extração, chunking, embedding, vector database, embedding da pergunta, similaridade, recuperação e engenharia de contexto.
- Falhas por etapa e como notá-las; validação humana.
- Parâmetros do RAG básico (tamanho do chunk, sobreposição, metadados, top-k, nota mínima) e o teste rápido do livro.
- A instrução de engenharia de contexto do livro e o exemplo.
- Checklist de curadoria da base; glossário e analogias; evoluções do RAG (só contexto).

### Fonte
As duas edições são e-books gratuitos de **Elio Nakano**:
- *RAG for Lawyers (and other non-programmer professionals)*, v.1 en-US, 70 páginas, 11 módulos: [PDF](claude/references/en/rag-for-lawyers.pdf).
- *RAG para Advogados (e outros profissionais não programadores)*, v.1 pt-BR, 71 páginas, 11 módulos: [PDF](claude/references/pt-BR/rag-para-advogados.pdf).

Os PDFs completos estão incluídos nas duas versões (`claude/references/` e `grok/references/`), então cada versão instalada é independente.

Os livros informam que o estilo é informal, que analogias e simplificações são didáticas, que não são manuais técnicos nem aconselhamento jurídico e que foram elaborados com a assistência de IA. Esta skill é um destilado com instruções acionáveis; não reproduz os livros e não acrescenta recomendações além deles.

### Como funcionam os idiomas
A skill responde no idioma do usuário. Em português lê `references/pt-BR/` (termos e analogias da edição pt-BR); em inglês lê `references/en/` (edição en-US).

### Licença
Este trabalho é licenciado sob a [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br) (Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional). Copyright (c) 2026 Nakano Elio (Elio Nakano). Você pode copiar, adaptar e redistribuir, dando crédito a Elio Nakano e aos livros de origem, sem uso comercial e distribuindo as derivações sob a mesma licença. Texto completo em `LICENSE`.

### Estrutura
Veja a árvore na seção em inglês acima.

### Instalação
**Claude**
- *Claude Code / Agent Skills em disco:* copie a pasta `claude/` para `~/.claude/skills/rag-para-advogados/` (o nome da pasta deve ser igual ao `name` do `SKILL.md`). No Windows: `%USERPROFILE%\.claude\skills\rag-para-advogados\`.
- *Claude.ai:* compacte em zip uma pasta chamada `rag-para-advogados` com `SKILL.md` e `references/` (o conteúdo de `claude/`) e envie em *Settings > Capabilities > Skills*.

**Grok (Grok Bot)**
Copie o conteúdo de `grok/` (`SKILL.md` + `references/`) para a pasta de skills do seu Grok Bot com o nome `rag-para-advogados`, ou peça ao Grok Bot para criar/importar uma skill a partir de `grok/SKILL.md` e anexe as referências.

### Aviso
Conteúdo educacional. Não é aconselhamento jurídico nem substitui a validação humana dos resultados de qualquer ferramenta.


Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
