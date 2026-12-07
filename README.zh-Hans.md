# Cóndor SGA · 分布式高校教务管理

[Español](README.md) · [English](README.en.md) · **简体中文**

使用 Django 和 PostgreSQL 构建的跨院系教务管理系统。通过统一网页界面管理院系结构、选课、成绩、学籍注册、财务、学分认定、指标和审计记录。

## 架构与角色

Django 模板提供网页界面，视图与服务根据用户设置功能权限和数据范围。教学与行政角色可访问不同的专业、院系、课程和记录。PostgreSQL 是教务数据库结构的权威来源。Django 使用非托管模型映射该结构，并只迁移其自有组件。

[组件依赖](docs/diagrams/component_dependencies.png) · [选课和成绩登记时序](docs/diagrams/sequence_inscripciones_notas.png)

## 本地配置

安装 Python 3.12+、PostgreSQL 16+ 和 uv。执行 `uv sync`，将 `.env.example` 复制到 `.env`，并为新的本地数据库设置 Django 与 PostgreSQL 参数。以下示例使用 `gestion_academica_local`。执行 SQL 前请配置 PostgreSQL 角色与访问权限。

```sh
uv sync
cp .env.example .env
```

编辑 `.env` 后，准备本地数据库结构，迁移 Django 的表，并设置功能组和演示账户：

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

打开 [localhost:8000](http://127.0.0.1:8000/)。演示账户列表和数据库配置详情见西班牙语 README。演示账户仅用于本地环境。

## 质量检查与技术文档

检查 Django 项目，对后端运行静态检查并执行测试：

```sh
uv run python backend/manage.py check
uv run ruff check backend/apps backend/config
uv run pytest
```

[文档索引](docs/00_readme_documentacion.md)链接到数据库结构、业务流程与课程资料。PostgreSQL 定义和初始数据脚本位于 `sql/`。Django 应用、模板、静态文件和测试位于 `backend/`。
