> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 3 — Fatiar os documentos em pedaços úteis

*(Chunking)*

Você já tem o texto limpo dos contratos e das políticas. Agora vem a pergunta prática: a gente entrega o contrato inteiro de 40 páginas para a IA de uma vez?

Na maioria das vezes, não.

## Por que não jogamos o contrato inteiro de uma vez?

A IA tem um limite de “atenção”. Esse limite se chama janela de contexto: a quantidade de texto que ela consegue considerar ao mesmo tempo enquanto responde.

Se você enfiar um contrato enorme + a política interna + três pareceres antigos numa única pergunta, duas coisas ruins podem acontecer:

1. Ela simplesmente não cabe tudo.
2. Mesmo que caiba, ela se perde. Dá mais atenção para o começo e para o final e trata o meio com menos cuidado (igual a gente quando lê um e-mail gigante correndo).

Por isso a gente fatia. Em vez de entregar o processo inteiro, a gente entrega os trechos que realmente importam para aquela pergunta.

## O que é chunking

Chunking (ou fragmentação) é dividir o texto longo em pedaços menores e coerentes ("chunks").

Esses pedaços podem ser:

- Um bloco de texto de tamanho controlado (por exemplo, mais ou menos X caracteres)
- Uma frase inteira.
- Uma cláusula inteira
- Um parágrafo ou conjunto de parágrafos que tratam do mesmo assunto
- Uma seção

O objetivo é que cada pedaço faça algum sentido sozinho. Se alguém ler só aquele cartão, ainda entende do que se trata.

## Como o chunking é feito na prática (passo a passo)

1. O sistema recebe o texto já extraído e limpo.
2. Vai agrupando o texto segundo um critério de corte determinado (número de caracteres, quebra de parágrafo, título de cláusula, mudança de seção, numeração etc.)
3. Quando chega perto do tamanho limite do chunk, corta e começa um novo pedaço.
4. Opcionalmente, repete um pedacinho do final do pedaço anterior no começo do próximo (sobreposição).
5. No final, guarda cada pedaço separado, geralmente com alguma informação extra (de qual documento veio, número da página, nome da cláusula etc.).

É mecânico, mas as decisões de “onde cortar” fazem muita diferença.

## Parâmetros do chunking (as decisões que alguém precisa tomar)

Os principais ajustes são:

- Tamanho do chunk: pedaços muito pequenos perdem contexto (“a multa será de 10%” — 10% de quê?). Pedaços muito grandes voltam ao problema original.
- Sobreposição: repetir um pouco do texto entre um pedaço e outro para não cortar uma ideia no meio.
- Respeito à estrutura: preferir cortar no fim da cláusula, e não no meio dela.
- O que guardar junto: às vezes vale a pena manter o título da seção colado em todos os pedaços daquela seção.

Não existe número mágico. Depende do tipo de documento e do seu uso.

> **Analogia — A analogia dos cartões de índice**
>
> Imagine que você pega um parecer e tem que colocá-lo integralmente numa apresentação.
>
> Você tem que decidir como dividir o texto do parecer para colocá-lo nas diversas páginas da apresentação.
>
> Cada página pode ter:
>
> - Uma frase ou parágrafo (ou um trecho coerente)
> - Um título ou referência.
> - Texto suficiente para alguém entender a ideia sem precisar do contrato inteiro
>
> E, cada página tem um espaço máximo, o que limita o tamanho do texto.

> **Exemplo — Como o chunking costuma ser formatado**
>
> Cada pedaço normalmente fica mais ou menos assim (conceitualmente):
>
> - Identificação: Contrato Fornecedor X – Cláusula 5.3
> - Texto: “A Contratada responderá por danos diretos comprovados, limitados ao valor pago nos últimos 12 meses…”
> - Metadados (informações extras): página 14, seção “Da Responsabilidade”, data do contrato etc.
>
> O chunking não gera PDF, Word ou qualquer arquivo “bonito”. Ele gera pedaços de texto.

## O que sai na prática

"O que sai na prática após o fatiamento?

O Chunking não gera um PDF bonito. Ele gera dados estruturados. No final do processo, cada pedaço de contrato é salvo como um "pacotinho" que contém:

- O Texto: O pedaço da cláusula em si (ex: 'A multa será de 10%').
- Os Metadados (A etiqueta): De onde esse texto veio (ex: Contrato X, Página 4, Cláusula 5).
- Para o sistema (nos bastidores), isso geralmente é guardado em formatos de dados que os programadores chamam de JSON ou Arrays, mas para você, advogado, pense nisso apenas como uma ficha catalográfica com o texto na frente e a fonte no verso."

## Decisões práticas simples que fazem diferença

- Prefira cortar no fim da cláusula ou do parágrafo, não no meio da frase.
- Use sobreposição moderada (um pouco do final do pedaço anterior aparece no próximo) para não perder o fio da meada.
- Em contratos, respeite a numeração. Cláusula 4.1 e 4.2 podem ficar juntas se forem curtas e tratarem do mesmo tema; não misture “Objeto” com “Foro” no mesmo pedaço.
- Documentos muito padronizados (sempre com as mesmas seções) são mais fáceis de fatiar bem do que contratos caóticos cheios de aditivos colados.

## Resultado dessa etapa

No final você tem muitos pedaços de texto, cada um relativamente autônomo e com tamanho controlado. Eles ainda não estão “inteligentes”. Só estão prontos para a próxima fase: serem transformados em mapas de significado para que o sistema consiga encontrar os mais parecidos com a pergunta do usuário.

Fatiar bem é chato, mas é o que separa um RAG que devolve a cláusula certa de um RAG que devolve um trecho genérico e inútil.
