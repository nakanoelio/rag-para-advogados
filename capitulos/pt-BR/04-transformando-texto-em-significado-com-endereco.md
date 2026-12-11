> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 4 — Transformando texto em significado com “endereço”

*(Embedding)*

Até agora a gente extraiu o texto, fatiou em pedaços (chunks). O texto está organizado, mas a máquina ainda não entende o que ele significa. Ela só vê caracteres e pedaços.

Aqui entra o embedding. E aqui, aviso logo: começa a aparecer um pouco de matemática. Nada de fórmula complicada, mas é o momento em que o texto vira número de verdade. Respira fundo que a gente explica com calma.

## O que é embedding

Embedding é a transformação de texto em vetores "organizados" (dados numéricos, que o computador consegue processar).

Não estamos contando quantas letras a palavra tem, nem qual é a palavra exata. O embedding é uma tentativa da máquina de capturar “sobre o que esse texto fala” em um formato que ela consiga ler. Depois que isso é feito, a máquina passa a comparar textos não pela igualdade visual das palavras, mas pela proximidade do sentido das ideias.

Quem faz isso é um modelo de IA para embedding treinado especificamente para essa função.

## A matemática por trás (sem sustos)

O modelo usa uma área da matemática (a álgebra linear) para organizar essas ideias. Não é mágica, é otimização: a IA ajusta os números até que textos com assuntos parecidos fiquem agrupados e textos muito diferentes fiquem afastados.

Mas neste livro, você não vai precisar saber calcular absolutamente nada disso. Só precisa saber que existe um "motor" matemático trabalhando nos bastidores para criar um grande mapa de significados.

## O que é um Vetor? O "Endereço" da Ideia

De forma simplificada, um vetor pode ser explicado como um segmento de reta orientado, possuindo simultaneamente magnitude, direção e sentido.

> **Analogia**
>
> Mas em vez de decorar explicações matemáticas sobre magnitude e sentido, pense no vetor como um 'Boletim de Notas' detalhado que a Inteligência Artificial dá para uma determinada cláusula.
>
> Imagine que a máquina criou centenas de 'matérias' (ou categorias invisíveis) para avaliar textos (ex: 'fala sobre dinheiro?', 'fala sobre prazo?', 'fala sobre briga na justiça?'). O vetor nada mais é do que a nota (de 0 a 10) que foi atribuída àquele trecho pela IA em cada uma dessas matérias.
>
> Por exemplo, uma cláusula de penalidade financeira tiraria nota 9 no assunto 'multas', nota 8 no assunto 'dinheiro' e nota 1 no assunto 'propriedade intelectual'. O vetor é simplesmente a lista dessas notas. Quanto mais parecidos forem os boletins (os vetores) de dois textos, mais próximas essas ideias estão uma da outra no 'mapa de significados' da máquina."

Se a ideia de um mapa de significados parecer muito abstrata, você pode visualizar os vetores de outra forma:

> **Analogia**
>
> O vetor como um GPS: Imagine o vetor como uma sequência de números que indique a posição de alguma coisa, como as coordenadas de um GPS ou a longitude e latitude num mapa, ou mesmo o endereço (rua 3, número 45 apto 67). Podendo ser entendido, como uma lista de características sobre a localização. Quanto mais parecidos forem os endereços (as coordenadas do GPS ou a longitude e latitude), mais próximas as ideias estão umas das outras (o apto 68 deve estar próximo do 67).

Na vida real, a máquina usa centenas ou milhares de características. Uma cláusula de limitação de responsabilidade, por exemplo, terá "notas altas" nas características relacionadas a risco e indenização, e "notas baixas" nos eixos de prazo ou foro. Porém, as características utilizadas pela máquina são decorrentes de cálculos matemáticos e não são necessariamente compreensíveis na linguagem humana. O vetor é exatamente essa combinação de características.

É importante ressaltar que essas "características" não necessariamente fazem sentido para nós humanos, mas fazem "sentido" matemático para as máquinas.

## Como o embedding cria a própria lógica

