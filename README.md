# Rust Axum REST API

A high-performance REST API built with **Rust**, **Axum**, and **SQLX**. The API supports creating, fetching, updating, and deleting **posts** and **users**, with **PostgreSQL** as the database.

This project follows the tutorial [Create a High-Performance REST API with Rust](https://www.rustfinity.com/blog/create-high-performance-rest-api-with-rust) from Rustfinity.

## Tech Stack

- **Rust** – Memory safety, zero-cost abstractions, performance
- **Axum** – Web framework for handling HTTP requests and responses
- **SQLX** – Compile-time checked, async SQL with PostgreSQL
- **Tokio** – Async runtime
- **Serde** – JSON serialization and deserialization
- **PostgreSQL** – Database

## API Endpoints

| Method | Endpoint           | Description                |
|--------|--------------------|----------------------------|
| GET    | `/posts`           | List all posts             |
| GET    | `/posts/{id}`      | Get a post by ID           |
| POST   | `/posts`           | Create a new post           |
| PUT    | `/posts/{id}`      | Update a post               |
| DELETE | `/posts/{id}`      | Delete a post               |
| POST   | `/users`           | Create a new user           |

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (Cargo)
- [PostgreSQL](https://www.postgresql.org/) (local or Docker)
- [SQLx CLI](https://github.com/launchbadge/sqlx#install) (optional, for migrations)

## Setup

1. **Clone and enter the project**

   ```bash
   cd rust-axum-rest-api
   ```

2. **Create a PostgreSQL database** (or use Docker as in the [tutorial](https://www.rustfinity.com/blog/create-high-performance-rest-api-with-rust)):

   ```bash
   sqlx database create
   ```

3. **Configure environment**

   Create a `.env` file in the project root:

   ```env
   DATABASE_URL=postgres://USER:PASSWORD@localhost:5432/rust-axum-rest-api
   ```

   Replace `USER`, `PASSWORD`, and the database name as needed.

4. **Run migrations**

   ```bash
   sqlx migrate run
   ```

## Run

```bash
cargo run
```

The server listens on **http://0.0.0.0:3000**.

## Conclusion

This API demonstrates a complete REST backend with Rust, Axum, and SQLX. It handles creating, fetching, updating, and deleting both users and posts, using **Serde** for JSON and **Tokio** as the async runtime. SQLX provides type-safe, efficient access to PostgreSQL.

You can extend it further by adding routes such as updating users, deleting users, or more complex queries. For the full step-by-step guide, see [Create a High-Performance REST API with Rust](https://www.rustfinity.com/blog/create-high-performance-rest-api-with-rust).
