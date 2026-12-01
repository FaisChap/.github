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

Multi-repository organization with a Go modular monolith (`core-api`), TypeScript clients (`customer-mobile`, `customer-web`, `seller-studio`, `admin-portal`), a generated TypeScript SDK (`shared-sdk`), infrastructure as code (`infrastructure`) and an internal knowledge base (`docs`).

See `README.md` for the repository map.

## Directory structure

See the tree in `README.md`.

## Development commands

`npx --yes markdownlint-cli2 "**/*.md"`

## Coding conventions

- English for all documentation and identifiers.
- Markdown must pass the repository markdownlint configuration.
- GitHub Actions: least-privilege `permissions`, third-party actions pinned to full commit SHAs with the version in a trailing comment.
- Conventional Commits for all commit messages.
- All development takes place directly on `main` during the MVP development phase.
- Keep changes focused, incremental, atomic and independently verifiable.

## Git workflow — MVP phase

FaisChap adopts a **Single Branch Development Strategy** until the official delivery and acceptance of the MVP.

The `main` branch is the sole authorized development branch across all FaisChap repositories during this phase.

### Mandatory rules

- Work exclusively on `main`.
- Commit and push changes directly to `main`.
- Do not create feature branches.
- Do not create fix, refactor, documentation, chore, release, staging or development branches.
- Do not create temporary branches for individual tasks or AI agent sessions.
- Do not open pull requests for routine development during the MVP phase.
- Do not configure branch protection rules that require pull requests or prevent authorized direct pushes to `main`.
- Do not create additional branches unless explicitly authorized by the project owner.
- Never delete existing branches without explicit authorization.
- Never force-push to `main`.
- Never rewrite shared commit history.
- Never bypass existing repository security controls.

### Before starting work

Every contributor must:

1. Verify the repository's current Git status.
2. Confirm that the active branch is `main`.
3. Inspect existing local modifications and preserve unrelated work.
4. Synchronize with the latest remote changes.
5. Review the relevant implementation and documentation.

### Before committing and pushing

Every contributor must:

1. Review the complete diff.
2. Execute applicable formatting, linting, testing and build commands.
3. Verify that no credentials, sensitive data or unintended files are included.
4. Stage only files relevant to the current task.
5. Create a meaningful Conventional Commit.
6. Verify that the remote branch has not introduced conflicting changes.
7. Push directly to `main`.
8. Verify the resulting remote commit and applicable CI status.

If conflicts occur, resolve them carefully without overwriting another contributor's work.

If an existing repository rule prevents direct pushes to `main`, report the blocker. Do not silently disable security controls or create an unauthorized alternative branch.

### Parallel development

Multiple developers and agents may contribute to the same repository, but they must maintain strict task isolation.

- Avoid concurrent modifications to the same files or business modules.
- Synchronize with remote changes frequently.
- Keep commits small and focused.
- Coordinate changes affecting shared API contracts, database migrations and financial business rules.
- Stop and report conflicts that cannot be safely resolved.
- Never use destructive Git commands to resolve synchronization issues.

### Post-MVP transition

This single-branch strategy remains in effect until the MVP has been officially delivered and accepted.

Any transition to feature branches, protected release branches, mandatory pull requests or another Git workflow requires explicit approval from FaisChap engineering leadership.

Agents must not independently introduce a new branching strategy.

## Commit standards and contribution attribution

All commits must follow the Conventional Commits specification.

Approved commit prefixes include:

- `feat:`
- `fix:`
- `docs:`
- `refactor:`
- `test:`
- `chore:`
- `build:`
- `ci:`
- `perf:`
- `style:`
- `revert:`

Commit messages must describe the actual technical or functional change, not the tool, agent or process used to produce it.

### Examples of valid commits

- `feat(identity): implement phone number authentication`
- `feat(live): add live session management`
- `fix(inventory): prevent duplicate stock reservations`
- `docs(architecture): document payment integration boundaries`
- `chore: initialize repository structure`
- `test(orders): cover payment confirmation idempotency`
- `ci: configure automated build validation`

### AI attribution policy

FaisChap does not include unsolicited AI tool attribution in repository contributions.

AI agents must not add references to themselves, their providers, their models or their execution environments in:

- Git commit titles and descriptions.
- Commit trailers.
- `Co-authored-by` metadata.
- `Signed-off-by` metadata added solely for AI attribution.
- Pull request titles and descriptions.
- GitHub issues and collaboration comments.
- Release notes and changelogs.
- Source code comments and generated file headers.
- Repository README files and contributor acknowledgments.

This applies to all AI coding agents and assistants, including but not limited to:

- Devin.
- Claude.
- Claude Code.
- ChatGPT.
- Codex.
- Cursor.
- GitHub Copilot.
- Gemini.
- Windsurf.
- OpenHands.
- Aider.

