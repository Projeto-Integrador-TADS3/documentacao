# Wireframes Mobile - Telas Principais do App

> App EASY em **Expo + Expo Router + HeroUI Native**, repositório `app`.
> Issue de origem: #32.

Os wireframes são de baixa fidelidade (ASCII), versionados junto com o código para facilitar revisão em pull request. Cores, fontes e componentes seguem o [Design System](../design-system/README.md).

**Situação no código (dez/2026):**

| Tela | Rota no Expo Router | Situação |
|------|---------------------|----------|
| Login | `app/sign-in.tsx` | Implementada |
| Home (Painel) com Drawer | `app/(drawer)/_layout.tsx`, `app/(drawer)/(tabs)/index.tsx` | Implementada |
| Lista de Propostas | `app/(drawer)/proposals/index.tsx` | Proposta neste documento |
| Detalhes da Proposta | `app/(drawer)/proposals/[id].tsx` | Proposta neste documento |

Perfis: o app é usado principalmente pelo **Engenheiro**, que **nunca vê valores** (a API omite os campos `[Money]`). Comercial e Admin também podem entrar e veem os valores. Os wireframes marcam com `$` o que só aparece para Comercial/Admin.

---

## 1. Login

```
┌─────────────────────────────────┐
│ 9:41                    ▂▄▆ ■■  │  status bar
│                                 │
│                                 │
│   Bem-vindo                     │  text-3xl bold
│   Entre com seu CPF e senha     │  text-base muted
│                                 │
│  ┌───────────────────────────┐  │
│  │ ⚠ CPF ou senha inválidos  │  │  erro (bg destructive/10), só se houver
│  └───────────────────────────┘  │
│                                 │
│   CPF *                         │  Label
│  ┌───────────────────────────┐  │
│  │ 000.000.000-00            │  │  Input, teclado numérico, máscara
│  └───────────────────────────┘  │  altura 48
│   Informe um CPF válido         │  FieldError (text-sm destructive)
│                                 │
│   Senha *                       │
│  ┌───────────────────────────┐  │
│  │ ••••••••             [👁] │  │  alternar visibilidade (alvo 44×44)
│  └───────────────────────────┘  │
│                                 │
│                Esqueci a senha  │  link primary
│                                 │
│  ┌───────────────────────────┐  │
│  │          Entrar           │  │  botão primary, largura total, 52 alt.
│  └───────────────────────────┘  │  "Entrando..." + spinner ao enviar
│                                 │
└─────────────────────────────────┘
```

Comportamento:
- `KeyboardAvoidingView`: o teclado não cobre o botão "Entrar".
- Botão desabilitado enquanto envia; feedback háptico no erro.
- Token e refresh token salvos no `expo-secure-store`; o refresh é automático pelo interceptor do axios.
- Sem conexão: mensagem "Sem conexão com a internet" no lugar do erro de credenciais.

---

## 2. Home (Painel) com Drawer

### 2.1 Home

```
┌─────────────────────────────────┐
│ [☰]        Home            [⎋]  │  header: menu (abre drawer) e sair
├─────────────────────────────────┤
│  Painel                         │  text-2xl bold
│  Olá, Carlos · Engenheiro       │  text-sm muted
│                                 │
│  ┌─────────────┐┌─────────────┐ │
│  │ 📄          ││ ✔           │ │  Cards de KPI (2 colunas)
│  │ Propostas   ││ Aprovadas   │ │  rótulo text-xs muted
│  │ 42          ││ 18          │ │  valor text-xl bold
│  └─────────────┘└─────────────┘ │
│  ┌─────────────┐┌─────────────┐ │
│  │ 🔧          ││ ↗           │ │
│  │ Equip.      ││ Serviços    │ │
│  │ ativos 120  ││ externos 9  │ │
│  └─────────────┘└─────────────┘ │
│                                 │
│  Propostas recentes   Ver todas │  link → Lista de Propostas
│  ┌───────────────────────────┐  │
│  │ v2026-0142-serv-crv Rev.01│  │  linha de 64 alt., toque abre detalhe
│  │ Metalúrgica Alfa [Emitida]│  │  badge warning
│  ├───────────────────────────┤  │
│  │ v2026-0139-serv-crv       │  │
│  │ Lab. Beta       [Aprovada]│  │  badge success
│  └───────────────────────────┘  │
│                                 │
├─────────────────────────────────┤
│   🏠 Home      🔧 Equipamentos  │  tab bar (alvos de 48 alt.)
└─────────────────────────────────┘
```

Puxar para baixo (*pull to refresh*) recarrega os indicadores.

### 2.2 Drawer aberto

