<div align="center">

# MenuFaz

### Plataforma comercial para food service, delivery e operação de loja
### *Business platform for food service, delivery and store operations*

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Produto em desenvolvimento ativo • Código-fonte privado**  
*Actively developed product • Private source code*

</div>

---

## 🇧🇷 Sobre o projeto

O **MenuFaz** é uma plataforma comercial criada para centralizar a operação de estabelecimentos de alimentação em um único ecossistema.

O projeto nasceu para resolver problemas reais de operação: receber pedidos, controlar vendas, trabalhar com balcão, mesas e comandas, organizar entregas, acompanhar financeiro, estoque e relatórios e integrar diferentes dispositivos usados no atendimento.

Este repositório é uma **vitrine pública do projeto**. O código-fonte principal permanece privado por se tratar de um produto em desenvolvimento e operação.

## 🇺🇸 About the project

**MenuFaz** is a business platform designed to centralize food-service operations in a single ecosystem.

It was built around real operational needs: order management, point of sale, counter sales, tables and tabs, deliveries, financial workflows, inventory, reporting and device integrations.

This repository is a **public project showcase**. The production source code remains private because MenuFaz is an actively developed commercial product.

---

## Principais áreas / Core areas

| Área | Visão geral |
|---|---|
| **Delivery** | Fluxo de pedidos e operação de entregas |
| **Balcão / POS** | Venda rápida no local com fluxo próprio de pagamento |
| **Mesas e comandas** | Gestão de consumo, fechamento e formas de pagamento |
| **Produtos** | Catálogo, opções, adicionais e produtos configuráveis |
| **Estoque** | Controle de estoque e suporte a ficha técnica |
| **Financeiro** | Registro e acompanhamento dos fluxos financeiros da operação |
| **Relatórios** | Indicadores operacionais e exportação de dados |
| **Entregadores** | Operação com entregadores fixos e freelancers |
| **Impressão** | Integração do fluxo operacional com impressão de pedidos |
| **Dispositivos** | Integração com tablets e outros equipamentos usados na operação |

---

## Arquitetura / Architecture

```mermaid
flowchart LR
    A[Cliente / Customer] --> F[Frontend React]
    B[Operador / Store staff] --> F
    C[Tablet / POS] --> API[Node.js API]
    F --> API
    API --> DB[(PostgreSQL)]
    API --> INT[Integrações / Integrations]
    API --> PRINT[Impressão / Printing]
    D[Caddy / HTTPS] --> F
    D --> API
    DEPLOY[Docker Compose] --> D
    DEPLOY --> F
    DEPLOY --> API
    DEPLOY --> DB
```

A aplicação utiliza frontend web em **React**, backend em **Node.js/Express**, banco **PostgreSQL** e infraestrutura baseada em **Docker**, com proxy HTTPS via **Caddy**.

*The application uses a React web frontend, a Node.js/Express API, PostgreSQL and a Docker-based deployment architecture with Caddy handling HTTPS and reverse proxying.*

---

## Stack principal / Main stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### Backend e dados

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### Infraestrutura

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Engenharia do produto / Product engineering

O desenvolvimento do MenuFaz envolve mais do que telas e CRUDs. Algumas das preocupações técnicas do projeto incluem:

- autenticação e autorização de usuários e dispositivos;
- isolamento dos dados por empresa/loja;
- idempotência em fluxos sensíveis;
- regras de negócio validadas no backend;
- integração entre web, tablets e dispositivos de operação;
- implantação containerizada;
- HTTPS e proxy reverso;
- compatibilidade progressiva durante migrações de dispositivos;
- observabilidade e rotinas operacionais de produção.

*MenuFaz engineering goes beyond UI and CRUD flows, covering authentication, tenant isolation, idempotency, server-side business rules, device integrations, containerized deployment, HTTPS, backward-compatible migrations and production operations.*

---

## Alguns fluxos implementados / Selected implemented flows

### Balcão / Counter POS

Venda rápida no local, produtos simples ou configuráveis, múltiplas formas de pagamento, cálculo de troco e integração com impressão.

*Fast counter sales with configurable products, multiple payment methods, change calculation and printing integration.*

### Mesas e comandas / Tables & tabs

Controle de consumo e fechamento, preservando a separação correta entre recebimentos financeiros e vendas.

*Table and tab management with proper separation between financial receipts and actual sales.*

### Relatórios / Reports

Centralização de informações operacionais com filtros e exportação para formatos como PDF, XLSX e CSV.

*Operational reporting with filters and exports to formats such as PDF, XLSX and CSV.*

### Entregadores / Couriers

Fluxos para entregadores fixos e freelancers, regras de elegibilidade e acompanhamento operacional.

*Flows for fixed and freelance couriers, eligibility rules and operational tracking.*

---

## Screenshots

### Dashboard operacional / Operational dashboard

![MenuFaz dashboard](assets/screenshots/menufaz-dashboard.png)

Painel operacional do MenuFaz com visão geral da loja, status do turno, fila imediata, entregas, estoque crítico, clientes e alertas ativos.  
*MenuFaz operational dashboard with store overview, shift status, immediate queue, deliveries, critical stock, customers and active alerts.*

### Marketplace / descoberta de lojas

![MenuFaz marketplace](assets/screenshots/menufaz-marketplace-v2.png)

Interface pública do MenuFaz para descoberta de estabelecimentos, categorias e opções de entrega.  
*Public MenuFaz marketplace for discovering stores, categories and delivery options.*

---

## Status

🟢 **Em desenvolvimento ativo / Active development**

O MenuFaz é um projeto real, continuamente evoluído a partir de necessidades de operação, integrações e feedback de uso.

*MenuFaz is a real-world product continuously evolving from operational requirements, integrations and usage feedback.*

---

<div align="center">

### Desenvolvido por Igor Nayran
### *Built by Igor Nayran*

[Perfil no GitHub](https://github.com/IgorNayran)

</div>
