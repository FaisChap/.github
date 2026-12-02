# Contribuer à FaisChap

Les repositories FaisChap sont propriétaires et développés par des contributeurs autorisés de GENIUS GROUPS SAS. Ces règles s'appliquent à chaque repository de l'organisation, sauf si un repository en définit de plus strictes.

## Avant de commencer

1. Lire le `README.md` et le `AGENTS.md` du repository.
2. Consulter le repository interne `docs` : règles fondamentales du produit, politique de développement et de déploiement, règles métier et Architecture Decision Records.
3. S'assurer que le travail a un périmètre convenu.

## Flux de travail (phase MVP)

Jusqu'à la livraison officielle du MVP, `main` est l'unique branche de développement.

1. Vérifier `git status` et se placer sur `main`.
2. Synchroniser : `git pull --rebase origin main`.
3. Faire des commits petits et cohérents en [Conventional Commits](https://www.conventionalcommits.org/).
4. Relire le diff complet.
5. Pousser directement sur `main`.
6. Vérifier la CI distante et, pour une application déployable, le déploiement et son bon fonctionnement.

Aucune feature branch ni pull request de routine pendant la phase MVP. Pas de force-push ni de réécriture de l'historique partagé.

## Messages de commit

```text
<type>(<portée facultative>): <résumé>
```

Types : `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`, `style`, `revert`. Le message décrit le changement réel, pas l'outil qui l'a produit.

## Attentes

- Une modification logique par commit.
- Tests ajoutés ou mis à jour pour tout comportement modifié ; vérifications exécutées dans la CI distante.
- Documentation mise à jour, en français, lorsque le comportement, la configuration ou l'architecture change.
- Aucun secret, identifiant, donnée personnelle ou donnée de production.
- Nouvelles dépendances justifiées.
- Choix d'architecture significatifs consignés en ADR dans `docs`.

## Standards d'ingénierie

- Documentation Markdown en français ; identifiants de code, routes et entités techniques en anglais.
- Semantic Versioning pour les artefacts versionnés.
- Contrats d'API définis en OpenAPI et détenus par `core-api`.
- Montants monétaires en entiers dans la plus petite unité de la devise, avec devise explicite.
- Les contrôles d'autorisation, de validation et de sécurité des paiements ne sont jamais contournés, y compris dans les tests et l'outillage.
- Aucun environnement d'exécution local n'est imposé : les validations sont réalisées à distance.

## Contributions assistées par IA

Les agents IA suivent les mêmes règles que les contributeurs humains et les règles de `AGENTS.md`. Aucune attribution promotionnelle d'outil IA n'est ajoutée aux commits ou métadonnées de collaboration. La personne qui pousse un commit en est responsable.

## Propriété intellectuelle

Toutes les contributions sont la propriété de GENIUS GROUPS SAS. N'incluez aucun code tiers dont la licence est incompatible avec un usage propriétaire.