```
┌──────────────────────┬──────────┐
│  ┌──┐                │░░░░░░░░░░│
│  │CS│ Carlos Souza   │░░░░░░░░░░│  UserAvatar (iniciais)
│  └──┘ Engenheiro     │░░░░░░░░░░│
│ ──────────────────── │░░░░░░░░░░│
│  🏠  Home            │░░░░░░░░░░│  item ativo com fundo accent
│  📄  Propostas       │░░░░░░░░░░│  (nova)
│  🔧  Equipamentos    │░░░░░░░░░░│
│  🛡  Análises Críticas│░░░░░░░░░│
│                      │░░░░░░░░░░│  overlay escurecido: toque fecha
│                      │░░░░░░░░░░│
│ ┌──────────────────┐ │░░░░░░░░░░│
│ │ ⎋  Sair          │ │░░░░░░░░░░│  bg destructive/10
│ └──────────────────┘ │░░░░░░░░░░│
└──────────────────────┴──────────┘
```

Itens do drawer com no mínimo 48 pt de altura e ícone de 22 pt. Abre por toque no ☰ ou gesto de arrastar da borda esquerda.

---

## 3. Lista de Propostas

```
┌─────────────────────────────────┐
│ [☰]       Propostas             │
├─────────────────────────────────┤
│ ┌─────────────────────────────┐ │
│ │ 🔍 Buscar código ou cliente │ │  busca com debounce (300 ms)
│ └─────────────────────────────┘ │
│ (Todas)(Emitida)(Aprovada)(Rep.)│  chips de status, rolagem horizontal
│ (Em análise)(Em execução)(...)  │  chips de etapa
│                                 │
│ ┌─────────────────────────────┐ │
│ │ v2026-0142-serv-crv  [Emit] │ │  código + badge de status
│ │ Metalúrgica Alfa Ltda       │ │  cliente (text-base medium)
│ │ ● Em análise · 3 itens      │ │  etapa (cor neutral) + qtd. itens
│ │ Emitida 28/11 · Prazo 15 d  │ │  datas (text-xs muted)
│ │                  $ R$ 12.400│ │  $ só Comercial/Admin
│ └─────────────────────────────┘ │
│ ┌─────────────────────────────┐ │
│ │ v2026-0139-serv-crv [Aprov.]│ │
│ │ Laboratório Beta            │ │
│ │ ● Em execução · 1 item      │ │  etapa (cor info)
│ │ Emitida 20/11 · Prazo 30 d  │ │
│ └─────────────────────────────┘ │
│              ...                │  carregamento infinito (paginação)
│                                 │
└─────────────────────────────────┘
```

Estados:

```
 Carregando            Vazio                     Erro
┌───────────────┐    ┌───────────────────┐    ┌──────────────────────┐
│ ▒▒▒▒▒▒▒▒▒▒▒▒  │    │       📄          │    │  ⚠ Não foi possível │
│ ▒▒▒▒▒▒▒       │    │ Nenhuma proposta  │    │  carregar.           │
│ ▒▒▒▒▒▒▒▒▒▒▒▒  │    │ com esses filtros │    │  [ Tentar de novo ]  │
│ (skeleton x3) │    │ [Limpar filtros]  │    │                      │
└───────────────┘    └───────────────────┘    └──────────────────────┘
```

Dados: `GET /api/proposals/list` com filtros de status, etapa, busca e paginação. A lista é atualizada em tempo real pelo hub SignalR `/hubs/proposals` quando alguém cria, revisa ou muda status/etapa.

---

## 4. Detalhes da Proposta

```
┌─────────────────────────────────┐
│ [←]  v2026-0142-serv-crv   [⋯]  │  voltar; menu: histórico, compartilhar$
├─────────────────────────────────┤
│  v2026-0142-serv-crv · Rev.01   │  text-xl bold
│  [Emitida]  ● Em análise        │  badge de status + etapa
│                                 │
│ ┌ 🔒 Maria (Comercial) está ───┐ │  aviso de trava de edição,
│ │    editando esta proposta    │ │  só se houver (bg warning-soft)
│ └──────────────────────────────┘ │
│                                 │
│ ┌ Cliente ────────────────────┐ │  Card
│ │ Metalúrgica Alfa Ltda       │ │
│ │ CNPJ 12.345.678/0001-90     │ │
│ │ Contato: João · (11) 9...[📞]│ │  toque liga / abre e-mail
│ └─────────────────────────────┘ │
│                                 │
│ ┌ Itens (3) ──────────────────┐ │
│ │ ▸ Balança XYZ-200 · Mettler │ │  accordion por item
│ │   Tecnologia: Eletrônica    │ │
│ │   2 equip. · 5 amostras     │ │
│ │   • Calibração (Interno) 5d │ │  serviços do item
│ │   • Ensaio (Externo) 10d    │ │
│ │   Horas: Eng 4h · Téc 6h    │ │
│ │                $ R$ 4.200   │ │
│ │ ▸ Paquímetro ...            │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌ Prazos ─────────────────────┐ │
│ │ Prazo máximo: 15 dias       │ │
│ │ Previsão de entrega: 13/12  │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌ Valores $ ──────────────────┐ │  card inteiro só Comercial/Admin
│ │ Subtotal        R$ 13.000   │ │
│ │ Desconto        - R$ 600    │ │
│ │ Total           R$ 12.400   │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌ Linha do tempo ─────────────┐ │
│ │ ● 28/11 Rev.01 por Maria    │ │
│ │ ● 25/11 Criada por Maria    │ │
│ └─────────────────────────────┘ │
├─────────────────────────────────┤
│ ┌─────────────────────────────┐ │  barra de ações fixa no rodapé
│ │   Mudar etapa  ▾            │ │  Engenheiro: Em execução / Concluída
│ └─────────────────────────────┘ │
│ ┌────────────┐ ┌──────────────┐ │  $ Comercial/Admin, só se Emitida
│ │  Reprovar  │ │   Aprovar    │ │  destructive / primary, 48 alt.
│ └────────────┘ └──────────────┘ │
└─────────────────────────────────┘
```

