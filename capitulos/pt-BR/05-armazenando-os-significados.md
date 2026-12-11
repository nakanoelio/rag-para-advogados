> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 5 — Armazenando os significados

*(Vector Database)*

Até agora a gente transformou os pedaços de texto em vetores — aqueles “endereços” que representam o significado. Mas onde a gente guarda tudo isso?

Podemos gravar num arquivo qualquer, numa pasta comum do Drive ou até num bloco de notas. Mas existe uma ferramenta especial para armazenar essa informação, chamada vector database (banco de dados de vetores).

## O que é um banco de dados de vetores

É um sistema feito especialmente para guardar, de forma organizada e eficiente, três coisas juntas:

1. O vetor daquele pedaço (a lista de números que representa o significado).
2. O pedaço de texto original (a cláusula, o parágrafo, o trecho da política). a que se refere o vetor
3. Os metadados do pedaço de texto original (informações extras como nome do documento, página, número da cláusula, data, tipo de contrato etc.).

Esses três elementos ficam amarrados numa mesma entrada. Assim, quando o sistema precisar daquele pedaço, ele já tem o vetor, o texto a que ele se refere, e a referência de onde veio e outras informações, tudo no mesmo lugar.

## Por que não guardar isso num arquivo de texto comum?

Dá para gravar tudo num arquivo de texto ou numa planilha? Tecnicamente sim. Mas fica ruim rápido.

Num arquivo de texto comum você teria que:

- Procurar linha por linha.
- Carregar tudo na memória para comparar.
- Lidar com arquivos gigantes e lentos conforme o acervo cresce.

O vector database foi feito exatamente para essa tarefa. Ele guarda essas informações de forma otimizada, consegue localizar entradas rapidamente e escala bem quando você tem milhares (ou dezenas de milhares) de pedaços. É a diferença entre guardar fichas de índice numa caixa de sapato e guardar num fichário profissional projetado para busca.

## A analogia do índice inteligente

Pense no acervo jurídico da empresa.

Na pasta comum você organiza por nome de arquivo ou por pastas (“Contratos 2024”, “Políticas”, “Pareceres”). Para achar algo, você precisa saber mais ou menos onde está ou buscar por palavra exata.

O vector database funciona como um índice inteligente do acervo. Cada pedaço de texto fica registrado junto com o seu vetor. Isso permite, mais tarde, localizar trechos não só pelo nome do arquivo, mas pela ideia que eles carregam (vetor).

É como ter um estagiário que organizou toda a documentação da operação classificando-a por área, assunto e tipo de documento e ainda fez o índice disso tudo!

## Diferença da pasta comum e de bancos de dados tradicionais

<!-- tabela reconstruída da extração do PDF -->
| Tipo de armazenamento | Para que serve bem | Limitação principal |
|---|---|---|
| Pasta comum (Drive, SharePoint) | Guardar e achar arquivos pelo nome | Não entende significado |
| Banco de dados tradicional | Dados estruturados e busca exata (“contrato nº 12345”, “todos os contratos da Empresa X”) | Não foi feito para comparar significado |
| Vector database | Guardar texto + vetor + metadados e permitir busca por proximidade de significado | Não substitui o banco tradicional para dados estruturados |

Os bancos de dados tradicionais são excelentes para perguntas do tipo “me dê o contrato número 4587” ou “liste todos os fornecedores ativos”. O vector database é ruim nesse tipo de consulta. Ele foi desenhado para outra coisa: guardar representações de significado e permitir encontrar o que está próximo.

Por isso, na prática, os dois costumam conviver. O banco tradicional cuida dos dados estruturados (números de contrato, partes, datas, status). O vector database cuida dos textos e dos seus vetores.

## O que é gravado em cada entrada

Cada registro no vector database normalmente contém:

- O texto do pedaço (exatamente como foi extraído e fatiado).
- O vetor correspondente (a lista de números gerada pelo modelo de embedding).
- Metadados: nome do arquivo original, número da página, título da seção ou cláusula, data do documento, tipo (contrato, política, parecer), versão etc.

O formato interno varia conforme a ferramenta (muitas usam estruturas semelhantes a JSON ou formatos otimizados próprios), mas a lógica é sempre a mesma: vetor, texto e informações de referência ficam juntos e vinculados.

## O vector database é necessário?

Para volumes pequenos, dá para improvisar (guardar em memória ou em arquivos simples). Assim que o acervo jurídico cresce — dezenas ou centenas de contratos, políticas e versões —, um vector database passa a fazer muita diferença em organização, velocidade e confiabilidade.

Ele não é o único jeito de armazenar vetores, mas é o jeito feito sob medida para isso.

## Resultado prático

No final dessa etapa, o acervo deixou de ser apenas “um monte de PDFs em pastas”. Cada pedaço relevante está registrado com o seu texto, o seu vetor e a referência de origem.

Isso cria a base organizada sobre a qual as próximas etapas vão trabalhar. O vector database é, essencialmente, o fichário inteligente que guarda os mapas de significado (vetores) prontos para serem consultados.
