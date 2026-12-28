# CUBRID Lab — Organization Landing Site

[![Docs](https://img.shields.io/badge/site-cubrid--lab.github.io-FF6600)](https://cubrid-lab.github.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository hosts the **cubrid-lab organization landing site** at
<https://cubrid-lab.github.io/> — an ecosystem portal for the open-source
CUBRID client libraries maintained by the [cubrid-lab](https://github.com/cubrid-lab)
organization.

## What lives here

| Path | Purpose |
|---|---|
| `docs/` | MkDocs Material source (Home, Packages, Documentation hub, Get Started, Roadmap, Community, About) |
| `mkdocs.yml` | Site configuration and navigation |
| `.github/workflows/docs.yml` | GitHub Pages build & deploy (same pattern as all cubrid-lab repos) |

## Local development

```bash
pip install mkdocs-material pymdown-extensions
mkdocs serve
# open http://localhost:8000
```

Build check (the deploy workflow runs it on `main`, not on pull requests):

```bash
mkdocs build --strict
```

## Site updates

The site has no versions, tags or GitHub Releases. A deploy publishes this
website only; it does not release a CUBRID Lab package. Each package lists its
own releases in its repository.

- **What is on `main`:** the [commit history of `docs/`](https://github.com/cubrid-lab/cubrid-lab.github.io/commits/main/docs)
  and of [`mkdocs.yml`](https://github.com/cubrid-lab/cubrid-lab.github.io/commits/main/mkdocs.yml).
  Each commit links to its pull request, author and discussion.
- **What is live:** the newest successful run of the
  [docs workflow](https://github.com/cubrid-lab/cubrid-lab.github.io/actions/workflows/docs.yml?query=branch%3Amain+is%3Asuccess).
  It names the commit it deployed. A merged change is not live until that run
  finishes.

Main changes to what readers saw:

| Merged | Change | Author |
|---|---|---|
| 2026-12-28 | **Correction:** the pages called all four Python projects stable, listed Python 3.10 and showed undated counts and a +588% figure without a published run. Each project now has the status that it declares itself, with links to the evidence ([#40](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/40)) | @yeongseon |
| 2026-12-19 | Contest award on the home page ([#33](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/33)) | @yeongseon |
| 2026-12-10 | Search descriptions for Get Started and Community, and `robots.txt` ([#37](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/37)) | @yeongseon |
| 2026-10-25 | CUBRID Lab emblem as the site logo and favicon ([#14](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/14)) | @yeongseon |
| 2026-09-13 | **Correction:** the SQLAlchemy example in Get Started used `cubrid+cubrid://` and now uses `cubrid+pycubrid://` ([#7](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/7)) | @yeongseon |
| 2026-09-13 | New home page with reworded claims, package cards and a band of test, coverage and release counts; package cards on the Documentation page ([#3](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/3)) | @yeongseon |
| 2026-09-13 | First version of the site ([#2](https://github.com/cubrid-lab/cubrid-lab.github.io/pull/2)) | @yeongseon |

Add a row only when a change corrects a claim, moves or removes a page, or adds
a section. The commit history covers the rest.

## Content policy

- **English-first**: canonical content is English; Korean translations follow
  the org-wide `README.ko.md` sync pattern.
- **No AI-authorship narrative**: public content describes the verification
  system (tests, CI gates), not who or what authored the code.
- **Metrics hygiene**: numbers are sourced from the verified metrics snapshot
  and re-measured at release milestones — no stale star/download badges.
- Claims are stated defensibly (e.g. "the first *publicly available* CUBRID
  MCP server", not "world's first").

## Contributing

See the [Community page](https://cubrid-lab.github.io/community/) for the
issue-first workflow, commit conventions, and translation governance used
across all cubrid-lab repositories.

## License

[MIT](LICENSE) — matching the stable cubrid-lab packages.
