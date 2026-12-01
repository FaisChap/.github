# Contributing to FaisChap

FaisChap repositories are proprietary and developed by authorized contributors of GENIUS GROUPS SAS. These rules apply to every repository in the organization unless a repository defines stricter ones.

## Before you start

1. Read the repository `README.md` and `AGENTS.md`.
2. Check the internal `docs` repository for the relevant business rules and Architecture Decision Records.
3. Make sure the work is tracked by an issue with an agreed scope.

## Workflow

1. Create a branch from `main`:
   - `feat/<feature-name>`
   - `fix/<issue-name>`
   - `refactor/<module-name>`
   - `docs/<topic>`
   - `chore/<topic>`
2. Make small, focused commits using [Conventional Commits](https://www.conventionalcommits.org/).
3. Run the repository's lint, type-check, test and build commands locally.
4. Open a pull request and fill in the template.
5. Address review comments. Pull requests are squash-merged and the branch is deleted.

Direct pushes to `main` are reserved for initial repository bootstrap.

## Commit messages

```text
<type>(<optional scope>): <summary>
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`, `revert`.

## Pull request expectations

- One logical change per pull request.
- Tests added or updated for changed behavior.
- Documentation updated when behavior, configuration or architecture changes.
- No secrets, credentials, personal data or production data.
- New dependencies are justified in the description.
- Significant architectural choices are recorded as an ADR in `docs`.

## Engineering standards

- English for code, identifiers and technical documentation.
- Semantic Versioning for versioned artifacts.
- API contracts are defined in OpenAPI and owned by `core-api`.
- Monetary amounts are integers in the smallest currency unit with an explicit currency.
- Authorization, validation and payment security controls are never bypassed, including in tests and local tooling.

## AI-assisted contributions

AI agents follow the same rules as human contributors and the operating rules in `AGENTS.md`. The person who opens the pull request is accountable for its content.

## Intellectual property

All contributions are the property of GENIUS GROUPS SAS. Do not include third-party code whose license is incompatible with proprietary use.
