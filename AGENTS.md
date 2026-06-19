# AGENTS.md

This file provides guidance to AI coding agents (Codex, Copilot, etc.) when working with this repository.

## Project Overview

**documentations** — MkDocs-based documentation for FIMS (Financial Information Management System). Covers backend domain design, API behavior, architecture decisions, and production deployment notes.

## Tech Stack

- **MkDocs** with **Material theme**
- Markdown source files in `docs/`
- Deployed as a static site

## Essential Commands

```bash
# Install dependencies (first time)
pip install mkdocs-material

# Serve docs locally with live reload
mkdocs serve
# → http://127.0.0.1:8000/

# Build static site
mkdocs build
# → Output in site/

# Deploy to GitHub Pages
mkdocs gh-deploy
```

## Site Structure

```
docs/
├── index.md                        # Home page
├── about.md                        # About FIMS
├── backend/
│   ├── sob/                        # Set of Books docs
│   ├── general_ledger/             # General Ledger docs
│   └── report/                     # Financial Reports docs
├── go_to_production/
│   └── todos.md                    # Production readiness checklist
└── archived/
    └── design.md                   # Archived design documents
```

Navigation is defined in `mkdocs.yml`.

## Writing Guidelines

- Use **Material theme** admonitions for notes, warnings, tips: `!!! note`, `!!! warning`
- Link between pages using relative paths: `[text](../other-page.md)`
- Code blocks should specify language for syntax highlighting
- Keep domain terms consistent with the backend codebase:
  - SoB / 账套 (Set of Books)
  - 总账 (General Ledger)
  - 凭证 (Journal)
  - 科目 (Account)
  - 期间 (Period)

## Adding New Pages

1. Create the `.md` file under `docs/`
2. Add it to the `nav:` section in `mkdocs.yml`
3. Run `mkdocs serve` to preview
