# Documentation UI (local site)

This repo includes a lightweight documentation UI powered by **MkDocs Material**.

## Install

```bash
python -m pip install -r requirements-docs.txt
```

## Run locally

```bash
mkdocs serve
```

Then open the printed local address in your browser.

## Notes

- Source content lives in `docs/` (same tree as the repo handbook).
- Site config is `mkdocs.yml`.
- Mermaid diagrams are rendered via `pymdownx.superfences` + the Material theme.
