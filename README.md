# Inventory Management REST API with Spring Boot, Spring Data JPA and MySQL

![Java 22](https://img.shields.io/badge/Java-22-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0--M3-6DB33F) ![MySQL](https://img.shields.io/badge/MySQL-database-4479A1) ![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)

A Spring Boot inventory management backend for creating inventory items and uploading item images through a REST API, built with Java, Spring Data JPA, Hibernate, Lombok and MySQL. It is a learning/portfolio project by Thushan Rathnayaka, a Sri Lankan software student in Japan.

> **Current status (verified from the code):** only the `backend/` module is present. There is no React frontend, user-management module, or authentication code in this repository yet, and the API currently exposes create/upload endpoints only — not full CRUD.

## What is the Inventory Management REST API?

The Inventory Management REST API is a Java Spring Boot backend that saves an inventory item (name, image filename, category, quantity and details) to a MySQL database through Spring Data JPA, and accepts an item image file upload. Cross-origin requests are allowed from `http://localhost:3000`, which suggests a local frontend was planned, but no frontend code is included.

## Features

- Create an inventory item with `POST /inventory` (JSON request body).
- Upload an item image with `POST /inventory/itemImg` (multipart form field named `file`).
- JPA entity `InventoryModel` with fields `id`, `itemName`, `itemImage`, `itemCategory`, `itemQty` and `itemDetails`.
- `InventoryRepository` extends Spring Data `JpaRepository<InventoryModel, Long>`.

Not yet implemented: listing, reading, updating or deleting items; user accounts; authentication; a React UI; input validation; tests.

## Tech stack

| Layer | Technology in this repo |
|---|---|
| Language | Java 22 |
| Framework | Spring Boot 4.1.0-M3 (milestone), `spring-boot-starter-web` |
| Persistence | Spring Data JPA / Hibernate, MySQL Connector/J |
| Boilerplate | Lombok |
| Build | Maven (`backend/pom.xml`; no Maven wrapper) |
| Database | MySQL, database `inventory_user_mgmt_db` |

## Architecture

```mermaid
flowchart LR
    Client[API client or planned local frontend] -->|POST inventory JSON| Controller[InventoryController]
    Client -->|POST itemImg multipart file| Controller
    Controller --> Repository[InventoryRepository JpaRepository]
    Repository --> Model[InventoryModel JPA entity]
    Model --> DB[(MySQL inventory_user_mgmt_db)]
    Controller --> Uploads[src main uploads folder]
    Main[Main SpringBootApplication] --> Controller
```

## Project structure

```text
backend/
├── pom.xml
└── src/main/
    ├── java/edu/TTss/
    │   ├── Main.java
    │   ├── Controller/
    │   ├── Exception/InventoryNotfoundException.java
    │   ├── Repository/InventoryRepository.java
    │   └── model/InventoryModel.java
    └── resources/application.yml
```

## How to run

Prerequisites: JDK 22, Maven, local MySQL.

1. In `backend/src/main/resources/application.yml`, set your own local MySQL credentials. Do not commit real credentials. Note `hibernate.ddl-auto` is set to `create`, which recreates the schema on startup.
2. Compile from `backend/` with `mvn compile`.
3. Run `edu.TTss.Main` from your IDE.

## FAQ

**Is this a full-stack Spring Boot and React app?** Not yet. Only the Spring Boot backend is in this repository.

**Does it support full CRUD and authentication?** No. The only endpoints are `POST /inventory` and `POST /inventory/itemImg`.

**Which database does it use?** MySQL, via Spring Data JPA/Hibernate.

## Project summary

| Field | Detail |
|---|---|
| Project | Inventory Management REST API |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | Java 22, Spring Boot 4.1.0-M3, Spring Data JPA, MySQL, Lombok, Maven |
| Purpose | Learning/portfolio backend for inventory item creation and image upload |
| Status | Work in progress; backend create/upload endpoints only |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
