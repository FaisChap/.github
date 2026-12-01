# AGENTS.md — FaisChap organization reference

This file serves two purposes:

1. It instructs AI agents working **in this `.github` repository**.
2. It is the public reference of the rules every FaisChap repository restates in its own `AGENTS.md`.

Agents do not inherit instructions across repositories. Each repository's own `AGENTS.md` is authoritative for work in that repository. The canonical internal AI context lives in the private `docs` repository under `ai/`.

## Project identity

- Product: FaisChap, a social commerce and live commerce platform.
- Owner: GENIUS GROUPS SAS. Proprietary software, all rights reserved.
- Initial market: Côte d'Ivoire. Long-term market: Africa.

## Repository responsibility

Organization profile, default community health files, issue and pull request templates, workflow templates. Nothing else.

## Business context

FaisChap lets merchants sell through live video, a marketplace and storefronts, with integrated payment and delivery tracking. Only the public summary in `profile/README.md` may appear here. Detailed business context is confidential and stored in `docs`.

## Architecture

Multi-repository organization with a Go modular monolith (`core-api`), TypeScript clients (`customer-mobile`, `customer-web`, `seller-studio`, `admin-portal`), a generated TypeScript SDK (`shared-sdk`), infrastructure as code (`infrastructure`) and an internal knowledge base (`docs`). See `README.md` for the repository map.

## Directory structure

See the tree in `README.md`.

## Development commands

```sh
npx --yes markdownlint-cli2 "**/*.md"
```

## Coding conventions

- English for all documentation and identifiers.
- Markdown must pass the repository markdownlint configuration.
- GitHub Actions: least-privilege `permissions`, third-party actions pinned to full commit SHAs with the version in a trailing comment.
- Conventional Commits. Branches: `feat/<name>`, `fix/<name>`, `refactor/<name>`, `docs/<name>`, `chore/<name>`.

## Testing requirements

- Markdown lint passes.
- A changed workflow template is exercised in at least one consuming repository before the change is considered verified.

## Security requirements

- **This repository is public.** Never add confidential specifications, pricing, budgets, financial targets, infrastructure details, internal URLs, credentials or personal data.
- Never invent official contact addresses, domains or brand assets.

## Allowed dependencies

None. This repository contains only Markdown and YAML.

## Architectural boundaries

- No product code, no infrastructure configuration, no internal documentation.
- Workflow templates must stay generic: no deployment jobs, no references to secrets or environments.

## Integration points

GitHub organization profile, default community health file resolution and workflow template discovery.

## Definition of Done

- Content is accurate, public-safe and written in English.
- Markdown lint passes.
- The change went through a pull request.
- `README.md` is updated when the repository structure changes.

## Prohibited practices

- Publishing confidential information.
- Adding an open-source license without written authorization from GENIUS GROUPS SAS.
- Assigning ownership to GitHub users or teams that do not exist.
- Force-pushing to `main`.

## Documentation requirements

Keep `README.md` and this file consistent with the actual repository content.

## Organization-wide agent operating rules

Every AI agent working on any FaisChap repository must:

1. Read the repository's `AGENTS.md` before making changes.
2. Inspect existing implementations before generating new code.
3. Consult the relevant documentation and Architecture Decision Records.
4. Preserve established conventions.
5. Not implement unapproved business rules.
6. Never hardcode credentials or financial parameters.
7. Never expose confidential information.
8. Avoid unnecessary dependencies and abstractions.
9. Write and execute appropriate tests.
10. Update documentation whenever behavior or architecture changes.
11. Report assumptions, limitations and unresolved decisions.
12. Never present mocked implementations as production-ready.
13. Never bypass authorization, validation or payment security controls.
14. Not modify unrelated repositories or files.
15. Prefer incremental, reviewable changes.
