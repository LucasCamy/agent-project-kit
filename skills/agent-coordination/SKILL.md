---
name: agent-coordination
description: Coordenar tarefas amplas com responsabilidades separáveis, roteamento por risco, revisão e handoff entre agentes quando delegação estiver disponível e autorizada.
---

# Coordenação entre agentes

Leia [as regras comuns](../project-workflow/references/common.md). Delegue somente quando responsabilidades separáveis trouxerem benefício e as instruções ativas permitirem. Tarefas pequenas podem ficar em um agente.

| Papel | Entrega |
|---|---|
| Orquestrador | Escopo, dependências, critérios e integração final |
| Implementador | Mudança delimitada, arquivos e decisões |
| Verificador | Evidências e conferência dos critérios |
| Revisor | Impacto arquitetural, contratos, segurança e dados |
| Executor | Pesquisa ou trabalho mecânico delimitado |

Papéis não exigem agentes distintos. Evite escritores simultâneos nos mesmos arquivos; declare escopo e dono. Use branches/worktrees quando apropriado e defina quem integra. Revisão adicional tem mais valor em contratos públicos, autorização, migrations, concorrência e produção.

## Capacidade e escalada

Escolha capacidade/esforço conforme natureza, ambiguidade e risco, entre opções disponíveis. Rotinas e pesquisa costumam precisar menos esforço; arquitetura, segurança e mudanças em dados precisam mais análise. Ajuste raciocínio antes de trocar modelo quando fizer sentido e houver suporte.

Não fixe nomes/preços/rankings voláteis nem instale roteador automático para tarefas comuns. Roteamento de APIs em produção é outro projeto. Se uma verificação falhar, investigue e faça uma correção focada; escale esforço/revisão quando a causa continuar incerta ou a tentativa falhar. Não repita tentativas sem hipótese nova. Verificações verdes não provam cobertura do comportamento.

Observe qualidade, retrabalho, tempo e custo por tarefa concluída quando disponíveis. Registre lições recorrentes úteis nas instruções do projeto; não transforme toda falha isolada em regra. Não invente custo nem adicione telemetria sem autorização.

## Handoff

Inclua objetivo; escopo de arquivos e operações; contexto e instruções locais; decisões tomadas; critérios de aceitação; comandos/resultados reais; riscos e pendências; branch/worktree e responsável pela integração se existirem. Preserve o contexto já descoberto em vez de repassar somente o pedido inicial.

O orquestrador confere o resultado integrado pela [matriz](../project-workflow/references/validation.md) e critérios da tarefa. Resolva conflitos materiais com evidência e instruções aplicáveis; relate decisões e limites que restarem.

## Execução sequencial por ondas (`WAVE_PLAN.md`)

Em projetos novos ou grandes conduzidos por agentes autônomos (como Codex ou Claude Code), divida a entrega em **ondas numeradas** registradas em `WAVE_PLAN.md`, onde cada onda:

1. **Fecha um corte vertical verificável:** compila, passa em `typecheck`/`lint`/`test` e entrega comportamento real testável (com adaptadores ou fixtures determinísticas quando integrações externas entrarem na onda seguinte).
2. **Congela contratos compartilhados cedo:** tipos de domínio, schemas de API e tokens visuais (`tokens.css`) nascem na primeira onda para evitar retrabalho estrutural nas seguintes.
3. **Atualiza o estado ao concluir:** ao terminar uma onda, o agente marca os itens entregues em `WAVE_PLAN.md`, registra decisões relevantes e deixa o repositório limpo para a próxima onda.