O modelo de embedding, ao ser treinado, classifica inúmeros trechos de textos (chunks) segundo as características e acaba criando relações próprias de significado. Um exemplo famoso na IA é que, matematicamente, a diferença entre os vetores que representam as palavras “rei” e “homem” é quase idêntica à diferença entre os vetores de “rainha” e “mulher”. Para a máquina, essas palavras não são apenas letras, mas conceitos com relações de proporção e gênero perfeitamente mapeadas.

> **Analogia — Embedding organizando as ferramentas**
>
> Imagine uma gaveta de ferramentas toda bagunçada. O equivalente ao embedding seria você analisar a função de cada ferramenta e organizá-las: colocar as chaves de fenda juntas, os alicates perto uns dos outros, e deixar pregos e martelos próximos. Você não organizou por ordem alfabética, organizou por utilidade e semelhança.

> **Exemplo — A Semântica na prática jurídica**
>
> Textos com significado parecido ficam perto um do outro nesse "mapa", mesmo usando palavras distintas. Veja este exemplo:
>
> - Texto A: “obrigação de indenizar sem limite”
> - Texto B: “responsabilidade ilimitada por danos”
>
> Se você fizer uma busca tradicional (Ctrl+F) pela palavra-chave "indenizar", o Texto B não será encontrado. Mas, com o embedding, como a essência das frases gera vetores (endereços) quase idênticos, a IA entende que elas tratam do mesmo assunto e entrega ambas para você. O sistema não procura a palavra; ele procura o endereço da ideia.

## Como o embedding é feito na prática: os bastidores do processo

Embora essa etapa aconteça em frações de segundo e de forma totalmente automática, vale a pena olhar "debaixo do capô" para entender como a máquina transforma texto jurídico em coordenadas matemáticas. Funciona como uma linha de montagem em três grandes fases:

## Fase 1: A chegada dos "ingredientes" (O texto já fatiado)

A máquina não tenta ler um contrato de 50 páginas de uma vez. Lembra que, nas etapas anteriores, nós fatiamos o documento em parágrafos ou cláusulas (os chunks).

Para serem processados, os chunks são submetidos a um processo de tokenização (que não vamos abordar neste livro) quebrando essas frases em pedacinhos ainda menores (os tokens) e colocados em ordem específica num formato numérico que a máquina consiga ler.

## Fase 2: A leitura e o "efeito vizinhança"

É aqui que a verdadeira inteligência do modelo de embedding brilha. A máquina não lê como nós; ela faz uma análise de contexto.

Se você pegar a palavra "ação" isoladamente, ela pode significar um processo judicial ou um pedaço de uma empresa (ação societária). Inicialmente, o modelo olha para o token "ação" e vê várias possibilidades.

Para resolver isso, o modelo aplica o que podemos chamar de "efeito vizinhança". Ele começa a analisar não apenas os tokens individuais, mas quem está ao lado de quem.

- Se "ação" está na mesma vizinhança que os tokens "trabalhista", "prazo" e "reclamante", o modelo ajusta o sentido para o lado contencioso.
- Se "ação" está cercada por "bolsa", "dividendos" e "S.A.", o modelo ajusta o sentido para o direito societário.

Durante esse processamento, o modelo vai combinando o significado de cada pedacinho, fazendo a análise de vizinhança, pesando a ordem das palavras e a relação entre elas (o contexto), até "compreender" a essência daquela cláusula inteira.

## Fase 3: O carimbo final (A geração do "endereço" ou "boletim")

Depois de analisar a vizinhança e o contexto de todos os tokens, o modelo precisa resumir a ideia central daquele pedaço de texto em um formato que o computador consiga buscar depois.

Ele pega toda essa compreensão e gera um único código final: o vetor.

Lembra do nosso "boletim de notas" da explicação anterior? O modelo carimba a cláusula com uma longa lista de números que representam as notas que ela tirou em centenas de características jurídicas e semânticas invisíveis. Esse vetor passa a ser o "endereço" definitivo daquele texto no grande mapa de ideias do sistema.

