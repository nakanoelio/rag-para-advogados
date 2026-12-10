# Glossário e analogias (edição pt-BR)

Fonte: *RAG para Advogados (e outros profissionais não programadores)*, Elio Nakano, v.1 pt-BR (e-book gratuito, 71 páginas, 11 módulos). O livro é intencionalmente informal; analogias e simplificações são didáticas e podem não refletir o funcionamento exato do RAG.

## Aviso do livro (disclaimer)
Não é manual técnico, não substitui a documentação oficial das ferramentas, não constitui aconselhamento jurídico e não deve ser a base única para implementação, auditoria ou decisão técnica ou jurídica. O leitor deve validar os conceitos, testar as ferramentas em seu ambiente e consultar profissionais qualificados. O e-book foi elaborado com a assistência de IA.

## Por que entender o "motor" do RAG (cap. 1)
Não é virar especialista: é parar de tratar a ferramenta como "caixa-preta mágica" e entender o que ela faz com os seus documentos, para saber **quando confiar, quando desconfiar e o que pedir ao time de TI (ou ao fornecedor)** quando algo não funcionar direito. Quando a resposta sai errada, você não sabe se foi a ferramenta, o jeito de perguntar ou a IA "achar" uma cláusula que não existia.

## Pré-requisitos (o livro não explica cada um)
IA; IA generativa; LLMs (Grandes Modelos de Linguagem); alucinações; viés (bias) em modelos de IA; janela de contexto; engenharia de prompt; human in the loop; principais riscos do uso de IA no ambiente profissional (vazamento de dados e falta de confiabilidade); governança e compliance de IA.

## O problema que o RAG resolve (cap. 1)
A IA genérica não conhece seus contratos, a política de alçada da empresa, a regra de não aceitar indenização ilimitada em contratos de software, o parecer do escritório sobre a cláusula de mudança de controle nem a minuta padrão. Ela responde com o que "viu por aí" no treinamento: às vezes acerta, muitas vezes inventa uma versão genérica e convincente. No jurídico corporativo a resposta certa quase sempre está nos documentos da empresa, não na média do mercado. Mesmo com modelos melhores, o RAG continua necessário: a IA não leu o contrato assinado ontem, nem o aditivo da semana passada, nem sabe qual versão da política está vigente.
O RAG também tem falhas: depende da extração e do fatiamento; base desatualizada ou com versões misturadas devolve material ruim com confiança; a busca por similaridade pode trazer cláusula parecida do contrato errado ou ignorar a exceção do parágrafo seguinte; pode entrar ruído no contexto. A resposta ainda precisa de validação humana: "ele reduz invenção, mas não elimina responsabilidade."

## Analogia-guia
O acervo do jurídico (contratos, minutas padrão, políticas, pareceres, playbooks, atas) como pasta que alguém precisa abrir, ler e lembrar: "o estagiário bom faz isso; o estagiário apressado chuta". O RAG é um **índice inteligente**: "o estagiário que nunca esquece de abrir a pasta, e que abre a pasta certa."

## Termos (como aparecem no livro)
- **RAG (Retrieval Augmented Generation)**: consultar seus documentos antes de responder.
- **Extração (Extraction)**: tirar o texto útil do arquivo; OCR para imagens/escaneados.
- **Chunking / fragmentação; chunk (pedaço)**: dividir texto longo em pedaços coerentes.
- **Sobreposição**: repetir um pedacinho do fim do pedaço anterior no começo do próximo.
- **Metadados**: "etiqueta" do pedaço (de onde veio: contrato, página, cláusula, data). "Ficha catalográfica: texto na frente, fonte no verso."
- **Token**: pedacinho ainda menor de texto, em formato numérico (tokenização não é abordada).
- **Embedding**: transformação de texto em vetor; "endereço de significado".
- **Vetor**: lista de números; "boletim de notas" em centenas de "matérias" invisíveis; "coordenadas de GPS".
- **Efeito vizinhança**: o sentido de um token depende de quem está ao lado ("ação" + "trabalhista, prazo, reclamante" vs. "bolsa, dividendos, S.A.").
- **Vector database (banco de dados de vetores)**: guarda vetor + texto + metadados; "fichário inteligente".
- **Similaridade de cosseno / Medidor de Alinhamento**: compara a direção das flechas; perto de 1 = mesmo tema.
- **Recuperação (Retrieval)**: escolher os melhores pedaços (top 3, 5 ou 10; nota mínima); estagiário bom que traz 3 ou 4 cláusulas marcadas.
- **Critério de corte**: por quantidade, por nota mínima ou combinação.
- **Engenharia de contexto (context engineering)**: pergunta + pedaços recuperados + instruções = contexto (prompt enriquecido).
- **Janela de contexto**: quantidade de texto que a IA considera ao mesmo tempo ("limite de atenção"); dá mais atenção ao começo e ao fim.
- **Alucinação**: resposta que inventa algo que parece real.
- **RAG básico (Naive RAG)**: o fluxo simples descrito no livro; tecnicamente superado por evoluções, mas é a base para entendê-las.

## Analogias do livro (referência rápida)
Estagiário (bom vs. apressado; com os autos na mão); índice/cartões de índice; ficha catalográfica; boletim de notas; GPS/endereço; gaveta de ferramentas organizada por uso; mapa da biblioteca (341.39 Tributário, 341.3 Administrativo, 516.24 Trigonometria); setas e Medidor de Alinhamento; bibliotecário traduzindo o pedido em código; caixa de sapato vs. fichário profissional; fichário desatualizado; pasta aberta no corredor.
