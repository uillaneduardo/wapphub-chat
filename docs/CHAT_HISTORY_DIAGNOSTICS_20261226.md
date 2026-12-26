# Histórico e diagnóstico

A abertura da conversa inicia a consulta da primeira página em paralelo com a conversa e libera a interface sem aguardar contato, notas e tags. A página só é aplicada após autorização da conversa. Eventos de importação são agrupados em janelas de 500 ms para reduzir consultas repetidas e liberar a fila realtime.

O diagnóstico agrupa conexão, fila/falhas e atividade. Durante atualizações, os dados anteriores permanecem visíveis. A atualização automática por revisão é limitada a uma vez por segundo.

A auditoria, o plano e o acompanhamento canônico estão no [WappHub Core](https://github.com/uillaneduardo/wapphub-core/blob/docs/chat-baileys-audit-plan-20261226/docs/CHAT_HISTORY_DIAGNOSTICS_PLAN_20261226.md). A latência do ambiente real ainda precisa ser medida. Homologação visual pendente.
