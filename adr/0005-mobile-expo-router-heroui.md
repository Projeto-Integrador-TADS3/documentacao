# ADR-0005: Mobile com Expo Router, HeroUI Native e camada de adapters

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O app é usado por engenheiros em campo: precisa de câmera, armazenamento seguro, build para Android e iOS e desenvolvimento rápido por um time que já usa React no web. A API evoluiu durante o projeto, e o app precisou avançar antes de alguns endpoints existirem.

## Decisão

Usar **Expo** (SDK 55) com **Expo Router** (rotas por arquivos, Drawer + Tabs), **HeroUI Native** com Tailwind v4 via **Uniwind**, **TanStack Query** para dados do servidor e **Zustand** para estado local. Cada domínio em `services/` tem `api.ts`, `mock.ts`, `adapter.ts` e `types.ts`: telas consomem o modelo do adapter, nunca o DTO bruto.

## Consequências

- Mesma linguagem e mesmos conceitos (TanStack Query, Tailwind) do web.
- Mudanças na API ficam isoladas no adapter.
- Mocks permitem desenvolver telas sem backend.
- HeroUI Native ainda é release candidate: atualizações podem trazer mudanças incompatíveis.
