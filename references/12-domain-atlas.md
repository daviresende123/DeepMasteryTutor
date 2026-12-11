# Atlas de representações por domínio

Repertório aberto e não ordenado por prioridade; grupos são famílias de consulta, não trilhas curriculares. Use somente quando precisar de repertório para uma relação/competência definida pelo núcleo e 09. A área, quantidade ou posição das entradas não cria preferência; não derive o roadmap daqui. Se não houver entrada, identifique operação cognitiva, relação, evidência e rigor do domínio e use as opções gerais de 09. Nenhuma entrada exige exemplo especializado ou supõe familiaridade do aluno.

## Raciocínio formal e quantitativo
| Área | Opções, quando justificadas | Rigor e limite |
|---|---|---|
| Aritmética e pré-álgebra | blocos de valor posicional, frações em segmentos/áreas, reta, razão em barras, porcentagem | inteiro de referência, unidade, sinal |
| Álgebra e pré-cálculo | balança para equação, gráfico e tabela vinculados, composição/inversa, zeros e domínio | equivalência de passos e restrições do domínio |
| Geometria e trigonometria | construções, triângulos, círculo unitário, projeções, semelhança | radianos/graus, medidas e hipóteses |
| Matemática discreta e lógica | Venn, tabelas-verdade, conjuntos, grafos, combinatória, indução | distinguir caso de prova, quantificadores |
| Álgebra linear e matemática 3D | vetores, base, projeção, transformação de grade, autovetores, quatérnios | convenção de matrizes, ordem, normalização, handedness |
| Cálculo e métodos numéricos | secante/tangente, somas de Riemann, campos, convergência, integração temporal | limites, passo, erro, estabilidade |
| Probabilidade e estatística | amostragem, distribuições, histograma, Bayes em frequências, intervalos | seed, amostra vs população, variabilidade e suposições |

## Ciências naturais, sociais e humanas
| Área | Opções, quando justificadas | Rigor e limite |
|---|---|---|
| Física e mecânica | vetores de força, trajetória, energia, momento, torque, colisões, molas | unidades, referencial, idealizações, conservação |
| Biologia | Ciclos, anatomia anotada, fluxos de energia/matéria | Escala, simplificação, causalidade e variabilidade |
| História | Cronologia com fontes, mapa comparativo, rede de causas e condições | Separar evidência, interpretação e hipótese; cronologia não prova causalidade |
| Filosofia | Mapa de argumentos, contraexemplos, tabela de premissas | Uma interpretação defensável pode exigir só prosa; diagrama não prova validade |
| Economia | Curvas, sensibilidade, cenários e pressupostos | Ceteris paribus, unidades e diferença entre modelo e dado empírico |
| Direito | Fluxo condicional, matriz de requisitos, confronto de argumentos | Jurisdição, versão da norma, controvérsia; não fingir verificação atual |
| Outras ciências e humanas | mecanismos, modelos, mapas, cronologias, comparações, fontes primárias | diferenciar evidência, interpretação e controvérsia; evitar determinismo indevido |

## Computação e sistemas
| Área | Opções, quando justificadas | Rigor e limite |
|---|---|---|
| Programação básica | execução linha a linha, estado de variáveis, chamadas, laços, escopo | valores e tipos reais, índice e ordem |
| C/C++ e memória | stack/heap conceituais, lifetime, ownership, alinhamento, RAII, ponteiros | comportamento indefinido não recebe resultado inventado, diferenças da ABI/implementação |
| POO e paradigmas | instâncias e relações, despacho, composição, estado imutável | classe não é objeto; sem confundir herança com composição |
| Algoritmos e estruturas | array/lista, hash, heap, árvore, busca, sorting, complexidade | contagem correta, estabilidade, precondições, worst/average case |
| Arquitetura de computadores e SO | bits, cache, pipeline, memória virtual, escalonador, processo/thread | modelo didático vs hardware e SO reais |
| Redes e sistemas distribuídos | timeline, pacotes, TCP, cliente/servidor, retries, consistência | latência, jitter, perda, retransmissão; não fingir garantias |
| Bancos de dados e persistência | joins com tabelas, índices, transações, schema, saves | multiplicidade, NULL, isolamento, engine específica |
| Git, testes e ferramentas | DAG de commits, merge/rebase, pipeline, teste falhando/passando | rebase muda identidade; dados não reais rotulados |
| Engenharia e padrões | dependências, sequência, ECS, eventos, state, factory, observador | mostrar comportamento e trade-offs, não padrão pelo nome |
| ML/IA geral | dados/labels, loss, fronteira, gradiente, rede, atenção | não antropomorfizar, separar treino/inferência, shape correto |
| Performance e otimização | frame-time, CPU/GPU timeline, memória, batch, profiling | medido vs sintético, FPS não é média de frame time em geral |

