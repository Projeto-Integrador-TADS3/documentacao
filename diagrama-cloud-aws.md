# Diagrama de Cloud AWS - Projeto EASY

## Visão Geral da Infraestrutura

Arquitetura AWS completa com VPC, subnets públicas/privadas em duas Availability Zones, EC2 (API .NET C# + Frontend React/Vite servido pelo Nginx), RDS (MySQL 8 com Multi-AZ) e S3.

> **Diagrama Visual:** Abra o arquivo `diagrama-cloud-aws.drawio` no [draw.io](https://app.diagrams.net) para visualizar o diagrama com layout e cores adequadas.

---

## Diagrama Simplificado

```mermaid
flowchart LR
    WEB["Web React + Vite"]
    MOB["Mobile Expo"]
    EC2["EC2\nAPI .NET C#\nFrontend Nginx (SPA)"]
    RDS["RDS\nMySQL 8"]
    S3["S3\nArquivos"]

    WEB -->|"HTTPS"| EC2
    MOB -->|"HTTPS"| EC2
    EC2 -->|"SQL :3306"| RDS
    EC2 -->|"SDK"| S3
```

---

## Componentes Detalhados

### 1. VPC - Virtual Private Cloud

| Propriedade | Valor |
|-------------|-------|
| **Nome** | `easy-vpc` |
| **CIDR** | `10.0.0.0/16` — 65.536 endereços IP |
| **Região** | `us-east-1` (Norte da Virgínia) |
| **DNS Hostnames** | Habilitado |
| **Internet Gateway** | `igw-easy` |

### 2. Subnets

| Subnet | CIDR | Tipo | AZ | Finalidade |
|--------|------|------|----|------------|
| `easy-sub-pub-a` | 10.0.1.0/24 | Pública | us-east-1a | EC2 — API + Frontend |
| `easy-sub-pub-b` | 10.0.2.0/24 | Pública | us-east-1b | EC2 Standby |
| `easy-sub-priv-a` | 10.0.3.0/24 | Privada | us-east-1a | RDS Primary |
| `easy-sub-priv-b` | 10.0.4.0/24 | Privada | us-east-1b | RDS Standby (Multi-AZ) |

### 3. EC2 - Elastic Compute Cloud

| Propriedade | Valor |
|-------------|-------|
| **Instância** | t3.small — 2 vCPU, 2 GB RAM |
| **SO** | Ubuntu 22.04 LTS |
| **Armazenamento** | 30 GB gp3 |
| **IP Público** | Elastic IP |

**Serviços na Instância:**

| Serviço | Porta | Descrição |
|---------|-------|-----------|
| Nginx | 80 / 443 | Reverse proxy, SSL/TLS e arquivos estáticos do front-end (build do Vite) |
| .NET API | 5000 | Backend REST API (C#) |
| systemd | — | Gerenciamento de processos e serviços |

### 4. RDS - Relational Database Service

| Propriedade | Valor |
|-------------|-------|
| **Motor** | MySQL 8.0 |
| **Instância** | t3.micro — 1 vCPU, 1 GB RAM |
| **Storage** | 20 GB gp3 (provisioned IOPS) |
| **Multi-AZ** | Sim — Failover automático para Standby |
| **Backup** | Retenção de 7 dias, backup automático diário |
| **Encryption** | AES-256 em repouso |
| **Porta** | 3306 |

### 5. S3 - Simple Storage Service

| Propriedade | Valor |
|-------------|-------|
| **Bucket** | `easy-prod-assets` |
| **Região** | us-east-1 |
| **Acesso** | Privado — acesso via Presigned URLs geradas pela API |
| **Versionamento** | Habilitado |
| **CORS** | Configurado para domínio da aplicação |

**Estrutura de Pastas:**
```
easy-prod-assets/
├── equipamentos/     → fotos de equipamentos
├── clientes/         → logos de clientes
└── propostas/        → documentos PDF de propostas
```

---

## Security Groups

### SG-Web (EC2)

| Direção | Porta | Origem | Descrição |
|---------|-------|--------|-----------|
| Inbound | 80 | 0.0.0.0/0 | HTTP |
| Inbound | 443 | 0.0.0.0/0 | HTTPS |
| Inbound | 22 | IP do administrador | SSH (acesso restrito) |
| Outbound | All | 0.0.0.0/0 | Tráfego de saída liberado |

### SG-Database (RDS)

| Direção | Porta | Origem | Descrição |
|---------|-------|--------|-----------|
| Inbound | 3306 | SG-Web | Acesso restrito à EC2 |
| Outbound | All | 0.0.0.0/0 | Patches e atualizações do motor |

---

## Route Tables

### Public Route Table

| Destino | Target |
|---------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | igw-easy (Internet Gateway) |

**Subnets associadas:** easy-sub-pub-a, easy-sub-pub-b

### Private Route Table

| Destino | Target |
|---------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

**Subnets associadas:** easy-sub-priv-a, easy-sub-priv-b

---

## Estimativa de Custos — Mensal

| Serviço | Configuração | Custo Estimado (USD) |
|---------|-------------|---------------------|
| EC2 | t3.small On-Demand | $15,00 |
| RDS | t3.micro + Multi-AZ | $26,00 |
| S3 | ~5 GB storage + requisições | $0,15 |
| NAT Gateway | 1 instância + processamento de dados | $32,00 |
| Elastic IP | 1 IP anexado à EC2 | $0,00 |
| Data Transfer | Tráfego estimado | $3,00 |
| **Total estimado** | | **~$76,15/mês** |
