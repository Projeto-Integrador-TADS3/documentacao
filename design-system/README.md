# Design System EASY

> Base visual compartilhada pelo **front-end web** (React + Vite + Tailwind CSS + shadcn/ui) e pelo **app mobile** (Expo + HeroUI Native + Uniwind/Tailwind v4).
> Issue de origem: #30.

Este documento descreve os tokens e componentes **que já estão implementados** no código. A fonte da verdade é:

| Plataforma | Arquivo |
|------------|---------|
| Web | `frontend/easy-web/src/index.css` (variáveis CSS) e `frontend/easy-web/tailwind.config.ts` |
| Web | `frontend/easy-web/src/components/ui/*` (componentes shadcn/ui) |
| Web | `frontend/easy-web/src/lib/dashboard-metrics.ts` (cores de status e etapa) |
| Mobile | `app/global.css` (tema do HeroUI Native) |
| Tokens exportados | [`tokens.json`](tokens.json) e [`tokens.css`](tokens.css) neste diretório |

---

## 1. Princípios

1. **Sóbrio e técnico.** O público é engenharia e comercial de laboratórios. Preto sobre um fundo off-white quente, sem cores decorativas.
2. **Cor tem significado.** Cor só aparece para comunicar estado (aprovada, atrasada, erro). Nunca como enfeite.
3. **Densidade no web, toque no mobile.** O web prioriza tabelas e formulários densos; o mobile prioriza áreas de toque grandes.
4. **Acessível.** Contraste mínimo AA (4.5:1) para texto; foco sempre visível (`ring`).

---

## 2. Paleta de cores

As cores são definidas em HSL como variáveis CSS e consumidas pelo Tailwind (`bg-primary`, `text-muted-foreground`...). Assim o tema escuro é só uma troca de variáveis na classe `.dark`.

### 2.1 Cores de marca e superfície

| Token | Uso | Claro (HSL) | Claro (HEX) | Escuro (HSL) |
|-------|-----|-------------|-------------|--------------|
| `--background` | Fundo da página | `40 20% 97%` | `#F9F8F6` | `0 0% 7%` |
| `--foreground` | Texto principal | `0 0% 0%` | `#000000` | `40 20% 97%` |
| `--card` | Fundo de cartões | `40 20% 97%` | `#F9F8F6` | `0 0% 10%` |
| `--primary` | Ação principal, botões, links | `0 0% 0%` | `#000000` | `40 20% 97%` |
| `--primary-foreground` | Texto sobre primary | `40 20% 97%` | `#F9F8F6` | `0 0% 0%` |
| `--secondary` | Ação secundária | `40 20% 97%` | `#F9F8F6` | `0 0% 15%` |
| `--secondary-foreground` | Texto sobre secondary | `0 0% 0%` | `#000000` | `40 20% 97%` |
| `--muted` | Fundos neutros, skeleton | `0 0% 90%` | `#E6E6E6` | `0 0% 20%` |
| `--muted-foreground` | Texto auxiliar, placeholders | `0 0% 56%` | `#8F8F8F` | `0 0% 60%` |
| `--accent` | Hover de itens, linhas selecionadas | `40 20% 94%` | `#F3F1EC` | `0 0% 15%` |
| `--border` / `--input` | Bordas e campos | `0 0% 88%` | `#E0E0E0` | `0 0% 20%` |
| `--ring` | Anel de foco | `0 0% 0%` | `#000000` | `40 20% 97%` |

### 2.2 Cores semânticas

| Papel | Token | Base (HEX) | Fundo suave | Texto | Borda | Onde aparece |
|-------|-------|-----------|-------------|-------|-------|--------------|
| **Primary** | `--primary` | `#000000` | `accent` | `primary-foreground` | `border` | Botão principal, links |
| **Secondary** | `--secondary` | `#F9F8F6` | `muted` | `foreground` | `border` | Botão secundário |
| **Success** | `--success` | `#10B981` (emerald-500) | `emerald-50` | `emerald-700` | `emerald-200` | Proposta *Aprovada*, etapa *Concluída*, salvo com sucesso |
| **Danger** | `--destructive` | `hsl(0 60% 60%)` ≈ `#D65C5C`; gráficos `#EF4444` | `red-50` | `red-600` | `red-200` | Proposta *Reprovada*, erros, excluir |
| **Warning** | `--warning` | `#F59E0B` (amber-500) | `amber-50` | `amber-700` | `amber-300` | Proposta *Emitida*, *Aguardando cliente*, prazos próximos |
| **Info** | `--info` | `#2563EB` (blue-600) | `blue-50` | `blue-700` | `blue-200` | Etapa *Em execução*, avisos neutros |
| **Neutral** | `--neutral` | `#64748B` (slate-500) | `muted` | `muted-foreground` | `border` | Etapa *Em análise* |

