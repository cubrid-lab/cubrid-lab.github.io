---
title: About the open-source CUBRID client projects
description: Why CUBRID Lab, an independent organization, builds open-source CUBRID drivers, ORM adapters and tools, and where to reach the project.
---

# About

**cubrid-lab** is an independent open-source organization building modern
client tooling for [CUBRID](https://www.cubrid.org/), the Apache-2.0
licensed open-source RDBMS.

## Why this exists

The latest release of the [CUBRID-Python](https://pypi.org/project/CUBRID-Python/#history)
driver on PyPI is from 2014, and integrations with current ORMs, web frameworks
and AI tools were sparse. That made it hard to use a CUBRID database from a
modern application.

cubrid-lab works on that gap with tested, documented clients. The Python driver
and SQLAlchemy dialect are stable; the [package catalog](packages.md) shows how
far the MCP server and the TypeScript, Go and Rust projects are.

## What we optimize for

- **Correctness over speed of shipping** — each repository tests against live
  CUBRID servers and documents which versions that covers.
- **Runnable truth** — claims are backed by runnable examples and
  reproducible benchmarks, not marketing copy.
- **Accessibility** — bilingual documentation (English canonical, Korean
  maintained) because a large share of CUBRID users work in Korean.

## Contact

- **GitHub organization**: [github.com/cubrid-lab](https://github.com/cubrid-lab)
- **Issues**: per-repository issue trackers (English)

This ecosystem is presented at the 2026 Korean OSS Developer Contest.
