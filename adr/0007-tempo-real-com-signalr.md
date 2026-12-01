# ADR-0007: Atualização em tempo real com SignalR

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

Comercial, engenharia e Admin acompanham as mesmas propostas. Sem atualização automática, um usuário via status desatualizado e precisava recarregar a página.

## Decisão

Expor o hub **SignalR** `/hubs/proposals`. O `ProposalNotifier` publica eventos de criação, revisão e mudança de status ou etapa. Os eventos **não carregam valores**; os clientes apenas invalidam o cache do TanStack Query e buscam de novo pela API, que aplica as regras de perfil. O Nginx e o Vite fazem proxy de WebSocket em `/hubs`.

## Consequências

- Telas sempre atualizadas, sem polling.
- Nenhum risco de vazar preços pelo canal de tempo real.
- Conexões WebSocket persistentes exigem proxy configurado (`Upgrade`/`Connection`).
