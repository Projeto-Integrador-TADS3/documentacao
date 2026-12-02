# Diagrama de Banco de Dados - Projeto EASY

> Atualizado a partir das entidades e configurações do EF Core em `backend/Models` e `backend/Data/Configurations` (dezembro de 2026). Issue #33.

## Visão geral

- **SGBD:** MySQL 8, acessado pelo Entity Framework Core 8 (provedor Pomelo), com migrations aplicadas na inicialização da API.
- **Chaves:** todas as entidades herdam `BaseModel`: `Id` (GUID), `CreatedAt` e `UpdatedAt` (UTC).
- **Clientes** são a tabela `Companies` (entidade `CompanyModel`).
- **Propostas congeladas:** `Proposals`, `ProposalItems` e `ProposalServices` guardam uma cópia dos dados de cliente, contato, equipamento, tecnologia e serviço no momento da emissão (propostas antigas também guardam a análise crítica, hoje extinta) (colunas `Client*`, `Contact*`, `Equipment*`, `*AtTime`, `*Version`). As FKs para o catálogo servem apenas para rastreabilidade.
- **Fluxo de serviço:** o Engenheiro cadastra o serviço (equipamento, tecnologia, prazo, horas e tipo) e o Comercial só preenche a seção de preço. Se o equipamento for alterado dentro do serviço, nasce uma nova instância em `Equipments` com `SourceEquipmentId` apontando para a original.
- **Selo Anatel:** vem de `Equipments.IsAccredited`. Proposta com algum equipamento acreditado recebe o selo automaticamente nos entregáveis. Não há selo Inmetro.
- **Versionamento:** cadastros com coluna `Version` têm cada versão salva em `EntityVersions` (JSON).

## Diagrama entidade-relacionamento

```mermaid
erDiagram
    Users ||--o{ RefreshTokens : "possui"
    Users ||--o{ Proposals : "cria"

    Companies ||--o{ Contacts : "tem"
    Companies ||--o{ Proposals : "recebe"

    Manufacturers ||--o{ Equipments : "fabrica"
    Manufacturers ||--o{ ManufacturerModels : "tem modelos"
    ManufacturerModels |o--o{ Equipments : "modelo de"
    Equipments |o--o{ Equipments : "instância de"
    Equipments ||--o{ EquipmentTechnologies : "tem"
    Technologies ||--o{ EquipmentTechnologies : "catálogo de"
    Technologies ||--o{ Services : "tecnologia de"
    Equipments ||--o{ EquipmentPhotos : "tem"
    Equipments ||--o{ Services : "oferece"
    Services ||--o{ ServiceRoleHours : "detalha horas"

    Proposals ||--o{ ProposalItems : "contém"
    Proposals ||--o{ ProposalServices : "contém"
    Proposals ||--o{ ProposalEvents : "registra"
    Proposals ||--o| ProposalEditLocks : "travada por"
    Proposals |o--o| Proposals : "revisão anterior"
    ProposalItems ||--o{ ProposalServices : "agrupa"
    Equipments ||--o{ ProposalItems : "origem de"
    Services ||--o{ ProposalServices : "origem de"
    Laboratories |o--o{ Proposals : "executa"
    CertificationBodies |o--o{ Proposals : "certifica"

    Users {
        guid Id PK
        string Name
        string Email UK
        string Cpf UK
        string PasswordHash
        enum Role "Admin | Comercial | Engenheiro"
    }
    RefreshTokens {
        guid Id PK
        guid UserId FK
        string TokenHash
        datetime ExpiresAt
        datetime RevokedAt
        string ReplacedByToken
    }
    Companies {
        guid Id PK
        string Name
        string TradeName
        string Cnpj UK
        string StateRegistration
        string Email
        string Phone
        string City
        string State
        string DefaultPaymentTerms
        int Version
    }
    Contacts {
        guid Id PK
        guid CompanyId FK
        string Name
        string Email
        string Phone
        string Role
    }
    Manufacturers {
        guid Id PK
        string Name
        int Version
    }
    ManufacturerModels {
        guid Id PK
        guid ManufacturerId FK
        string Name "único por fabricante"
    }
    Technologies {
        guid Id PK
        string Name UK
    }
    Equipments {
        guid Id PK
        string Name
        guid ManufacturerId FK
        guid ManufacturerModelId FK
        string Model "cópia do nome do modelo"
        enum Type "Ensaio | Calibracao"
        bool IsAccredited
        guid SourceEquipmentId FK
        bool IsActive
        int Version
    }
    EquipmentTechnologies {
        guid Id PK
        guid EquipmentId FK
        guid TechnologyId FK
        string Name "cópia do catálogo"
        text Description "escopo da tecnologia"
    }
    EquipmentPhotos {
        guid Id PK
        guid EquipmentId FK
        string S3Key UK
        string ContentType
        long SizeBytes
        bool IsPrimary
        int Order
        bool IsDeleted
    }
    Services {
        guid Id PK
        guid EquipmentId FK
        guid TechnologyId FK
        decimal EngineerHours
        decimal TechnicianHours
        decimal Price
        decimal BasePrice
        decimal FinancialPrice
        decimal CommercialPrice
        int DeadlineDays
        enum Type "Interno | Externo"
        int Version
    }
    ServiceRoleHours {
        guid Id PK
        guid ServiceId FK
        string Role
        decimal Hours
        decimal HourlyRate
    }
    Proposals {
        guid Id PK
        string Code
        int Revision
        guid CompanyId FK
        guid UserId FK
        guid ContactId
        guid PreviousRevisionId FK
        guid SupersededByProposalId
        enum Status "Emitida | Aprovada | Reprovada"
        enum Stage "EmAnalise | AguardandoCliente | EmExecucao | Concluida"
        string ClientName "snapshot"
        string ClientCnpj "snapshot"
        guid LaboratoryId FK
        guid CertificationBodyId FK
        decimal TotalPrice
        decimal DiscountAmount
        decimal FinalPrice
        int MaxDeadlineDays
        datetime ExpectedDeliveryAt
        datetime DecidedAt
    }
    ProposalItems {
        guid Id PK
        guid ProposalId FK
        int Order
        guid EquipmentId FK
        int EquipmentVersion
        string EquipmentName "snapshot"
        string TechnologyName "snapshot"
        string CriticalAnalysisTitle "snapshot"
        decimal EngineerHours
        decimal TechnicianHours
        int EquipmentQuantity
        int SampleQuantity
        decimal Subtotal
    }
    ProposalServices {
        guid Id PK
        guid ProposalId FK
        guid ProposalItemId FK
        guid ServiceId FK
        int ServiceVersion
        string Description "snapshot"
        enum Type
        int DeadlineDays
        decimal PriceAtTime
        int Quantity
        decimal LineTotal
        json RoleHoursJson
    }
    ProposalEvents {
        guid Id PK
        guid ProposalId FK
        enum Type
        string FromValue
        string ToValue
        guid UserId
        string UserName
    }
    ProposalEditLocks {
        guid Id PK
        string Code
        guid ProposalId FK
        guid UserId
        string UserName
        datetime AcquiredAt
        datetime ExpiresAt
    }
    Laboratories {
        guid Id PK
        string Name UK
        bool IsActive
    }
    CertificationBodies {
        guid Id PK
        string Name UK
        enum Type
        string Email
        string Phone
        bool IsActive
        int Version
    }
```

