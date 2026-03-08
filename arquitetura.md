# Arquitetura - Projeto EASY

## O que é o Sistema EASY?

### Visão do Negócio

O **EASY** é uma solução de gestão de propostas comerciais para empresas de engenharia (calibração e ensaios). O objetivo é centralizar o conhecimento técnico e agilizar o processo de vendas.

Ele substitui planilhas dispersas por uma plataforma integrada onde o comercial consegue montar propostas técnicas com "carrinho de compras", puxando dados já preenchidos pela engenharia.

---

## Arquitetura da Solução

O sistema é **Multi-plataforma**, com separação clara de responsabilidades:

### Frontend Web (Next.js)
**Foco:** Administração e Cadastro

*   Interface mais rica para digitação de dados complexos
*   Telas: Equipamentos, Serviços, Relatórios, Gestão de Usuários
*   Ideal para trabalho administrativo no escritório

### Frontend Mobile (Expo)
**Foco:** Mobilidade e Operação

*   Para o engenheiro/comercial usar em campo
*   Funcionalidades: Consultar propostas, criar pedidos rápidos, atualizar status
*   Ideal para trabalho externo

### Backend (API)
**Foco:** Cérebro do Sistema

*   Banco de dados único e centralizado
*   Regras de negócio compartilhadas
*   Serve dados tanto para Web quanto para Mobile

---

## Funcionamento - Fluxo Principal

```
1. ADMIN (Web)
   Cadastra Engenheiros, Clientes e o Catálogo de Serviços (Preço/Prazo)

2. COMERCIAL (Web/Mobile)
   Abre uma "Nova Proposta", seleciona o Cliente

3. MONTAGEM
   Adiciona os serviços desejados. O sistema calcula o Total

4. GESTÃO
   A proposta é salva e seu status (Aprovada/Reprovada) é atualizado
   em tempo real, visível tanto no Web quanto no Mobile
```

---

## Stack Tecnológico

### Backend
*   **Node.js** (Express ou NestJS) ou **C# (.NET)**
*   Recomendação: Node.js pela facilidade de integração com Front e Mobile (mesma linguagem base)

### Frontend Web (Next.js)
*   *Server Side Rendering* para listagens de propostas (melhor performance)
*   *Client Components* para formulários dinâmicos

### Mobile (Expo)
*   Focar em usabilidade
*   Telas simples, botões grandes para ações em campo

### Banco de Dados
*   PostgreSQL ou MySQL

---

## Infraestrutura AWS

O sistema será hospedado na Amazon Web Services (AWS) utilizando os seguintes serviços:

### EC2 (Elastic Compute Cloud)
*   Hospedagem do servidor Backend (API)
*   Executa o servidor Node.js ou .NET
*   Acessível via REST APIs para Frontend Web e Mobile

### RDS (Relational Database Service)
*   Banco de dados gerenciado (PostgreSQL ou MySQL)
*   Backups automáticos
*   Escalabilidade e alta disponibilidade

### S3 (Simple Storage Service)
*   Armazenamento de imagens e arquivos estáticos
*   Fotos de equipamentos, logotipos de clientes, documentos de propostas

### Arquitetura de Deploy

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Next.js   │────▶│     EC2     │────▶│     RDS     │
│   (Web)     │     │   (API)     │     │  (Database) │
└─────────────┘     └─────────────┘     └─────────────┘
                            │
┌─────────────┐            │
│   Expo      │────────────▶
│  (Mobile)   │
└─────────────┘         ┌─────────────┐
                        │     S3      │
                        │  (Imagens)  │
                        └─────────────┘
```
