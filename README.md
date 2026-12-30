# marketspace-api

Spring Boot REST API for the MarketSpace marketplace: JWT authentication, product management, product images, file storage (MinIO or local filesystem), and user profile endpoints.

## Features

- **Authentication**: signup, login, token issuance, and refresh-token flow (stateless JWT).
- **Products**: create, list (filters: `isNew`, `acceptTrade`, `query`, `paymentMethods`), get by id, update, activate/deactivate, delete. Products are scoped to the authenticated user; the list only returns active products not owned by the current user.
- **Product images**: upload images (png/jpeg/jpg) to a product; delete an image.
- **Files and avatars**: upload an avatar (png/jpeg/jpg, max 1MB) via `POST /me/avatar`; download a file by name via `GET /files/{fileName}` (local-storage profile).
- **Storage backends**: MinIO (`minio` profile) or local filesystem (`local-storage` profile).
- **Schema**: managed by Liquibase (PostgreSQL).
- **OpenAPI**: Swagger UI at `/swagger-ui/index.html`; API docs at `/v3/api-docs`.

## Tech Stack

- Java 21, Spring Boot 3.5.6 (Web, Data JPA, Security)
- PostgreSQL, Liquibase
- JJWT (JWT), MinIO client
- MapStruct, Lombok, springdoc-openapi
- Testcontainers, REST Assured, JaCoCo (test)

## Prerequisites

- JDK 21 (Corretto recommended)
- Maven (or the included Maven wrapper `./mvnw`)
- Docker (for `docker-compose.yaml` services and Testcontainers-based tests)

## Installation

Start the backing services:

```bash
docker compose up -d
```

This starts PostgreSQL (port 5432) and MinIO (ports 9000 and 9001).

The app reads its configuration from environment variables:

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | yes | JDBC URL of PostgreSQL, e.g. `jdbc:postgresql://localhost:5432/marketplacedb` |
| `DB_USERNAME` | yes | PostgreSQL user (`marketplace_user`) |
| `DB_PASSWORD` | yes | PostgreSQL password (`marketplace_password`) |
| `TOKEN_SECRET` | yes | Secret used to sign JWTs |
| `TOKEN_EXPIRATION_TIME` | no | Token expiration in seconds (default `3600`) |
| `MINIO_URL` | yes (minio profile) | MinIO endpoint, e.g. `http://localhost:9000` |
| `MINIO_ACCESS_KEY` | yes (minio profile) | MinIO access key |
| `MINIO_ACCESS_SECRET` | yes (minio profile) | MinIO access secret |
| `BUCKET_NAME` | yes (minio profile) | MinIO bucket name |

> [!NOTE]
> Storage is selected with a profile: run with `--spring.profiles.active=minio` or `--spring.profiles.active=local-storage`.
> For the `local-storage` profile, also set `api.storage.local-storage.path` (e.g. `filesdata/`) and `api.storage.local-storage.apiUrl`.

## Usage

Run with the Maven wrapper:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=minio
```

With the environment variables exported above. Only `POST /auth/**` and the Swagger `GET` endpoints are public; all other endpoints require a JWT, sent as `Authorization: Bearer <token>`.

Authentication examples:

```bash
curl -s -X POST http://localhost:8080/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"name":"John Doe","email":"john@example.com","password":"secret","tel":"1234567890"}'
```

The response contains `token` and `refreshToken`.

Login:

```bash
curl -s -X POST http://localhost:8080/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"email":"john@example.com","password":"secret"}'
```

Refresh token:

```bash
curl -s -X POST http://localhost:8080/auth/refresh-token \
  -H 'Content-Type: application/json' \
  -d '{"refreshToken":"<refresh-token-uuid>"}'
```

Create a product (requires `Authorization: Bearer <token>`; `paymentMethods` entries must match existing keys in the `payments_methods` table):

```bash
curl -s -X POST http://localhost:8080/products \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"name":"Product","description":"desc","isNew":true,"price":10.00,"acceptTrade":true,"paymentMethods":["cash"]}'
```

List products with filters:

```bash
curl -s 'http://localhost:8080/products?isNew=true&acceptTrade=true&query=foo&paymentMethods=cash' \
  -H 'Authorization: Bearer <token>'
```

Current user info and my products:

```bash
curl -s http://localhost:8080/me -H 'Authorization: Bearer <token>'
curl -s http://localhost:8080/me/products -H 'Authorization: Bearer <token>'
```

Upload an avatar (multipart):

```bash
curl -s -X POST http://localhost:8080/me/avatar \
  -H 'Authorization: Bearer <token>' \
  -F "file=@avatar.png"
```

Download a file by name:

```bash
curl -s http://localhost:8080/files/<fileName>
```

Run the tests (unit and integration, using Testcontainers):

```bash
./mvnw verify
```

Swagger UI: http://localhost:8080/swagger-ui/index.html

## Project Structure

```
src/main/java/br/app/fsantana/marketspaceapi
├── api       # controllers, requests, responses
├── domain    # models, services, dataproviders, exceptions
├── infra     # configs (storage, API) and implementations
├── secutiry  # auth: controllers, services, config (JWT)
└── utils     # mappers, validations

src/main/resources
├── application.yaml
└── db        # Liquibase changelogs

src/test/java
└── br/app/fsantana/marketspaceapi
    ├── api/controllers       # controller integration tests
    └── configs              # Testcontainers-based test configuration
```
