---
title: Poysha — Offline-First Personal Finance Platform
description: Portfolio case study for a progressive web and Android finance tracker built with an offline-first architecture.
tags:
  - Personal Finance
  - PWA
  - Android TWA
  - Offline First
  - PHP
  - MariaDB
  - JavaScript
---

# Poysha — Offline-First Personal Finance Platform

**Poysha** is a personal and small-business finance tracking platform designed to help users manage income, expenses, transfers, budgets, recurring payments, reports, and multi-currency accounts from both web and Android.

The project was built as a lightweight Progressive Web Application with an Android Trusted Web Activity wrapper, supported by a PHP API backend and MariaDB database. The key engineering goal was to keep the application fast, installable, and usable in low-bandwidth environments while supporting structured financial workflows.

<div class="grid cards" markdown>

-   :material-cellphone-link:{ .lg .middle } **Platform**

    ---

    Web PWA and Android TWA with responsive desktop and mobile layouts.

-   :material-database-sync:{ .lg .middle } **Architecture**

    ---

    Decoupled client-server model with local browser storage and backend synchronization.

-   :material-cash-multiple:{ .lg .middle } **Domain**

    ---

    Personal finance, budgeting, account tracking, SMS-assisted transaction import, and reporting.

-   :material-tools:{ .lg .middle } **Stack**

    ---

    Vanilla JavaScript, Service Worker, IndexedDB, PHP API, MariaDB, Apache/Nginx.

</div>

---

## Project Summary

Poysha focuses on practical financial recordkeeping without forcing users into a rigid accounting structure. It supports personal usage and business-style tracking through flexible categories, accounts, transaction types, templates, recurring rules, and reports.

The system is designed around three main principles:

1. **Offline-first usability** — users can continue working even when connectivity is unstable.
2. **Low operational complexity** — the stack avoids unnecessary framework overhead.
3. **Flexible finance modeling** — income, expense, transfer, loan, savings, credit card, and cash flows can be organized in a configurable way.

---

## Key Features

### Transaction and Account Management

- Track income, expenses, and transfers.
- Manage cash, bank, credit card, loan, and savings accounts.
- Organize transactions using custom categories.
- Save transaction templates for repeated entries.
- Track excluded accounts separately when needed.

### Budgeting and Forecasting

- Create budgets and monitor spending progress.
- Configure scheduled payments and recurring expenses.
- Forecast future expenses based on upcoming obligations.
- Review spending trends by category.

### Reporting and Analysis

- Generate income and expense reports.
- Review credit card utilization.
- Analyze spending distribution by category.
- Export transactions to CSV.
- Print useful financial reports.

### Android SMS Import Workflow

- Import financial SMS messages on Android.
- Review AI-assisted SMS transaction suggestions before saving.
- Use local parsing rules to reduce unnecessary server-side processing.
- Keep the final transaction entry under user control.

### Multi-Currency Support

- Track accounts in different currencies.
- Maintain custom exchange rates.
- Support users who manage mixed cash, bank, card, and digital finance records.

---

## System Architecture

The application uses a decoupled client-server architecture. The frontend handles the user experience, offline state, and local persistence, while the backend exposes API endpoints for authentication, data persistence, synchronization, and reporting.

```text
+---------------------------------------------------------------------------------+
|                               CLIENT LAYER                                      |
|                                                                                 |
|  [ Service Worker ] <---> [ Vanilla JS App ] <---> [ IndexedDB / Local Storage ] |
|                                                                                 |
|  PWA installability, offline caching, responsive UI, Android TWA compatibility   |
+---------------------------------------------------------------------------------+
                                      |
                                      | API requests / sync payloads
                                      v
+---------------------------------------------------------------------------------+
|                               SERVER LAYER                                      |
|                                                                                 |
|  [ Apache / Nginx ] ---> [ PHP API Controller ] ---> [ MariaDB Database ]        |
|                                                                                 |
|  Authentication, persistence, reports, account data, transaction data            |
+---------------------------------------------------------------------------------+
```

### Client Layer

The client is implemented as a lightweight single-page web application. It avoids heavy frontend framework dependencies, which keeps load time low and makes the application easier to deploy on basic hosting infrastructure.

Important client-side responsibilities include:

