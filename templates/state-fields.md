# Convenção dos registros do estado

O JSON vazio é um modelo, não um estado avaliado. Campos abaixo são o contrato lógico (não um schema JSON formal). Acrescente campos quando úteis, sem alterar o significado dos existentes. IDs únicos por plano e estáveis. Campos desconhecidos ficam null. Listas vazias significam sem registro, não ausência de conhecimento. Use datas ISO quando conhecidas.

| Coleção | Campos mínimos por registro |
|---|---|
| roadmap.modules | id, title, goal, prerequisite_ids, unit_ids, status |
| sources | id, title, author, edition, year, locator, verification_status, accessed_ranges, notes |
| bibliographic_plan | order, source_id, chapter_or_section, pages_printed, pages_file, competency_ids, purpose, verification_status |
| chapters | id, source_id, title, unit_ids, coverage_map (seção, localização, competências, status, justificativa), status |
| units | id, module_id, chapter_id, title, competency_ids, prerequisite_ids, teaching_parts, status, gate_reason |
| competencies | id, unit_id, title, outcome, prerequisite_ids, scope_reason, source_refs, rubric, level (null ou inteiro 0–5), mastery_status (not_applicable/demonstrated/reconfirmed), retention_status (unverified/reconfirmed/reopened, opcional), retention_evidence_ids (opcional), evidence_ids, next_check, status |
| evidence | id, competency_ids, question_id, session_id, date, student_response_summary, check_type, assistance (none/hint/explanation/consulted/unknown), delayed_recall (true/false/null), conditions (opcional: recursos permitidos, variação, intervalo observado), criteria_met, criteria_missing, conclusion |
| misconceptions | id, competency_ids, question_id, observed_response, diagnosis, type, intervention, status, recheck_ids, anki_ids |
| anki_candidates | id, competency_ids, origin_question_id, type (atomic/integrative), front, back (null se ainda aguardando avaliação), essential_points, reason, source_refs, status (suggested/ready/discarded/manually_added), confirmation |
| assessments | id, type, scope_ids, coverage, item_ids, status, rules, result, evidence_ids, recovery_pending |
| review_pending | competency_id, reason, target_milestone, status |
| history | date, action, affected_ids, reason |

Os registros de avaliação em andamento destinados ao aluno não devem conter respostas ou critérios que revelem soluções. Campos de perguntas pendentes: id, prompt, competency_ids (omita da visão do aluno se der pista), mode, status. Nunca registre como independente uma tentativa que recebeu ajuda. Para competência 5, mastery_status é demonstrated ou reconfirmed; para demais, not_applicable. Use evidence_ids verificáveis; não basta escrever “dominou”. Um gate aberto exige todas as competências obrigatórias daquela unidade em ≥4 com evidências válidas, cobertura e checkpoint de unidade concluídos (evidências existentes podem satisfazê-lo), além dos marcos de transição aplicáveis. Registre reconfirmação por evidência, histórico e retention_status; não infira retenção por nível; oportunidades de elevar 4 a 5 não são bloqueantes. Na migração v1.0/v1.1, recalcule gate pelo 05/07 sem mudar níveis automaticamente ou apagar evidências. Se unidade for reaberta, preserve histórico e status. Use os protocolos para resolver transições, não apenas os campos.

## Campos opcionais da versão 2.0 (compatíveis com 1.2)
- Raiz `skill_version`: versão da skill, não do schema. `profile.goal` é objetivo do plano; `profile.preferences` pode guardar preferências/restrições explicitamente informadas e sua vigência quando material. `profile.prior_knowledge` pode guardar declaração provisória, não substitui evidências. Não derive domínio de interesses nem persista uma escolha de exemplo como preferência obrigatória; sem necessidade de novos campos.
- `competencies[].rubric_version`: identificador local da rubrica; critérios com IDs estáveis dentro da competência, sem exigir refatoração de notas antigas.
- `evidence[].criteria_refs`: lista de objetos `{competency_id, criterion_id, rubric_version, conclusion, conditions}`; permite avaliação independente por critério, inclusive quando um artefato mistura assistência e autonomia. `modality`: text/diagram/code/artifact/interactive/oral/other/unknown; `observation`: student_report/observed_response/inspected_artifact/executed_output/unknown. Ausência de modalidade não invalida evidência antiga. Não use `executed_output` sem execução efetiva; execução do tutor não é evidência de execução pelo aluno. `production_ref`: referência real, se disponível, nunca dados presumidos.
- `session.representation_context`: null ou objeto pequeno com `competency_ids, purpose, modality, information, residual_obstacle, resource_ref` quando material à continuidade. Não persistir capacidades de host como fato permanente.
- `assistance` continua preservado; em produções com apoio misto, explicite condição por critério e use resumo conservador. Ausência/ambiguidade de informação não autoriza promoção. Não exporte gabaritos, rubricas reveladoras ou artefato contaminante em prova pendente.
