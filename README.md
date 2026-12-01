# .github

Organization-level defaults for the [FaisChap](https://github.com/FaisChap) GitHub organization.

> This repository is **public**. It must never contain confidential product specifications, financial targets, infrastructure details, credentials or private endpoints. Internal documentation lives in the private `docs` repository.

## Purpose

- Organization profile shown on the FaisChap GitHub page (`profile/README.md`).
- Default community health files inherited by repositories that do not define their own (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, issue and pull request templates).
- Reusable GitHub Actions workflow templates (`workflow-templates/`).
- Public reference of FaisChap engineering principles for humans and AI agents (`AGENTS.md`).

## Product context

FaisChap is a social commerce and live commerce platform initiated by GENIUS GROUPS SAS. Initial market: Côte d'Ivoire. See `profile/README.md` for the public introduction.

## Scope and responsibilities

| In scope | Out of scope |
| --- | --- |
| Public organization profile | Product source code |
| Default community health files | Internal product and business documentation |
| Workflow templates | Infrastructure configuration |
| Public engineering principles | Secrets, credentials, private endpoints |

## Technology stack

Markdown, YAML (GitHub issue forms and GitHub Actions workflow templates).

## Architecture overview

FaisChap uses a multi-repository organization:

| Repository | Responsibility |
| --- | --- |
| `.github` | Organization profile, standards and workflow templates (this repository) |
| `core-api` | Go backend: business domains and transactional engine |
| `customer-mobile` | React Native application for buyers and merchants |
| `customer-web` | Next.js public marketplace and web live shopping |
| `seller-studio` | Next.js merchant management portal |
| `admin-portal` | Next.js internal administration platform |
| `shared-sdk` | TypeScript API client and generated API contracts |
| `infrastructure` | Infrastructure as code and operational tooling |
| `docs` | Internal knowledge base and architecture decisions |

All repositories except `.github` are private.

## Directory structure

```text
.
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── profile/
│   └── README.md
├── .github/
│   ├── CODEOWNERS
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
└── workflow-templates/
```

## Prerequisites

- Git.
- Node.js 22 or later, only to run the Markdown linter locally.

## Installation

```sh
git clone https://github.com/FaisChap/.github.git
```

No dependencies need to be installed.

## Environment variables

None.

## Development commands

```sh
npx --yes markdownlint-cli2 "**/*.md"
```

## Testing

The `Docs CI` workflow lints Markdown on every pull request and on pushes to `main`. Workflow templates are validated by using them in the product repositories.

## Integration points

- GitHub renders `profile/README.md` on the organization page.
- GitHub applies the community health files and issue/PR templates to every organization repository that does not override them.
- GitHub offers `workflow-templates/` when creating a workflow in an organization repository. Templates in a public `.github` repository are available to private repositories of the organization.

## Contribution guidelines

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes go through pull requests using Conventional Commits.

## Security considerations

- This repository is public: review every change for confidential content before merging.
- Report vulnerabilities according to [SECURITY.md](SECURITY.md).

## Current implementation status

| Item | Status |
| --- | --- |
| Organization profile | Implemented |
| Community health files | Implemented |
| Issue and pull request templates | Implemented |
| Go and TypeScript workflow templates | Implemented |
| Official contact channels, brand assets | Not defined — pending GENIUS GROUPS SAS decision |

## Proprietary notice

Copyright © GENIUS GROUPS SAS. All rights reserved. No open-source license is granted.
