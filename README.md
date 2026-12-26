<h1 align="center">Web E-Commerce</h1>

<p align="center"><strong>An E-Commerce Webapp built through Java, JSP, and Servlets</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/JSP%20%2F%20Servlets-007396?style=for-the-badge" alt="JSP / Servlets" />
  <img src="https://img.shields.io/badge/JavaScript%20%2F%20CSS-3178C6?style=for-the-badge&logo=javascript&logoColor=white" alt="Native Web" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black" alt="Apache Tomcat" />
  <img src="https://img.shields.io/badge/Status-Archived-lightgrey?style=for-the-badge" alt="Status: Archived" />
  <img src="https://img.shields.io/badge/Context-Academic%20Project-blue?style=for-the-badge" alt="Academic Project" />
</p>

<p align="center">
  <a href="#overview--context">Overview</a> •
  <a href="#key-features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#tech-stack--highlights">Tech Stack</a> •
  <a href="#team--contributions">Contributors</a> •
  <a href="#getting-started">Setup</a>
</p>

---

## Overview & Context

**Web E-Commerce** is a transactional e-commerce web application built with **Java, JSP, and Servlets** on a classic server-side stack (Apache Tomcat + PostgreSQL).

> **Background:** Final project for *Intermediate Programming* — PLM Computer Science, 1st Year, 2nd Semester.
>
> **Task:** Create any **Transaction Processing System (TPS)** utilizing **Java as the primary programming language**.

The project implements the core transaction flow of an online store: browsing a product catalog and completing a checkout — engineered to be **lightweight and compact**, with no heavy frameworks.

---

## Architecture

*No screenshots — the diagram below shows how the pieces fit together:*

```mermaid
flowchart LR
    B["Browser<br/>(Native JS / CSS)"]

    subgraph T["Apache Tomcat"]
        S["Servlets<br/>(Request handling &<br/>transaction logic)"]
        J["JSP<br/>(Server-rendered views:<br/>Catalog & Product pages)"]
    end

    P[("PostgreSQL<br/>(Products & orders)")]

    B -- "HTTP requests" --> S
    S -- "render" --> J
    J -- "HTML response" --> B
    S -- "SQL" --> P
```

**Request flow:** Browser → Servlet (business/transaction logic) → PostgreSQL → JSP view rendered back to the client.

---

## Key Features

- **Product Catalog** — Browse the store's available items on a dedicated catalog page.
- **Product Detail Pages** — View individual products with their details via server-rendered pages.
- **Checkout** — Complete the core transaction: the transaction-processing heart of the system.
- **Lightweight & Compact** — Built without heavyweight frameworks: plain Java, JSP, Servlets, and native JS/CSS for a small footprint.
- **Persistent Storage** — Product and order data handled through **PostgreSQL**.

---

## Tech Stack & Highlights

| Layer | Technology |
|---|---|
| **Language** | Java (primary) |
| **Web Layer** | JSP, Servlets |
| **Frontend** | Native Web (JavaScript / CSS) |
| **Database** | PostgreSQL |
| **Server** | Apache Tomcat |

> **Notable technical decision:** The team deliberately kept the stack **lightweight and compact** — no external web frameworks. Everything runs on core Java web technology, which kept the codebase small and made the underlying request/response and transaction flow fully visible to the team.

---

## Team & Contributions

| Member | Role | Contributions |
|---|---|---|
| **Iwag, John Michael** *(Leader)* | Leader | Full Stack, Backend Lead, Project Management, Database |
| Reyes, John Andrei | Frontend Lead | Frontend |
| Diesta, Raymart | Frontend | Frontend |
| Domingo, Fiona | Frontend | Frontend |
| Fresnoza, Dione Dominic | Backend | Backend |
| Santos, Daniel | Backend | Backend |

---

## Getting Started

<details>
<summary><strong>Click to expand setup instructions</strong></summary>

### Prerequisites

- **JDK** installed and on your `PATH`
- **PostgreSQL** server running
- **Apache Tomcat** installed

### Setup

Setup commands for this project were not documented at archive time. If you'd like to run it locally:

```bash
# 1. Clone the repository
git clone https://github.com/[Insert Username]/kg-ozone-ecommerce.git
cd kg-ozone-ecommerce

# 2. Configure your PostgreSQL connection
#    (create the database and update the JDBC connection settings — see source for details)

# 3. Build & deploy the WAR to Tomcat, then start Tomcat
#    [Insert exact build/deploy commands here]
```

> **Note:** This repository is archived and setup commands were not preserved. Open an issue if you need help getting it running.

</details>

---

## Status & License

| | |
|---|---|
| **Status** | **Archived** — completed as an academic final project; read-only |
| **License** | [Insert License Here] |