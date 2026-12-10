# Pipeline do RAG básico, etapa por etapa (edição pt-BR)

Fonte: *RAG para Advogados (e outros profissionais não programadores)*, Elio Nakano, v.1 pt-BR. Texto didático, com analogias e simplificações intencionais; não é manual técnico.

**O fluxo em uma frase (cap. 1):** transformamos os documentos em pedaços, transformamos os pedaços em "mapas de significado" (parece mágica, mas é matemática), guardamos esses mapas e, na hora da pergunta, buscamos os pedaços mais parecidos antes de responder.

Conceitos do livro: Extraction, Chunking, Embedding, Vector Databases, Similarity, Retrieval e Context. O livro NÃO entra em: fórmulas, treinamento de modelos, arquiteturas avançadas (agentes, grafos, sistemas multi-etapas), programação.

## Parte A: preparar a base (antes de qualquer pergunta)

### 1. Extração (cap. 2): tirar o texto dos documentos
- É a etapa "mais chata e, ao mesmo tempo, uma das mais importantes": se for mal feita, todo o resto sofre.
- Extração = pegar o conteúdo que interessa (cláusulas, parágrafos, tabelas importantes, nomes das partes) de PDF, Word, e-mail com anexo, planilha de preços ou parecer, e jogar fora (ou ignorar) o que não ajuda.
- Passo a passo (exemplo com PDF): (1) o arquivo chega (upload, pasta compartilhada, anexo); (2) o programa abre e identifica o tipo: PDF "de verdade" (texto selecionável) ou imagem escaneada; (3) extrai o texto bruto: se há texto, copia quase como Ctrl+A / Ctrl+C; se é imagem, aciona OCR (reconhecimento óptico de caracteres); (4) tenta preservar o que importa: ordem dos parágrafos, reconhecer tabela como tabela, até extrair informação de figuras. Nem sempre consegue, por isso em contratos importantes muita gente ainda revisa o texto extraído; (5) entrega o texto limpo (bloco corrido, ainda "não inteligente, só legível") para a próxima etapa.
- Cuidados comuns ("alguns documentos são verdadeiros vilões"):
  - PDF escaneado ou foto: o texto não existe, só imagem; OCR funciona bem com bom escaneamento e vira "festival de erros" se estiver torto, borrado ou com "letra de médico".
  - Tabelas de cláusulas ou valores: muitas ferramentas destroem a tabela e viram texto corrido confuso ("valor 100.000 prazo 30 dias multa 10%" tudo misturado).
  - Formatação que desaparece: negrito, sublinhado, numeração de cláusulas e marcadores; a cláusula 5.2 vira um parágrafo perdido.
  - Documentos muito ruins: PDF protegido, arquivo corrompido, Word cheio de caixa de texto flutuante, contrato salvo como imagem dentro do PDF; a extração "pode sair pela culatra".
  - Por isso muita gente faz limpeza manual nos documentos mais importantes antes de jogar tudo no sistema.
- Caso real do livro, "O Inferno da Extração: a realidade jurídica brasileira": marcas d'água de tribunais, carimbos de juntada sobrepostos ao texto, matrículas tortas e rodapés de assinatura digital repetidos a cada página. Para a IA esses elementos não são transparentes: são lidos e podem se embaralhar com as cláusulas, gerando respostas confusas, incompletas ou alucinadas. Extração é higienização prévia rigorosa para esse ruído não contaminar a base.
- Curadoria (cap. 2): alguém decide o que entra na base. Isso inclui: escolher quais contratos, políticas e pareceres realmente importam; tirar versões antigas e desatualizadas (ou marcar claramente a vigente); separar o confidencial do que o time todo pode consultar; atualizar a base quando sai aditivo, nova política ou parecer importante. Sem curadoria o sistema pode recuperar a minuta de 2021 em vez do contrato assinado em 2024, e a resposta "certa" está errada.
- Técnicas mais avançadas (o livro não detalha): identificar automaticamente capítulos, seções, número de página, títulos de cláusulas e estrutura lógica (perceber que "CLÁUSULA QUINTA DA RESCISÃO" é título, não parágrafo comum).
- Resultado: muito texto limpo, ainda não fatiado. Boa extração = texto limpo e fiel ao original. Se for mal feita, "nenhuma técnica avançada de busca salva o resultado".