> `--success`, `--warning`, `--info` e `--neutral` estão hoje como classes do Tailwind espalhadas no código (`bg-emerald-50 text-emerald-700`...) e como HEX em `dashboard-metrics.ts`. O arquivo [`tokens.css`](tokens.css) já traz essas variáveis prontas para centralizar o uso.

### 2.3 Mapeamento de status e etapas da proposta

Use sempre o mesmo mapeamento nas três plataformas.

| Domínio | Valor (enum backend) | Rótulo | Cor |
|---------|----------------------|--------|-----|
| `ProposalStatus` | 1 | Emitida | Warning `#F59E0B` |
| `ProposalStatus` | 2 | Aprovada | Success `#10B981` |
| `ProposalStatus` | 3 | Reprovada | Danger `#EF4444` |
| `ProposalStage` | 1 | Em análise | Neutral `#64748B` |
| `ProposalStage` | 2 | Aguardando cliente | Warning `#F59E0B` |
| `ProposalStage` | 3 | Em execução | Info `#2563EB` |
| `ProposalStage` | 4 | Concluída | Success `#10B981` |

---

## 3. Tipografia

| Papel | Família | Pesos carregados | Onde |
|-------|---------|------------------|------|
| Títulos (`h1`–`h6`, `font-heading`) | **Montserrat** | 400, 500, 600, 700 | Títulos de página, cards, diálogos |
| Corpo (`font-body`) | **Inter** | 400, 500 | Texto, tabelas, formulários |
| Mobile | Fonte do sistema (San Francisco / Roboto) | 400–700 | App, para melhor renderização nativa |

As fontes são carregadas do Google Fonts em `index.css`.

### 3.1 Escala

Segue a escala padrão do Tailwind (base 16 px).

| Token | Tamanho / altura de linha | Peso típico | Uso |
|-------|---------------------------|-------------|-----|
| `text-xs` | 12 / 16 px | 400–600 | Badges, legendas, hints |
| `text-sm` | 14 / 20 px | 400–500 | Corpo no web, botões, labels, tabelas |
| `text-base` | 16 / 24 px | 400 | Campos no mobile (evita zoom no iOS), corpo do mobile |
| `text-lg` | 18 / 28 px | 600 | Subtítulos |
| `text-xl` | 20 / 28 px | 700 | Números de KPI no mobile |
| `text-2xl` | 24 / 32 px | 600–700 | Título de card (`CardTitle`), título de tela no mobile |
| `text-3xl` | 30 / 36 px | 700 | Título de login, título de página |

Pesos: `font-normal` 400, `font-medium` 500, `font-semibold` 600, `font-bold` 700.

---

## 4. Espaçamentos

Escala de **4 px** do Tailwind. Use apenas estes passos:

| Token | px | Uso |
|-------|----|-----|
| `1` | 4 | Ícone e texto colados |
| `1.5` | 6 | Espaço interno do `CardHeader` |
| `2` | 8 | Gap entre ícone e rótulo de botão |
| `3` | 12 | Padding horizontal de input, itens de lista |
| `4` | 16 | Padding de tela no mobile, gap de formulário |
| `6` | 24 | Padding de card (`p-6`) |
| `8` | 32 | Padding do container web, separação de seções |
| `12` | 48 | Espaço entre blocos grandes |

**Raio de borda:** `--radius: 0.75rem` (12 px) → `rounded-lg` 12 px, `rounded-md` 10 px, `rounded-sm` 8 px, `rounded-full` para badges e avatares.

**Container web:** centralizado, `padding: 2rem`, largura máxima 1400 px.

**Sombras:** apenas `shadow-sm` em cards. Hierarquia vem de borda e espaço, não de sombra.

---

## 5. Componentes base

### 5.1 Button

Arquivo: `src/components/ui/button.tsx` (variantes com `class-variance-authority`).

| Variante | Visual | Quando usar |
|----------|--------|-------------|
| `default` | Fundo preto, texto off-white | Ação principal da tela (uma por tela): "Salvar", "Emitir proposta" |
| `secondary` | Fundo off-white | Ação secundária ao lado da principal |
| `outline` | Borda, fundo transparente | Filtros, "Cancelar", ações em toolbars |
| `ghost` | Sem borda, só hover | Ações em linhas de tabela, ícones |
| `destructive` | Fundo vermelho | Excluir, reprovar (sempre com confirmação em `AlertDialog`) |
| `link` | Texto sublinhado no hover | Navegação inline |

| Tamanho | Altura | Padding |
|---------|--------|---------|
| `sm` | 36 px (`h-9`) | `px-3` |
| `default` | 40 px (`h-10`) | `px-4` |
| `lg` | 44 px (`h-11`) | `px-8` |
| `icon` | 40 × 40 px | — |

Estados: foco com `ring-2 ring-ring ring-offset-2`; desabilitado com `opacity-50` e sem eventos; ícones `lucide-react` em 16 px.

