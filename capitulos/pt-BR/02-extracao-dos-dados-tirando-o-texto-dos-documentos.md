> Fonte: Elio Nakano, *RAG para Advogados*, v.1 pt-BR — CC BY-NC-SA 4.0

# Capítulo 2 — Extração dos dados – tirando o texto dos documentos

*(Extraction)*

Antes de qualquer mágica acontecer, a IA precisa conseguir ler o que está nos seus arquivos. E “ler” aqui não significa abrir o PDF e admirar a formatação bonita. Significa pegar o texto útil que está lá dentro e transformar em algo limpo, sem firula.

É a etapa mais chata e, ao mesmo tempo, uma das mais importantes. Se essa parte for mal feita, todo o resto do RAG sofre.

## O que é extração na prática

Extração é simplesmente pegar o conteúdo que interessa de um documento e jogar fora (ou ignorar) o que não ajuda.

Pode ser um PDF de contrato, um Word com minuta, um e-mail com anexo, uma planilha com tabela de preços ou um parecer salvo em PDF (ou algum outro formato). O sistema abre o arquivo, puxa o texto e tenta deixar só o que é relevante: cláusulas, parágrafos, tabelas importantes, nomes das partes etc.

Na prática é como se alguém abrisse o documento e copiasse o miolo, deixando de lado o que é só enfeite.

## Como a extração é feita na prática (o passo a passo operacional)

Na teoria parece simples: “pega o texto do documento”. Na prática, o sistema ou programa segue uma sequência mais ou menos assim (utilizando um arquivo pdf como exemplo):

1. O arquivo chega: um PDF que alguém subiu na ferramenta, ou que está numa pasta compartilhada, num anexo de e-mail, etc. O sistema recebe o arquivo bruto.
2. Ele tenta abrir e identificar o tipo: primeiro o programa abre o arquivo e verifica se é um PDF “de verdade” (com texto selecionável) ou se é só uma imagem escaneada.
3. Extração do texto bruto
  - se o PDF já tem texto, ele copia o conteúdo quase como se você fizesse Ctrl+A e Ctrl+C.
  - se for imagem ou escaneado, aciona o OCR (optical character recognition): o sistema “olha” para a página e tenta reconhecer as letras, como se estivesse digitando o que vê.
4. Tentativa de preservar o que importa. Bons sistemas tentam manter a ordem dos parágrafos e, quando possível, identificar que uma tabela é uma tabela (em vez de misturar tudo) e até mesmo extrair texto e informações de figuras. Nem sempre conseguem. Por isso, em contratos importantes, muita gente ainda revisa o texto extraído.
5. O texto limpo é entregue para a próxima etapa. No final você tem um bloco de texto corrido (ou vários blocos) pronto para ser fatiado. Ainda não está inteligente. Só está legível.

> **Analogia — Analogia rápida de escritório:**
>
> É como pedir para o estagiário:“Abre esse PDF, copia só o texto do contrato, cola num documento limpo e me entrega.”
>
> Se o PDF for escaneado torto, o estagiário vai errar algumas palavras. Se tiver tabela complicada, ele pode bagunçar as colunas. Por isso a revisão humana ainda faz diferença nos documentos críticos.

Essa é a parte operacional da extração. Não é glamourosa, mas se ela falhar, todo o resto do RAG trabalha com informação ruim.

## Cuidados comuns (onde costuma dar problema)

Nem todo documento colabora. Alguns são verdadeiros vilões:

- PDF escaneado ou foto de documento: o texto não existe de verdade, é só uma imagem. Aí entra o OCR (reconhecimento óptico de caracteres), que tenta “ler” a imagem e transformar em texto. Funciona bem quando o escaneamento é bom. Quando está torto, borrado ou com letra de médico, vira um festival de erros.
- Tabelas de cláusulas ou de valores: muitas ferramentas destroem a tabela na hora de extrair. O que era uma coluna organizada vira um texto corrido confuso (“valor 100.000 prazo 30 dias multa 10%” tudo misturado).
- Formatação que desaparece: negrito, sublinhado, numeração de cláusulas e marcadores às vezes somem. A cláusula 5.2 vira só um parágrafo perdido no meio do texto.
- Documentos muito ruins: PDF protegido, arquivo corrompido, Word cheio de caixa de texto flutuante ou contrato salvo como imagem dentro do PDF. Nesses casos a extração pode sair pela culatra.

Por isso, no mundo real, muita gente faz uma limpeza manual nos documentos mais importantes antes de jogar tudo no sistema.

> **Caso real — O "Inferno" da Extração: A Realidade Jurídica Brasileira**
>
> Diferente dos PDFs perfeitos idealizados, a realidade jurídica brasileira é tomada por um "lixo digital" composto por marcas d'água de tribunais, carimbos de juntada sobrepostos ao texto, matrículas tortas e rodapés de assinatura digital que se repetem a cada página. Para a IA, esses elementos visuais não são transparentes; eles são lidos e podem se embaralhar junto ao conteúdo das cláusulas. Se o documento for entregue bruto ao sistema, a máquina tentará interpretar carimbos e certificações como se fizessem parte da argumentação, resultando em respostas confusas, incompletas ou alucinadas. Por isso, a extração não é o simples ato mecânico de abrir um arquivo, mas um trabalho rigoroso de higienização prévia para evitar que esses ruídos contaminem toda a sua base de conhecimento.

## O resultado dessa etapa

No final da extração você fica com um monte de texto limpo (ou o mais limpo possível). Ainda não está fatiado nem organizado de forma inteligente. É só o conteúdo bruto, pronto para a próxima etapa: ser cortado em pedaços menores.

Pense nisso como a pilha de folhas que você separou dos autos e colocou em cima da mesa, já sem os grampos e sem as capas inúteis. Agora dá para trabalhar.

## Fazendo a curadoria e a atualização dos documentos base

Não adianta extrair tudo de qualquer jeito. Alguém precisa decidir o que entra na base.

Isso inclui:

- Escolher quais contratos, políticas e pareceres realmente importam.
- Tirar versões antigas e desatualizadas (ou marcar claramente qual é a vigente).
- Separar o que é confidencial do que pode ser consultado por todo o time.
- Atualizar a base quando sai um aditivo, uma nova política ou um parecer importante.

Sem essa curadoria, o sistema pode acabar recuperando a minuta de 2021 em vez do contrato assinado em 2024. E aí a resposta “certa” na verdade está errada.

## Técnicas mais avançadas (que não vamos detalhar aqui)

Existem formas mais sofisticadas de extração que identificam automaticamente capítulos, seções, número de página, títulos de cláusulas e até a estrutura lógica do documento. Algumas ferramentas conseguem perceber que “CLÁUSULA QUINTA – DA RESCISÃO” é um título e não um parágrafo comum.

Essas técnicas melhoram bastante a qualidade, mas fogem do básico que estamos vendo. Por enquanto, o importante é entender que a extração boa é aquela que entrega texto limpo e fiel ao original. Se essa etapa for bem feita, as próximas ficam muito mais fáceis. Se for mal feita, nenhuma técnica avançada de busca salva o resultado.