### 2. Chunking, fatiar em pedaços úteis (cap. 3)
- Por que não entregar o contrato inteiro: a janela de contexto (quantidade de texto que a IA considera de uma vez) é limitada. Com contrato enorme + política + pareceres numa pergunta: (1) não cabe tudo; (2) mesmo cabendo, ela se perde: dá mais atenção ao começo e ao fim e trata o meio com menos cuidado. Em vez do processo inteiro, entregam-se os trechos que importam para aquela pergunta.
- Chunking (fragmentação) = dividir texto longo em pedaços menores e coerentes. Um pedaço pode ser: um bloco de tamanho controlado, uma frase, uma cláusula, um parágrafo ou conjunto sobre o mesmo assunto, uma seção. Objetivo: cada pedaço fazer sentido sozinho.
- Passo a passo: o sistema recebe o texto extraído e limpo; agrupa por um critério de corte (número de caracteres, quebra de parágrafo, título de cláusula, mudança de seção, numeração); ao chegar perto do limite, corta e abre novo pedaço; opcionalmente repete um pedacinho do fim do anterior no começo do próximo (sobreposição); guarda cada pedaço separado, geralmente com informação extra (documento de origem, página, nome da cláusula).
- Parâmetros (decisões que alguém precisa tomar; "não existe número mágico", depende do tipo de documento e do uso):
  - Tamanho do chunk: muito pequeno perde contexto ("a multa será de 10%": 10% de quê?); muito grande volta ao problema original.
  - Sobreposição: repetir um pouco de texto entre pedaços para não cortar uma ideia no meio.
  - Respeito à estrutura: preferir cortar no fim da cláusula ou do parágrafo, não no meio da frase.
  - O que guardar junto: às vezes vale manter o título da seção colado em todos os pedaços dela.
- Em contratos: respeite a numeração. Cláusulas 4.1 e 4.2 podem ficar juntas se curtas e do mesmo tema; não misture "Objeto" com "Foro" no mesmo pedaço. Documentos muito padronizados são mais fáceis de fatiar bem do que contratos caóticos cheios de aditivos colados.
- Saída: não um PDF bonito, e sim dados estruturados (geralmente JSON/arrays nos bastidores). Cada pedaço vira um "pacotinho": identificação (ex.: Contrato Fornecedor X, Cláusula 5.3), texto, metadados (página 14, seção "Da Responsabilidade", data do contrato). Analogia: ficha catalográfica com o texto na frente e a fonte no verso.
- Analogia dos cartões de índice: dividir um parecer em páginas de apresentação; cada página tem espaço máximo e pode ter uma frase/parágrafo, um título ou referência e texto suficiente para entender a ideia sem o contrato inteiro.
- "Fatiar bem é chato, mas é o que separa um RAG que devolve a cláusula certa de um RAG que devolve um trecho genérico e inútil."

## Parte B: transformar em significado e guardar

