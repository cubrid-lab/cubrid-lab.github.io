---
title: CUBRID packages for Python, TypeScript, Go and Rust
description: Compare the CUBRID Lab drivers, ORM adapters and tools by language. See what each one does, how mature it is, and where its repository is.
---

# Packages

All repositories live in the [cubrid-lab](https://github.com/cubrid-lab)
organization. The code projects listed below are under the MIT license; each one
has a `LICENSE` file. The entries describe what each repository documents as of
December 28, 2026. "Published" means that you can install it, not that it is
ready for production; read the linked support documents for that.

## Python { #python-stable-on-pypi }

### pycubrid

Pure-Python DB-API 2.0 (PEP 249) driver speaking the CUBRID CAS wire protocol.
No C extensions and no C compiler. Its only dependency is `tzdata`, on Windows.

- [Repository](https://github.com/cubrid-lab/pycubrid) ·
  [Documentation](https://cubrid-lab.github.io/pycubrid/) ·
  [PyPI](https://pypi.org/project/pycubrid/)
- Status: stable
- Python 3.11 or later, CUBRID 10.2, 11.0, 11.2 and 11.4
  ([support matrix](https://github.com/cubrid-lab/pycubrid/blob/main/docs/SUPPORT_MATRIX.md))
- TLS/SSL support, LOB handling, async variant included
- Liveness checks use the protocol's own ping instead of a query; see
  [Roadmap](roadmap.md#performance-focus) for the measurement

### sqlalchemy-cubrid

SQLAlchemy 2.0 and 2.1 dialect. It runs on pycubrid or on the CUBRIDdb C extension.

- [Repository](https://github.com/cubrid-lab/sqlalchemy-cubrid) ·
  [Documentation](https://cubrid-lab.github.io/sqlalchemy-cubrid/) ·
  [PyPI](https://pypi.org/project/sqlalchemy-cubrid/)
- Status: stable
- Python 3.11 or later, CUBRID 10.2, 11.0, 11.2 and 11.4
  ([support matrix](https://github.com/cubrid-lab/sqlalchemy-cubrid/blob/main/docs/SUPPORT_MATRIX.md))
- Schema reflection (tables, columns, PK/FK, indexes, views, comments)
- `MERGE`, `ON DUPLICATE KEY UPDATE`, `REPLACE`
- Native `ENUM` support
- Alembic migration support

### cubrid-cookbook-python

Runnable examples and application templates. It is a repository to copy from,
not a package.

- [Repository](https://github.com/cubrid-lab/cubrid-cookbook-python) ·
  [Documentation](https://cubrid-lab.github.io/cubrid-cookbook-python/)
- Python 3.11 or later. CI runs on CUBRID 11.4 daily and on 11.2 and 11.4
  weekly; 10.2 and 11.0 are untested
- Templates: FastAPI, Flask, Django, Streamlit, Celery, batch ETL, AI agent, RAG
- The [support matrix](https://github.com/cubrid-lab/cubrid-cookbook-python/blob/main/SUPPORT_MATRIX.md)
  lists the current number of examples and how each group is verified

### cubrid-mcp-server

Model Context Protocol (MCP) server for CUBRID.

- [Repository](https://github.com/cubrid-lab/cubrid-mcp-server) ·
  [Documentation](https://cubrid-lab.github.io/cubrid-mcp-server/) ·
  [PyPI](https://pypi.org/project/cubrid-mcp-server/)
- Status: beta
- Python 3.11 or later, CUBRID 10.2–11.4
- Read-only by default. The `execute_write` tool is registered only when
  [write mode](https://github.com/cubrid-lab/cubrid-mcp-server#write-mode-opt-in) is
  turned on
- The SQL checks are a guardrail, not a security boundary: connect with a
  database user that holds only the grants the model needs
  ([security model](https://github.com/cubrid-lab/cubrid-mcp-server/blob/main/docs/SECURITY_MODEL.md))
- Guides on CUBRID SQL and prompt templates for schema review

## Rust — in progress

Neither project is on crates.io yet.

| Repository | Current state |
|---|---|
| [cubrid-rs](https://github.com/cubrid-lab/cubrid-rs) | CAS protocol codec and clients — workspace with `cubrid-protocol`, `cubrid-client` (sync), `cubrid-tokio` (async), `cubrid-pool` (connection pool). Before 1.0. See its [verified server support](https://github.com/cubrid-lab/cubrid-rs#verified-server-support) |
| [diesel-cubrid](https://github.com/cubrid-lab/diesel-cubrid) | Pre-release Diesel backend and synchronous CUBRID connection built on cubrid-rs. Not published on crates.io. See its [support matrix](https://github.com/cubrid-lab/diesel-cubrid/blob/main/docs/SUPPORT_MATRIX.md) for verified combinations and limitations. Updated on January 1, 2027. |

## Go — in progress

| Repository | Current state |
|---|---|
| [cubrid-go](https://github.com/cubrid-lab/cubrid-go) | Pure-Go `database/sql` driver for CUBRID, before 1.0. CI tests CUBRID 11.4 only; other server versions are unverified. The repository also holds a GORM dialector as a separate Go module |
| [gorm-cubrid](https://github.com/cubrid-lab/gorm-cubrid) | GORM dialect for CUBRID on top of cubrid-go, before 1.0. CI tests CUBRID 11.4 only; see its [requirements](https://github.com/cubrid-lab/gorm-cubrid#requirements) for other versions |

## TypeScript — in progress

Both packages are on npm.

| Repository | Current state |
|---|---|
| [cubrid-client](https://github.com/cubrid-lab/cubrid-client) | Node.js client that speaks the CAS protocol over TCP, 1.x with semantic versioning; not certified as production-ready. Node.js 18 or later; see the [support matrix](https://github.com/cubrid-lab/cubrid-client/blob/main/docs/SUPPORT_MATRIX.md) for server versions |
| [drizzle-cubrid](https://github.com/cubrid-lab/drizzle-cubrid) | Community Drizzle ORM adapter, before 1.0 and not yet signed off for production use. The main entry generates CUBRID SQL itself. In 0.4.x the deprecated `drizzle-cubrid/legacy` entry still uses Drizzle's **MySQL** classes. Drizzle Kit is not supported, and the migrator is experimental. CI tests CUBRID 11.2 and 11.4 ([compatibility](https://github.com/cubrid-lab/drizzle-cubrid/blob/main/docs/COMPATIBILITY.md)) |

## Tooling

| Repository | Description |
|---|---|
| [cubrid-benchmark](https://github.com/cubrid-lab/cubrid-benchmark) | Benchmark experiments for the CUBRID clients, with raw results |
| [showcase](https://github.com/cubrid-lab/showcase) | Contest materials, press kit, and presentation assets |
