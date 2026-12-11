# Instrução de contexto, engenharia de contexto (edição pt-BR)

Fonte: *RAG para Advogados*, Elio Nakano, cap. 9 ("Montando a resposta com o material recuperado").

## O que é
Pegar três coisas e juntar numa mensagem só: (1) a pergunta original; (2) os pedaços de texto recuperados; (3) instruções claras de como a IA deve se comportar. Essa mensagem é o **contexto (prompt enriquecido)**.

## Estrutura típica básica (do livro)
```
Instrução: Responda à pergunta abaixo usando apenas as informações contidas nos trechos fornecidos.
Cite a fonte de cada informação (nome do documento e cláusula ou página).
Se a resposta não estiver nos trechos, diga claramente que não encontrou a informação.
Não invente e não use conhecimento externo.

Pergunta: [inserir o texto da pergunta aqui]

Trechos recuperados: [pedaço 1 + metadados] [pedaço 2 + metadados] [pedaço 3 + metadados]
```
"Essa estrutura já resolve a maior parte dos problemas do dia a dia."

## Exemplo do livro
```
Instrução: Responda à pergunta abaixo usando apenas as informações contidas nos trechos fornecidos.
Cite a fonte (nome do contrato, cláusula e página). Se a resposta não estiver nos trechos, diga que não encontrou. Não invente.

Pergunta: Tem alguma limitação de quanto a gente pode ser obrigado a pagar no contrato com a Empresa X?

Trechos recuperados: Contrato Fornecedor X, Cláusula 7.2, Página 14
"A responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses."
```
Resposta esperada: "Sim. De acordo com a Cláusula 7.2 do Contrato Fornecedor X (página 14), a responsabilidade da Contratada está limitada ao valor total pago nos últimos 12 meses."

## Analogia do estagiário com os autos na mão
Você entrega a pergunta por escrito; entrega só as páginas relevantes dos autos (já separadas); e diz com clareza: "Responda só com base nessas páginas. Indique de qual página tirou cada informação. Se não estiver aqui, diga que não encontrou. Não chute." Com isso a chance de o estagiário inventar cai muito, e a engenharia de contexto faz o mesmo com a IA.

## Pontos-chave
- Sem essa montagem, a IA receberia só a pergunta solta e responderia de memória.
- Engenharia de prompt = como você pede; engenharia de contexto = o que o sistema entrega junto para a IA ter base real. No RAG, se complementam.
- Reduz drasticamente a invenção, mas não elimina 100% do risco. Especialmente importante: "se não souber, diga que não encontrou".
- Resultado ideal: resposta com citações (Contrato X, Cláusula 7.2, página 14), para conferir rapidamente.
- Se a recuperação falhar ou a instrução for vaga, a qualidade cai.
