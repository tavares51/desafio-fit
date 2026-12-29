# Books API · FastAPI reference backend

[![tests](https://github.com/tavares51/desafio-fit/actions/workflows/tests.yml/badge.svg)](https://github.com/tavares51/desafio-fit/actions/workflows/tests.yml)

> **Portfolio case** by [Victor Tavares](https://github.com/tavares51) · Backend developer (Python & .NET) · Available for freelance and remote contracts
> 🇧🇷 [Resumo em português](#-resumo-em-português) · Front end: [book-crud](https://github.com/tavares51/book-crud)

A clean, production-ready REST API for managing a book catalog, built for a technical hiring challenge. It is a compact example of how I structure backends for clients: layered architecture, database migrations, JWT authentication, file storage, automated tests and one-command setup with Docker.

---

## Highlights

| | |
| --- | --- |
| **Layered architecture** | `router → service → repository`, one module per domain (`auth`, `books`) |
| **Authentication** | JWT bearer tokens with scopes (`books:read`, `books:write`) |
| **Database** | PostgreSQL with SQLAlchemy 2 and versioned Alembic migrations |
| **File storage** | Book covers uploaded to Supabase Storage |
| **Tests** | pytest + FastAPI TestClient on an in-memory SQLite database, run on every push by GitHub Actions |
| **Delivery** | Dockerfile and Docker Compose (API + Postgres), OpenAPI docs generated automatically |

## Architecture

```mermaid
flowchart LR
    C[Client / book-crud SPA] -->|JWT| R[Routers<br/>auth · books]
    R --> S[Services<br/>business rules & validation]
    S --> RP[Repositories<br/>SQLAlchemy]
    RP --> DB[(PostgreSQL)]
    S --> ST[(Supabase Storage<br/>book covers)]
```

```
app/
├── main.py            application factory
├── config.py          settings from environment variables
├── common/            security (JWT), errors, logging, Supabase client
├── db/                engine, session, declarative base
└── modules/
    ├── auth/          login and token issuing
    └── books/         model, schemas, repository, service, router
migrations/            Alembic versions
tests/                 API tests
```

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| POST | `/auth/login` | Returns a JWT (demo user `admin` / `admin`) |
| GET | `/books` | List books |
| POST | `/books` | Create a book |
| GET | `/books/{id}` | Get a book |
| PATCH | `/books/{id}` | Update a book |
| DELETE | `/books/{id}` | Delete a book |
| POST | `/books/{id}/cover` | Upload the cover image |

Book model: `title`, `author`, `date_publish` (optional, `YYYY-MM-DD`), `cover_url` (optional).

## Run it

**Docker Compose (recommended)**

```bash
cp .env.example .env
docker compose up --build
docker compose exec api alembic upgrade head
# Swagger UI: http://127.0.0.1:8000/docs
```

**Local Python**

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # point DATABASE_URL to your Postgres
alembic upgrade head
uvicorn app.main:app --reload
```

**Tests**

```bash
pytest -q
```

## Design decisions

- **Modules by domain, layers inside each module.** New features (e.g. loans, users) are added as new modules without touching existing ones.
- **Settings only from the environment** (`pydantic-settings`), so the same image runs locally, in CI and in production.
- **Tests do not need Postgres.** The database dependency is overridden with in-memory SQLite, keeping the suite fast enough to run on every commit.
- **Storage behind a small client** (`common/supabase.py`), so moving covers to S3 or Azure Blob is a one-file change.

---

## 🇧🇷 Resumo em português

API REST de catálogo de livros em **FastAPI**, feita para um desafio técnico de contratação e mantida como exemplo de como eu estruturo backends: arquitetura em camadas, migrations com Alembic, autenticação JWT com escopos, upload de capas no Supabase Storage, testes automatizados no GitHub Actions e Docker Compose para subir tudo com um comando. O front-end em React está em [book-crud](https://github.com/tavares51/book-crud).

---

## Work with me · Trabalhe comigo

I build APIs, integrations and AI-powered tools for companies in Brazil and abroad. **Need a backend like this?**

📧 [vhstavares@gmail.com](mailto:vhstavares@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/victor-hugo-soares-tavares-642255160/) · 🌐 [V2 Aliança](https://v2alianca.com.br/quem-somos)
