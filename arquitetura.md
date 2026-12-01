# Arquitetura Técnica - Projeto EASY

> Documento de arquitetura do sistema EASY, atualizado com base no código dos repositórios `backend`, `frontend` e `app` (dezembro de 2026).
> Issue de origem: #33.

## Sumário

1. [O que é o EASY](#1-o-que-é-o-easy)
2. [Visão geral da arquitetura](#2-visão-geral-da-arquitetura)
3. [Diagrama de componentes](#3-diagrama-de-componentes)
4. [Especificação de tecnologias](#4-especificação-de-tecnologias)
5. [Backend (API)](#5-backend-api)
6. [Frontend Web](#6-frontend-web)
7. [App Mobile](#7-app-mobile)
8. [Banco de dados](#8-banco-de-dados)
9. [Fluxos principais](#9-fluxos-principais)
10. [Segurança](#10-segurança)
11. [Padrões de projeto utilizados](#11-padrões-de-projeto-utilizados)
12. [Infraestrutura e deploy](#12-infraestrutura-e-deploy)
13. [Decisões arquiteturais (ADRs)](#13-decisões-arquiteturais-adrs)

---

## 1. O que é o EASY

O **EASY** é uma solução de gestão de propostas comerciais para laboratórios de engenharia (calibração e ensaios). Centraliza o conhecimento técnico (equipamentos, tecnologias, serviços, análises críticas e horas) e agiliza a montagem de propostas no estilo "carrinho de compras", substituindo planilhas dispersas.

Perfis de usuário:

| Perfil | Vê valores | Principal plataforma | O que faz |
|--------|-----------|----------------------|-----------|
| **Admin** | Sim | Web | Tudo, incluindo usuários, auditoria e desempenho da equipe |
| **Comercial** | Sim | Web | Clientes, contatos, fabricantes e propostas (criar, revisar, aprovar, reprovar, gerar link) |
| **Engenheiro** | **Não** | Mobile e Web | Catálogo técnico (equipamentos, serviços, análises críticas) e etapa de execução das propostas |
| **Cliente** | Só da própria proposta | Web (link público) | Consulta e responde a proposta sem login |

---

## 2. Visão geral da arquitetura

O sistema é **multiplataforma**, com uma API única servindo dois clientes:

| Camada | Repositório | Tecnologia | Foco |
|--------|-------------|-----------|------|
| **Frontend Web** | `frontend/easy-web` | **React 18 + Vite** (SPA), TypeScript, Tailwind CSS, shadcn/ui | Administração, cadastros, montagem de propostas, painéis |
| **App Mobile** | `app` | **Expo (React Native)** + Expo Router, HeroUI Native | Engenheiro em campo: catálogo técnico com fotos, consulta de propostas |
| **Backend (API)** | `backend` | **.NET 8 / ASP.NET Core**, EF Core 8, SignalR | Regras de negócio, autenticação, tempo real, arquivos |
| **Banco de dados** | — | **MySQL 8** | Fonte única da verdade |
| **Arquivos** | — | **Amazon S3** | Fotos de equipamentos |

> **Correção em relação à versão anterior deste documento:** o front-end web **não usa Next.js**. É uma SPA em React com Vite, servida por Nginx, sem *Server Side Rendering*. O banco é **MySQL 8** (Pomelo), não PostgreSQL. Ver [ADR-0002](adr/0002-frontend-web-react-vite.md) e [ADR-0004](adr/0004-mysql-com-ef-core.md).

```mermaid
flowchart LR
    subgraph Clientes
        WEB["🖥️ Web<br/>React + Vite (SPA)"]
        MOB["📱 Mobile<br/>Expo / React Native"]
        PUB["🔗 Cliente externo<br/>link público"]
    end

    subgraph Servidor
        NGX["Nginx<br/>arquivos estáticos + proxy"]
        API["API .NET 8<br/>REST + SignalR"]
    end

    DB[("MySQL 8")]
    S3[("Amazon S3<br/>fotos")]

    WEB -->|HTTPS| NGX
    PUB -->|HTTPS /p/:token| NGX
    NGX -->|/api, /hubs| API
    MOB -->|HTTPS REST + JWT| API
    API -->|EF Core| DB
    API -->|AWS SDK| S3
```

---

## 3. Diagrama de componentes

```mermaid
flowchart TB
    subgraph WEB["Frontend Web (React + Vite)"]
        direction TB
        W_PAGES["Pages<br/>Index (login), NovaProposta, PropostaDetalhes,<br/>PropostaPublica, admin/* (Dashboard, Clientes,<br/>Equipamentos, Servicos, Usuarios, Historico...)"]
        W_COMP["Componentes de domínio<br/>ProposalItemsBuilder, ProposalFiltersBar,<br/>dashboard/*, proposal/*, RichTextEditor"]
        W_UI["components/ui<br/>shadcn/ui + Radix + Tailwind"]
        W_GUARD["ProtectedRoute / RequireRole"]
        W_STATE["TanStack Query<br/>cache e sincronização"]
        W_HOOKS["Hooks<br/>use-proposal-live-updates,<br/>use-proposal-edit-lock, use-local-draft"]
        W_LIB["lib/auth.ts (JWT + refresh)<br/>lib/catalog.ts, query-keys, roles"]
        W_SR["@microsoft/signalr"]
        W_PAGES --> W_COMP --> W_UI
        W_PAGES --> W_GUARD
        W_PAGES --> W_STATE --> W_LIB
        W_HOOKS --> W_SR
        W_HOOKS --> W_STATE
    end

    subgraph MOB["App Mobile (Expo)"]
        direction TB
        M_ROUTES["Expo Router<br/>sign-in, (drawer)/(tabs),<br/>equipments, critical-analyses"]
        M_COMP["components<br/>equipment/*, service/*,<br/>critical-analysis/*, manufacturer/*"]
        M_HOOKS["hooks (TanStack Query)<br/>use-equipments, use-services,<br/>use-dashboard, use-versions..."]
        M_SVC["services/*<br/>api.ts + adapter.ts + mock.ts<br/>por domínio"]
        M_API["services/api/client.ts<br/>axios + interceptor de refresh"]
        M_STORE["Zustand<br/>form-store, ui-store"]
        M_SEC["expo-secure-store<br/>tokens"]
        M_ROUTES --> M_COMP --> M_HOOKS --> M_SVC --> M_API
        M_COMP --> M_STORE
        M_API --> M_SEC
    end

    subgraph API["Backend (.NET 8)"]
        direction TB
        A_MW["Middleware<br/>JWT Bearer, CORS, ApiExceptionHandler,<br/>ProblemDetails, Swagger"]
        A_CTRL["Controllers<br/>Auth, Users, Clients, Contacts, Manufacturers,<br/>Equipment, EquipmentPhotos, Services,<br/>CriticalAnalyses, Proposals, PublicProposals,<br/>Dashboard, RoleDashboards, Versions, AuditLogs,<br/>Laboratories, CertificationBodies, Health"]
        A_MED["MediatR<br/>Commands (Auth, HealthCheck)<br/>Queries (GetStatus)"]
        A_SVC["Services<br/>ProposalService, RoleDashboardService,<br/>ProposalEditLocks, ProposalShareLinks,<br/>ProposalCodeGenerator, ProposalCsvExporter,<br/>ProposalNotifier, AuthService, TokenService"]
        A_HUB["Hubs/ProposalsHub<br/>/hubs/proposals"]
        A_UTIL["Utils<br/>MoneySerialization, PriceRedaction,<br/>BrazilTime, PasswordHasher"]
        A_DATA["Data/AppDbContext<br/>EF Core + Migrations"]
        A_S3["Storage/S3StorageService"]
        A_MW --> A_CTRL
        A_CTRL --> A_MED --> A_SVC
        A_CTRL --> A_SVC
        A_SVC --> A_DATA
        A_SVC --> A_HUB
        A_CTRL --> A_S3
        A_CTRL -.-> A_UTIL
    end

    DB[("MySQL 8")]
    S3[("Amazon S3")]

    W_LIB -->|REST /api| A_MW
    W_SR -->|WebSocket /hubs/proposals| A_HUB
    M_API -->|REST /api| A_MW
    A_DATA --> DB
    A_S3 --> S3
```

---

## 4. Especificação de tecnologias

### 4.1 Backend

| Área | Tecnologia | Versão |
|------|-----------|--------|
| Runtime / framework | .NET / ASP.NET Core | 8 |
| ORM | Entity Framework Core + Pomelo MySQL | 8.0.11 / 8.0.2 |
| Mediator | MediatR | 11.1 |
| Autenticação | JWT Bearer (`System.IdentityModel.Tokens.Jwt`) + refresh token | 8.0 |
| Senhas | BCrypt.Net-Next | 4.0.3 |
| Tempo real | SignalR | nativo do ASP.NET Core 8 |
| Arquivos | AWSSDK.S3 | 3.7 |
| Documentação de API | Swashbuckle (Swagger) | 6.6 |
| Testes | e2e em contêineres descartáveis (Docker + Python) | — |

### 4.2 Frontend Web

| Área | Tecnologia | Versão |
|------|-----------|--------|
| Biblioteca de UI | React | 18.3 |
| Build / dev server | **Vite** + `@vitejs/plugin-react-swc` | 5.x |
| Linguagem | TypeScript | 5.x |
| Rotas | React Router (`BrowserRouter`) | 6.30 |
| Estado de servidor | TanStack Query | 5 |
| Estilo | Tailwind CSS + `tailwindcss-animate` | 3.4 |
| Componentes | shadcn/ui sobre Radix UI, ícones `lucide-react` | — |
| Formulários | react-hook-form + zod | 7 / 3 |
| Gráficos | Recharts | 2.15 |
| Tempo real | `@microsoft/signalr` | 8.0.7 |
| Testes | Vitest + Testing Library; Playwright (e2e) | — |
| Servidor em produção | Nginx (estáticos + proxy de `/api` e `/hubs`) | — |

### 4.3 App Mobile

| Área | Tecnologia | Versão |
|------|-----------|--------|
| Plataforma | Expo SDK | 55 |
| Runtime | React Native | 0.83 |
| Navegação | Expo Router (Drawer + Tabs + Stack) | 55 |
| Componentes | HeroUI Native | 1.0 rc |
| Estilo | Tailwind CSS v4 via Uniwind | 4.1 / 1.4 |
| Estado de servidor | TanStack Query | 5 |
| Estado local | Zustand | 5 |
| HTTP | axios | 1.13 |
| Armazenamento seguro | expo-secure-store | — |
| Mídia | expo-image-picker, expo-image-manipulator | — |
| Animação / gestos | Reanimated 4, Gesture Handler | — |
| Build | EAS (`eas.json`) | — |

### 4.4 Dados e infraestrutura

| Área | Tecnologia |
|------|-----------|
| Banco | MySQL 8.0 |
| Arquivos | Amazon S3 |
| Contêineres | Docker + Docker Compose (`mysql`, `api`, `web`, `cloudflared`) |
| Exposição em desenvolvimento/demonstração | Cloudflare Tunnel (`cloudflared`) |
| Produção | AWS (ver [diagrama-cloud-aws.md](diagrama-cloud-aws.md)) |

---

## 5. Backend (API)

Estrutura em camadas dentro de um único projeto ASP.NET Core:

```text
backend/
├── Controllers/   Endpoints HTTP (finos: validam, autorizam e delegam)
├── Commands/      Comandos MediatR (Auth, HealthCheck)
├── Queries/       Consultas MediatR e filtros/projeções de propostas
├── Services/      Regras de negócio (propostas, painéis, trava, links, CSV, tokens)
├── Hubs/          SignalR (ProposalsHub)
├── Models/        Entidades de domínio e enums
├── DTOs/          Contratos de entrada e saída
├── Data/          AppDbContext, configurações do EF Core e migrations
├── Utils/         Ocultação de valores, erros, fuso horário, hashing
└── tests/e2e/     Baterias: legado, paineis, seguranca, trava
```

Pontos de destaque:

- **Propostas congeladas (snapshot):** ao emitir, a proposta copia cliente, contato, equipamentos, tecnologias, análises críticas, serviços, horas e preços. Cadastros alterados depois não afetam propostas já emitidas. Ver [ADR-0006](adr/0006-snapshot-de-propostas-e-revisoes.md).
- **Revisões:** editar cria uma nova revisão (Rev.00, Rev.01...), e a anterior fica marcada como substituída.
- **Trava de edição:** `POST/DELETE /api/proposals/{id}/lock`, com expiração de 2 minutos sem renovação. Ver [ADR-0008](adr/0008-trava-de-edicao-de-proposta.md).
- **Versionamento e auditoria:** cadastros versionados (`EntityVersions`) e log de alterações por campo (`AuditLogs`).
- **Tempo real:** `ProposalNotifier` publica no hub `/hubs/proposals` toda criação, revisão e mudança de status/etapa, sem valores. Ver [ADR-0007](adr/0007-tempo-real-com-signalr.md).
- **Link público:** `POST /api/proposals/{id}/share-link` gera link assinado válido por 30 dias.
- **Padrão de erro:** `{ "message": "..." }`, com 400 para regra de negócio, 409 para conflito e 500 sem detalhes internos.
- **Datas:** gravadas em UTC; filtros por dia/mês no horário de Brasília (`BrazilTime`).

## 6. Frontend Web

SPA React construída com Vite e servida pelo Nginx. Em desenvolvimento, o Vite faz proxy de `/api` e `/hubs` para `localhost:5000`; em produção, o `nginx.conf` faz o mesmo para o contêiner `api`.

- **Rotas** (`App.tsx`): `/` (login), `/p/:token` (proposta pública), `/propostas`, `/propostas/:id`, `/admin/*`. Rotas protegidas por `ProtectedRoute` e, por perfil, por `RequireRole` (ex.: `/admin/usuarios` só Admin).
- **Dados:** TanStack Query com chaves centralizadas em `lib/query-keys.ts`; invalidação disparada pelos eventos SignalR (`use-proposal-live-updates`).
- **Autenticação:** `lib/auth.ts` guarda o token em `localStorage` ("lembrar de mim") ou `sessionStorage` e renova pelo refresh token.
- **Rascunhos locais:** `use-local-draft` preserva propostas em edição.
- **UI:** shadcn/ui + Tailwind com tokens descritos no [Design System](design-system/README.md).

## 7. App Mobile

App Expo focado no Engenheiro (ver `app/prd-engenheiro-app.md`).

- **Navegação:** Expo Router com Drawer (`(drawer)/_layout.tsx`) contendo Tabs (Home e Equipamentos) e telas de Análises Críticas e formulários. Wireframes em [wireframes/mobile.md](wireframes/mobile.md).
- **Camada de serviços por domínio:** cada pasta em `services/` tem `api.ts` (chamadas reais), `mock.ts` (dados fictícios), `adapter.ts` (converte o DTO da API para o modelo da tela) e `types.ts`. Ver [ADR-0005](adr/0005-mobile-expo-router-heroui.md).
- **HTTP:** `services/api/client.ts` com axios, injeção do token e fila de requisições durante o refresh.
- **Estado:** TanStack Query para dados do servidor; Zustand para formulários longos e estado de UI (ex.: *exit guard* ao sair com alterações não salvas).
- **Fotos:** captura pela câmera, compressão com `expo-image-manipulator` e envio para a API, que grava no S3.

## 8. Banco de dados

MySQL 8, mapeado pelo EF Core com *code first* e migrations aplicadas automaticamente na inicialização. Todas as entidades herdam `BaseModel` (`Id` GUID, `CreatedAt`, `UpdatedAt`).

O diagrama entidade-relacionamento completo está em [diagrama-banco-de-dados.md](diagrama-banco-de-dados.md).

## 9. Fluxos principais

### 9.1 Login e renovação de token

```mermaid
sequenceDiagram
    actor U as Usuário
    participant C as Web / Mobile
    participant A as API
    participant DB as MySQL
    U->>C: CPF/e-mail + senha
    C->>A: POST /api/auth/login (web, e-mail) ou /api/auth/login/cpf (mobile)
    A->>DB: busca usuário, valida BCrypt
    A-->>C: { token (JWT), refreshToken, user }
    C->>C: guarda tokens (Storage / SecureStore)
    C->>A: GET /api/... (Authorization: Bearer)
    A-->>C: 401 (token expirado)
    C->>A: POST /api/auth/refresh { refreshToken }
    A->>DB: revoga o antigo, grava o novo (rotação)
    A-->>C: novos tokens
    C->>A: repete a requisição original
```

### 9.2 Criação de proposta com atualização em tempo real

```mermaid
sequenceDiagram
    actor COM as Comercial (Web)
    participant W as Web
    participant A as API
    participant DB as MySQL
    participant H as ProposalsHub
    participant O as Outros clientes
    COM->>W: seleciona cliente e itens (equipamento + tecnologia + serviços)
    W->>A: POST /api/proposals
    A->>A: ProposalService calcula subtotais e total,<br/>ProposalCodeGenerator gera o código
    A->>DB: grava proposta congelada (snapshot) + evento
    A->>H: ProposalNotifier.Created (sem valores)
    H-->>O: evento em /hubs/proposals
    O->>A: refaz consultas (TanStack Query invalida cache)
    A-->>W: 201 + ProposalDto
```

## 10. Segurança

- **Autenticação:** JWT de curta duração + refresh token com rotação e hash no banco (`RefreshTokens`). Ver [ADR-0003](adr/0003-autenticacao-jwt-refresh-token.md).
- **Autorização:** política padrão exige usuário autenticado em toda a API (`FallbackPolicy`); exceções explícitas: login, refresh, health check e link público.
- **Valores monetários:** campos marcados com `[Money]` são omitidos na serialização para quem não é Comercial/Admin; a API não inicia se um DTO tiver campo de valor sem classificação; `PriceRedaction` é a segunda camada. Ver [ADR-0009](adr/0009-ocultacao-de-valores-por-perfil.md).
- **Senhas:** BCrypt.
- **Cadastro:** somente Admin cadastra usuários; com banco vazio, o primeiro cadastro cria o Admin inicial.
- **CORS:** domínios configuráveis em `Cors__AllowedOrigins`.
- **Segredos:** por variáveis de ambiente, nunca no repositório.

## 11. Padrões de projeto utilizados

| Padrão | Onde | Para quê |
|--------|------|----------|
| **MVC / Controllers finos** | `backend/Controllers` | Separar HTTP das regras de negócio |
| **Service Layer** | `backend/Services` (`ProposalService`, `RoleDashboardService`) | Concentrar regras de proposta e painéis, reutilizáveis entre controllers |
| **Mediator / CQRS leve** | MediatR em `Commands/` e `Queries/` | Desacoplar autenticação e consultas dos controllers |
| **Repository / Unit of Work** | `AppDbContext` do EF Core | Acesso a dados e transações |
| **DTO** | `backend/DTOs` | Contratos estáveis, sem expor entidades |
| **Snapshot (Memento)** | Propostas e `EntityVersions` | Congelar o estado no momento da emissão e versionar cadastros |
| **Observer / Pub-Sub** | `ProposalNotifier` + SignalR | Notificar clientes de mudanças |
| **Dependency Injection** | `Program.cs` (ASP.NET Core DI) | Baixo acoplamento e testabilidade |
| **Lease (trava com expiração)** | `ProposalEditLocks` | Edição exclusiva sem travas órfãs |
| **Adapter** | `app/services/*/adapter.ts` | Converter DTOs da API em modelos das telas |
| **Strategy (API x Mock)** | `app/services/*/index.ts` | Trocar fonte real por dados fictícios no desenvolvimento |
| **Store (Flux)** | Zustand no app | Estado de formulário e UI |
| **Server-state cache** | TanStack Query (web e app) | Cache, revalidação e deduplicação de requisições |
| **Compound Components / Variants** | shadcn/ui + `class-variance-authority` | Componentes reutilizáveis e consistentes |
| **Route Guard** | `ProtectedRoute`, `RequireRole` | Proteger rotas por autenticação e perfil |

## 12. Infraestrutura e deploy

### 12.1 Ambiente local / demonstração (Docker Compose, repositório `backend`)

```mermaid
flowchart LR
    subgraph compose["docker compose"]
        MY[("mysql<br/>mysql:8.0")]
        AP["api<br/>.NET 8 :5000"]
        WB["web<br/>Nginx + build Vite"]
        CF["cloudflared<br/>túnel"]
    end
    DEV["Navegador / Expo Go"] --> WB
    DEV --> CF
    WB -->|/api, /hubs| AP
    CF --> AP
    AP --> MY
    AP --> S3[("S3")]
```

### 12.2 Produção (AWS)

| Serviço | Uso |
|---------|-----|
| **EC2** | Contêineres da API (.NET) e do front-end (Nginx com o build do Vite) |
| **RDS (MySQL 8)** | Banco gerenciado, subnet privada, backups automáticos |
| **S3** | Fotos de equipamentos |

```text
┌──────────────┐  HTTPS  ┌──────────────────────────┐        ┌──────────────┐
│ Web (SPA)    │────────▶│ EC2                      │──3306─▶│ RDS MySQL 8  │
│ React + Vite │         │  Nginx (estáticos+proxy) │        └──────────────┘
└──────────────┘         │  API .NET 8 + SignalR    │
┌──────────────┐  HTTPS  │                          │──SDK──▶┌──────────────┐
│ Mobile Expo  │────────▶│                          │        │ S3 (fotos)   │
└──────────────┘         └──────────────────────────┘        └──────────────┘
```

Detalhes de VPC, subnets e Security Groups em [diagrama-cloud-aws.md](diagrama-cloud-aws.md).

## 13. Decisões arquiteturais (ADRs)

Registradas no formato de Michael Nygard em [`adr/`](adr/README.md):

| ADR | Decisão | Status |
|-----|---------|--------|
| [0001](adr/0001-registro-de-decisoes.md) | Registrar decisões arquiteturais em ADRs | Aceita |
| [0002](adr/0002-frontend-web-react-vite.md) | Front-end web como SPA React + Vite (não Next.js) | Aceita |
| [0003](adr/0003-autenticacao-jwt-refresh-token.md) | Autenticação com JWT + refresh token rotativo | Aceita |
| [0004](adr/0004-mysql-com-ef-core.md) | MySQL 8 com EF Core (Pomelo) e migrations automáticas | Aceita |
| [0005](adr/0005-mobile-expo-router-heroui.md) | Mobile com Expo Router, HeroUI Native e camada de adapters | Aceita |
| [0006](adr/0006-snapshot-de-propostas-e-revisoes.md) | Propostas congeladas (snapshot) e revisões | Aceita |
| [0007](adr/0007-tempo-real-com-signalr.md) | Atualização em tempo real com SignalR | Aceita |
| [0008](adr/0008-trava-de-edicao-de-proposta.md) | Trava de edição de proposta com expiração | Aceita |
| [0009](adr/0009-ocultacao-de-valores-por-perfil.md) | Ocultação de valores monetários por perfil na serialização | Aceita |
| [0010](adr/0010-backend-dotnet.md) | Backend em .NET 8 (C#) | Aceita |
