# Definition of Ready (DoR) e Definition of Done (DoD)

> Padrões de qualidade do time EASY. Vale para todos os repositórios: `backend`, `frontend` (web), `app` (mobile) e `documentacao`.
> Issue de origem: #36.

## Por que ter DoR e DoD

- **DoR** responde: *"podemos começar?"*. Uma história só entra na sprint quando está pronta para ser desenvolvida sem idas e vindas.
- **DoD** responde: *"podemos dizer que acabou?"*. Um item só sai da coluna "Em revisão" quando cumpre todos os critérios. Sem DoD, o trabalho fica eternamente "quase pronto".

Os dois documentos são revisados na retrospectiva. Qualquer integrante pode propor mudanças por pull request neste arquivo.

---

## 1. Definition of Ready (DoR)

Uma história de usuário (US) ou tarefa está **pronta** quando:

| # | Critério | Como verificar |
|---|----------|----------------|
| R1 | Escrita no formato "Como **perfil**, quero **ação**, para **benefício**" | Texto da issue |
| R2 | Perfil afetado identificado (Admin, Comercial, Engenheiro ou cliente pelo link público) | Label ou texto da issue |
| R3 | Critérios de aceite escritos e testáveis (ver [template](#4-template-de-aceitação-de-user-story)) | Seção "Critérios de aceite" preenchida |
| R4 | Regras de negócio esclarecidas: o que acontece com valores, revisões e permissões | Dúvidas respondidas nos comentários |
| R5 | Design validado: tela existente ou wireframe aprovado ([Design System](../design-system/README.md), [wireframes mobile](../wireframes/mobile.md)) | Link para o wireframe ou print |
| R6 | Contrato da API definido quando houver integração (endpoint, verbo, corpo, resposta, erros) | Rascunho no Swagger ou na issue |
| R7 | Dependências mapeadas e desbloqueadas (outra US, migration, bucket S3, etc.) | Seção "Dependências" |
| R8 | Estimada pelo time (story points) e cabe em uma sprint (até 8 pontos; acima disso, quebrar) | Campo de estimativa |
| R9 | Labels aplicadas: repositório/área, prioridade e tipo | Issue no GitHub |

> Se faltar algum item, a história volta para o refinamento. O Scrum Master não puxa para a sprint uma história que não esteja pronta.

---

## 2. Definition of Done (DoD)

### 2.1 Critérios gerais (todos os itens)

| # | Critério |
|---|----------|
| D1 | Todos os critérios de aceite da história atendidos e demonstráveis |
| D2 | Código em branch própria, integrado por **pull request** na `main` |
| D3 | PR revisado e aprovado por **pelo menos 1 outro integrante** |
| D4 | Build e lint passando, sem erros de TypeScript ou de compilação |
| D5 | Testes automatizados criados ou atualizados para a regra alterada, e passando |
| D6 | Sem segredos no código (`.env`, chaves AWS, `JwtSettings__SecretKey`) |
| D7 | Documentação atualizada: README do repositório, Swagger ou este repositório, quando a mudança afeta uso, arquitetura ou contrato |
| D8 | Validado manualmente no ambiente local com `docker compose up` |
| D9 | Issue fechada pelo PR (`Closes #N`) e card movido para "Concluído" |

### 2.2 Checklist por tipo de tarefa

#### Backend (.NET 8 / EF Core / MySQL)

- [ ] Endpoints protegidos com `[Authorize]` e a política de perfil correta
- [ ] **Valores monetários** marcados com `[Money]` e ocultos para o Engenheiro (a API não inicia se faltar classificação)
- [ ] Migration criada com `dotnet ef migrations add` e testada sobre um banco com dados antigos
- [ ] Erros no formato padrão `{ "message": "..." }` (400 regra de negócio, 409 conflito)
- [ ] Datas gravadas em UTC
- [ ] Bateria e2e relevante passando (`./tests/e2e/run.sh legado|paineis|seguranca|trava`)
- [ ] Endpoint aparece corretamente no Swagger

#### Frontend Web (React + Vite + Tailwind + shadcn/ui)

- [ ] Usa componentes de `src/components/ui` e os tokens do [Design System](../design-system/README.md), sem cores fixas fora da paleta
- [ ] Rotas restritas protegidas com `ProtectedRoute` / `RequireRole`
- [ ] Estados de carregamento, vazio e erro tratados (skeleton, mensagem e toast)
- [ ] Formulários validados com `react-hook-form` + `zod`, com mensagens em português
- [ ] Testado em largura de 1280 px e 375 px
- [ ] `npm run lint`, `npm run build` e `npm test` passando

#### Mobile (Expo + Expo Router + HeroUI Native)

- [ ] Testado em Android **e** iOS (dispositivo ou Expo Go)
- [ ] Áreas de toque com no mínimo **44 × 44 pt** ([wireframes](../wireframes/mobile.md#6-considerações-de-toque))
- [ ] Token salvo apenas no `expo-secure-store`
- [ ] Comportamento sem conexão tratado (mensagem clara, sem travar a tela)
- [ ] Engenheiro não vê preços
- [ ] Teclado não cobre campos (`KeyboardAvoidingView` / `react-native-keyboard-controller`)
- [ ] Sem `console.log` esquecido

#### Documentação

- [ ] Escrita em português, revisada ortograficamente
- [ ] Diagramas em Mermaid ou draw.io versionados no repositório
- [ ] Links internos funcionando
- [ ] Coerente com o código atual (sem citar tecnologias que não são usadas)

#### Infraestrutura (AWS)

- [ ] Recurso criado com nome no padrão `easy-*`
- [ ] Security Groups com o mínimo de portas abertas
- [ ] Variáveis e segredos fora do repositório
- [ ] Passo a passo registrado em `diagrama-cloud-aws.md`

---

## 3. Checklist de validação no PR

Copie no corpo do pull request:

```markdown
## Checklist DoD
- [ ] Critérios de aceite atendidos
- [ ] Build, lint e testes passando
- [ ] Revisado por outro integrante
- [ ] Documentação atualizada (se aplicável)
- [ ] Sem segredos no código
- [ ] Checklist específico da área (backend / web / mobile / docs) conferido
Closes #
```

---

## 4. Template de aceitação de user story

```markdown
## US<NN> - <Título curto>

**Como** <perfil>,
**quero** <ação>,
**para** <benefício>.

### Critérios de aceite (Dado / Quando / Então)
1. **Dado** <contexto>, **quando** <ação>, **então** <resultado esperado>.
2. ...

### Regras de negócio
- ...

### Fora de escopo
- ...

### Design
- Link do wireframe / tela de referência

### Dependências
- #<issue>

### Estimativa
<pontos>

### Checklist DoR
- [ ] R1 a R9 conferidos
```

---

## 5. Exemplos de uso

### Exemplo 1: US08 - Status da proposta (Backend + Web + Mobile)

**Como** Comercial, **quero** aprovar ou reprovar uma proposta, **para** acompanhar quais negócios foram fechados.

Critérios de aceite:
1. **Dado** uma proposta com status *Emitida*, **quando** o Comercial clicar em "Aprovar", **então** o status muda para *Aprovada* e a data de decisão é registrada.
2. **Dado** que outra pessoa está editando a proposta, **quando** o Comercial tentar aprovar, **então** recebe o aviso de quem está editando e a ação é bloqueada (HTTP 409).
3. **Dado** uma proposta aprovada, **quando** outro usuário estiver com a listagem aberta, **então** a listagem é atualizada em tempo real (SignalR).
4. **Dado** um Engenheiro logado, **quando** abrir a proposta, **então** não vê os botões de aprovar/reprovar nem valores.

DoR: wireframe da tela de detalhes aprovado; contrato `POST /api/proposals/{id}/approve` e `POST /api/proposals/{id}/reject` definido; depende da trava de edição.
DoD: e2e `trava` e `seguranca` passando; badge de status usando as cores semânticas do Design System; PR revisado; issue fechada.

### Exemplo 2: Tarefa de documentação

**Tarefa:** atualizar o diagrama de banco após nova tabela `Laboratories`.
DoR: migration já mergeada no backend. DoD: `diagrama-banco-de-dados.md` atualizado, diagrama Mermaid renderizando no GitHub, PR revisado.

### Exemplo 3: História que **não** está pronta

> "Melhorar o dashboard."

Falha em R1 (sem perfil e benefício), R3 (sem critério testável) e R8 (não estimável). Volta para refinamento e é reescrita como, por exemplo, *"Como Comercial, quero ver a taxa de conversão do mês no painel, para acompanhar a meta"*.

---

## 6. Divulgação

- Este documento fica no repositório `documentacao` e é referenciado no template de PR de cada repositório.
- É apresentado na Sprint Planning e revisado na retrospectiva ao fim de cada sprint.