### 3. Embedding, texto com "endereço" (cap. 4)
- A máquina só vê caracteres e pedaços; o embedding é a transformação do texto em vetores "organizados" (dados numéricos). Não conta letras nem procura a palavra exata: tenta capturar "sobre o que esse texto fala" e passa a comparar pela proximidade do sentido. Feito por um modelo de IA de embedding treinado para isso. O livro admite que aqui "começa a aparecer um pouco de matemática".
- Matemática "sem sustos": álgebra linear; é otimização: a IA ajusta os números até textos de assuntos parecidos ficarem agrupados e muito diferentes ficarem afastados. Você não precisa calcular nada.
- Vetor: de forma simplificada, segmento de reta orientado (magnitude, direção e sentido). Analogia do **boletim de notas**: a máquina criou centenas de "matérias" invisíveis ("fala sobre dinheiro?", "fala sobre prazo?", "fala sobre briga na justiça?"); o vetor é a lista das notas (0 a 10) do trecho em cada uma. Cláusula de penalidade financeira: 9 em "multas", 8 em "dinheiro", 1 em "propriedade intelectual". Boletins parecidos = ideias próximas no mapa de significados. Na vida real são centenas ou milhares de características, que vêm de cálculo e nem sempre fazem sentido em linguagem humana.
- Analogia do **GPS**: sequência de números que indica posição (coordenadas, latitude/longitude, endereço); endereços parecidos = ideias próximas (apto 68 perto do 67).
- Lógica própria: exemplo famoso: a diferença entre os vetores de "rei" e "homem" é quase igual à de "rainha" e "mulher".
- Analogia da **gaveta de ferramentas**: organizar por utilidade e semelhança, não por ordem alfabética.
- Exemplo jurídico: Texto A "obrigação de indenizar sem limite" e Texto B "responsabilidade ilimitada por danos". Ctrl+F por "indenizar" não acha o B; com embedding os vetores são quase idênticos e o sistema entrega ambos. "O sistema não procura a palavra; ele procura o endereço da ideia."
- Como funciona (linha de montagem em 3 fases): 
  1. Chegada dos "ingredientes": os chunks passam por tokenização (não abordada no livro): viram tokens em formato numérico, em ordem específica.
  2. Leitura e **efeito vizinhança**: análise de contexto. "Ação" sozinha pode ser processo judicial ou ação societária. Perto de "trabalhista", "prazo", "reclamante" o sentido vai para o contencioso; perto de "bolsa", "dividendos", "S.A." vai para o societário. O modelo pesa a ordem das palavras e as relações entre elas até "compreender" a essência da cláusula.
  3. **Carimbo final**: gera o vetor, o "endereço" definitivo do texto no mapa de ideias (ex.: [0.88, 0.03, 0.67, ...], lista de até milhares de números; cada posição seria uma característica como risco financeiro, foro aplicável, direito penal).
- O que é armazenado: texto original, vetor e metadados (nome do contrato, página, data). **Atenção:** os metadados não entram na matemática do vetor; ficam "ao lado". Para o nome do documento influenciar o sentido da busca, essa informação precisa estar escrita dentro do próprio texto da cláusula. Formato típico: JSON ou direto num banco vetorial; estrutura sempre texto + vetor + informações extras.
- Por que é necessário: computador entende número, não palavra. Sem embedding só dá para buscar palavras iguais.
- Exemplo concreto: "A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses." vira um vetor ("responsabilidade limitada + valor pago + período de 12 meses"). As perguntas "tem teto de indenização?" ou "quanto a gente pode ser obrigado a pagar?" geram vetor parecido. Guardado junto: texto, vetor, metadados (Contrato Fornecedor X, Cláusula 7.2, página 14, versão vigente).
- Pontos de atenção: o embedding é tão bom quanto o modelo que o gerou ("modelos ruins geram mapas ruins"); não é perfeito (aproxima o que não é tão parecido, afasta o que é); pode se confundir com homônimos ("ação", "banco") e nem sempre separa o sentido só pelo contexto do pedaço; a lógica interna das "categorias" nem sempre é intuitiva; uma vez gerado o vetor fica **estático**: se o texto mudar, é preciso gerar o embedding de novo.

### 4. Banco de dados de vetores, vector database (cap. 5)
- Sistema feito para guardar, juntos e amarrados na mesma entrada: (1) o vetor do pedaço; (2) o texto original; (3) os metadados (nome do documento, página, número da cláusula, data, tipo de contrato, versão etc.).
- Por que não arquivo de texto/planilha: dá, mas fica ruim rápido (busca linha por linha, tudo na memória, arquivos gigantes e lentos). O vector database localiza rápido e escala com milhares ou dezenas de milhares de pedaços: "caixa de sapato" vs. "fichário profissional".
- Tabela do livro:

| Tipo de armazenamento | Para que serve bem | Limitação principal |
|---|---|---|
| Pasta comum (Drive, SharePoint) | Guardar e achar arquivos pelo nome | Não entende significado |
| Banco de dados tradicional | Dados estruturados e busca exata ("contrato nº 12345", "todos os contratos da Empresa X") | Não foi feito para comparar significado |
| Vector database | Guardar texto + vetor + metadados e buscar por proximidade de significado | Não substitui o banco tradicional para dados estruturados |

