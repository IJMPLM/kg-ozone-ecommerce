<div align="center">

# Web E-Commerce

**An E-Commerce Webapp built through Java, JSP, and Servlets**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![JSP / Servlets](https://img.shields.io/badge/JSP_%2F_Servlets-007396?style=for-the-badge)](https://jakarta.ee/specifications/servlet/)
[![JavaScript / CSS](https://img.shields.io/badge/JavaScript_%2F_CSS-3178C6?style=for-the-badge&logo=javascript&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Apache Tomcat](https://img.shields.io/badge/Apache_Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)](https://tomcat.apache.org/)
[![Status](https://img.shields.io/badge/Status-Archived-lightgrey?style=for-the-badge)](#status)
[![Type](https://img.shields.io/badge/Type-Academic_Project-blue?style=for-the-badge)](#overview--context)

[Overview](#overview--context) • [Features](#key-features) • [Architecture](#architecture) • [Contributors](#team--contributions) • [Setup](#getting-started)

</div>

---

## Overview & Context

**Web E-Commerce** is a transactional e-commerce web application built with **Java, JSP, and Servlets** on an Apache Tomcat and PostgreSQL stack. It implements the core online store workflow—browsing a product catalog, viewing product details, and completing checkout—in a lightweight, framework-free codebase.

| | |
|---|---|
| **Background** | Final Project — *Intermediate Programming* |
| **Course** | PLM Computer Science, 1st Year, 2nd Semester |
| **Task Goal** | Create a Transaction Processing System (TPS) utilizing Java as the primary programming language |

---

## Key Features

- **Product Catalog** — Browse available store items on a dedicated catalog page.
- **Product Detail Pages** — View individual products and their details via server-rendered JSP views.
- **Checkout Flow** — Complete purchase transactions through servlet-backed processing.
- **Lightweight & Compact** — Built with plain Java, JSP, Servlets, and native JS/CSS without heavyweight frameworks.
- **Persistent Storage** — Stores product and order records in PostgreSQL.

---

## Architecture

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

---

## Tech Stack & Highlights

| Layer | Technology |
|---|---|
| **Language** | Java |
| **Web Layer** | JSP, Servlets |
| **Frontend** | Native Web (JavaScript, CSS) |
| **Database** | PostgreSQL |
| **Server** | Apache Tomcat |

**Notable technical decisions:**

- **Framework-free Java web stack:** Kept the architecture compact using core Servlets and JSP, making the full HTTP request/response lifecycle and transaction flow explicit.

---

## Team & Contributions

| Member | Role | Contributions |
|---|---|---|
| **Iwag, John Michael** | **Backend & Team Lead** | **Full Stack, Project Management, Database** |
| Reyes, John Andrei | Frontend Lead | Frontend |
| Diesta, Raymart | Frontend | Frontend |
| Domingo, Fiona | Frontend | Frontend |
| Fresnoza, Dione Dominic | Backend | Backend |
| Santos, Daniel | Backend | Backend |

---

## Getting Started

**Prerequisites:** JDK, PostgreSQL, and Apache Tomcat.

```bash
# Clone the repository
git clone https://github.com/IJMPLM/kg-ozone-ecommerce.git
cd kg-ozone-ecommerce
```

1. Create a PostgreSQL database and update the JDBC connection settings in the source.
2. Build and deploy the project to Apache Tomcat, then start the Tomcat server.

---

## Status

**Archived** — Completed as an academic final project and preserved as a read-only reference.
