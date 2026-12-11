> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 9 — Montando a resposta com o material recuperado

*(Context Engineering)*

Chegamos na última etapa do fluxo básico. Os pedaços certos já foram recuperados. Agora é hora de entregar tudo isso para a IA de um jeito organizado e pedir que ela responda.

Essa etapa se chama engenharia de contexto (context engineering). É o momento em que a gente monta a instrução completa que a IA vai receber. Isso acontece muitas vezes por trás dos panos sem que você veja o que está acontecendo.

## O que é engenharia de contexto

É pegar três coisas e juntar numa mensagem só:

1. A sua pergunta original
2. Os pedaços de texto que foram recuperados
3. Instruções claras de como a IA deve se comportar

Essa mensagem completa é o que chamamos de contexto (ou prompt enriquecido). É com base nela que a IA vai gerar a resposta final.

Sem essa montagem cuidadosa, a IA receberia só a pergunta solta e voltaria a responder de memória. Com ela, a IA é obrigada a olhar para o material real antes de escrever.

A diferença entre prompt engineering e context engineering é que o primeiro cuida de como você pede e pergunta à IA; já o context engineering cuida do que o "sistema" entrega junto com o pedido para a IA ter base real antes de responder. No RAG, os dois se complementam, mas o context engineering é o que amarra a resposta aos documentos da empresa.

> **Estrutura — Estrutura típica básica**
>
> Uma instrução de context engineering bem simples costuma ser mais ou menos assim:
>
> Instrução: Responda à pergunta abaixo usando apenas as informações contidas nos trechos fornecidos. Cite a fonte de cada informação (nome do documento e cláusula ou página).Se a resposta não estiver nos trechos, diga claramente que não encontrou a informação.Não invente e não use conhecimento externo.
>
> Pergunta: [inserir o texto da pergunta aqui]
>
> Trechos recuperados: [pedaço 1 + metadados][pedaço 2 + metadados] [pedaço 3 + metadados]
>
> Essa estrutura já resolve a maior parte dos problemas do dia a dia.

> **Analogia — A analogia do estagiário com os autos na mão**
>
> Imagine que você chama o estagiário e faz o seguinte:
>
> - Entrega a pergunta por escrito.
> - Entrega só as páginas relevantes dos autos (já separadas).
> - Diz com clareza: “Responda só com base nessas páginas. Indique de qual página tirou cada informação. Se não estiver aqui, diga que não encontrou. Não chute.”
>
> O estagiário até pode ser brilhante, mas com essas instruções e com o material limitado na frente dele, a chance de ele inventar cai muito.
>
> A engenharia de contexto faz exatamente isso com a IA.

> **Exemplo — Como o pacote chega para a IA (exemplo real)**
>
> Instrução: Responda à pergunta abaixo usando apenas as informações contidas nos trechos fornecidos. Cite a fonte (nome do contrato, cláusula e página). Se a resposta não estiver nos trechos, diga que não encontrou. Não invente.
>
> Pergunta: Tem alguma limitação de quanto a gente pode ser obrigado a pagar no contrato com a Empresa X?
>
> Trechos recuperados: [Contrato Fornecedor X – Cláusula 7.2 – Página 14] “A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses.”
>
> A IA, com esse material na mão, tende a responder algo como:
>
> > “Sim. De acordo com a Cláusula 7.2 do Contrato Fornecedor X (página 14), a responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses.”

## Por que isso reduz invenção

A IA generativa, sozinha, gosta de completar texto de forma convincente. Se você só faz a pergunta, ela usa tudo o que “lembra” do treinamento e pode inventar uma cláusula que parece real (Alucinações).

Quando você coloca os trechos reais na frente dela e dá a instrução explícita de usar apenas aquele material, você muda o jogo. Ela passa a ter uma base concreta e uma ordem clara para não sair dela.

Não elimina 100% do risco (nenhuma técnica elimina), mas reduz drasticamente. Especialmente quando a instrução inclui “se não souber, diga que não encontrou”.

## Resultado final

No final dessa etapa a IA gera a resposta já com base nos documentos da empresa.

Idealmente a resposta vem acompanhada das citações (Contrato X, Cláusula 7.2, página 14). Assim você consegue conferir rapidamente se o que ela disse realmente está lá.

Se os pedaços recuperados forem bons e a instrução for clara, a resposta costuma ser útil e fundamentada. Se a recuperação tiver falhado ou a instrução for vaga, a qualidade cai — por isso as etapas anteriores importam tanto.

## Fechando o ciclo

Engenharia de contexto é o fechamento do RAG básico:

- Os documentos foram preparados e transformados em mapas de significado.
- A pergunta também virou mapa.
- Os pedaços mais próximos foram recuperados.
- E agora tudo isso é entregue de forma organizada para a IA responder com lastro.

É a diferença entre perguntar para uma IA de memória e perguntar para uma IA que está com os autos abertos na mesa. No jurídico, a gente prefere a segunda opção.
