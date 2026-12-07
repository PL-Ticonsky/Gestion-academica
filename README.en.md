# Cóndor SGA · Distributed university management

[Español](README.md) · **English** · [简体中文](README.zh-Hans.md)

A Django and PostgreSQL system for university processes across faculties. It brings academic structures, registration, grades, enrollment, finance, transfer credits, indicators, and audit records into one web interface.

## Architecture and roles

Django templates provide the web interface. Views and services apply functional permissions and data scope for each user. Academic and administrative roles can have different access to programs, faculties, courses, and records. PostgreSQL is the source of truth for the academic schema. Django maps it through unmanaged models and handles migrations for its own components.

[Component dependencies](docs/diagrams/component_dependencies.png) · [Course registration and grades sequence](docs/diagrams/sequence_inscripciones_notas.png)

## Local setup

Install Python 3.12+, PostgreSQL 16+, and uv. Run `uv sync`, copy `.env.example` to `.env`, and define the Django and PostgreSQL settings for a clean local database. The example below uses `gestion_academica_local`. Configure your PostgreSQL role and access before applying SQL.

```sh
uv sync
cp .env.example .env
```

After editing `.env`, prepare the local schema, migrate Django’s tables, and set up the groups and demo accounts:

```sh
createdb gestion_academica_local
psql -d gestion_academica_local -f sql/01_ddl.sql
psql -d gestion_academica_local -f sql/02_inserts_catalogos.sql
psql -d gestion_academica_local -f sql/03_inserts_operativos.sql
uv run python backend/manage.py migrate
psql -d gestion_academica_local -f sql/09_auth_user_m2m_tables.sql
uv run python backend/manage.py setup_functional_groups
uv run python backend/manage.py seed_demo_users
uv run python backend/manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/). The demo account matrix and database setup details are in the Spanish README. Demo accounts are intended for local use.

## Quality and technical documentation

Check the Django project, lint the backend, and run tests:

```sh
uv run python backend/manage.py check
uv run ruff check backend/apps backend/config
uv run pytest
```

The [documentation index](docs/00_readme_documentacion.md) links to the schema, functional workflows, and supporting academic material. The `sql/` directory contains the PostgreSQL schema and seed scripts. Django applications, templates, static files, and tests live in `backend/`.
