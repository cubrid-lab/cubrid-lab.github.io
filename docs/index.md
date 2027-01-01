<div class="cubrid-hero" markdown>

# :material-database-search: CUBRID Lab

<p class="cubrid-tagline" markdown>
**Open-source client ecosystem for CUBRID**: Python packages on PyPI,
TypeScript packages on npm, and Rust and Go clients in development.
</p>

<div class="cubrid-hero-actions" markdown>
[Explore the docs](documentation.md){ .cubrid-btn }
[Get started — 30 seconds](get-started.md){ .cubrid-btn .cubrid-secondary }
[GitHub org](https://github.com/cubrid-lab){ .cubrid-btn .cubrid-secondary }
</div>

</div>

## The Python ecosystem { #the-python-ecosystem-stable-and-on-pypi }

<div class="grid cards" markdown>

-   :material-database:{ .lg .middle } **pycubrid**

    ---

    Pure-Python DB-API 2.0 driver speaking the CAS wire protocol.
    No C extensions, no compiler. Stable, on PyPI.

    [:octicons-arrow-right-24: Documentation](https://cubrid-lab.github.io/pycubrid/)
    · [:octicons-mark-github-16:](https://github.com/cubrid-lab/pycubrid)
    · `pip install pycubrid`

-   :material-layers-triple:{ .lg .middle } **sqlalchemy-cubrid**

    ---

    SQLAlchemy 2.0 and 2.1 dialect with schema reflection, `MERGE`, native
    `ENUM` and Alembic migrations. Stable, on PyPI.

    [:octicons-arrow-right-24: Documentation](https://cubrid-lab.github.io/sqlalchemy-cubrid/)
    · [:octicons-mark-github-16:](https://github.com/cubrid-lab/sqlalchemy-cubrid)
    · `pip install "sqlalchemy-cubrid[pycubrid]"`

-   :material-book-open-variant:{ .lg .middle } **cubrid-cookbook-python**

    ---

    Runnable examples and application templates (FastAPI, Flask, Django,
    Streamlit, Celery, AI agent). The
    [support matrix](https://github.com/cubrid-lab/cubrid-cookbook-python/blob/main/SUPPORT_MATRIX.md)
    says which ones run against live servers in CI.

    [:octicons-arrow-right-24: Documentation](https://cubrid-lab.github.io/cubrid-cookbook-python/)
    · [:octicons-mark-github-16:](https://github.com/cubrid-lab/cubrid-cookbook-python)

-   :material-robot:{ .lg .middle } **cubrid-mcp-server**

    ---

    Model Context Protocol server for CUBRID. Read-only by default; the
    `execute_write` tool exists only when you
    [turn write mode on](https://github.com/cubrid-lab/cubrid-mcp-server#write-mode-opt-in).
    Beta, on PyPI.

    [:octicons-arrow-right-24: Documentation](https://cubrid-lab.github.io/cubrid-mcp-server/)
    · [:octicons-mark-github-16:](https://github.com/cubrid-lab/cubrid-mcp-server)
    · `uvx cubrid-mcp-server`

</div>

## Awards & Recognition

[![2026 Open Source Developer Contest - Bronze Award](https://img.shields.io/badge/2026_Open_Source_Developer_Contest-Bronze_Award-93602F?style=flat)](https://www.oss.kr/pages/10/4716)

The CUBRID Lab Python ecosystem received the Bronze Award (CUBRID CEO Award) at Korea's 2026 Open Source Developer Contest (2026 오픈소스 개발자대회). The award recognizes the community's work across pycubrid, sqlalchemy-cubrid, cubrid-mcp-server, and cubrid-cookbook-python.

[Official award announcement](https://www.oss.kr/pages/10/4716)

## How the projects are verified { #why-you-can-trust-it }

Each repository records what its tests cover. Start there before you rely on a
version or a feature:

- **pycubrid**: [support matrix](https://github.com/cubrid-lab/pycubrid/blob/main/docs/SUPPORT_MATRIX.md)
  and [CI policy](https://github.com/cubrid-lab/pycubrid/blob/main/docs/CI_POLICY.md)
- **sqlalchemy-cubrid**: [support matrix](https://github.com/cubrid-lab/sqlalchemy-cubrid/blob/main/docs/SUPPORT_MATRIX.md)
  and [CI policy](https://github.com/cubrid-lab/sqlalchemy-cubrid/blob/main/docs/CI_POLICY.md)
- **cubrid-cookbook-python**: [support matrix](https://github.com/cubrid-lab/cubrid-cookbook-python/blob/main/SUPPORT_MATRIX.md)
- **cubrid-mcp-server**: [security model](https://github.com/cubrid-lab/cubrid-mcp-server/blob/main/docs/SECURITY_MODEL.md)
- **cubrid-client**: [support matrix](https://github.com/cubrid-lab/cubrid-client/blob/main/docs/SUPPORT_MATRIX.md)
- **drizzle-cubrid**: [compatibility](https://github.com/cubrid-lab/drizzle-cubrid/blob/main/docs/COMPATIBILITY.md)
- **cubrid-rs**: [verified server support](https://github.com/cubrid-lab/cubrid-rs#verified-server-support)
- **diesel-cubrid**: [support matrix](https://github.com/cubrid-lab/diesel-cubrid/blob/main/docs/SUPPORT_MATRIX.md); pre-release
- **cubrid-go and gorm-cubrid**: no support matrix. Their CI
  ([cubrid-go](https://github.com/cubrid-lab/cubrid-go/blob/main/.github/workflows/ci.yml),
  [gorm-cubrid](https://github.com/cubrid-lab/gorm-cubrid/blob/main/.github/workflows/ci.yml))
  tests CUBRID 11.4 only

## Get started in 30 seconds

```bash
pip install pycubrid
```

```python
import pycubrid

conn = pycubrid.connect(
    host="localhost", port=33000, user="dba", password="", database="testdb"
)
```

More paths — SQLAlchemy, cookbook examples, MCP — on the
[Get Started](get-started.md) page.

## Ecosystem map

| Language | Packages | Status |
|---|---|---|
| Python | pycubrid, sqlalchemy-cubrid | Stable, on PyPI |
| Python | cubrid-mcp-server | Beta, on PyPI |
| Python | cubrid-cookbook-python | Examples; not a package |
| TypeScript | cubrid-client | 1.x, on npm; not certified as production-ready |
| TypeScript | drizzle-cubrid | Before 1.0, on npm |
| Go | cubrid-go (`database/sql`), gorm-cubrid | In progress, before 1.0 |
| Rust | cubrid-rs (protocol, client, tokio, pool) | In progress, not on crates.io |
| Rust | diesel-cubrid | Pre-release; Diesel backend built on cubrid-rs |

See [Packages](packages.md) for what each one supports today and
[Roadmap](roadmap.md) for the maturity matrix.
