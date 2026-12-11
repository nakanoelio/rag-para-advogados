> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 6 — A pergunta do usuário também vira embedding

Até agora a gente preparou o acervo: extraiu, fatiou, gerou os embeddings e guardou tudo no vector database.

Agora vem a hora em que você faz a pergunta à sua IA preferida. E a pergunta também precisa virar número.

## Quando você faz a pergunta

No momento em que você digita algo como:

- “Qual é a limitação de responsabilidade no contrato com a Empresa X?”

O sistema não sai procurando essas palavras nos documentos. Primeiro ele transforma a sua pergunta no mesmo tipo de “código de significado” que foi usado nos pedaços de texto. Ou seja: a pergunta também vira um vetor.

É o mesmo processo de embedding, só que agora aplicado à pergunta (ou à instrução) que você deu à IA.

Um ponto crucial é que os modelos de embedding usados para a pergunta devem ser os mesmos utilizados no documento original, pois cada modelo organiza os “significados” de forma diferente e isto dificulta a sua comparação.

## Por que fazer isso

Porque eu preciso comparar o significado da sua pergunta a alguma parte do texto extraído do documento original.

Para fazer essa comparação, a metodologia RAG impõe que os textos a serem comparados sejam processados por meio de embedding e gerem vetores, que são representações numéricas desses textos que carregam o significado desses textos. Se a pergunta continuar sendo só texto, o sistema não tem como fazer essa comparação que é realizada ao se medir a “distância” entre os vetores, conforme veremos no próximo capítulo. Em teoria, quanto menor essa “distância” mais parecidos são os vetores.

Sem transformar a pergunta em vetor, a busca por significado não funciona.

## E se a pergunta for muito complexa ou longa?

Às vezes a pessoa escreve um texto enorme, cheio de contexto, ou faz várias perguntas de uma vez. Nesses casos, algumas ferramentas usam a própria IA para extrair primeiro os principais temas da pergunta.

> **Exemplo**
>
> Exemplo: você cola um e-mail longo do cliente e pergunta “o que isso impacta nos nossos contratos?”. O sistema pode pedir para a IA resumir os pontos principais e só depois gerar o embedding desses pontos. Isso ajuda a deixar a busca mais focada.

Não é obrigatório, mas é um recurso útil quando a pergunta vem bagunçada.

> **Analogia — A analogia do endereço**
>
> Imagine que você chega na biblioteca e diz para o bibliotecário:
>
> > “Estou procurando cláusulas que limitam a responsabilidade do administrador de uma empresa.”
>
> O bibliotecário não sai correndo atrás da palavra “limitam”. Ele traduz o que você disse para o “livros de direito empresarial” e aí pega o código para livros de direito empresarial e vai até as prateleiras onde estão os livros com os códigos parecidos.
>
> É exatamente isso. Você descreve o que procura (em linguagem normal). O sistema gera o endereço daquela descrição e compara com os endereços dos pedaços que já estão guardados.

## Por que isso é importante

Porque a busca deixa de ser por palavra idêntica e passa a ser por significado parecido, pois, ao se realizar o processo de embedding (utilizando o mesmo modelo de embedding), os vetores passam a carregar uma carga semântica, e podem ser comparados para verificar a sua semelhança.

Se você perguntar “tem teto de indenização?” e o contrato falar “a responsabilidade está limitada ao valor dos últimos doze meses”, o sistema ainda consegue encontrar, porque os dois textos ficam com endereços próximos no mapa.

Se fosse só busca por palavra-chave, essa cláusula provavelmente passaria batido.

## Na prática

1. Você escreve a pergunta.
2. Gera o embedding da pergunta — o vetor dela.
3. Leva esse vetor até o vector database.
4. Compara o seu vetor da pergunta com os vetores armazenados

A partir daí começa a recuperação de verdade. Mas o passo de transformar a pergunta em endereço é o que permite que tudo o que foi preparado antes faça sentido.

Sem esse embedding da pergunta, o mapa de significados dos documentos ficaria bonito, mas inutilizável. Com ele, a sua pergunta entra no mesmo mapa e a busca por sentido começa a funcionar.
