# Task Manager Backend

A RESTful API for user management built with Spring Boot and SQLite. This project implements a layered architecture including Controllers, Services, and Repositories to ensure separation of concerns.

## Features
* User Registration: Create new user accounts via POST requests.
* Authentication: Custom logic to verify user credentials against the database.
* Database Migrations: Automatic schema management and versioning using Flyway.
* Layered Architecture: Clean separation between Web, Business Logic, and Data Access layers.

## Tech Stack
* Java 17
* Spring Boot 3.4.0 (Web, Data JPA, Security)
* SQLite (Relational Database)
* Hibernate (ORM)
* Flyway (Database Migrations)
* Lombok (Code simplification)

## Project Setup

### 1. Environment Configuration
Create a file named `.env` in the root directory. Use `.env.example` as a template. Add the following database configuration:
```text
DB_URL=jdbc:sqlite:taskmanager.db
DB_DRIVER=org.sqlite.JDBC
DB_DIALECT=org.hibernate.community.dialect.SQLiteDialect