# ADR-0010: Backend em .NET 8 (C#)

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O planejamento inicial considerava Node.js ou .NET. A disciplina e parte do time tinham experiência com C#, e a API precisava de tipagem forte, ORM maduro, autenticação JWT e tempo real.

## Decisão

Construir a API em **.NET 8 / ASP.NET Core** com controllers, EF Core, MediatR para comandos e consultas, SignalR, Swagger e AWS SDK para S3. Empacotada em Docker.

## Consequências

- Ecossistema completo sem bibliotecas de terceiros para autenticação, DI e tempo real.
- Linguagem diferente do front-end (TypeScript): contratos são conferidos pelo Swagger.
- Imagem Docker oficial e boa performance em instâncias pequenas (t3.micro/t3.small).
