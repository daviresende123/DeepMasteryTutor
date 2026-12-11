# Protocolo de qualidade e testes

Leia antes de entregar simulação ou laboratório selecionado por 09. Não é gate de domínio do estudante; é controle de qualidade do recurso. Use verificação proporcional à complexidade; nenhum requisito de QA justifica inventar uma execução ou atrasar uma resposta textual simples.

## Gate conceitual
- Escreva a afirmação central e 2–5 invariantes/fatos indispensáveis. Compare a definição da fonte com o modelo. Identifique hipóteses, unidades, limites, convenções e simplificações. Verifique se narrativa e desenho usam a mesma representação.
- Teste caso conhecido, valores mínimos/máximos válidos, zero/singularidade, inversão/direção quando aplicável, mudanças de preset e caso adverso. Evite divisão por zero, NaN, overflow e extrapolação silenciosa. Teste conservação ou propriedades pertinentes. Não invente uma interpretação para entrada inválida: rejeite, limite explicitamente ou explique.
- Algoritmos: use trace manual pequeno e compare com execução se houver runtime. Teste casos vazios/duplicados quando relevantes. Para C/C++ não simule resultado garantido de UB. Para benchmarks, não confunda contagens teóricas com medições.
- Gráficos: confira dados, domínio, eixos, escala (barras começam em zero salvo exceção explicada), unidades, legendas, proporções e conclusões. Para fontes reais, rastreie a origem. Casos ilustrativos devem ser explicitamente assim rotulados.

## Gate visual e de interação
- Renderize quando houver navegador. Inspecione estado inicial, estado intermediário, extremos válidos, reset e layout estreito; se houver temas, ambos. Sem sobreposição, corte ou texto minúsculo; contraste e significado não dependem só de cor.
- Exercite todos os controles: sliders alteram efetivamente o estado, números e desenho; voltar e avançar são consistentes; reset limpa estados; pause não avança; teclado e foco funcionam. Verifique ausência de erros de console quando acessível. Em 3D, câmera e zoom não ocultam o mecanismo fundamental.
- Se houver script de teste, execute e guarde resultados reais. Em arquivo autocontido, teste carregamento offline quando possível; não alegue suporte offline se não verificado. Não confunda validação sintática com teste de execução ou renderização.
- Se subagentes autorizados estiverem disponíveis para LAB complexo, solicite dois olhares separados: auditor conceitual (modelo, hipóteses, fontes, narrativa) e auditor visual (render, legibilidade, interação). Não entregue como revisão independente se ambos forem a mesma sessão sem isolamento. Corrija blockers; se não puder, simplifique ou entregue texto correto, não um lab quebrado.

## Estado de entrega
Use estado conciso quando relevante: `modelo verificado manualmente`, `testes executados: ...`, `render inspecionado: ...`, `não testado no host: ...`. Não imprima esta checklist toda na aula. Um bloqueio matemático ou factual exige correção/substituição. Limitações do runtime devem ser explicitadas sem exagerar. O exercício deve medir raciocínio, não navegação no artefato.

## Verificação de não contaminação e custo
Antes de disponibilizar uma avaliação, procure respostas inferíveis sem a habilidade-alvo em legenda, cor, DOM, código, resultado inicial, feedback automático e controles. Teste a representação sem resposta; se o recurso inevitavelmente revela o alvo, não use para evidência independente desse critério. Em ensino, compare com alternativa menor: se recurso exige uma segunda aula para interpretar e não traz benefício específico, simplifique. Um resultado aprovado em teste de código não prova que o estudante aprendeu. Quando falha visual não puder ser corrigida, preserve o componente cognitivo por 09; não promova automaticamente a evidência.
