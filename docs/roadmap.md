---
title: Maturity and roadmap of the CUBRID client projects
description: See which CUBRID Lab projects are stable, in beta, in progress or paused, what comes next, and how much a faster connection check gained in Python.
---

# Roadmap

## Maturity matrix

| Package | Language | Status | Notes |
|---|---|---|---|
| pycubrid | Python | **Stable** | On PyPI; Python 3.11 or later; CUBRID 10.2–11.4 |
| sqlalchemy-cubrid | Python | **Stable** | On PyPI; Python 3.11 or later; CUBRID 10.2–11.4 |
| cubrid-mcp-server | Python | Beta | On PyPI; read-only by default, write mode is opt-in |
| cubrid-cookbook-python | Python | Examples | Not a package; CI runs on CUBRID 11.2 and 11.4 |
| cubrid-client | TypeScript | 1.x | On npm; Node.js client; not certified as production-ready |
| drizzle-cubrid | TypeScript | In progress | On npm, before 1.0; generates CUBRID SQL, migrator experimental |
| cubrid-go | Go | In progress | Before 1.0; `database/sql` driver |
| gorm-cubrid | Go | In progress | Before 1.0; GORM dialect |
| cubrid-rs | Rust | In progress | Not on crates.io; protocol, sync client, tokio, pool |
| diesel-cubrid | Rust | Pre-release | Diesel backend built on cubrid-rs; not published on crates.io |

States as documented by each repository on December 28, 2026; the Rust ORM entry was updated on January 1, 2027. Stable is what the
package itself declares on PyPI. Publication on a registry or passing CI alone
does not make a project ready for production; [Packages](packages.md) links the
support documents.

## Direction

1. **Deepen Python** — performance work on the driver hot path, broader
   SQLAlchemy/Alembic coverage, more cookbook golden tests.
2. **Replicate the playbook** — the process validated on Python
   (protocol-level tests, live-DB CI matrix, translation governance,
   registry publishing) is being applied to Rust, Go, and TypeScript.
3. **AI-ready tooling** — expand MCP server capabilities and domain
   knowledge packs as the ecosystem grows.

## Performance focus

pycubrid checks a connection with the protocol's own ping (`CHECK_CAS`) instead
of a `SELECT 1`. A [paired test on April 22, 2026](https://github.com/cubrid-lab/cubrid-benchmark/tree/main/experiments/orm-overhead#2026-04-22-native-ping-hot-path)
compared the two on the same installed versions: pycubrid 1.3.2,
sqlalchemy-cubrid 1.4.2, SQLAlchemy 2.0.48 and CUBRID 11.2. Later releases were
not measured:

| Workload | Median throughput change |
|---|---|
| Ping alone | +279.9% |
| SQLAlchemy Core: check out with `pool_pre_ping`, select one row | +108.2% |
| SQLAlchemy ORM: open a session with `pool_pre_ping`, select one row | +42.1% |

The test pings on every operation. An application that keeps a connection for
several statements gains less.

Further driver-level optimization is tracked in each repository's issue
tracker and milestones (e.g. [pycubrid milestones](https://github.com/cubrid-lab/pycubrid/milestones)).
