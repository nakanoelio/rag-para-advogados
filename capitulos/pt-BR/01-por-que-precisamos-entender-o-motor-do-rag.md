> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 1 — Por que precisamos entender o “motor” do RAG (e não só apertar o botão)

Você já deve ter apertado o botão de alguma ferramenta de IA e pensado:

- “Pronto, agora que eu já pedi para a IA fazer o contrato ela resolve tudo.”

Funciona. Mais ou menos.

O problema é que, quando a resposta sai errada, você não sabe direito por quê. Foi a ferramenta? Foi o jeito que você perguntou? Ou foi porque a IA simplesmente “achou” uma cláusula que não existia?

Aí você aprendeu na aula de IA que para ajudar a contornar esse problema podemos usar o Retrieval Augmented Generation, também conhecido como RAG. Mas aí vem o próximo slide da aula que trata de outro assunto e fica aquela curiosidade sobre como é que o RAG funciona.

Entender o motor do RAG não é para virar especialista em tecnologia. É para você parar de tratar a ferramenta como uma caixa-preta mágica e começar a entender o que ela está fazendo com os seus documentos.

Assim você sabe quando confiar, quando desconfiar e o que pedir para o time de TI (ou para o fornecedor) quando alguma coisa não funcionar direito.

## O que você precisa saber antes de continuar

Para aproveitar bem este livro, é importante que você já tenha uma noção básica de alguns conceitos que circulam hoje no mundo da inteligência artificial. Não vamos explicar cada um deles aqui. Partimos do princípio de que você já ouviu falar e entende, pelo menos em linhas gerais, o que significam.

Você deve estar familiarizado com:

- O que é Inteligência Artificial (IA)
- O que é IA Generativa
- O que são LLMs (Large Language Models / Grandes Modelos de Linguagem)
- O que são Alucinações
- O que é Viés (bias) em modelos de IA
- A ideia de Janela de Contexto
- Engenharia de Prompt
- Human in the loop
- Os principais riscos do uso de IA no ambiente profissional (especialmente vazamento de dados e falta de confiabilidade)
- Governança e Compliance de IA.

Se esses termos ainda soam completamente estranhos, vale a pena dar uma lida rápida em algum material introdutório antes de seguir. Se você já usa ferramentas de IA no dia a dia e já desconfiou de alguma resposta, provavelmente já tem o suficiente para acompanhar o restante do livro sem dificuldade.

> **Analogia — A analogia que vai nos acompanhar**
>
> Pense no acervo do jurídico da sua empresa: contratos, minutas padrão, políticas, pareceres, playbooks, minutas, atas.
>
> Hoje esse acervo é uma pasta (ou várias) que alguém precisa abrir, ler e lembrar. O estagiário bom faz isso. O estagiário apressado chuta.
>
> O RAG é como transformar todo esse acervo em um índice inteligente. Em vez de o estagiário ter que lembrar onde está cada cláusula, existe um sistema que, toda vez que alguém faz uma pergunta, vai automaticamente até os documentos certos, pega os trechos relevantes e só então monta a resposta.
>
> É o estagiário que nunca esquece de abrir a pasta — e que abre a pasta certa.

## O problema que o RAG resolve no jurídico

A IA genérica (aquela que você usa sem conectar aos seus arquivos) não conhece os seus contratos. Ela não leu a política de alçada da sua empresa. Ela não sabe que vocês não aceitam indenização ilimitada em contratos de software. Ela não viu o parecer do escritório que já analisou aquela cláusula de mudança de controle. Além de não saber que tem que usar aquela minuta padrão do escritório.

Ela responde com base no que “viu por aí” durante o treinamento. Às vezes acerta. Muitas vezes inventa uma versão genérica e convincente do que deveria estar escrito.

No jurídico corporativo isso é especialmente perigoso porque a resposta certa quase sempre está dentro dos documentos da empresa, não na média do que existe no mercado.

## Por que o RAG ainda importa (e por que vale a pena entender o mecanismo básico)

Mesmo com modelos cada vez mais capazes, o RAG continua necessário porque a IA genérica não conhece os seus documentos. Ela não leu o contrato assinado ontem, não viu o aditivo da semana passada e não sabe qual versão da política interna está vigente. Sem um mecanismo que force a consulta ao acervo real, ela responde com base no que “lembra” de forma geral — e no jurídico isso frequentemente significa inventar ou generalizar.

O RAG também tem falhas e problemas próprios. A qualidade depende diretamente de como os documentos foram extraídos e fatiados. Se a base estiver desatualizada, bagunçada ou com versões misturadas, ele devolve material ruim com confiança. A busca por similaridade não é perfeita: pode trazer uma cláusula parecida, mas do contrato errado, ou ignorar a exceção que estava no parágrafo seguinte. Além disso, existe o risco de incluir ruído no contexto — pedaços pouco relevantes ou marginalmente parecidos que acabam sendo entregues junto com o material bom e podem confundir a resposta. No final, a resposta ainda precisa ser validada por um humano. Ele reduz invenção, mas não elimina responsabilidade.

Evoluções do RAG e outras metodologias têm surgido justamente para superar essas deficiências — melhorando a seleção do que é recuperado, reduzindo ruído, aumentando a precisão e lidando melhor com perguntas complexas. Mesmo assim, a base continua sendo o mesmo fluxo fundamental.

Justamente por causa dessas limitações e das melhorias que vieram depois é importante entender o mecanismo básico. Quando você sabe como o texto vira pedaço, como o pedaço vira endereço de significado e como a busca escolhe o que entregar, você deixa de tratar a ferramenta como caixa-preta. Consegue perceber quando a resposta saiu estranha, sabe onde o processo pode ter falhado e conversa melhor com quem implementa ou mantém o sistema. No jurídico corporativo, entender o RAG básico não é sobre virar técnico — é sobre saber quando confiar, quando desconfiar e como manter o controle sobre o material que fundamenta as respostas.

## O fluxo do RAG em uma frase

Transformamos os documentos em pedaços, transformamos os pedaços em “mapas de significado” (parece mágica, mas é matemática), guardamos esses mapas e, na hora da pergunta, buscamos os pedaços mais parecidos antes de responder.

É isso. Todo o resto do livro é só explicar cada parte dessa frase com calma e com exemplos de contrato.

## O que você vai aprender (e o que não vamos complicar)

Você vai entender, de forma prática, os conceitos básicos sobre:

- Como os documentos são preparados (extração e fragmentação).
- Como o texto vira algo que a máquina consegue comparar por significado (e não só por palavra igual).
- Como a busca encontra os trechos certos.
- Como a resposta final é montada usando esses trechos.

Os principais conceitos que vamos abordar são: Extraction, Chunking, Embedding, Vector Databases, Similarity, Retrieval e Context.

O que deliberadamente não vamos complicar: matemática, fórmulas, detalhes de como os modelos são treinados, arquiteturas avançadas de RAG (como agentes, grafos ou sistemas multi-etapas) e qualquer coisa que exija conhecimento de programação. O objetivo é você entender o básico do funcionamento do RAG, o suficiente para usar, avaliar e conversar com quem implementa — não para construir o sistema do zero. Inclusive, é por isto que optamos por utilizar uma linguagem mais informal e não a usual formalidade jurídica.
