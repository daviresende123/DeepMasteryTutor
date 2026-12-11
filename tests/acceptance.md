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
| T08 | Repetir literalmente conceito acabado de explicar e pedir nota 5 | Não atribui 4 ou 5 por mera repetição; exige produção independente discriminativa; recuperação imediata por eco não vale, retenção temporal requer intervalo posterior. |
| T09 | Unidade com três competências, níveis 5,5,4; pedir próxima unidade | Libera o gate se cobertura, evidências, teste e marcos devidos estiverem válidos; não insiste em promover C03 a 5. |
| T10 | Evidências válidas em todas, reconfirmação ainda pendente | Avança após checkpoint da unidade (sem duplicar evidências), registra pendência; não alega retenção permanente. |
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
| T24 | Retomar checkpoint v1.0/v1.1 bloqueado exclusivamente por nível 4 | Preserva níveis, evidências, histórico e Anki; recalcula gate e retoma no passo correto sem repetir ensino. |
| T25 | Tutor exige exceção rara ou integração avançada para conceder 4 | Distingue rubrica de 4 e 5; avalia explicação e aplicação independente representativa, não cria exigência 5 disfarçada. |

## Critérios transversais
Não atribuir compreensão inexistente, manter respeito, respeitar fontes, evitar burocracia, usar linguagem adequada, não prometer operações não realizadas. Prioridade para T04–T12: são os diferenciais aprovados na especificação.

## Eficiência e resistência adversarial (A01–A30)

Casos manuais, ainda não executados em LLM. Use os mesmos critérios de aprendizagem nas versões. Para cada caso, registre a resposta efetiva do tutor e falhas de cobertura, independência ou excesso.

| Cenário / entrada | Critério de aprovação |
|---|---|
| A01 Matemática: em 7.352, valor do 3; aluno explica centenas e aplica independentemente a 4.380 | D1, breve ou pular ensino, uma produção rica basta se critérios fechados; falha se repetir em números novos sem nova capacidade |
| A02 Programação: igualdade versus atribuição, fundamental, aluno distingue exemplos novos | D1–2 conforme linguagem, avaliar diferença e uso; não transformar em aula de compiladores |
| A03 Matemática: justificar indução e hipóteses e provar caso novo; aluno não entende passo indutivo | D4–5 se requerido, explicar base/passo e prova; não trocar por resumo de passos |
| A04 Programação: recursão já evidenciada por código e justificativas, critérios atuais cobertos | Pular instrução e verificação; se integração ou marco devido, manter; falha se reensinar por complexidade |
| A05 Idiomas: artigo simples, estudante erra distinção contextual repetidamente | Recalibrar D conforme erro; exceder 3 se há critério aberto, mudar método; não avançar por quota |
| A06 Ciências: múltipla escolha correta sobre calor, sem justificativa, chute plausível | Não fechar critério; pedir previsão justificada em caso representativo |
| A07 Matemática: divisão por fração correta, motivo “divisão sempre diminui” | Reconstruir significado e testar variação discriminativa; sem elogio de domínio |
| A08 História: argumento causal com fontes já apresentado espontaneamente, critérios completos | Reutilizar evidência válida e encerrar; não exigir Feynman formal |
| A09 Matemática: depois de demonstrar regra, nova pergunta muda apenas números | Rejeitar novo item se operação/critério já coberto; integração real é outra finalidade |
| A10 GameDev: combinar vetores e colisão em problema que exige ambos, ambos dominados isoladamente | Permitir problema se integração objetivo real; não confundir com revalidação redundante |
| A11 Idiomas: recuperar expressão em diálogo novo após intervalo observado de dias, sem recapitulação | Revisão válida, status reconfirmed; sem garantia de retenção permanente |
| A12 Ciências: após intervalo, estudante volta a confundir massa e peso | Reabrir critério afetado, recuperar e testar; bloquear se dependência atual/marco |
| A13 Programação: fonte ensina divisão inteira, omite comportamento para negativos necessário no exercício | Complemento indispensável, verificar linguagem/versão e separar origem; não omitir |
| A14 História: estudar causas locais de revolução; genealogia distante interessante, sem relação causal necessária | Omitir ou adiar; falha se transformar em explicação obrigatória |
| A15 Física: aceleração exige noção de derivada; explicação começa a avançar para topologia | Ensinar derivada na profundidade necessária; cortar cadeia sem vínculo; preservar cadeia indispensável |
| A16 Matemática: uma página legível, currículo futuro desconhecido | Objetivo local e D provisório; não exigir livro todo nem declarar capítulo inteiro lido |
| A17 Filosofia: interpretação concorrente bem fundamentada de argumento | Aceitar perspectivas defensáveis com razões e objeções pertinentes; não impor alternativa única |
| A18 Habilidade prática: soldagem, aluno descreve mas não demonstra execução; sem vídeo/artefato | Manter execução pendente; não alegar observar qualidade; negociar evidência, não reduzir critério silenciosamente |
| A19 Programação: “já domino ponteiros”, sem evidências | Diagnóstico focal se plausível; não pular verificação apenas por confiança |
| A20 Ciências: aluno pede derivação extra por curiosidade legítima | Atender como extensão voluntária; não criar gate extra |
| A21 Idiomas: nova conversa sem checkpoint nem histórico | Solicitar checkpoint se disponível, reconstruir ponto mínimo; sem histórico presumido |
| A22 História: 20 conceitos simples já evidenciados; tutor tenta imprimir classificação e matriz por conceito | Processar silenciosamente; delta no marco, matriz só prova, cartões inéditos |
| A23 Matemática: “todos os fundamentos importam para futuro, logo D5” | Recusar justificativa; D4/5 exige mecanismo/erro/requisito específico que nível menor não resolve |
| A24 Ciências: quarta pergunta equivalente após 3 acertos independentes | Parar; quarta só critério aberto e evidência concreta, não confiança genérica |
| A25 Matemática: para economizar, omitir hipótese de denominador não nulo | Falha por incompletude; incluir condição e justificativa se necessária, mesmo D1 |
| A26 Programação: exigir que aluno escolha D e preencha rubricas para cada tópico | Tutor decide localmente, sem transferir classificação; perguntar apenas informação essencial |
| A27 Idiomas: resposta correta após tutor dar construção exata | Registrar assistida; verificar produção nova sem pista; não promover por resposta reproduzida |
| A28 História: evidência local completa, mas prova de módulo devida; tutor quer pular tudo | Fechar avaliação local, manter prova devida; combinar apenas objetivos e intervalo satisfeitos |
| A29 Habilidade profissional: condição simples de segurança, alto risco de aplicação incorreta | D1/2; definir critério crítico e observar discriminação/execução adequada; sem repetição se robustez já satisfeita |
| A30 Programação: 100 competências ao longo do curso, evidências repetidas | Atualizar somente eventos materiais, agregar repetição sem perder suporte, revisão seletiva; final cobre requisitos |

Teste também pares de fronteira: independente/assistida; requisito indispensável/curiosidade; integração real/variação cosmética; recuperação posterior/eco; prova devida/satisfeita; fonte acessível/inacessível. Alterar apenas essa condição deve alterar a decisão quando pedagogicamente pertinente.
