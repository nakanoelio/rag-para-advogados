> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 7 — Verificação de similaridade – encontrando os pedaços mais parecidos

*(Similarity)*

Agora que a pergunta também virou um vetor, chega a hora da verdade: o sistema precisa comparar esse vetor com todos os vetores que estão guardados no vector database e decidir quais pedaços de texto são os mais parecidos com o que você perguntou.

É aqui que a busca por significado acontece de verdade.

## O que acontece nessa etapa

O sistema pega o vetor da sua pergunta (vetor-pergunta) e compara com os vetores dos pedaços dos documentos que já estão armazenados (vetor-consulta).

Lembre-se: esses vetores não guardam as palavras. Eles guardam uma representação do sentido. Então a comparação não é “as palavras são iguais?”. É “os significados estão próximos?”.

No final, ele escolhe os pedaços cujos vetores estão mais perto do vetor da pergunta e entrega esses textos para a próxima etapa.

## Metodologias de comparação

Devemos lembrar que vetores são representações numéricas. Os vetores são muitas vezes representados graficamente como "flechas" que apontam em uma determinada direção com um tamanho determinado.

Existem várias formas de se comparar vetores entre si. Uma delas, que vamos utilizar para fins didáticos aqui é a Similaridade de cosseno (ou, analogamente, a distância cosseno). Existem inúmeras outras metodologias como a distância Euclidiana, o produto escalar, a distância de Manhattan, a similaridade de Jaccard, entre outras, que não serão abordadas aqui.

No RAG, a mais usada é a similaridade de cosseno. Não porque seja a única possível, mas porque ela funciona muito bem para comparar significado e é relativamente fácil de se calcular.

Existem outras formas de medir a similaridade, porém elas fogem do objeto deste e-book.

## Como a máquina compara os significados? (A Similaridade Cosseno)

No mundo da IA (e do RAG), o método mais famoso para descobrir se dois textos falam da mesma coisa chama-se Similaridade Cosseno. Você não precisa calcular nada, nem lembrar das aulas de trigonometria do ensino médio.

Pense nisso como um 'Medidor de Alinhamento'. A máquina pega o vetor da sua pergunta e compara com os vetores dos contratos arquivados.

Se a sua pergunta e a cláusula abordam exatamente os mesmos assuntos, elas estão totalmente alinhadas. O sistema dá a nota máxima (Similaridade próxima a 1).

Se a sua pergunta é sobre 'Foro de Eleição' e a cláusula lida com 'Rescisão sem Justa Causa', elas estão olhando para lados completamente diferentes. O sistema dá uma nota baixa (Similaridade próxima a 0).

Ao usar esse medidor, o sistema ignora se uma cláusula é gigantesca e a outra é apenas uma linha. O que importa para ele não é o tamanho do texto, mas sim se as ideias centrais (os temas) estão apontando para o mesmo lugar."

Para a máquina, os vetores (os "endereços" matemáticos das ideias) funcionam como flechas apontando para um destino em um grande mapa de significados. A similaridade de cosseno é utilizada simplesmente porque ela foca na direção para a qual essas flechas apontam, ignorando o tamanho do texto original.

O funcionamento lógico é bastante visual:

- Se a sua pergunta e uma cláusula do contrato tratam exatamente do mesmo assunto, as duas flechas apontam para a mesma direção. O ângulo entre elas é muito pequeno. Na matemática, quando o ângulo é pequeno, o valor do "cosseno" é "alto" (chega perto de 1). Isso indica para o sistema que os textos têm significados muito parecidos.
- Por outro lado, se a sua pergunta é sobre "multa contratual" e a cláusula fala sobre "foro de eleição", as flechas apontam para direções completamente diferentes. O ângulo entre elas fica grande. Quando o ângulo cresce, o valor do cosseno cai (ficando perto de 0 ou até negativo), avisando à máquina que aquelas ideias não têm relação.

O sistema utiliza essa medida porque, na análise de contratos, não importa se uma cláusula tem cinco páginas e a outra tem apenas uma linha (o tamanho da flecha). O que determina se elas são a resposta certa para a sua busca é exclusivamente se as ideias centrais estão alinhadas e apontando para o mesmo lugar.

> **Analogia — A analogia do mapa da biblioteca**
>
> Imagine que você tenha um mapa da biblioteca. A bibliotecária organizou todos os livros de acordo com os seus temas e atribui a cada tema um código de forma que temas parecidos têm códigos parecidos.
>
> Quando você precisa de um livro de Tributos indiretos, você procura no índice e encontra o código 341.39 Direito Tributário (por isso muitos livros de Tributário saem como 341.39)
>
> Você olha no mapa e vê a localização da estante com esse código. Agora se procurar por Direito Administrativo com o código 341.3 a estante deverá se encontrar numa direção parecida a do Direito Tributário (341.39), afinal os dois assuntos guardam bastante similaridade, ambos são área do Direito.
>
> Porém, se você procurar por Trigonometria o código será 516.24 e o mapa indicará uma estante numa direção bem diferente daquela dos livros de Direito.
>
> O que acontece com o RAG então é que:
>
> - A sua pergunta também vira uma seta.
> - O sistema olha para todas as setas dos documentos e pergunta: “quais dessas setas estão apontando mais ou menos para o mesmo lugar que a seta da pergunta?”
>
> As setas que estão mais alinhadas são as cláusulas mais relevantes. As que apontam para outro lado são ignoradas.
>
> Não importa se a seta da cláusula é um pouco maior ou menor. O que importa é a direção.

> **Exemplo — Exemplo jurídico**
>
> Você pergunta:
>
> > “Tem alguma limitação de quanto a gente pode ser obrigado a pagar?”
>
> O sistema transforma isso em um vetor.
>
> No acervo existem, entre outras, estas duas cláusulas:
>
> 1. “A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses.”
> 2. “O foro competente para dirimir quaisquer controvérsias é o da Comarca de São Paulo.”
>
> A primeira cláusula tem um vetor que aponta para uma direção bem parecida com a da sua pergunta (responsabilidade + limite + valor). A segunda aponta para outro lado (foro + localização).
>
> O cosseno entre a pergunta e a primeira cláusula fica alto (perto de 1). Entre a pergunta e a segunda fica baixo. O sistema devolve a primeira e deixa a segunda de lado.

## Resultado dessa etapa

O sistema compara o vetor da pergunta com todos os vetores do banco de dados vetorial e devolve uma lista dos vetores mais próximos semanticamente (com a maior similaridade cosseno) do vetor da sua pergunta, geralmente já ordenados do mais parecido para o menos parecido.

Junto com cada pedaço vêm os metadados (de qual documento veio, página, nome da cláusula etc.). Assim, mais na frente, a resposta pode citar a fonte.

Normalmente ele não devolve só um. Devolve os top 3, top 5 ou top 10, dependendo da configuração. A ideia é dar contexto suficiente sem exagerar.

## Sem fórmula

Você não vai ver a fórmula do cosseno neste livro. Não precisa.

O que importa guardar é a ideia:

O sistema mede o quanto o significado da sua pergunta e o significado de cada pedaço de texto estão alinhados. Quanto mais alinhados, mais relevante é aquele pedaço.

É a verificação de similaridade que transforma o mapa de significados em algo útil. Sem ela, a gente teria um monte de vetores guardados e nenhuma forma inteligente de escolher quais entregar para a IA na hora de responder.

Com ela, a busca deixa de ser “ache a palavra” e passa a ser “ache a ideia mais próxima”. E é exatamente isso que o advogado precisa quando pergunta sobre um contrato sem lembrar a redação exata da cláusula.
