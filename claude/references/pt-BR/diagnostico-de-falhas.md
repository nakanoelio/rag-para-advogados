# Diagnóstico: onde o RAG pode falhar e como notar (edição pt-BR)

Fonte: *RAG para Advogados*, Elio Nakano, cap. 10 ("O que pode dar errado em cada etapa e como notar") e cap. 11 ("Limitações do RAG básico e cuidados no jurídico corporativo").

Princípio do livro: "quando algo não funciona, quase sempre dá para identificar em qual etapa o problema ocorreu." Entender o fluxo completo transforma o RAG de caixa-preta em um processo que você consegue acompanhar e questionar. E: quando a resposta parecer estranha, **olhe os pedaços que foram recuperados antes de "culpar a IA"**.

## Falhas por etapa e como notar

| Etapa | O que dá errado | Como notar (livro) |
|---|---|---|
| Extração | Artigo sai cortado ou ilegível; OCR torto, tabela destruída, texto cortado | A resposta omite uma regra que você sabe que existe |
| Chunking | Corta um artigo/cláusula no meio ou junta regras de temas diferentes | A resposta mistura assuntos ou traz trechos incompletos |
| Embedding | Modelo fraco: não aproxima bem perguntas e artigos relacionados; não captura todas as nuances; homônimos ("ação", "banco") | A dúvida sobre presente não recupera o artigo que fala exatamente disso |
| Base de conhecimento | Código/contrato revisado e versão nova não entrou; aditivo não incluído; três versões sem marcar a vigente; base cheia de rascunhos, minutas descartadas e e-mails antigos | A resposta cita regra antiga já alterada; responde com base no contrato antigo; mais ruído |
| Similaridade / recuperação | Traz cláusula muito parecida de outro contrato; trecho do mesmo tema com regra oposta; material próximo semanticamente mas juridicamente irrelevante; perde a exceção do parágrafo seguinte; corte frouxo (ruído) ou rígido (pode não vir nada) | Resposta genérica ou diz que não encontrou quando a regra existe; citação do contrato errado |
| Contexto mal montado | Não pede para citar o artigo ou não restringe a resposta ao material fornecido | A resposta inventa uma regra ou não indica de onde tirou |
| Controle de acesso | Sem controle de acesso bem feito, recupera e mostra documento que o usuário não deveria ver ("tão grave quanto deixar a pasta aberta no corredor") | Usuário vê conteúdo restrito (M&A, litígios estratégicos, dados pessoais) |

## O que o livro diz para fazer (por problema)
- **Extração ruim**: muita gente faz limpeza manual nos documentos mais importantes e revisa o texto extraído em contratos importantes. Se as respostas estão estranhas ou incompletas, "o primeiro lugar para olhar é a qualidade do texto que entrou e como ele foi fatiado."
- **Chunking**: preferir cortar no fim da cláusula ou do parágrafo; sobreposição moderada; respeitar a numeração; manter o título da seção junto.
- **Acervo desatualizado ou bagunçado gera busca ruim**: "o vector database só é tão bom quanto o que foi colocado nele" (analogia do fichário desatualizado: o índice funciona, mas aponta para o documento errado). Manter a base limpa e atualizada, só a versão vigente; preferir qualidade a quantidade ao incluir documentos.
- **Citação da fonte é indispensável**: sem ela você não percebe rápido que o sistema puxou a cláusula do contrato errado. Sempre peça (e confira) a citação.
- **Sistemas bem feitos** podem mostrar as fontes e as notas de similaridade, para você ver se o material recuperado presta antes de confiar.
- **Acesso**: o vector database precisa respeitar as mesmas regras de permissão do acervo original; garanta que as permissões sejam respeitadas.

## Procedimento de diagnóstico (a partir do livro)
1. Veja a pergunta feita e a resposta recebida.
2. Olhe os pedaços que foram recuperados (e as fontes/notas, se a ferramenta mostrar).
3. O pedaço certo foi recuperado? Se não, o problema quase sempre está na extração, no chunking ou na qualidade da base, "não na IA em si". Use a tabela acima para identificar a etapa.
4. O pedaço certo veio, mas a resposta saiu errada ou sem fonte? Veja se a instrução de contexto pede citação e restringe ao material fornecido (`instrucao-de-contexto.md`).
5. Os pedaços são do contrato/versão corretos? Se não, o problema é de curadoria da base.

## Teste rápido do livro
Ver `parametros-e-teste-rapido.md`.

## Validação humana (cap. 11)
O RAG reduz invenção e acelera a busca, mas **não transfere a responsabilidade**. A resposta final ainda precisa ser conferida por um humano, especialmente quando: a decisão tem impacto financeiro ou de risco; a citação parece boa demais; o tema é sensível (responsabilidade, rescisão, confidencialidade, dados pessoais etc.). Trate a resposta como rascunho, não como versão final. Analogia: um estagiário muito rápido e organizado, que traz o material e até redige um primeiro rascunho, mas "quem assina o parecer continua sendo você".
