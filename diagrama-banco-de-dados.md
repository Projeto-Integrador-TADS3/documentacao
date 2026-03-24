# Diagrama de Banco de Dados - Projeto EASY

## Visão Geral

Como a arquitetura é separada (Web/Mobile/Backend), o banco de dados é o ponto de verdade. O modelo abaixo é robusto o suficiente para o MVP, garantindo integridade dos dados.

## Modelo Entidade-Relacionamento

### 1. USERS (Usuários)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `name` | string | Nome completo do usuário |
| `email` | string (Único) | Email de acesso |
| `password_hash` | string | Senha criptografada |
| `role` | enum | ('admin', 'comercial', 'engenheiro') |

### 2. CLIENTS (Clientes)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `name` | string | Nome da empresa/cliente |
| `cnpj` | string (Único) | CNPJ |
| `email` | string | Email de contato |
| `phone` | string | Telefone |
| `address` | string | Endereço completo |

### 3. MANUFACTURERS (Fabricantes)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `name` | string | Nome do fabricante |

### 4. EQUIPMENTS (Equipamentos)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `name` | string | Nome do equipamento |
| `manufacturer_id` | FK | Referência para MANUFACTURERS |
| `model` | string | Modelo |
| `requirement` | string(40) | Requisito do equipamento (máx. 40 caracteres) |
| `scope` | text | Escopo detalhado (editor de texto rico) |
| `isActive` | boolean | Status ativo/inativo do equipamento |

### 5. SERVICES (Serviços)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `equipment_id` | FK | Referência para EQUIPMENTS |
| `description` | string | Descrição do serviço |
| `price` | Decimal | Preço do serviço |
| `deadline_days` | int | Prazo em dias |
| `type` | enum | ('Interno', 'Externo') |

### 6. PROPOSALS (Propostas)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `client_id` | FK | Referência para CLIENTS |
| `user_id` | FK | Usuário que criou |
| `status` | enum | ('Emitida', 'Aprovada', 'Reprovada') |
| `total_price` | Decimal | Valor total da proposta |
| `created_at` | timestamp | Data de criação |

### 7. PROPOSAL_SERVICES (Itens da Proposta)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | PK | Identificador único |
| `proposal_id` | FK | Referência para PROPOSALS |
| `service_id` | FK | Referência para SERVICES |
| `price_at_time` | Decimal | Preço no momento da proposta |

## Diagrama Visual (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ PROPOSALS : "cria"
    CLIENTS ||--o{ PROPOSALS : "recebe"
    MANUFACTURERS ||--o{ EQUIPMENTS : "fabrica"
    EQUIPMENTS ||--o{ SERVICES : "possui"
    SERVICES ||--o{ PROPOSAL_SERVICES : "é item de"
    PROPOSALS ||--o{ PROPOSAL_SERVICES : "contém"

    USERS {
        int id PK
        string name
        string email
        string password_hash
        string role
    }

    CLIENTS {
        int id PK
        string name
        string cnpj
        string phone
    }

    MANUFACTURERS {
        int id PK
        string name
    }

    EQUIPMENTS {
        int id PK
        string name
        int manufacturer_id FK
        string model
        string requirement
        text scope
        boolean isActive
    }

    SERVICES {
        int id PK
        int equipment_id FK
        string description
        float price
        int deadline_days
    }

    PROPOSALS {
        int id PK
        int client_id FK
        int user_id FK
        string status
        float total_price
    }

    PROPOSAL_SERVICES {
        int id PK
        int proposal_id FK
        int service_id FK
        float price_at_time
    }
```

## Recomendações Técnicas

*   **Banco:** PostgreSQL ou MySQL
*   **Backend:** Node.js (Express ou NestJS) ou C# (.NET)

---

## Hospedagem do Banco - AWS RDS

O banco de dados será hospedado no **Amazon RDS** (Relational Database Service):

| Vantagem | Descrição |
|----------|-----------|
| Backup Automático | Backups diários com retenção configurável |
| Alta Disponibilidade | Multi-AZ deployment para failover automático |
| Escalabilidade | Redimensionamento de CPU, RAM e armazenamento |
| Segurança | Encryption em repouso e em trânsito |
| Patch Management | Atualizações automáticas do motor do banco |

### Configuração Sugerida
*   **Motor:** PostgreSQL 15+ ou MySQL 8+
*   **Instância:** t3.micro (dev) / t3.medium (produção)
*   **Armazenamento:** 20-100 GB (provisionado IOPS)
*   **Backup:** Retenção de 7-30 dias
