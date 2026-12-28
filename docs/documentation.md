---
title: Documentation for CUBRID drivers, ORMs and tools
description: Find the documentation of pycubrid, sqlalchemy-cubrid, the CUBRID Python cookbook, the CUBRID MCP server, and the TypeScript, Go and Rust projects.
---

# Documentation

Each package ships its own documentation site, versioned and deployed from
its repository. This page is the hub.

## Python { #python-stable }

<div class="grid cards" markdown>

-   :material-database:{ .lg .middle } **pycubrid**

    ---

    Connection strings, type mapping, CAS wire protocol reference,
    complete API reference.

    [:octicons-arrow-right-24: cubrid-lab.github.io/pycubrid](https://cubrid-lab.github.io/pycubrid/)

-   :material-layers-triple:{ .lg .middle } **sqlalchemy-cubrid**

    ---

    Dialect setup, schema reflection, MERGE/ENUM behavior,
    Alembic migrations.

    [:octicons-arrow-right-24: cubrid-lab.github.io/sqlalchemy-cubrid](https://cubrid-lab.github.io/sqlalchemy-cubrid/)

-   :material-book-open-variant:{ .lg .middle } **cubrid-cookbook-python**

    ---

    Runnable examples and application templates, with the
    verification status of each group.

    [:octicons-arrow-right-24: cubrid-lab.github.io/cubrid-cookbook-python](https://cubrid-lab.github.io/cubrid-cookbook-python/)

-   :material-robot:{ .lg .middle } **cubrid-mcp-server**

    ---

    Tools, resources and prompts, configuration, the security
    model and opt-in write mode.

    [:octicons-arrow-right-24: cubrid-lab.github.io/cubrid-mcp-server](https://cubrid-lab.github.io/cubrid-mcp-server/)

</div>

## Rust / Go / TypeScript — in progress

These projects have no documentation site yet; their documentation is in the
repositories. The package catalog links them and states what works today:

- [Rust packages](packages.md#rust-in-progress) — cubrid-rs workspace, sea-orm-cubrid
- [Go packages](packages.md#go-in-progress) — cubrid-go, gorm-cubrid
- [TypeScript packages](packages.md#typescript-in-progress) — cubrid-client, drizzle-cubrid

## Documentation conventions

- Every repository deploys its docs with the same MkDocs Material pipeline
  (`mkdocs build --strict` → GitHub Pages).
- Docs are bilingual where it matters most: English canonical content with
  Korean translations maintained in-repo.
- API references are generated from type-annotated sources — if the docs and
  the code disagree, the code wins; please open an issue.
