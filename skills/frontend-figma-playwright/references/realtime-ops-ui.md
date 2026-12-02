# Painéis de Observabilidade, Tempo Real e Operações (`realtime-ops-ui.md`)

Referência para centrais de comando, telemetria de infraestrutura, visualizadores de logs ao vivo, status pages e painéis com ações operacionais. Combine com [product-ui-system.md](product-ui-system.md).

---

## 1. Hierarquia Tática ("Desvio e Ação Antes da Série")

- **Topo de decisão em 3 segundos:** exiba primeiro anomalias ativas (`OOMKilled`, serviço fora, disco em *spindown*/degradado, certificado < 15 dias, cota próxima do teto) com o botão ou atalho de diagnóstico ao lado. Quando tudo estiver saudável, reduza o topo a uma faixa compacta de confirmação (`CircleCheck` + frescor da coleta) sem ocupar metade da tela.
- **Frescor explícito (Zero Dado Fantasma):** toda tela em tempo real exibe a idade real da última amostra (`Ao vivo · há 3s`, `Atrasado · há 2m` em âmbar, `Desconectado` em erro). Nunca mantenha números congelados com aparência de "ao vivo" quando o stream ou coletor cair.

---

## 2. Séries Temporais, Cotas e Gráficos de Alta Frequência

- **Leitura inequívoca:** números sempre em `font-data` (`tabular-nums`) com **unidade + janela temporal** (`412 MiB / 1 GiB · agora`, `p95 18 ms · 1h`, `Down 84,2 Mbps · Vivo`).
- **Realizado vs. Teto/Reserva:** consumido atual usa traço/preenchimento **sólido**; `requests`, `limits` e limiares de alerta usam linha de referência **pontilhada/tracejada** rotulada.
- **Performance de renderização:** atualize pontos novos sem desmontar o gráfico inteiro nem disparar transição CSS em cada tick de 1–5s; respeite `prefers-reduced-motion`.
- **Acessibilidade:** contraste da série `≥ 3:1` contra `surface`; leitura no hover/toque **e** por teclado (`Tab` no gráfico + `ArrowLeft`/`ArrowRight` anunciando timestamp e valor em região `aria-live="polite"`).

---

## 3. Streams Ao Vivo (`SSE` / `WebSocket`) e Console de Logs

- **Ciclo de vida limpo:** cancele conexões (`EventSource.close()` / `AbortController`) ao desmontar a rota/gaveta ou ocultar aba quando apropriado; reconecte com *exponential backoff + jitter* (`1s → 2s → 4s → máx. 30s`).
- **Buffer circular limitado:** mantenha teto em memória no cliente (ex.: últimas `2.000` linhas) para não degradar a aba em sessões longas.
- **Auto-scroll inteligente:** siga o final automaticamente apenas enquanto o usuário estiver no rodapé; ao rolar para cima para ler um erro, **pause o auto-scroll** na hora e mostre pílula fixa `"Retomar ao vivo (N novas linhas)"`.

---

## 4. Ações Operacionais Seguras (Blast Radius, Idempotência e Auditoria)

- **Allowlist fechada no servidor:** ações remotas (`rollout restart`, bloquear conta SFTP, disparar backup, reiniciar container) mapeiam para identificadores tipados no backend — **proibido** receber comandos shell livres da UI.
- **Confirmação com raio de impacto:** antes de executar ação mutável, exiba o alvo exato (`namespace/deployment` ou host) e o efeito esperado (ex.: *"Reinicia os pods gradualmente; conexões ativas podem reconectar"*).
- **Idempotência e trilha:** envie `Idempotency-Key` para impedir duplo clique acidental, aplique timeout explícito no executor e grave em tabela de auditoria (`timestamp`, `ator`, `acao`, `alvo`, `status`, `duracaoMs`, `resumo`).

---

## 5. Dupla Superfície: Status Público vs. Console Privado

- **Separação estrita de payload no backend:** endpoints públicos (`/api/public/status`) **nunca** retornam IPs internos (`192.168.x`, `10.x`, `100.x`), nomes internos de nós/pods, caminhos de disco, versões exatas de pacotes ou mensagens brutas de exceção. Retorne apenas nome público, grupo, estado semântico (`up`, `degraded`, `down`, `maintenance`), histórico diário de disponibilidade e incidentes públicos publicados.