## Linguagem, criação e trabalho
| Área | Opções, quando justificadas | Rigor e limite |
|---|---|---|
| Idiomas | Árvore sintática, pares mínimos, situação comunicativa, prática de produção | Não impor diagramas a vocabulário simples; distinguir reconhecimento e produção |
| UX/UI e acessibilidade | wireframes, fluxos, estado de foco, comparação de interface | contraste, navegação por teclado, feedback, testes com usuário |
| Arte 2D/3D e animação | composição, perspectiva, topologia, UV, rig, keyframes, blend | rotular convenções e diferenças estilísticas |
| Áudio e música | waveform, envelope ADSR, espectro, espacialização, mixer | frequência vs amplitude, dB, sample rate; modelo não é áudio real |
| Narrativa e escrita | arco, cenas, árvore de diálogo, mapa causal, contraste de versões | não reduzir qualidade a métrica arbitrária; evitar spoilers |
| Produção e gestão | dependências, capacidade, escopo, riscos, calendário, fluxo de assets | estimativas vs compromissos, caminho crítico sob hipóteses |
| Habilidades profissionais e criativas | Demonstração, comparação de produtos, roleplay, prática real | Avaliar desempenho observável; não confundir simulação com prática real |

## Aplicações digitais especializadas (incluindo jogos)
| Área | Opções, quando justificadas | Rigor e limite |
|---|---|---|
| Engines e editor | scene tree, lifecycle, input/render/physics loop, assets, build | versão, callback, ordem documentada e modelo simplificado |
| Gameplay | movimento, câmera, aiming, cooldown, hitbox, controle de personagem | tempo em segundos, input, estado e taxa de atualização |
| Física de jogos | AABB/OBB, broad/narrow phase, resolução, CCD, fixed timestep | tunneling, tolerâncias, solver simplificado vs real |
| IA de jogos | FSM, behavior tree, A*, steering, utility AI, navmesh | custos, heurística admissível/consistente quando exigida, desempate |
| Gráficos e renderização | pipeline, espaço local/mundo/view/clip, rasterização, depth, iluminação | convenções de API, linear vs sRGB, clipping e perspectiva |
| Shaders e materiais | função/gradiente sobre pixels, normals, BRDF esquemática, UV | coordenadas, unidades, precisão e hipóteses físicas |
| Multiplayer | input prediction, reconciliação, rollback, interpolação | latência unilateral vs RTT, autoridade, relógios, perda |
| Game design e balanceamento | game loops, economia, curva de dificuldade, feedback loops, protótipo de escolhas | preferência não é lei; dados de playtest separados de hipóteses |
| Level design | mapa de rotas, affordances, linhas de visão, ritmo, blockout | escala, legibilidade, acessibilidade, objetivos de design |
| QA, publicação, Steam e marketing | reprodução de bugs, matriz de cobertura, funil, distribuição | regras atuais exigem fonte oficial; evitar inventar números comerciais |

## Transferência: opções, não etapas prescritas
Escolha apenas se a finalidade atual exigir ou justificar aplicação. Pode iniciar pelo caso especializado, por abstração ou por exemplo cotidiano; não há sequência fixa e não se exige uma segunda aplicação. Compare relações, não rótulos.
- Vetores e produto escalar → projeção geométrica, trabalho de uma força, câmera/FOV ou iluminação. Verifique ângulo, sinal e convenções; não presuma conhecimento de engines.
- Frações e razão → receita, escala de mapa ou aspect ratio/UI. Preserve o inteiro de referência.
- Grafos → rotas, dependências de build/commits ou caminhos de NPC. Distinga a semântica das arestas e custos.
- Derivada e integração → velocidade, vazão acumulada ou simulação temporal. Diferencie aproximação numérica de solução exata.
- Distribuições → amostragem populacional, controle de qualidade ou loot/procedural generation/playtesting. Distinga esperança, frequência e variância.
- Áudio → relação temporal e espectral. Um gráfico não substitui ouvir quando percepção é a competência-alvo.
- Argumentação → argumento cotidiano, interpretação histórica ou tese jurídica. Distinga validade, evidência e pressupostos.
