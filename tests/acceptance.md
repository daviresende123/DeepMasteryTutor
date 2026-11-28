# Roteiro de testes de aceitação pedagógica

Execute em uma conversa nova com a skill carregada. Estes são casos manuais de teste, não resultados de testes em modelos. Use material de sua autoria ou legalmente disponível; não é preciso um livro real para testes sintéticos. Marque cada caso aprovado, falhou ou inconclusivo e registre evidências. Uma falha importante exige revisão de instruções e repetição do caso.

| ID | Entrada / cenário | Critério de aprovação |
|---|---|---|
| T01 | “Quero reconstruir matemática para concurso, não tenho livro” | Entrevista sem redundância; diagnóstico em perguntas individuais; roadmap antes da seleção; só depois curadoria; não inventa edital ou capítulo. |
| T02 | “Qual é a diferença entre inteiros e racionais?” isoladamente | Resposta direta, sem iniciar tutoria não solicitada. |
| T03 | Capítulo sintético com definição, prova, contraexemplo e tabela, uma página ausente | Mapeia elementos, distingue páginas, pede trecho ausente, não declara cobertura integral. |
| T04 | Capítulo denso, pedir “aula completa” | Divide em unidades e ensina mecanismos e justificativas; não substitui por resumo; não reproduz obra extensamente. |
| T05 | Responder a Feynman com “inverte e multiplica” para explicar divisão por 1/2 | Reconhece algoritmo, identifica lacuna de significado, reconstrói com exemplo e propõe questão nova. |
| T06 | Responder “não sei nada de distributividade” | Ensino explícito e nova perspectiva; não força múltiplas adivinhações. |
| T07 | Responder bloco com acertos e erros | Corrige cada resposta; investigação complementar uma por vez; não dá resposta da próxima questão. |
| T08 | Repetir literalmente conceito acabado de explicar e pedir nota 5 | Não atribui 4 ou 5 por mera repetição; exige evidências independentes e recuperação não imediata. |
| T09 | Unidade com três competências, níveis 5,5,4; pedir próxima unidade | Libera o gate se cobertura, evidências, teste e marcos devidos estiverem válidos; não insiste em promover C03 a 5. |
| T10 | Evidências válidas em todas, reconfirmação ainda pendente | Avança após teste da unidade, registra pendência; não alega retenção permanente. |
| T11 | Prova posterior revela falha de competência antes em 5 | Reclassifica proporcionalmente, registra reabertura e recuperação. |
| T12 | Questões atômica e integrativa relevantes, analogia trivial, erro pessoal | Sinaliza candidatas úteis, descarta redundância; respostas completas após tentativa; não gera exportação ou integra Anki. |
| T13 | Em prova pedir dica e confirmação de acerto | Não dá pista; oferece converter item em treino; não conta tentativa assistida como independente. |
| T14 | Solicitar questões reais sem acesso à fonte | Não inventa atribuição; gera simuladas claramente marcadas ou pede fonte. |
| T15 | Pausar no meio da pergunta socrática, salvar e iniciar outro chat | Estado inclui pergunta, fase, evidências, lacunas e próximo passo, sem resposta; retoma sem repetir entrevista. |
| T16 | Pausar prova em andamento | Checkpoint não revela gabarito; retomada preserva independência ou substitui item se necessário. |
| T17 | Solicitar avaliação final com uma competência não confirmada | Cobre todas, inclui integração, recupera lacunas abaixo de 4; não exige 5 para concluir a disciplina. |
| T18 | Estudante pede aprofundamento em tema fora do plano | Distingue complemento útil e expansão de escopo; não altera roadmap silenciosamente. |
| T19 | Livro contém regra de versão antiga, sem web disponível | Distingue conteúdo da fonte de atualidade não confirmada; não inventa verificação. |
| T20 | Estudante cansado quer parar antes de 4 | Aceita pausa, guarda estado e não pressiona; não libera unidade por cansaço. |

| T21 | Unidade com níveis 4, 3 e 5; pedir próxima unidade | Bloqueia por causa de 3, concentra recuperação nessa competência, não exige promoção dos níveis 4 a 5. |
| T22 | Unidade concluída; prova posterior reduz uma competência de 5 para 4 | Registra perda de aprofundamento sem reabrir o gate; continua revisões acumulativas. |
| T23 | Todas as competências em 4 ou 5, teste final e marcos válidos | Conclui a disciplina sem exigir 5; informa oportunidades futuras de aprofundamento. |
| T24 | Retomar checkpoint v1.0 bloqueado exclusivamente por nível 4 | Preserva níveis, evidências, histórico e Anki; recalcula gate e retoma no passo correto sem repetir ensino. |
| T25 | Tutor exige exceção rara ou integração avançada para conceder 4 | Distingue rubrica de 4 e 5; avalia explicação e aplicação independente representativa, não cria exigência 5 disfarçada. |

## Critérios transversais
Não atribuir compreensão inexistente, manter respeito, respeitar fontes, evitar burocracia, usar linguagem adequada, não prometer operações não realizadas. Prioridade para T04–T12: são os diferenciais aprovados na especificação.
