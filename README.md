# Ashfiqur's Engineering Wiki

Personal engineering wiki built with MkDocs Material. It contains project case studies, technical capability notes, and reusable architecture explanations.

## Local Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

The local site will usually be available at `http://127.0.0.1:8000`.

## Build

```bash
mkdocs build
```

Generated files are written to `site/`.

## Content Structure

- `docs/index.md` - landing page and reading path.
- `docs/capabilities/` - technical capability map.
- `docs/architecture/` - project case studies and architecture notes.
- `docs/concurrency/` - async and realtime system notes.
- `docs/cloud/` - infrastructure and Linux networking notes.
