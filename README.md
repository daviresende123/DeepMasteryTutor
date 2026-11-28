# Deep Mastery Tutor — v1.1.0

Tutor baseado em livros, com ensino aprofundado, correção Feynman adaptativa, investigação socrática, domínio mínimo 4/5 por unidade e aprofundamento progressivo até 5/5, Anki manual e avaliações acumulativas. Implementa a especificação pedagógica v0.3 com a revisão aprovada D + B: domínio profundo progressivo e bloqueio por unidade.

## Uso
- **Agente com Agent Skills:** copie a pasta `deep-mastery-tutor` para o diretório de skills do agente conforme documentação dele; ative por nome ou solicite estudo estruturado. O `SKILL.md` contém o orquestrador e referencia protocolos que devem estar acessíveis. Não há scripts, dependências, instalação de bibliotecas, API, FSRS paralelo ou acesso automático ao Anki.
- **Chat comum (ChatGPT, Claude, Gemini):** anexe a versão consolidada `Deep-Mastery-Tutor-v1.1-completa.md` distribuída separadamente, ou anexe o ZIP e peça leitura do `SKILL.md` e referências se o ambiente puder extrair ZIP. Não anexe só o orquestrador se os arquivos auxiliares não estiverem acessíveis. Nem todo ambiente ativa skills nativamente; nesse caso, o Markdown funciona como instruções de tutoria, sujeito às capacidades do modelo.
- **Retomada:** use `/save` e guarde o estado; em nova conversa, forneça a skill, estado e material ainda necessário e solicite `/resume`. Não dependa apenas da memória do chat. Para migrar da v1.0, carregue a v1.1 e use o estado anterior com `/resume`; mantenha os níveis e evidências válidos e recalcule os bloqueios pelo mínimo 4/5. Não recomece o estudo nem promova notas automaticamente.

### Prompt inicial sugerido
> Ative a skill Deep Mastery Tutor e siga integralmente seus protocolos. Comece pela entrevista inicial, sem assumir conhecimentos que não demonstrei. Meu objetivo é estudar para concursos públicos. Quero escolher a primeira disciplina junto com você. Use livros como base e preserve o mínimo 4/5 por unidade e o aprofundamento progressivo até 5/5, a correção adaptativa e a sinalização manual para o Anki.

### Organização
- `SKILL.md`: instruções centrais e roteamento.
- `references/`: oito protocolos especializados cobrindo os doze módulos conceituais.
- `templates/`: modelos de estado, cobertura e registros; não são dados preenchidos.
- `tests/acceptance.md`: vinte e cinco cenários de teste manual.
- `ATTRIBUTION.md`: referências de inspiração e decisões de implementação.

A skill não inclui exportação Anki, sincronização, instalação de ferramentas ou validação externa automatizada. O rigor depende de interpretação das instruções e da disponibilidade das fontes. Testes de estrutura são distintos de eficácia pedagógica em uma conversa real.
