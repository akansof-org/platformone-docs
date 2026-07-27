# PlatformOne Docs

Central documentation for Akansof PlatformOne.

## Status

Draft documentation foundation for Stage 1 of the implementation roadmap.

## Ownership

- Owner: PlatformOne
- Reviewers: Security and SRE functions where relevant

## What This Repository Contains

- `docs/`: MkDocs and Backstage TechDocs source content
- `docs/planning/`: Stage 0 planning documents
- `docs/decisions/`: Architecture Decision Records
- `docs/standards/`: PlatformOne standards
- `docs/templates/`: Documentation templates
- `.github/workflows/`: Documentation validation workflows

## Local Development

Install dependencies:

```sh
python3 -m pip install -r requirements.txt
```

Serve the site locally:

```sh
mkdocs serve
```

Build the site:

```sh
mkdocs build --strict
```

## Validation

The documentation workflow validates:

- MkDocs build
- Markdown lint
- Link checking

## Security

Do not publish secrets, real account IDs, private credentials, personal data, or active infrastructure access details.

## Documentation

Start at `docs/index.md`.