### Prohibited attribution patterns

Do not generate commit messages or collaboration metadata containing statements such as:

- `Generated by Claude`
- `Generated with Claude Code`
- `Implemented by Devin`
- `Created with ChatGPT`
- `AI-generated changes`
- `Assisted by GitHub Copilot`
- `Co-authored-by: Claude`
- `Co-authored-by: Devin`
- `Co-authored-by: ChatGPT`
- `Co-authored-by: Cursor`

Do not add AI-related promotional links, signatures, badges, advertisements or branding to repository contributions.

### Git identity and collaboration

- Use the Git identity and authenticated credentials already authorized for the working environment.
- Do not independently modify global or local Git identity settings.
- Do not invent contributor names or email addresses.
- Do not impersonate employees, maintainers or organization members.
- Do not invite AI agent accounts as repository collaborators.
- Do not create GitHub users, teams or permissions dedicated to AI agents without explicit authorization.
- Do not remove legitimate contributor attribution or required legal notices.
- Do not circumvent platform-required provenance, signatures, audit logs or security disclosures.

Where an execution environment automatically enforces attribution that cannot be disabled through authorized configuration, report the limitation instead of falsifying contribution metadata.

## Testing requirements

- Markdown lint passes.
- A changed workflow template is exercised in at least one consuming repository before the change is considered verified.
- All applicable checks must pass before pushing changes to `main`.
- A failed build or test must be investigated and resolved, or explicitly reported as a blocker.
- Never disable or weaken tests solely to make a commit pass.

## Security requirements

- **This repository is public.** Never add confidential specifications, pricing, budgets, financial targets, infrastructure details, internal URLs, credentials or personal data.
- Never invent official contact addresses, domains or brand assets.
- Never commit credentials, tokens, API keys, private certificates or environment secrets.
- Never bypass GitHub security controls.
- Maintain the principle of least privilege across workflows and repository operations.

## Allowed dependencies

No application runtime dependencies.

This repository contains documentation, GitHub configuration, workflow templates and their associated metadata.

Any additional development tooling must be justified and documented.

## Architectural boundaries

- No product code, no infrastructure configuration, no internal documentation.
- Workflow templates must stay generic: no deployment jobs, no references to secrets or environments.
- Do not introduce architecture decisions that conflict with the canonical internal documentation.

## Integration points

GitHub organization profile, default community health file resolution and workflow template discovery.

## Definition of Done

A task is considered complete when:

- Content is accurate, public-safe and written in English.
- The implementation respects the repository's scope.
- Markdown lint and applicable automated checks pass.
- The complete diff has been reviewed.
- No unrelated changes or sensitive information are included.
- Documentation reflects the actual implementation.
- Changes have been committed directly to `main`.
- Commit messages follow Conventional Commits.
- No unsolicited AI attribution has been added.
- The remote commit has been verified.
- Applicable CI results have been verified or their status explicitly reported.
- `README.md` is updated when the repository structure changes.

A pull request is not required during the MVP development phase.

## Prohibited practices

- Publishing confidential information.
- Adding an open-source license without written authorization from GENIUS GROUPS SAS.
- Assigning ownership to GitHub users or teams that do not exist.
- Creating unauthorized Git branches.
- Creating feature branches during the MVP phase.
- Opening unnecessary pull requests during the MVP phase.
- Force-pushing to `main`.
- Rewriting shared Git history.
- Overwriting unrelated contributor changes.
- Committing unverified or intentionally broken implementations.
- Adding unsolicited AI attribution to commits, source code or collaboration metadata.
- Adding unauthorized AI accounts as repository collaborators.
- Falsifying Git author identities or contribution records.

## Documentation requirements

Keep `README.md` and this file consistent with the actual repository content.

Every architectural or engineering policy change must be reflected in the relevant documentation.

Organization-wide policies must be explicitly restated in every repository's own `AGENTS.md`.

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
16. Work exclusively on `main` until the official delivery and acceptance of the MVP.
17. Never create feature branches or alternative development branches without explicit authorization.
18. Commit and push completed, verified changes directly to `main`.
19. Synchronize with remote changes before beginning work and before pushing commits.
20. Preserve the work of other contributors.
21. Use professional Conventional Commit messages.
22. Never add unsolicited AI agent names, provider references or promotional attribution to repository contributions.
23. Never invent contributor identities or modify Git identity settings without authorization.
24. Verify the remote repository state after pushing changes.
25. Never independently modify the organization's engineering governance or branching strategy.

These rules apply to all FaisChap repositories and all AI-assisted engineering workflows.

**GENIUS GROUPS SAS — All rights reserved.**