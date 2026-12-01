# Planejamento das Sprints 1 a 4 - Cronograma de Execução

> Complementa o [sprints.md](../sprints.md) com estimativas, capacidade do time, dependências e acompanhamento por burndown.
> Issue de origem: #37. Critérios de pronto em [dod-dor.md](dod-dor.md).

## 1. Premissas e capacidade do time

| Item | Valor |
|------|-------|
| Integrantes | 4 (Backend & Infra, Web Cadastros, Web Propostas & Painéis, Mobile) |
| Dedicação | ~10 h por semana por integrante (disciplina + outras matérias) |
| Escala de estimativa | Story points em Fibonacci (1, 2, 3, 5, 8). 1 ponto ≈ 2 h de trabalho focado |
| Fator de foco | 70% (reuniões, estudo, imprevistos) |
| Capacidade por semana | 4 × 10 h × 0,7 ÷ 2 h ≈ **14 pontos** |
| Reserva | 10% da capacidade de cada sprint para correções e dívida técnica |

| Sprint | Semanas | Capacidade bruta | Reserva | **Capacidade planejável** | Planejado |
|--------|---------|------------------|---------|---------------------------|-----------|
| 1 - Fundação e Autenticação | 1–3 | 42 | 4 | **38** | 37 |
| 2 - Catálogo Técnico | 4–7 | 56 | 6 | **50** | 49 |
| 3 - Clientes e Propostas | 8–11 | 56 | 6 | **50** | 50 |
| 4 - Dashboard e Mobile | 12–15 | 56 | 6 | **50** | 48 |

## 2. Backlog refinado por sprint

Legenda de responsável: **BE** Backend & Infra · **WC** Web Cadastros · **WP** Web Propostas & Painéis · **MB** Mobile.

### Sprint 1 - Fundação e Autenticação (semanas 1–3)

**Objetivo:** API no ar com banco, login funcionando no web e no mobile, layout base das duas plataformas.

| ID | Tarefa | Resp. | Pts | Depende de |
|----|--------|-------|-----|------------|
| S1-01 | Projeto .NET 8, Docker Compose com MySQL 8, Swagger, health check | BE | 3 | — |
| S1-02 | `UserModel`, migration inicial, BCrypt | BE | 3 | S1-01 |
| S1-03 | Login JWT + refresh token rotativo (`/auth/login`, `/auth/login/cpf`, `/auth/refresh`) | BE | 5 | S1-02 |
| S1-04 | Cadastro de usuário restrito ao Admin e criação do Admin inicial | BE | 3 | S1-03 |
| S1-05 | Projeto React + Vite + Tailwind + shadcn/ui, tokens do Design System | WC | 3 | — |
| S1-06 | Tela de login web, `lib/auth.ts`, `ProtectedRoute` | WC | 5 | S1-03, S1-05 |
| S1-07 | Layout base (`AdminLayout`, Sidebar, Header) e `RequireRole` | WP | 3 | S1-05 |
| S1-08 | Tela de gestão e cadastro de usuários | WP | 3 | S1-04, S1-07 |
| S1-09 | Projeto Expo + Expo Router (Drawer/Tabs) + HeroUI Native | MB | 3 | — |
| S1-10 | Login mobile por CPF, `expo-secure-store`, interceptor de refresh | MB | 5 | S1-03, S1-09 |
| S1-11 | DoD/DoR, Design System e wireframes publicados | Todos | 1 | — |
| | **Total** | | **37** | |

### Sprint 2 - Catálogo Técnico (semanas 4–7)

**Objetivo:** engenharia cadastra fabricantes, análises críticas, equipamentos (com tecnologias e fotos) e serviços.

