# ADR-0008: Trava de edição de proposta com expiração

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

Duas pessoas editando a mesma proposta geravam revisões conflitantes. Uma trava simples sem expiração ficaria órfã se o navegador fosse fechado.

## Decisão

Quem abre a edição recebe uma **trava com expiração (lease)** em `ProposalEditLocks`, renovada automaticamente pelo cliente (`POST /api/proposals/{id}/lock`) e liberada ao sair (`DELETE`). Sem renovação, vence em 2 minutos (`ProposalLocks:LeaseSeconds`). Com trava ativa, os demais veem quem está editando e não conseguem revisar, aprovar, reprovar, mudar etapa, excluir ou aceitar pelo link (HTTP 409). Só um Admin pode assumir a edição de outra pessoa.

## Consequências

- Elimina revisões conflitantes.
- Travas órfãs se resolvem sozinhas.
- O cliente precisa renovar periodicamente (`use-proposal-edit-lock`).
- Coberto pela bateria e2e `trava`.