Regras de interação:
- **Aprovar/Reprovar** pedem confirmação em um *bottom sheet* ("Aprovar a proposta v2026-0142-serv-crv?").
- **Mudar etapa** abre um *bottom sheet* com as etapas; a atual vem marcada.
- Com trava ativa de outra pessoa, as ações ficam desabilitadas e mostram o motivo.
- Dados: `GET /api/proposals/{id}`; ações `POST /api/proposals/{id}/approve`, `POST /api/proposals/{id}/reject`, `PUT /api/proposals/{id}/stage`. Conflito de trava retorna 409.

---

## 5. Fluxo de navegação mobile

```mermaid
flowchart TD
    A([Abrir app]) --> B{Token salvo<br/>e válido?}
    B -- Não --> L[Login]
    B -- Sim --> H
    L -- credenciais ok --> H[Home / Painel]
    L -- erro --> L

    H <-->|☰ / gesto| D[[Drawer]]
    D --> H
    D --> P[Lista de Propostas]
    D --> E[Equipamentos]
    D --> C[Análises Críticas]
    D -- Sair --> L

    H -- "Ver todas" --> P
    H -- toque em proposta recente --> PD
    P -- toque no card --> PD[Detalhes da Proposta]
    PD -- Mudar etapa --> S1[/Bottom sheet: etapas/]
    PD -- "Aprovar / Reprovar ($)" --> S2[/Bottom sheet: confirmação/]
    S1 --> PD
    S2 --> PD

    H -. tab bar .- E
    E --> ED[Detalhe do Equipamento]
    ED --> EE[Editar Equipamento]
    ED --> SN[Novo / Editar Serviço]
    E --> EN[Novo Equipamento]

    X[[Refresh token expirado]] -.-> L
```

Estrutura de rotas (Expo Router):

```
app/
├── sign-in.tsx                      Login
└── (drawer)/
    ├── _layout.tsx                  Drawer
    ├── (tabs)/
    │   ├── index.tsx                Home / Painel
    │   └── equipments/              Lista e detalhe de equipamentos
    ├── proposals/                   (novo)
    │   ├── index.tsx                Lista de Propostas
    │   └── [id].tsx                 Detalhes da Proposta
    ├── equipments/…                 Formulários de equipamento e serviço
    └── critical-analyses/index.tsx  Análises Críticas
```

---

## 6. Considerações de toque

| Diretriz | Valor | Aplicação |
|----------|-------|-----------|
| Área mínima de toque | **44 × 44 pt** (iOS HIG) / **48 × 48 dp** (Material) | Usar 48 como padrão: ícones do header, olho da senha, chips |
| Botão de ação principal | 48–52 pt de altura, largura total | "Entrar", "Aprovar", "Salvar" |
| Espaço entre alvos | ≥ 8 pt | Aprovar/Reprovar lado a lado com `gap-3` (12 pt) |
| Itens de lista | ≥ 64 pt de altura, área inteira tocável | Cards de proposta e equipamento |
| Zona do polegar | Ações frequentes no terço inferior | Barra de ações fixa no rodapé do detalhe; tab bar |
| Ações destrutivas | Longe da ação principal e sempre com confirmação | "Reprovar" à esquerda, "Sair" no fim do drawer |
| Ícones pequenos | `hitSlop` de 8–12 pt no `Pressable` | Ícone de sair (24 pt) no header |
| Feedback | Estado pressionado visível + háptico leve (`expo-haptics`) | Botões, sair, mudança de etapa |
| Texto de campo | `text-base` (16 pt) | Evita zoom automático no iOS e melhora leitura em campo |
| Teclado | Tipo adequado ao campo | `number-pad` para CPF, `email-address` para e-mail |
| Uso com luvas / sol | Alto contraste (preto sobre off-white), sem informação só por cor | Badges sempre com texto, não só cor |

---

## 7. Revisão com o time

| Data | Participantes | Resultado |
|------|---------------|-----------|
| _a preencher na Sprint Review_ | Time EASY | Aprovar ou pedir ajustes nas telas 3 e 4 antes da implementação |

Checklist da revisão:
- [ ] Engenheiro consegue achar e abrir uma proposta em até 3 toques a partir da Home
- [ ] Nenhum valor aparece para o perfil Engenheiro
- [ ] Todas as áreas de toque respeitam 44 pt
- [ ] Estados de carregamento, vazio, erro e sem conexão previstos
