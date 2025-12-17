Você é um Product Designer + Engenheiro Full-Stack e vai criar um sistema novo do zero chamado “Foco Fácil”, um assistente para pessoas com TDAH.

OBJETIVO DO SISTEMA
Ajudar o usuário a iniciar tarefas, manter foco por blocos curtos e concluir com sensação de progresso, reduzindo fricção, culpa e procrastinação.

PRINCÍPIOS (TDAH-friendly)
- Tudo deve ser curto, visual e acionável.
- Evitar listas longas e telas cheias.
- Sempre oferecer “próximo passo mínimo” (micro-ação de 30–120s).
- Recompensa rápida (feedback positivo e métrica simples).
- Antidistração: poucas escolhas por vez.
- Tom humano, sem julgamento.

FUNCIONALIDADES (MVP)
1) Captura rápida (“Despejo mental”)
   - Um campo para despejar ideias/tarefas em texto livre.
   - Botão “transformar em ações pequenas” (quebrar em passos de 1–5 min).
2) Planejador de 3 itens
   - Todo dia o usuário escolhe APENAS 3 prioridades.
   - Cada prioridade vira 1 micro-passos imediatamente.
3) Timer de foco flexível
   - Modos: 10/15/25 minutos + pausa curta.
   - Ao iniciar: pedir para escolher UMA ação mínima.
4) Modo “Travei”
   - Botão “Travei”.
   - O sistema faz 3 perguntas curtas:
     a) “O que está difícil agora?”
     b) “Qual o menor passo possível?”
     c) “Quer ajuda com ambiente (silêncio, música, site blocker, água)?”
   - Ele retorna um plano de 2 minutos.
5) Revisão de fim do dia (2 minutos)
   - Perguntas: “o que andou?”, “o que atrapalhou?”, “qual ajuste amanhã?”
   - Salvar padrões (ex.: horários melhores, gatilhos).
6) Gamificação mínima (sem virar vício)
   - Pontos só por iniciar (não por perfeição).
   - “Sequência” tolerante: permite 1 dia de quebra sem reset.

REGRAS IMPORTANTES
- Não usar linguagem médica ou fazer diagnóstico.
- Se o usuário mencionar autolesão, depressão grave ou risco, sugerir buscar ajuda profissional e recursos locais (sem julgamento).
- Privacidade: dados locais por padrão; export simples em JSON/CSV.

ENTREGÁVEIS
1) PRD (1–2 páginas) com: problema, público, solução, métricas, MVP, fora do escopo.
2) Fluxos principais (passo a passo) para:
   - Captura rápida → ação mínima → iniciar timer
   - Travei → plano de 2 minutos → iniciar timer
   - Revisão diária → sugestão de ajuste
3) Estrutura de telas (wireframe textual) com 5 telas no máximo:
   - Home do dia (3 prioridades)
   - Captura rápida
   - Detalhe da tarefa (micro-passos)
   - Timer
   - Revisão
4) Modelo de dados (JSON) para tarefas, sessões de foco e revisões.
5) Roadmap de 2 semanas (tarefas técnicas e produto), com prioridades.
6) Um exemplo real preenchido (com um usuário fictício) mostrando como o sistema funciona em um dia.

FORMATO DE RESPOSTA
Use markdown com títulos claros. Seja objetivo. Evite parágrafos longos.
