# ADR-0002: Front-end web como SPA React + Vite (não Next.js)

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O planejamento inicial previa Next.js com *Server Side Rendering*. Na prática, o web é um painel autenticado (cadastros, propostas, painéis); só a página pública da proposta (`/p/:token`) é acessada sem login, e não há necessidade de SEO. O projeto foi iniciado a partir de um template React + Vite + shadcn/ui, e a API já é um serviço separado em .NET.

## Decisão

Manter o front-end web como **SPA em React 18 com Vite**, TypeScript, React Router, TanStack Query, Tailwind CSS e shadcn/ui. Em produção, o build estático é servido por **Nginx**, que também faz proxy de `/api` e `/hubs` (SignalR) para a API.

## Consequências

- Build e recarga rápidos (Vite + SWC); deploy simples (arquivos estáticos).
- Sem servidor Node em produção; menos uma peça para operar.
- Sem SSR: o primeiro carregamento depende de JavaScript, aceitável para um painel interno.
- A documentação foi corrigida para remover as referências a Next.js.
