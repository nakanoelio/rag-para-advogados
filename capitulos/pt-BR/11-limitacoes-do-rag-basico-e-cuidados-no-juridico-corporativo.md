> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 11 — Limitações do RAG básico e cuidados no jurídico corporativo

O RAG básico (Naive RAG) é poderoso, mas não é mágica. Ele resolve bem o problema de “consultar os documentos antes de responder”, porém carrega limitações claras. Conhecê-las evita frustração e, principalmente, evita risco.

Usado de forma simples ele está superado tecnicamente, pois existem evoluções do próprio RAG e outras metodologias mais eficientes e que produzem resultado melhores.

Porém, o entendimento do funcionamento do mecanismo básico RAG é fundamental para melhor entender essas metodologias aprimoradas.

## Qualidade da extração e do chunking determina quase tudo

Se a extração sair ruim (OCR torto, tabela destruída, texto cortado) ou se o chunking cortar as cláusulas no meio, o resto do sistema trabalha com material defeituoso.

É como entregar para o estagiário um processo com páginas faltando e texto ilegível. Por mais inteligente que ele seja, a análise sai comprometida.

Na prática: se as respostas estão estranhas ou incompletas, o primeiro lugar para olhar é a qualidade do texto que entrou e como ele foi fatiado.

## Acervo desatualizado ou bagunçado gera busca ruim

O vector database só é tão bom quanto o que foi colocado nele.

- Se o aditivo novo não foi incluído, a IA vai responder com base no contrato antigo.
- Se existem três versões do mesmo contrato e ninguém marcou qual é a vigente, ela pode puxar a errada.
- Se a base está cheia de rascunhos, minutas descartadas e e-mails antigos, o ruído aumenta.

Analogia direta: é o fichário desatualizado. O índice até funciona, mas aponta para o documento errado.

## O modelo de embedding

O modelo de embedding também não garante que o vetor gerado capture todas as nuances semânticas dos textos, o que pode prejudicar a recuperação de trechos relevantes.

## A similaridade não é perfeita

A similaridade cosseno mede proximidade de significado, mas não é infalível.

Ele pode trazer:

- Uma cláusula muito parecida, porém de outro contrato.
- Um trecho que fala do mesmo tema, mas com regra oposta.
- Material semanticamente próximo, mas juridicamente irrelevante para aquela pergunta.

Por isso a citação da fonte é indispensável. Sem ela, você não consegue perceber rapidamente que o sistema puxou a cláusula do contrato errado.

## Você continua responsável por validar

O RAG reduz invenção e acelera a busca, mas não transfere a responsabilidade.

A resposta final ainda precisa ser conferida por um humano, especialmente quando:

- A decisão tem impacto financeiro ou de risco.
- A citação parece boa demais.
- O tema é sensível (responsabilidade, rescisão, confidencialidade, dados pessoais etc.).

Pense no RAG como um estagiário muito rápido e organizado. Ele traz o material e até redige um primeiro rascunho. Mas quem assina o parecer continua sendo você.

## Privacidade e controle de acesso

No jurídico corporativo isso é crítico.

- Nem todo mundo pode ver todo contrato.
- Informações de M&A, litígios estratégicos ou dados pessoais não podem vazar para quem não tem acesso.
- O vector database precisa respeitar as mesmas regras de permissão do acervo original.

Se o sistema de RAG não tiver controle de acesso bem feito, ele pode recuperar (e mostrar) um documento que o usuário não deveria ver. Isso é tão grave quanto deixar a pasta aberta no corredor.

## O RAG não elimina a necessidade de validação humana.

Cuidados práticos do dia a dia:

- Mantenha a base limpa e atualizada. Versão vigente e atualizada.
- Prefira qualidade a quantidade na hora de incluir documentos.
- Sempre peça (e confira) a citação da fonte.
- Trate a resposta como rascunho, não como versão final.
- Garanta que as permissões de acesso sejam respeitadas.
- Quando a resposta parecer estranha, olhe os pedaços que foram recuperados antes de “culpar a IA”.

O RAG básico é uma ferramenta excelente para o jurídico corporativo — desde que usado com os mesmos cuidados que a gente já tem com estagiários, com pastas compartilhadas e com minutas. Ele acelera e organiza. Mas não substitui o julgamento humano nem o controle sobre o acervo.

> **Teste — Teste rápido que você pode fazer**
>
> Pegue uma cláusula que você conhece bem (ex.: limitação de responsabilidade ou foro).
>
> Faça três perguntas diferentes sobre o mesmo assunto:
>
> - usando as palavras exatas da cláusula;
> - usando sinônimos (“teto de indenização”, “quanto podemos ser obrigados a pagar”);
> - fazendo uma pergunta mais ampla (“quais são os riscos financeiros deste contrato?”).
>
> Observe se o sistema recupera a cláusula certa e se cita a fonte corretamente. Se não recuperar, o problema quase sempre está na extração, no chunking ou na qualidade da base — não “na IA” em si.

## Uma palavra sobre a evolução da tecnologia

O RAG nasceu em 2020 como uma forma de fazer os modelos de linguagem consultarem documentos externos antes de responder. Desde então ele evoluiu bastante: ficaram melhores as formas de fatiar documentos, de medir similaridade, de ranquear resultados e de combinar várias fontes. Hoje existem versões mais sofisticadas (com agentes que decidem o que buscar, com grafos de conhecimento, com verificação automática etc.).

Essas versões mais avançadas são interessantes, mas fogem do escopo deste livro. Aqui vamos ficar no RAG básico e bem feito — aquele que já resolve a maior parte dos problemas do dia adiado jurídico corporativo. Quando você dominar essa base, fica muito mais fácil entender (e avaliar) as evoluções que vierem depois.

## Evoluções do RAG

O RAG que vimos até aqui é apenas o alicerce da tecnologia. O mercado avança rápido e o nosso "estagiário virtual" já está ganhando novas habilidades para lidar com cenários jurídicos mais complexos. Uma dessas evoluções é o RAG com Agentes (Agentic RAG), no qual a ferramenta ganha autonomia para raciocinar: em vez de apenas entregar a primeira cláusula que encontrou, ela avalia a própria pesquisa, percebe se a busca inicial foi incompleta, cruza novos dados e só então formula a resposta final.

Outro avanço importante é o RAG com Grafos (GraphRAG), que transforma a IA em uma verdadeira investigadora. Com ele, o sistema mapeia conexões em teia entre os documentos, conseguindo entender, por exemplo, que a empresa citada em um contrato compartilha o mesmo procurador de outro acordo totalmente diferente.

Conhecer essas novas nomenclaturas serve apenas para você ter a tranquilidade de que as limitações pontuais do RAG básico não são o fim da linha, mas sim o ponto de partida para ferramentas cada vez mais sofisticadas.

## Tecnologias que complementam ou, em alguns cenários, reduzem a dependência do RAG clássico

- Janelas de contexto muito grandes — permitem colocar muitos documentos direto no prompt.
- Modelos de raciocínio — pensam melhor antes de responder e alucinam menos em algumas tarefas.
- Fine-tuning / Continual Pre-training — “ensina” o modelo com os documentos da empresa (mais caro e menos flexível que RAG).
- Memória de longo prazo / Memory systems — sistemas que guardam e recuperam informações de conversas e documentos ao longo do tempo.
- Knowledge Graphs + LLMs — grafos de conhecimento estruturados combinados com modelos de linguagem.
- Retrieval-Augmented Fine-Tuning (RAFT) e técnicas híbridas — misturam fine-tuning com recuperação.