> **Analogia — Analogia Jurídica**
>
> Imagine que a máquina acabou de ler uma cláusula de limitação de responsabilidade. Ao final da leitura e da análise de vizinhança, o sistema cospe um código numérico.
>
> Na vida real, a máquina gera números quebrados para ter muita precisão, resultando em algo visualmente intimidador, como: [0.88, 0.03, -0.67,...] (uma lista que pode ter até milhares de números).
>
> No entanto, traduzindo para a nossa realidade jurídica, cada posição dessa lista seria uma característica (risco financeiro, foro aplicável, direito penal, etc.) e o que essa lista de números realmente está dizendo para o sistema é:
>
> - "Esta cláusula tem nota alta na característica risco financeiro (0.88)."
> - "Esta cláusula tem nota quase zero na característica foro aplicável (0.03)."
> - "Esta cláusula está no extremo oposto da característica direito penal (-0.67)."
>
> Resumo da ópera: O modelo pega as peças soltas (tokens), entende a relação entre elas baseado na vizinhança, consolida essa ideia e devolve um endereço numérico único. A partir desse momento, a cláusula está pronta para ser encontrada no sistema não pelas palavras exatas que o advogado digitou, mas pela ideia central que ela carrega.

## Como isso é guardado no sistema?

O processo de criação do embedding entrega um "pacote" organizado. O sistema armazena:

1. O texto original (a cláusula em si, para você poder ler).
2. O vetor (o endereço matemático invisível, para a máquina fazer a busca).
3. Os metadados (as etiquetas: nome do contrato, número da página, data).

Atenção: Os metadados não entram na matemática do vetor. Eles ficam guardados "ao lado" do texto. Se você quiser que o nome do documento influencie o sentido matemático da busca, essa informação precisa estar escrita dentro do próprio texto da cláusula.

## Como é a saída e como fica organizado

A saída típica é algo assim:

- O texto do pedaço
- O vetor (a lista de números)
- Os metadados (documento, página, seção etc.)

Isso costuma ser armazenado em formato JSON ou direto num banco de dados vetorial. O formato exato varia conforme a ferramenta, mas a estrutura é sempre essa: texto + vetor + informações extras.

## Por que isso é necessário

Computador não entende palavra. Ele entende número.

Para ele conseguir comparar “essa cláusula se parece com aquela”, alguém precisa transformar o texto em número de um jeito que preserve o significado. É exatamente isso que o embedding faz.

Sem essa etapa, a única coisa que a máquina conseguiria fazer é buscar palavras iguais. Com o embedding, ela consegue comparar os vetores (que representam os textos) e buscar ideias parecidas.

> **Exemplo — Exemplo concreto – da cláusula ao “endereço”**
>
> Imagine esta cláusula retirada de um contrato de prestação de serviços:
>
> “A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses.”
>
> Depois da extração e do chunking, esse texto vira um pedaço só. Na etapa de embedding, a máquina transforma essa frase em um vetor — uma lista longa de números que funciona como o “endereço de significado” da ideia “responsabilidade limitada + valor pago + período de 12 meses”.
>
> Uma pergunta como “tem teto de indenização?” ou “quanto a gente pode ser obrigado a pagar?” gera um vetor parecido. Por isso o sistema consegue achar essa cláusula mesmo que as palavras não sejam idênticas.
>
> O que fica guardado junto:
>
> - o texto original da cláusula;
> - o vetor (endereço matemático);
> - os metadados (Contrato Fornecedor X, Cláusula 7.2, página 14, versão vigente).

## Pontos de atenção

- O embedding é tão bom quanto o modelo que o gerou. Modelos ruins geram mapas ruins.
- Ele não é perfeito. Às vezes aproxima coisas que para a gente não são tão parecidas, ou afasta coisas que são.
- O embedding pode se confundir com palavras homônimas, porque a mesma palavra (como “ação” ou “banco”) recebe um vetor parecido mesmo quando os significados são completamente diferentes, e o modelo nem sempre consegue separar bem o sentido só pelo contexto do pedaço.
- A lógica interna das "categorias" do embedding nem sempre é intuitiva para humanos.
- Uma vez gerado o vetor, ele fica estático. Se o texto mudar, é preciso gerar o embedding de novo.

No final das contas, o embedding é o momento em que o texto deixa de ser só texto e vira um endereço no mapa de significados. A partir daqui, a máquina consegue procurar por sentido, não só por palavra. E é isso que permite, mais na frente, recuperar a cláusula certa mesmo quando a pergunta usa termos diferentes dos que estão no contrato.