- Responsive UI rendering for desktop and mobile screens.
- Offline asset caching through a Service Worker.
- Local persistence through browser storage.
- Transaction form handling and validation.
- SMS-import review flow on Android.
- CSV export and report-facing interactions.

### Server Layer

The backend follows a procedural PHP API style with a relational MariaDB database. This keeps the deployment model simple while still supporting structured finance data.

Important backend responsibilities include:

- User authentication and session-aware API responses.
- Transaction, account, category, budget, and report data persistence.
- Sync handling between client-side state and server-side records.
- Report query execution and printable output support.
- Business-rule enforcement for finance-related operations.

---

## Engineering Decisions

### 1. Offline-First Design

Financial entries often happen at the time of spending, not always when the user has a stable connection. The offline-first design allows core interactions to remain available even when the network is unreliable.

**Why this matters:** users can keep records consistently, and the app feels dependable on mobile connections.

### 2. Progressive Web App Foundation

Poysha uses a PWA approach so the same frontend can serve desktop users, mobile browser users, and Android users through a TWA wrapper.

**Why this matters:** one web codebase can cover multiple distribution channels without maintaining separate native apps.

### 3. Lightweight Frontend

The frontend uses vanilla JavaScript instead of a large framework.

**Why this matters:** the application remains fast, easier to audit, and practical for a solo-developed or small-team product.

### 4. Simple PHP API Backend

The backend is intentionally straightforward and deployable on common LAMP/LEMP environments.

**Why this matters:** the system can run on affordable hosting while remaining maintainable.

### 5. Flexible Financial Model

Instead of supporting only one type of personal ledger, Poysha allows different account types, transaction categories, recurring payments, budgets, and reports.

**Why this matters:** the same platform can serve personal users, families, freelancers, and small businesses.

---

## Technical Highlights

| Area | Implementation Focus |
|---|---|
| Frontend | Responsive SPA, vanilla JavaScript, installable PWA |
| Android | Trusted Web Activity wrapper for Play Store distribution |
| Offline support | Service Worker caching and local browser persistence |
| Data layer | MariaDB relational schema for structured finance records |
| Backend | PHP API controller with procedural request handling |
| Sync | Client-server synchronization using API payloads |
| Reporting | Income/expense, category analysis, credit card utilization, printable reports |
| Import workflow | Android financial SMS parsing with user review before transaction creation |

---

## Challenges Solved

### Keeping the App Usable on Slow Networks

A finance tracker should not become unusable whenever the connection is weak. Poysha addresses this through a lightweight frontend, cached assets, and local browser storage.

### Supporting Both Personal and Business Use Cases

The app needed to support simple daily expense tracking while also allowing more structured workflows, such as business categories, multiple accounts, credit card monitoring, and custom reports.

### Reducing Manual Entry with SMS Assistance

Many financial transactions are already described in bank or card SMS messages. Poysha uses SMS import and review flows to reduce typing while still keeping the user in control before saving a transaction.

### Maintaining a Small Deployment Footprint

The backend was designed to remain deployable on standard PHP and MariaDB hosting environments, avoiding unnecessary infrastructure complexity.

---

## Outcome

Poysha demonstrates a practical full-stack product architecture for a finance application that is:

- Installable as a PWA and available through Android.
- Usable across desktop and mobile layouts.
- Designed for unstable network conditions.
- Flexible enough for personal and small-business financial tracking.
- Built with a cost-conscious and maintainable technology stack.

---

## Role and Contributions

This project involved end-to-end product and technical work, including:

- Product feature planning.
- Frontend interface design and implementation.
- PWA setup and service worker configuration.
- Android TWA packaging and Play Store preparation.
- PHP API development.
- MariaDB data modeling.
- Finance workflow design for accounts, categories, budgets, recurring entries, reports, and SMS import.
- Deployment, hosting, SSL, and production troubleshooting.

---

## Skills Demonstrated

- Full-stack web application development.
- Progressive Web App architecture.
- Offline-first application design.
- API design and backend implementation.
- Relational database modeling.
- Android web-wrapper deployment through TWA.
- Financial product design.
- Production troubleshooting and deployment operations.

---

## Links

- **Web app:** [poysha.cloud](https://poysha.cloud)
- **Platform:** Web, PWA, Android