| ID | Tarefa | Resp. | Pts | Depende de |
|----|--------|-------|-----|------------|
| S2-01 | Models e CRUD de `Manufacturers` e `CriticalAnalyses` | BE | 3 | S1-02 |
| S2-02 | Models e CRUD de `Equipments` + `EquipmentTechnologies` | BE | 5 | S2-01 |
| S2-03 | `Services` + `ServiceRoleHours` com preços e prazo | BE | 5 | S2-02 |
| S2-04 | Upload de fotos para S3 (`EquipmentPhotos`) e bucket provisionado | BE | 5 | S2-02 |
| S2-05 | Ocultação de valores por perfil (`[Money]`, `PriceRedaction`) | BE | 3 | S2-03 |
| S2-06 | Telas web de fabricantes e análises críticas | WC | 3 | S2-01 |
| S2-07 | Tela web de equipamentos (filtros, editor rich text, tecnologias) | WC | 8 | S2-02 |
| S2-08 | Tela web de serviços (máscaras de valor, horas por função) | WP | 5 | S2-03 |
| S2-09 | Lista e detalhe de equipamentos no app | MB | 5 | S2-02 |
| S2-10 | Cadastro/edição de equipamento no app com câmera e compressão de fotos | MB | 5 | S2-04, S2-09 |
| S2-11 | Cadastro/edição de serviço no app com editor rich text | MB | 2 | S2-03 |
| | **Total** | | **49** | |

### Sprint 3 - Clientes e Propostas (semanas 8–11)

**Objetivo:** cadastro de clientes e contatos e fluxo completo de proposta (montagem, cálculo, revisão, aprovação).

| ID | Tarefa | Resp. | Pts | Depende de |
|----|--------|-------|-----|------------|
| S3-01 | `Companies` e `Contacts` com CRUD e versionamento | BE | 3 | S1-02 |
| S3-02 | `Proposals`, `ProposalItems`, `ProposalServices` com snapshot e cálculo | BE | 8 | S2-03, S3-01 |
| S3-03 | Revisões, linha do tempo (`ProposalEvents`) e geração de código | BE | 5 | S3-02 |
| S3-04 | Aprovar/reprovar, etapas e trava de edição | BE | 5 | S3-03 |
| S3-05 | Telas web de clientes e contatos | WC | 5 | S3-01 |
| S3-06 | Tela "Montar proposta" (`ProposalItemsBuilder`, rascunho local) | WP | 8 | S3-02 |
| S3-07 | Detalhe da proposta web: revisões, status, etapas, trava | WP | 5 | S3-04 |
| S3-08 | Link público da proposta (`/p/:token`) com aceite do cliente | WC | 5 | S3-04 |
| S3-09 | Lista de propostas no app (wireframe 3) | MB | 3 | S3-02 |
| S3-10 | Detalhe da proposta no app com mudança de etapa (wireframe 4) | MB | 3 | S3-04, S3-09 |
| | **Total** | | **50** | |

### Sprint 4 - Dashboard e Mobile (semanas 12–15)

**Objetivo:** painéis por perfil, tempo real, listagem gerencial e acabamento do app.

| ID | Tarefa | Resp. | Pts | Depende de |
|----|--------|-------|-----|------------|
| S4-01 | Painéis comercial e de engenharia (`RoleDashboardService`) | BE | 5 | S3-04 |
| S4-02 | Hub SignalR `/hubs/proposals` e `ProposalNotifier` | BE | 3 | S3-03 |
| S4-03 | Listagem gerencial com filtros, paginação e exportação CSV | BE | 5 | S3-02 |
| S4-04 | Auditoria (`AuditLogs`) e histórico de versões (`EntityVersions`) | BE | 3 | S2-01, S3-01 |
| S4-05 | Painel comercial web (funil, conversão, gráficos Recharts) | WP | 5 | S4-01 |
| S4-06 | Painel de engenharia web (fila, prazos, horas, sem valores) | WP | 3 | S4-01 |
| S4-07 | Atualização em tempo real no web (`use-proposal-live-updates`) | WC | 3 | S4-02 |
| S4-08 | Listagem gerencial web + filtros + CSV | WC | 5 | S4-03 |
| S4-09 | Tela de histórico/auditoria web | WC | 3 | S4-04 |
| S4-10 | Painel (Home) do app com indicadores e propostas recentes | MB | 3 | S4-01 |
| S4-11 | Tempo real, estados offline e polimento de toque no app | MB | 5 | S4-02 |
| S4-12 | Build EAS e testes em Android e iOS | MB | 5 | S4-10 |
| | **Total** | | **48** | |

