# BUILDLOG

Diário de construção deste projeto. Uma seção por dia, mais recente no topo.
O BIP Reporter lê as seções pela data do cabeçalho — mantenha o formato `## AAAA-MM-DD`.

## 2026-12-22

**Feito:** O Maestro deixou de usar a nota RESULTS. O histórico fica no commit de cada tarefa, no BUILDLOG e no resumo final da sessão, que agora lista os commits, as sugestões dos Builders e as trocas de provedor por limite.
**Por quê:** A nota tinha virado um log sem fim, regravado a cada tarefa: no maior workspace passou de mil entradas e quase 2 MB. Ficou inutilizável e era uma das causas prováveis da lentidão do Maestri.
**Decisões:** Tarefa bloqueada segue marcada no TODO, com o motivo em poucas palavras na linha do ACTIONS. O rascunho do BUILDLOG sai das tarefas commitadas na sessão.
**Travou/aprendi:** Perde-se o registro detalhado de cada tarefa (verificação e docs das tarefas COMPLEX); o commit passa a ser a fonte.
**Próximo:** Cada Maestro apaga a sua nota RESULTS; a partitura Orchestrator Default ainda precisa ser salva sem ela.

## 2026-12-21

**Feito:** O Maestro passa a seguir o roteamento da nota AI-TIERS: cada tipo de trabalho vai para o provedor definido ali (Claude, Codex ou Antigravity), a revisão é sempre feita por um provedor diferente de quem construiu, e o failover por limite de uso passa a ter 3 vias.
**Por quê:** O usuário tem planos nos três provedores e quer dividir o uso tirando o melhor de cada modelo; o Codex vinha carregando quase toda a construção e o Gemini ficava parado.
**Decisões:** A nota decide os provedores e a role guarda só os padrões; a revisão cruzada vale também sem nota; o provedor do próprio Maestro ganhou teto de recrutas com transbordo, para a orquestração não ficar sem cota.
**Travou/aprendi:** O plano original usava um modelo do Codex que o próprio catálogo marca como legado, e a nota de tiers antiga apontava modelos do Gemini que já não existem.
**Próximo:** Atualizar o Maestro e a nota do juntin e observar os primeiros lotes distribuídos entre os três provedores.

## 2026-12-10

**Feito:** Maestro passa a manter toda a equipe numa única banda do Maestri: recruta já entra nela e só sai ao ser dispensado. A seção de Build Log do Maestro foi reescrita — no fim da sessão, o Maestro redige a entrada e um Git Manager grava, commita e dá push. Este repo passa a registrar cada sync no BUILDLOG, e 5 roles que ainda não estavam versionadas entraram nele.
**Por quê:** Pedido do usuário para acompanhar todos os agentes numa janela só, como um chat; e a seção de Build Log do Maestro estava quebrada desde a primeira versão, sem nenhum agente capaz de cumpri-la.
**Decisões:** A banda virou pedido permanente na role, para vencer o padrão do Maestri de deixar recrutas soltos; o push de fim de sessão fica com o Git Manager, sem abrir exceção para o Committer.
**Travou/aprendi:** Textos entre crases gravados pela linha de comando sumiram sem aviso, e a seção nunca funcionou; regras de "só mexa nestes arquivos" deixaram o BUILDLOG deste repo sem dono por 7 syncs.
**Próximo:** Levar a banda aos workspaces ativos com o prompt geral e observar o primeiro fechamento de sessão com o novo Build Log.

## 2026-09-23

**Feito:** Transição do ecossistema de agentes para papéis especializados (Backend Builder, Frontend Builder, Infra Engineer, UI/UX Designer e Investigator), com remoção do Builder genérico e do Maestro Design; Maestro atualizado com execução paralela por padrão e fluxo formal de diagnóstico de bugs; partitura Orchestrator Default atualizada para a nova estrutura.
**Por quê:** O Builder genérico causava sobreposição de escopo e gargalos de contexto; a especialização divide o trabalho com clareza entre arquitetura, implementação e investigação.
**Decisões:** Priorizar execução concorrente de tarefas independentes na orquestração e criar o papel de Investigator dedicado a diagnóstico antes de qualquer correção.
**Travou/aprendi:** Papéis generalistas tendem a acumular responsabilidades concorrentes; manter tarefas atômicas e atribuídas por domínio acelera a orquestração autônoma.
**Próximo:** Consolidar os fluxos de trabalho nos projetos ativos usando os novos papéis especializados.
