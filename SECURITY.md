# Security Policy

FaisChap handles commerce and payment-related data. Security issues are treated as a priority.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security vulnerability.**

- **Organization members:** use GitHub private vulnerability reporting on the affected repository (Security tab → Report a vulnerability), or contact an organization owner directly.
- **External reporters:** use GitHub private vulnerability reporting on this repository: <https://github.com/FaisChap/.github/security/advisories/new>.

Include:

- The affected repository, component or URL.
- A description of the issue and its potential impact.
- Steps to reproduce or a proof of concept.
- Any suggested mitigation.

Never include real customer data, credentials or payment information in a report.

## What to expect

Reports are acknowledged and triaged by the organization owners. Response timelines and a formal disclosure policy are not yet defined and will be published here once approved by GENIUS GROUPS SAS.

## Scope

All repositories of the FaisChap GitHub organization and the services built from them.

## Baseline requirements for contributors

- Never commit secrets, credentials, tokens, private keys or Terraform state.
- Never log secrets, authentication tokens or full payment identifiers.
- Never weaken authentication, authorization, input validation or payment verification controls.
- Keep dependencies up to date and act on dependency alerts.
- Report any suspected secret exposure immediately so it can be rotated.

## Supported versions

FaisChap is in its engineering foundation phase. No public release exists yet.
