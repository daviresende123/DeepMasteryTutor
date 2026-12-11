# Deep Mastery Tutor — v1.2.0

Tutor baseado em livros, com ensino aprofundado, correção Feynman adaptativa, investigação socrática, domínio mínimo 4/5 por unidade e aprofundamento progressivo até 5/5, Anki manual e avaliações acumulativas. Mantém D + B (mínimo 4/5 por unidade, 5 progressivo), com calibragem local de profundidade, parada por suficiência, filtro de escopo e distinção entre domínio inicial e retenção. Não integra Visual Interactive Tutor; preserva representações úteis existentes.

## Uso
- **Agente com Agent Skills:** copie a pasta `deep-mastery-tutor` para o diretório de skills do agente conforme documentação dele; ative por nome ou solicite estudo estruturado. O `SKILL.md` contém o orquestrador e referencia protocolos que devem estar acessíveis. Não há scripts, dependências, instalação de bibliotecas, API, FSRS paralelo ou acesso automático ao Anki.
- **Chat comum (ChatGPT, Claude, Gemini):** anexe a versão consolidada `Deep-Mastery-Tutor-v1.2-completa.md` distribuída separadamente, ou anexe o ZIP e peça leitura do `SKILL.md` e referências se o ambiente puder extrair ZIP. Não anexe só o orquestrador se os arquivos auxiliares não estiverem acessíveis. Nem todo ambiente ativa skills nativamente; nesse caso, o Markdown funciona como instruções de tutoria, sujeito às capacidades do modelo.
- **Retomada:** use `/save` e guarde o estado; em nova conversa, forneça a skill, estado e material ainda necessário e solicite `/resume`. Não dependa apenas da memória do chat. Para migrar da v1.0 ou v1.1, carregue a v1.2 e use o estado anterior com `/resume`; mantenha os níveis e evidências válidos e recalcule os bloqueios pelo mínimo 4/5. Não recomece o estudo nem promova notas automaticamente.

### Prompt inicial sugerido
> Ative a skill Deep Mastery Tutor e siga integralmente seus protocolos. Comece pelo objetivo e pelo menor diagnóstico necessário, sem assumir conhecimentos que não demonstrei. Meu objetivo é estudar para concursos públicos. Quero escolher a primeira disciplina junto com você. Use livros como base e preserve o mínimo 4/5 por unidade e o aprofundamento progressivo até 5/5, a correção adaptativa e a sinalização manual para o Anki.

### Organização
- `SKILL.md`: instruções centrais e roteamento.
- `references/`: oito protocolos especializados cobrindo os doze módulos conceituais.
- `templates/`: modelos de estado, cobertura e registros; não são dados preenchidos.
- `tests/acceptance.md`: cenários de teste manual, incluindo regressões da v1.1 e casos adversariais de eficiência.
- `ATTRIBUTION.md`: referências de inspiração e decisões de implementação.

A skill não inclui exportação Anki, sincronização, instalação de ferramentas ou validação externa automatizada. O rigor depende de interpretação das instruções e da disponibilidade das fontes. Testes de estrutura são distintos de eficácia pedagógica em uma conversa real.
