# ADR-0004: MySQL 8 com EF Core (Pomelo) e migrations automáticas

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

O planejamento citava PostgreSQL ou MySQL. O time tinha mais familiaridade com MySQL, e o provedor Pomelo para EF Core é maduro. O RDS da AWS oferece MySQL gerenciado no nível gratuito.

## Decisão

Usar **MySQL 8** com **Entity Framework Core 8** (code first) e o provedor **Pomelo**. Migrations ficam em `Data/Migrations` e são aplicadas automaticamente na inicialização da API, inclusive sobre bancos com dados de versões anteriores. Identificadores são GUID (`BaseModel`). Datas em UTC.

## Consequências

- Esquema versionado junto com o código; ambientes novos sobem com `docker compose up`.
- Migrations automáticas exigem cuidado com alterações destrutivas (coberto pela bateria e2e `legado`).
- Portas e strings de conexão de infraestrutura devem usar 3306 (não 5432).
