> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 8 — Recuperação – trazendo os pedaços certos

*(Retrieval)*

A verificação de similaridade já ranqueou os pedaços. Agora chega a etapa de recuperação: pegar os melhores e entregar para a IA usar na resposta.

É o momento em que o sistema para de comparar e começa a selecionar o que realmente vai ser usado.

## O que é a recuperação

Recuperação é simplesmente selecionar os pedaços de texto mais similares à pergunta e prepará-los para a próxima etapa.

Não é ainda a resposta final. É a entrega do material de apoio. É como separar os documentos que vão para cima da mesa antes de começar a redigir o parecer.

O sistema pega os vetores que ficaram mais perto da pergunta, recupera o texto original daqueles pedaços (mais os metadados) e monta um pacote com esse material.

## Quantos pedaços trazer

Normalmente poucos. Os mais relevantes.

Trazer 50 pedaços não ajuda. A IA tem limite de atenção (a janela de contexto) e, quanto mais texto irrelevante você joga, maior a chance de ela se perder ou dar peso para coisa que não importa.

Na prática, a maioria dos sistemas traz entre 3 e 10 pedaços. Às vezes menos, às vezes um pouco mais, dependendo do tamanho dos chunks e da complexidade da pergunta.

A regra de ouro é: melhor poucos pedaços bons do que muitos pedaços medianos.

## Critério de decisão e critério de corte

O critério principal é a similaridade (geralmente medida pelo cosseno). Os pedaços são ordenados do mais parecido para o menos parecido.

O critério de corte pode ser:

- Por quantidade: pegar só os top 5, por exemplo.
- Por nota mínima: só trazer pedaços que tenham similaridade acima de um certo valor (ex.: acima de 0,75). Se nenhum chegar nessa nota, o sistema pode avisar que não encontrou nada relevante.
- Combinação dos dois: pegar no máximo 5, mas só se estiverem acima de determinada similaridade.

Esses números não são mágicos. São configurações que alguém ajusta conforme o tipo de documento e o quanto se quer ser rigoroso.

## Como isso funciona na prática

1. A pergunta já virou vetor.
2. O vector database devolve a lista ordenada dos pedaços mais próximos, com a nota de similaridade de cada um.
3. O sistema aplica o critério de corte (quantidade e/ou nota mínima).
4. Recupera o texto completo e os metadados desses pedaços selecionados.
5. Monta o pacote e entrega para a próxima etapa (a montagem do contexto).

Tudo isso acontece em fração de segundo.

> **Analogia — A analogia do estagiário**
>
> Você pede ao estagiário:
>
> > “Me traz o que a gente tem sobre limitação de responsabilidade no contrato com a Empresa X.”
>
> Um estagiário ruim traz o contrato inteiro de 40 páginas e diz “tá aí”.
>
> Um estagiário bom volta com 3 ou 4 cláusulas impressas, já marcadas, e diz: “Essas são as que tratam disso. A mais direta é a 7.2, na página 14.”
>
> A recuperação é esse estagiário bom. Ela não joga o processo inteiro em cima da mesa. Ela traz só os trechos que realmente têm a ver com o que você perguntou.

> **Exemplo — Na prática, com a cláusula de responsabilidade**
>
> Depois da comparação, o sistema entrega um pacote pequeno, algo assim:
>
> - Texto: “A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses.”
> - Metadados: Contrato Fornecedor X – Cláusula 7.2 – Página 14 – Versão vigente (assinada em 15/03/2024)
> - Similaridade: alta (próxima de 1)
>
> Ele não manda o contrato inteiro de 40 páginas. Manda só os trechos que realmente tratam do que você perguntou, já com a indicação de onde vieram.

## Cuidados simples

Se a recuperação trouxer material fraco ou irrelevante, a resposta final sofre.

- Se os pedaços vierem com similaridade baixa, a IA pode inventar ou generalizar.
- Se vierem pedaços de documentos desatualizados ou da versão errada do contrato, a resposta sai com base errada.
- Se o critério de corte for muito frouxo, entra ruído. Se for muito rígido, pode não vir nada.

Por isso, em sistemas bem feitos, existe a possibilidade de mostrar as fontes e as notas de similaridade. Assim você (ou o usuário) consegue ver se o material recuperado realmente presta antes de confiar na resposta.

A recuperação é a ponte entre o mapa de significados e a resposta final. Se ela entregar os pedaços certos, a IA tem com o que trabalhar. Se entregar lixo, nenhuma engenharia de prompt salva o resultado.