- Na prática os dois costumam conviver: o tradicional cuida de números de contrato, partes, datas, status; o vector database cuida dos textos e vetores.
- É necessário? Para volumes pequenos dá para improvisar (memória, arquivos simples). Com dezenas ou centenas de contratos, políticas e versões, passa a fazer muita diferença em organização, velocidade e confiabilidade.
- Resultado: o acervo deixa de ser "um monte de PDFs em pastas"; é o "fichário inteligente" com os mapas de significado prontos para consulta.

## Parte C: responder a cada pergunta

### 5. A pergunta também vira embedding (cap. 6)
- A pergunta passa pelo mesmo processo e vira vetor. **Os modelos de embedding da pergunta devem ser os mesmos usados nos documentos**, pois cada modelo organiza os significados de forma diferente e isso dificulta a comparação. Sem vetor da pergunta, a busca por significado não funciona.
- Pergunta longa ou confusa: algumas ferramentas usam a própria IA para extrair antes os principais temas (opcional). Exemplo: colar e-mail longo do cliente e perguntar "o que isso impacta nos nossos contratos?"; o sistema resume os pontos e só então gera o embedding.
- A busca deixa de ser por palavra idêntica e passa a ser por significado parecido: "tem teto de indenização?" encontra "a responsabilidade está limitada ao valor dos últimos doze meses".
- Analogia do endereço: o bibliotecário não corre atrás da palavra "limitam"; traduz o pedido para "livros de direito empresarial" e vai às prateleiras de códigos parecidos.
- Na prática: (1) você escreve; (2) gera o vetor da pergunta; (3) leva o vetor ao vector database; (4) compara com os vetores armazenados.

### 6. Verificação de similaridade (cap. 7)
- O vetor-pergunta é comparado com os vetores dos pedaços. A pergunta é "os significados estão próximos?", não "as palavras são iguais?".
- Método didático: **similaridade de cosseno** (ou distância cosseno), a mais usada no RAG por funcionar bem para significado e ser fácil de calcular. Outras (distância Euclidiana, produto escalar, Manhattan, Jaccard) não são abordadas.
- **Medidor de Alinhamento:** vetores como flechas. Mesmo assunto = flechas na mesma direção, ângulo pequeno, cosseno alto (próximo de 1). Assuntos diferentes (ex.: pergunta sobre "Foro de Eleição" vs. cláusula de "Rescisão sem Justa Causa", ou "multa contratual" vs. "foro de eleição") = direções diferentes, ângulo grande, cosseno perto de 0 ou negativo. Tamanho do texto é ignorado; importa a direção (o tema central).
- Analogia do mapa da biblioteca: 341.39 Direito Tributário, 341.3 Direito Administrativo (direção parecida), 516.24 Trigonometria (direção bem diferente).
- Resultado: lista dos vetores semanticamente mais próximos, ordenada do mais ao menos parecido, com os metadados de cada pedaço (para a resposta citar a fonte). Normalmente top 3, top 5 ou top 10, conforme a configuração.
- Exemplo jurídico: pergunta "Tem alguma limitação de quanto a gente pode ser obrigado a pagar?" Cláusula 1: "A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses." (cosseno alto). Cláusula 2: "O foro competente para dirimir quaisquer controvérsias é o da Comarca de São Paulo." (baixo). Devolve a primeira e deixa a segunda de lado.
- Sem a similaridade o sistema teria vetores guardados e nenhuma forma inteligente de escolher; com ela, a busca vira "ache a ideia mais próxima".