```tsx
<Button>Salvar</Button>
<Button variant="outline" size="sm"><Filter /> Filtros</Button>
<Button variant="destructive">Excluir</Button>
```

No **mobile**, o botão principal tem no mínimo 48 px de altura, largura total e texto `text-base font-semibold` (ex.: "Entrar" na tela de login).

### 5.2 Input

Arquivo: `src/components/ui/input.tsx`. Sempre acompanhado de `Label` e, em formulários, de `FormMessage` (`react-hook-form` + `zod`).

- Altura 40 px (`h-10`), `rounded-md`, borda `--input`, fundo `--background`.
- Padding `px-3 py-2`; texto `text-base` no mobile e `md:text-sm` no desktop.
- Placeholder em `--muted-foreground`.
- Foco: `ring-2` preto. Erro: mensagem em `text-destructive` abaixo do campo, `text-sm`.
- Desabilitado: `opacity-50`, `cursor-not-allowed`.

Mobile: `TextField` + `Input` + `Label` + `FieldError` do HeroUI Native, com máscara (ex.: CPF `000.000.000-00` no login).

```tsx
<Label htmlFor="cnpj">CNPJ</Label>
<Input id="cnpj" placeholder="00.000.000/0000-00" />
```

### 5.3 Card

Arquivo: `src/components/ui/card.tsx`. Composto por `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent` e `CardFooter`.

- `rounded-lg` (12 px), `border`, `bg-card`, `shadow-sm`.
- `CardHeader` e `CardContent` com `p-6`; título `text-2xl font-semibold`.
- Uso: KPIs do painel, blocos do detalhe da proposta, formulários agrupados.

Mobile: cartões de KPI do painel (rótulo `text-xs` em `muted-foreground`, valor `text-xl font-bold`) e cartões de equipamento na lista.

### 5.4 Badge

Arquivo: `src/components/ui/badge.tsx`.

- `rounded-full`, `px-2.5 py-0.5`, `text-xs font-semibold`.
- Variantes nativas: `default`, `secondary`, `destructive`, `outline`.
- **Badges de status** usam a combinação "fundo suave + texto forte + borda" da seção 2.2:

```tsx
<Badge variant="outline" className="border-emerald-200 bg-emerald-50 text-emerald-700">Aprovada</Badge>
<Badge variant="outline" className="border-amber-300 bg-amber-50 text-amber-700">Emitida</Badge>
<Badge variant="outline" className="border-red-200 bg-red-50 text-red-600">Reprovada</Badge>
```

Recomendação: adicionar as variantes `success`, `warning` e `info` ao `badgeVariants` usando os tokens de [`tokens.css`](tokens.css), para eliminar as classes repetidas.

### 5.5 Outros componentes disponíveis

O web inclui o catálogo completo do shadcn/ui em `src/components/ui`: `Dialog`, `AlertDialog`, `Select`, `Tabs`, `Table`, `Tooltip`, `Popover`, `Command` (combobox), `Calendar`, `Sheet`, `Skeleton`, `Toast`/`Sonner`, `Sidebar`, `Chart` (Recharts), entre outros. Componentes de domínio construídos sobre eles: `FormCombobox`, `ProposalItemsBuilder`, `RichTextEditor`, `ProposalFiltersBar`, `DashboardUI`.

---

## 6. Ícones

- Web: [`lucide-react`](https://lucide.dev), 16 px dentro de botões, 20–24 px em navegação.
- Mobile: `@expo/vector-icons` (Ionicons), 22–24 px. Ex.: `construct-outline` (Equipamentos), `shield-checkmark-outline` (Análises Críticas), `log-out-outline` (Sair).

---

## 7. Tokens de design exportados

| Arquivo | Formato | Uso |
|---------|---------|-----|
| [`tokens.json`](tokens.json) | JSON no formato *Design Tokens* (W3C) | Importar no Figma (plugin *Tokens Studio*) ou gerar outros formatos |
| [`tokens.css`](tokens.css) | Variáveis CSS (claro e escuro) | Colar em `index.css` do web ou em `global.css` do app |

### 7.1 Configuração no Tailwind

As variáveis de marca já estão configuradas em `tailwind.config.ts`. Para adicionar as semânticas:

```ts
// tailwind.config.ts → theme.extend.colors
success: { DEFAULT: "hsl(var(--success))", foreground: "hsl(var(--success-foreground))" },
warning: { DEFAULT: "hsl(var(--warning))", foreground: "hsl(var(--warning-foreground))" },
info:    { DEFAULT: "hsl(var(--info))",    foreground: "hsl(var(--info-foreground))" },
```

No mobile (Tailwind v4 + Uniwind), as mesmas variáveis vão em `global.css` dentro de `@theme`.

---

## 8. Figma

Não há arquivo Figma oficial. Para criar um, importe `tokens.json` com o plugin **Tokens Studio for Figma** e use os componentes do kit *shadcn/ui* da comunidade, que é o mesmo conjunto usado no web.