> A Sprint 5 (semanas 16–18, deploy na AWS) segue descrita em [sprints.md](../sprints.md).

## 3. Dependências mapeadas

```mermaid
flowchart LR
    subgraph S1[Sprint 1]
        A1[API + MySQL] --> A2[Users] --> A3[Login JWT]
        A3 --> W1[Login web]
        A3 --> M1[Login mobile]
    end
    subgraph S2[Sprint 2]
        B1[Fabricantes / Análises] --> B2[Equipamentos] --> B3[Serviços]
        B2 --> B4[Fotos S3]
        B3 --> B5[Ocultação de valores]
    end
    subgraph S3[Sprint 3]
        C1[Clientes] --> C2[Propostas + snapshot] --> C3[Revisões] --> C4[Aprovação + trava]
        C4 --> C5[Link público]
    end
    subgraph S4[Sprint 4]
        D1[Painéis]
        D2[SignalR]
        D3[Listagem + CSV]
    end
    A2 --> B1
    A2 --> C1
    B3 --> C2
    C4 --> D1
    C3 --> D2
    C2 --> D3
```

Dependências externas e riscos:

| Dependência | Afeta | Mitigação |
|-------------|-------|-----------|
| Conta AWS e bucket S3 | S2-04, S2-10 | Criar na semana 4; mock de upload no app até lá |
| Contrato da API antes do front | Todas as telas | Swagger publicado no início da sprint; `mock.ts` no app |
| Aprovação dos wireframes de proposta mobile | S3-09, S3-10 | Revisar na Sprint Review da Sprint 2 |
| Conta de desenvolvedor Apple/Google | S4-12 | Usar Expo Go/EAS internal distribution se não houver conta |

## 4. Cerimônias

| Cerimônia | Quando | Duração | Saída |
|-----------|--------|---------|-------|
| Sprint Planning | 1º dia da sprint | 1 h | Objetivo da sprint e tarefas puxadas até a capacidade planejável |
| Daily (assíncrona) | Dias úteis, no grupo do time | 5 min | Fiz / vou fazer / impedimentos |
| Refinamento | Meio da sprint | 45 min | Histórias da próxima sprint atendendo à DoR |
| Sprint Review | Último dia | 45 min | Demonstração com `docker compose up` |
| Retrospectiva | Último dia | 30 min | Até 3 ações de melhoria; revisão da DoD/DoR |

## 5. Burndown

O burndown é atualizado ao fim de cada dia útil com a soma dos pontos das tarefas que ainda não cumprem a DoD. Exemplo do gráfico ideal x real da Sprint 1 (15 dias úteis, 37 pontos):

```mermaid
xychart-beta
    title "Burndown - Sprint 1 (pontos restantes)"
    x-axis "Dia útil" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
    y-axis "Pontos" 0 --> 40
    line "Ideal" [37, 34.4, 31.7, 29.1, 26.4, 23.8, 21.1, 18.5, 15.9, 13.2, 10.6, 7.9, 5.3, 2.6, 0]
    line "Real" [37, 37, 34, 34, 31, 26, 26, 21, 18, 18, 13, 8, 5, 3, 0]
```

Planilha de acompanhamento (copie para cada sprint):

| Dia | Pontos restantes (ideal) | Pontos restantes (real) | Observação |
|-----|--------------------------|-------------------------|------------|
| 1 | total | total | Planning |
| … | total − (total ÷ dias) × (dia − 1) | | |
| último | 0 | | Review |

Regras de leitura:
- Linha real **acima** da ideal por 3 dias seguidos: o Scrum Master discute na daily o que remover do escopo.
- Linha real **plana**: tarefas grandes demais ou bloqueadas; quebrar ou escalar o impedimento.
- Pontos só caem quando a tarefa cumpre a DoD (PR revisado e mergeado), não quando o código "está quase pronto".
