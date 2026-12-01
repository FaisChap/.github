# FaisChap

**Social commerce infrastructure for Africa.**
A GENIUS GROUPS SAS company.

FaisChap is a social and transactional ecosystem that lets merchants turn their smartphones into interactive storefronts and their audiences into customers. It combines live shopping, a marketplace, merchant tooling and secure digital transactions in a single mobile-first experience.

## Mission

Simplify how African consumers, merchants and creators discover, buy, sell and distribute products.

## Vision

Build Africa's leading social commerce infrastructure by combining commerce, entertainment, communities and digital transactions.

## Relationship with GENIUS GROUPS SAS

FaisChap is a product initiative started and operated by GENIUS GROUPS SAS. The initial market is Côte d'Ivoire, with a long-term pan-African ambition.

## Product ecosystem

| Domain | Purpose |
| --- | --- |
| FaisChap Live | Interactive live shopping |
| FaisChap Market | Product discovery and marketplace |
| FaisChap Business | Merchant management tools |
| FaisChap Clips | Shoppable short-form videos |
| FaisChap Creators | Creator and affiliate commerce |
| FaisChap Wholesale | B2B and wholesale commerce |
| FaisChap Ads | Sponsored commercial visibility |
| FaisChap Delivery | Logistics orchestration |

These are business domains of one ecosystem, not necessarily separate applications. Availability of each domain depends on the product roadmap.

## Engineering philosophy

- **Mobile-first and low-bandwidth-first.** The product must work on unstable mobile networks.
- **Transactional integrity.** Money, orders and inventory are handled with explicit, auditable and idempotent operations.
- **Simplicity before scale.** A modular monolith with clear domain boundaries, extracted into services only when justified.
- **Security by design.** Least privilege, no secrets in source control, reviewed changes.
- **Documented decisions.** Significant technical choices are recorded as Architecture Decision Records.
- **Human and AI collaboration.** Every repository carries explicit engineering context for engineers and AI agents.

## Technology overview

Go, PostgreSQL and Redis on the backend; React Native and Next.js with TypeScript on the clients; OpenAPI contracts between them; Docker, Terraform and GitHub Actions for delivery. This baseline is provisional and evolves through recorded architecture decisions.

## Proprietary notice

Copyright © GENIUS GROUPS SAS. All rights reserved.
FaisChap source code, documentation and assets are proprietary. No license is granted to use, copy, modify or distribute them unless explicitly stated in writing by GENIUS GROUPS SAS.