### Tabelas de apoio (sem relacionamento por FK)

```mermaid
erDiagram
    EntityVersions {
        guid Id PK
        string EntityName
        guid EntityId
        int Version
        json SnapshotJson
        guid ChangedByUserId
        string ChangedByUserName
        datetime ChangedAt
    }
    AuditLogs {
        guid Id PK
        string EntityName
        guid EntityId
        enum Action
        string PropertyName
        string OldValue
        string NewValue
        guid ChangedByUserId
        datetime ChangedAt
    }
    ProposalSequences {
        guid Id PK
        int Year
        int LastSequence
        long Version "concorrência otimista"
    }
```

## Dicionário resumido

| Tabela | Entidade | Descrição |
|--------|----------|-----------|
| `Users` | `UserModel` | Usuários e perfil de acesso |
| `RefreshTokens` | `RefreshToken` | Refresh tokens (hash), com rotação e revogação |
| `Companies` | `CompanyModel` | Clientes (empresas), CNPJ único |
| `Contacts` | `ContactModel` | Contatos de cada cliente |
| `Manufacturers` | `ManufacturerModel` | Fabricantes de equipamentos |
| `Equipments` | `EquipmentModel` | Catálogo de equipamentos: tipo (Ensaio/Calibração), acreditado e instância de origem |
| `ManufacturerModels` | `ManufacturerModelEntry` | Modelos de cada fabricante, sugeridos no cadastro |
| `Technologies` | `TechnologyModel` | Catálogo de tecnologias (nome único) |
| `EquipmentTechnologies` | `EquipmentTechnologyModel` | Tecnologias de cada equipamento, com o escopo de cada uma |
| `EquipmentPhotos` | `EquipmentPhotoModel` | Metadados das fotos; o arquivo fica no S3 (`S3Key`) |
| `Services` | `ServiceModel` | Serviço = equipamento + tecnologia + tipo, com prazo, horas de engenheiro/técnico e preços. A identificação é "Ensaio (ou Calibração) de {tecnologia} — {equipamento}" |
| `ServiceRoleHours` | `ServiceRoleHourModel` | Horas e valor-hora por função em cada serviço |
| `Proposals` | `ProposalModel` | Proposta (cabeçalho), com snapshot do cliente, condições comerciais e revisões |
| `ProposalItems` | `ProposalItemModel` | Itens: equipamento + tecnologia + quantidades, com snapshot |
| `ProposalServices` | `ProposalServiceModel` | Serviços de cada item, com preços congelados |
| `ProposalEvents` | `ProposalEventModel` | Linha do tempo (criação, revisão, status, etapa) |
| `ProposalEditLocks` | `ProposalEditLockModel` | Trava de edição com expiração |
| `ProposalSequences` | `ProposalSequenceModel` | Numeração anual dos códigos de proposta |
| `Laboratories` | `LaboratoryModel` | Laboratórios executores |
| `CertificationBodies` | `CertificationBodyModel` | Organismos de certificação |
| `EntityVersions` | `EntityVersionModel` | Histórico de versões dos cadastros (JSON) |
| `AuditLogs` | `AuditLogModel` | Auditoria de alterações por campo |

## Regras de cálculo

- `ProposalItems.Subtotal` = soma dos serviços do item × `EquipmentQuantity`.
- `Proposals.TotalPrice` = soma dos subtotais; `FinalPrice` = `TotalPrice` − `DiscountAmount` (desconto percentual ou em valor, `DiscountType`).
- `Proposals.MaxDeadlineDays` = maior prazo entre os serviços.
- `ProposalItems.EngineerHours` e `TechnicianHours` = soma das horas dos serviços do item.
- Código da proposta gerado por `ProposalCodeGenerator` a partir de `ProposalSequences` (`v{ano}-{número}-serv-crv`).