### 7. Recuperação, trazendo os pedaços certos (cap. 8)
- Selecionar os pedaços mais similares e prepará-los (texto original + metadados) em um pacote. Ainda não é a resposta final: é "separar os documentos que vão para cima da mesa".
- Quantos: normalmente poucos. 50 pedaços não ajudam (a janela de contexto tem limite e o excesso de texto irrelevante aumenta a chance de a IA se perder). Em geral entre 3 e 10. **Regra de ouro: melhor poucos pedaços bons do que muitos medianos.**
- Critério de decisão: similaridade (geralmente cosseno), em ordem. Critério de corte: por quantidade (top 5), por nota mínima (ex.: acima de 0,75; se nenhum chegar, o sistema pode avisar que não encontrou nada relevante) ou combinação (no máximo 5, mas só acima de certa similaridade). Não são números mágicos: alguém ajusta conforme o tipo de documento e o rigor desejado.
- Fluxo: pergunta virou vetor → vector database devolve lista ordenada com nota → aplica critério de corte → recupera texto completo e metadados → monta o pacote para a montagem do contexto. Tudo em fração de segundo.
- Analogia do estagiário: o ruim traz o contrato de 40 páginas e diz "tá aí"; o bom volta com 3 ou 4 cláusulas impressas e marcadas: "A mais direta é a 7.2, na página 14."
- Exemplo de pacote: Texto: "A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses." Metadados: Contrato Fornecedor X, Cláusula 7.2, Página 14, Versão vigente (assinada em 15/03/2024). Similaridade: alta (próxima de 1).
- Cuidados: material fraco = resposta sofre; sistemas bem feitos podem mostrar fontes e notas de similaridade para você ver se o material presta antes de confiar. Similaridade baixa: a IA pode inventar ou generalizar; documentos desatualizados ou versão errada: base errada; corte frouxo: ruído; rígido: pode não vir nada. "Se entregar lixo, nenhuma engenharia de prompt salva o resultado."

### 8. Engenharia de contexto, montando a resposta (cap. 9)
- Juntar numa mensagem só: (1) a pergunta original; (2) os pedaços recuperados; (3) instruções claras de como a IA deve se comportar. Essa mensagem é o **contexto (prompt enriquecido)**. Muitas vezes acontece "por trás dos panos". Sem ela a IA voltaria a responder de memória.
- Diferença: engenharia de prompt = como você pede e pergunta; engenharia de contexto = o que o sistema entrega junto com o pedido para a IA ter base real. No RAG se complementam, mas a de contexto é o que amarra a resposta aos documentos da empresa.
- A estrutura típica e o exemplo completo estão em `instrucao-de-contexto.md`.
- Por que reduz invenção: a IA generativa sozinha gosta de completar texto de forma convincente e pode inventar cláusula que parece real (alucinações). Com trechos reais e ordem explícita de usar só aquele material, ganha base concreta. Não elimina 100% do risco, mas reduz drasticamente, sobretudo com "se não souber, diga que não encontrou".
- Resultado ideal: resposta com citações (Contrato X, Cláusula 7.2, página 14) para conferência rápida. Se a recuperação falhou ou a instrução é vaga, a qualidade cai.
- Analogia do estagiário com os autos na mão; "perguntar para uma IA de memória" vs. "uma IA que está com os autos abertos na mesa. No jurídico, a gente prefere a segunda opção."

## Fluxo completo (cap. 10)
Exemplo do livro: Código de Ética do escritório/empresa. **Documentos** (PDF entra) → **extração** (cabeçalhos repetidos, numeração de página e carimbos ficam de lado) → **chunking** (por artigo, inciso ou seção: "Dos Deveres", "Das Vedações", "Dos Conflitos de Interesse") → **embedding** de cada artigo → **armazenamento** no vector database (texto + vetor + metadados, ex.: "Código de Ética, Artigo 12, Seção Conflitos"). Consulta: **pergunta** ("Posso aceitar um presente de um cliente em um caso ativo?") → **embedding da pergunta** → **similaridade (cosseno)** → **recuperação** (artigos sobre presentes, vantagens, conflitos de interesse) → **montagem do contexto** (pergunta + artigos + instrução "responda apenas com base nos trechos abaixo e cite o artigo") → **resposta** fundamentada.
Segundo exemplo: Contrato de Fornecimento: Contrato Fornecedor X entra; cláusula 7.2 vira um pedaço só; pergunta "Tem teto de indenização no contrato com a Empresa X?"; similaridade acha a 7.2; resposta com citação da cláusula.
Os modos de falha por etapa estão em `diagnostico-de-falhas.md`.
