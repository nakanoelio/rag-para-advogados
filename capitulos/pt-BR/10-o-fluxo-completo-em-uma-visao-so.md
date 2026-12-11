> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 10 — O fluxo completo em uma visão só

*(o RAG básico do começo ao fim)*

Chegou a hora de juntar tudo. Até aqui a gente viu cada peça separada. Agora vamos ver o caminho inteiro, do documento bruto até a resposta final, usando como exemplo um Código de Ética do escritório ou da empresa — o tipo de documento que o advogado consulta o tempo todo para saber o que pode ou não pode fazer.

## O caminho dos documentos (preparação)

1. Documentos: O pdf do Código de Ética entra no sistema.
2. Extração: O texto útil é tirado do arquivo. Cabeçalhos repetidos, numeração de página e eventuais carimbos são deixados de lado. Fica o conteúdo das regras.
3. Chunking: O código é fatiado em pedaços coerentes — de preferência por artigo, inciso ou seção (“Dos Deveres”, “Das Vedações”, “Dos Conflitos de Interesse”).
4. Embedding: Cada artigo ou trecho é transformado em um vetor — que representa o “endereço de significado” daquela regra.
5. Armazenamento no vector database: O texto do artigo + o vetor + os metadados (ex.: “Código de Ética, Artigo 12, Seção Conflitos”) são guardados no índice inteligente.

> **Analogia**
>
> Analogia de escritório: é como receber o Código de Ética, separar os artigos úteis, transformar cada um em um cartão de índice com um código que indica o tema da regra e guardar tudo num fichário organizado por assunto.

## O caminho da pergunta (consulta)

1. Pergunta: O advogado pergunta, por exemplo: “Posso aceitar um presente de um cliente em um caso ativo?”
2. Embedding da pergunta: A pergunta passa pelo mesmo processo de tokenização e embedding e vira um vetor (com carga semântica).
3. Comparação de similaridade (cosseno): O sistema verifica quais artigos do código apontam na direção mais parecida com a pergunta, por meio da similaridade cosseno (quanto maior a similaridade cosseno, maior a semelhança semântica)
4. Recuperação dos pedaços: São trazidos os artigos mais próximos (por exemplo, os que tratam de presentes, vantagens e conflitos de interesse).
5. Montagem do contexto: A pergunta + os artigos recuperados + a instrução (“responda apenas com base nos trechos abaixo e cite o artigo”) são juntados.
6. Geração da resposta: A IA escreve a resposta fundamentada nos artigos do Código de Ética que foram recuperados.

> **Analogia**
>
> Analogia de escritório: o advogado descreve a dúvida, o sistema localiza os artigos do código que tratam daquele tema, entrega esses artigos junto com a pergunta e pede: “responda só com base nisso e indique o artigo”.

> **Exemplo — Exemplo Prático – Contrato de Fornecimento**
>
> 1. Documento: PDF do Contrato Fornecedor X entra no sistema.
> 2. Extração: O texto da cláusula é copiado limpo (sem cabeçalho nem carimbo).
> 3. Chunking: A cláusula 7.2 inteira vira um pedaço só.
> 4. Embedding: O pedaço vira um vetor (“endereço de significado”).
> 5. Armazenamento: Texto + vetor + metadados (Contrato Fornecedor X, Cláusula 7.2, página 14, versão vigente) vão para o vector database.
> 6. Pergunta: Você pergunta: “Tem teto de indenização no contrato com a Empresa X?”
> 7. Embedding da pergunta: A pergunta também vira vetor.
> 8. Similaridade: O sistema compara e encontra a cláusula 7.2 como a mais próxima.
> 9. Recuperação: Recupera o texto do vetor similar + metadados.
> 10. Contexto: Monta o contexto com a instrução “responda só com base nos trechos e cite a fonte”.
> 11. Resposta: A IA gera a resposta já fundamentada e com a citação da cláusula.

## O que pode dar errado em cada etapa (e como notar)

- Extração ruim: algum artigo sai cortado ou ilegível.  
  Como notar: a resposta omite uma regra que você sabe que existe no código.
- Chunking ruim: corta um artigo no meio ou junta regras de temas diferentes.  
  Como notar: a resposta mistura assuntos ou traz trechos incompletos.
- Embedding fraco: não aproxima bem perguntas e artigos relacionados.  
  Como notar: a dúvida sobre presente não recupera o artigo que fala exatamente disso.
- Base desatualizada: o código foi revisado e a versão nova não entrou.  
  Como notar: a resposta cita regra antiga já alterada.
- Recuperação fraca: traz artigos pouco relevantes ou deixa de fora o principal.  
  Como notar: a resposta fica genérica ou diz que não encontrou quando a regra existe.
- Contexto mal montado: não pede para citar o artigo ou não restringe ao material fornecido.  
  Como notar: a resposta inventa uma regra ou não indica de onde tirou.

Quando algo não funciona, quase sempre dá para identificar em qual etapa o problema ocorreu. Entender o fluxo completo transforma o RAG de caixa-preta em um processo que você consegue acompanhar e questionar — especialmente importante quando a base é um Código de Ética que orienta a conduta profissional.
