# .github

Paramètres par défaut de l'organisation GitHub [FaisChap](https://github.com/FaisChap).

> Ce repository est **public**. Il ne doit jamais contenir de spécifications produit confidentielles, d'objectifs financiers, de détails d'infrastructure, d'identifiants ni d'endpoints privés. La documentation interne se trouve dans le repository privé `docs`.

## Objet

- Profil de l'organisation affiché sur la page GitHub de FaisChap (`profile/README.md`).
- Fichiers communautaires par défaut hérités par les repositories qui n'en définissent pas (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, modèles de tickets et de pull requests).
- Modèles de workflows GitHub Actions réutilisables (`workflow-templates/`).
- Référence publique des principes d'ingénierie de FaisChap pour les humains et les agents IA (`AGENTS.md`).

## Contexte produit

FaisChap est une plateforme sociale, vidéo et transactionnelle initiée par GENIUS GROUPS SAS. Marché initial : Côte d'Ivoire. Présentation publique : `profile/README.md`.

## Périmètre

| Dans le périmètre | Hors périmètre |
| --- | --- |
| Profil public de l'organisation | Code source du produit |
| Fichiers communautaires par défaut | Documentation produit et métier interne |
| Modèles de workflows | Configuration d'infrastructure |
| Principes d'ingénierie publics | Secrets, identifiants, endpoints privés |

## Stack technique

Markdown, YAML (formulaires de tickets GitHub et modèles de workflows GitHub Actions).

## Organisation des repositories

| Repository | Responsabilité |
| --- | --- |
| `.github` | Profil, standards et modèles de workflows de l'organisation (ce repository) |
| `core-api` | Backend Go : domaines métier et moteur transactionnel |
| `customer-mobile` | Application React Native : vidéo, achat et vente |
| `customer-web` | Expérience Web Next.js : vidéo, boutiques, lives et achat |
| `seller-studio` | Portail marchand Next.js |
| `admin-portal` | Plateforme d'administration interne Next.js |
| `shared-sdk` | Client API TypeScript et contrats d'API générés |
| `infrastructure` | Configuration de déploiement et outillage opérationnel |
| `docs` | Base de connaissance interne et décisions d'architecture |

Tous les repositories sauf `.github` sont privés.

## Structure des répertoires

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

## Prérequis

Git. Node.js 22 ou plus uniquement pour exécuter localement le lint Markdown, ce qui est facultatif.

## Installation

```sh
git clone https://github.com/FaisChap/.github.git
```

Aucune dépendance à installer.

## Variables d'environnement

Aucune.

## Commandes

```sh
npx --yes markdownlint-cli2 "**/*.md"
```

## Tests

Le workflow `Docs CI` vérifie le Markdown à chaque push sur `main`. Les modèles de workflows sont validés par leur utilisation dans les repositories produit.

## Points d'intégration

- GitHub affiche `profile/README.md` sur la page de l'organisation.
- GitHub applique les fichiers communautaires et les modèles de tickets et de pull requests aux repositories qui ne les redéfinissent pas.
- GitHub propose `workflow-templates/` lors de la création d'un workflow dans un repository de l'organisation.

## Contribution

Voir [CONTRIBUTING.md](CONTRIBUTING.md). Pendant la phase MVP, les modifications sont commitées directement sur `main` en Conventional Commits.

## Sécurité

- Ce repository est public : relire chaque modification pour s'assurer qu'aucun contenu confidentiel n'est publié.
- Signaler les vulnérabilités selon [SECURITY.md](SECURITY.md).

## État

| Élément | État |
| --- | --- |
| Profil de l'organisation | En place |
| Fichiers communautaires | En place |
| Modèles de tickets et de pull requests | En place |
| Modèles de workflows Go et TypeScript | En place |
| Canaux de contact officiels, éléments de marque | Non définis — en attente de décision de GENIUS GROUPS SAS |

## Mention de propriété

Copyright © GENIUS GROUPS SAS. Tous droits réservés. Aucune licence open source n'est accordée.
