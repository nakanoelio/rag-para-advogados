# Parâmetros do RAG básico e teste rápido (edição pt-BR)

Fonte: *RAG para Advogados*, Elio Nakano (caps. 3, 4, 6, 8 e 11). O livro não traz listas de auditoria; esta é a síntese dos ajustes e do teste que ele descreve.

## A. Parâmetros e decisões (o que alguém precisa ajustar)
Não existe "número mágico": depende do tipo de documento e do uso.
- **Chunking** (cap. 3): tamanho do chunk (pequeno demais perde contexto; grande demais volta ao problema original); sobreposição; respeito à estrutura (cortar no fim da cláusula, não no meio); o que guardar junto (título da seção colado em cada pedaço). Em contratos, respeitar a numeração; documentos padronizados fatiam melhor que contratos caóticos cheios de aditivos colados.
- **Metadados** (cap. 3, 4 e 5): documento de origem, página, seção ou cláusula, data, tipo (contrato, política, parecer), versão. Eles ficam ao lado do vetor e não entram na matemática dele; se o nome do documento deve influenciar o sentido da busca, precisa estar no texto do pedaço.
- **Modelo de embedding** (cap. 4 e 6): o mesmo para documentos e perguntas. Vetor é estático: se o texto mudar, gerar o embedding de novo.
- **Quantos pedaços trazer e critério de corte** (cap. 7 e 8): normalmente de 3 a 10 (top 3, top 5, top 10). Corte por quantidade (ex.: top 5), por nota mínima (ex.: acima de 0,75; se nenhum chegar, o sistema pode avisar que não encontrou nada relevante) ou combinação. Frouxo demais = ruído; rígido demais = pode não vir nada. Regra de ouro: melhor poucos pedaços bons do que muitos medianos.
- **Instrução de contexto** (cap. 9): ver `instrucao-de-contexto.md`.
- **Curadoria da base** (cap. 2 e 11): escolher o que entra; tirar versões antigas ou marcar a vigente; separar confidencial do que todos podem consultar; atualizar quando sair aditivo, nova política ou parecer; qualidade acima de quantidade.

## B. Teste rápido que você pode fazer (cap. 11)
1. Pegue uma cláusula que você conhece bem (ex.: limitação de responsabilidade ou foro).
2. Faça três perguntas diferentes sobre o mesmo assunto:
   - usando as palavras exatas da cláusula;
   - usando sinônimos ("teto de indenização", "quanto podemos ser obrigados a pagar");
   - fazendo uma pergunta mais ampla ("quais são os riscos financeiros deste contrato?").
3. Observe se o sistema recupera a cláusula certa e se cita a fonte corretamente.
4. Se não recuperar, o problema quase sempre está na extração, no chunking ou na qualidade da base, não "na IA" em si. Identifique a etapa com `diagnostico-de-falhas.md`.

## C. Evoluções e alternativas (cap. 11; só contexto, o livro não aprofunda)
- O RAG básico (Naive RAG) "está superado tecnicamente" por evoluções e outras metodologias, mas entender o mecanismo básico é fundamental para entendê-las. O RAG nasceu em 2020; evoluíram as formas de fatiar, medir similaridade, ranquear e combinar fontes.
- **RAG com Agentes (Agentic RAG)**: a ferramenta avalia a própria pesquisa, percebe se a busca inicial foi incompleta, cruza novos dados e só então formula a resposta.
- **RAG com Grafos (GraphRAG)**: mapeia conexões em teia entre documentos (ex.: a empresa de um contrato compartilha o mesmo procurador de outro acordo).
- Tecnologias que complementam ou, em alguns cenários, reduzem a dependência do RAG clássico: janelas de contexto muito grandes; modelos de raciocínio; fine-tuning / continual pre-training (mais caro e menos flexível que RAG); memória de longo prazo; Knowledge Graphs + LLMs; RAFT (Retrieval-Augmented Fine-Tuning) e técnicas híbridas.
- Mensagem do livro: as limitações pontuais do RAG básico "não são o fim da linha, mas o ponto de partida" para ferramentas mais sofisticadas.
