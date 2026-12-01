# ADR-0006: Propostas congeladas (snapshot) e revisões

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

Preços, horas e descrições do catálogo mudam com o tempo. Uma proposta enviada ao cliente não pode mudar porque alguém editou um serviço depois. Também é preciso saber o que mudou entre versões enviadas.

## Decisão

Ao emitir, a proposta **copia** cliente, contato, equipamento, tecnologia, análise crítica, serviços, horas e preços para as próprias tabelas (`Proposals`, `ProposalItems`, `ProposalServices`), guardando também a versão de cada cadastro de origem. Editar uma proposta cria uma **nova revisão** (Rev.00, Rev.01...); a anterior permanece congelada e é marcada como substituída (`SupersededByProposalId`). Os cadastros são versionados em `EntityVersions`.

## Consequências

- Propostas são imutáveis e auditáveis.
- Dados duplicados no banco (aceitável pelo volume).
- Relatórios devem considerar apenas a revisão vigente.
