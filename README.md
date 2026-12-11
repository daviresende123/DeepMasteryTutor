# Deep Mastery Tutor 2.0.1 — Unified Adaptive & Visual Learning System

Uma Agent Skill de instruções em português brasileiro; o mesmo núcleo escolhe profundidade, modalidade e avaliação. Visualizações proativas e seletivas, sem ativar outra skill. Não é um renderizador, aplicação ou motor de execução instalado.

## Instalação
Extraia o ZIP e copie a pasta `deep-mastery-tutor` inteira para o diretório de skills do host. No Antigravity, a documentação entregue nas versões anteriores indica `<workspace>/.agents/skills/deep-mastery-tutor/` ou `~/.gemini/config/skills/deep-mastery-tutor/` (global; no Windows, `~` corresponde ao perfil do usuário). Confirme o diretório com a documentação da versão instalada: https://antigravity.google/docs/skills/. Não mantenha duas pastas que declaram o mesmo nome. Faça backup dos arquivos antigos e do estado de estudo. Desative/remova Visual Interactive Tutor 1.0 da configuração de descoberta se estiver ativo; preserve backup. O `SKILL.md` deve ficar diretamente dentro da pasta de nome correspondente. Abra nova sessão, solicite explicitamente o uso da skill uma vez para verificar descoberta; depois teste ativação natural sem mencionar figuras. A instalação não exige Visualize ou Visual Explainer; só delega representação a esses recursos opcionais se instalados, disponíveis e autorizados.

No Gemini Web, se a interface permitir criar/importar instruções, use o arquivo consolidado opcional entregue separadamente (não carregue o ZIP e o consolidado simultaneamente). Se YAML não for aceito, retire o frontmatter. O consolidado consome mais contexto por necessidade do ambiente sem referências; prefira pacote modular quando o host o suporta. Não presuma acesso ao workspace, renderização nativa, execução, memória ou ferramentas do Antigravity.

## Comportamento e retomada
- Estudo estruturado: informe objetivo ou envie trecho. Não é necessário mapear todo currículo para começar.
- Personalização: objetivo atual e qualidade pedagógica orientam seleção; interesse é recurso opcional, não conhecimento presumido ou prioridade temática.
- Perguntas isoladas: resposta direta; representação automática apenas se útil; não inicia trilha ou prova.
- Uma representação pode substituir exposição ou uma avaliação redundante, não critérios de domínio. Interatividade não equivale a domínio. Use linguagem natural para ajustar mídia, nível ou ritmo.
- `/resume`: carregue seu checkpoint anterior. Schema 1.0.0 preservado, versão da skill 2.0.1; metadados multimodais opcionais. Não reiniciar curso nem exigir novos testes só por atualização. `/save`: arquivo real autorizado ou estado portátil. Anki permanece manual.
- A documentação de auditoria e testes é entregue fora do pacote de instalação.

## Validação
A atualização 2.0.1 possui verificações estruturais e uma suíte de validação comparativa entregue separadamente. Verificação estrutural não equivale a sessões independentes em LLM nem a validação de aprendizagem. Consulte os relatórios para o que foi e não foi executado. A disponibilidade de UI depende do host. A skill orienta fallback honesto; não garante widgets, imagens ou execução em todo ambiente.

Veja `ATTRIBUTION.md` e `LICENSE-JANE-STREET.md` para proveniência.
