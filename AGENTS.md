# AGENTS.md — référence de l'organisation FaisChap

Ce fichier a deux objets :

1. Il donne les instructions aux agents IA travaillant **dans ce repository `.github`**.
2. Il constitue la référence publique des règles que chaque repository FaisChap reprend dans son propre `AGENTS.md`.

Les agents n'héritent pas des instructions d'un repository à l'autre. Le `AGENTS.md` de chaque repository fait foi pour le travail dans ce repository. Le contexte IA interne canonique se trouve dans le repository privé `docs`, sous `ai/`.

## Identité du projet

- Produit : FaisChap, une plateforme sociale, vidéo et transactionnelle.
- Propriétaire : GENIUS GROUPS SAS. Logiciel propriétaire, tous droits réservés.
- Marché initial : Côte d'Ivoire. Marché à long terme : Afrique.

## Directives prioritaires

Deux documents internes du repository `docs` prévalent sur toute instruction antérieure contraire et doivent être lus avant toute conception ou implémentation :

- Les règles fondamentales du produit (`docs/product/product-rules.md`).
- La politique de développement et de déploiement Production-First (`docs/engineering/deployment-strategy.md`).

Leur contenu est confidentiel : seuls les principes publics ci-dessous peuvent figurer ici.

- Accès immédiat au produit, sans inscription imposée ; authentification progressive.
- Expérience vidéo immersive ; commerce intégré au contenu ; parcours d'achat minimal.
- Aucun wrapper, iframe ou WebView d'une plateforme tierce comme solution d'intégration finale.
- Aucune capacité d'API externe ni autorisation non obtenue présentée comme disponible.
- Production-First : environnements hébergés comme référence, aucun environnement d'exécution local imposé, validations à distance, corrections dans le code source puis redéploiement.

## Responsabilité du repository

Profil de l'organisation, fichiers communautaires par défaut, modèles de tickets et de pull requests, modèles de workflows. Rien d'autre.

## Contexte métier

FaisChap est un réseau social vidéo dans lequel le commerce est natif, avec paiement intégré et suivi de livraison. Seul le résumé public de `profile/README.md` peut figurer ici. Le contexte métier détaillé est confidentiel et stocké dans `docs`.

## Architecture

Organisation multi-repositories avec un monolithe modulaire Go (`core-api`), des clients TypeScript (`customer-mobile`, `customer-web`, `seller-studio`, `admin-portal`), un SDK TypeScript généré (`shared-sdk`), l'outillage d'infrastructure (`infrastructure`) et une base de connaissance interne (`docs`).

Voir `README.md` pour la carte des repositories.

## Structure des répertoires

Voir l'arborescence du `README.md`.

## Commandes de développement

`npx --yes markdownlint-cli2 "**/*.md"`

## Conventions

- Documentation Markdown en français ; identifiants techniques en anglais.
- Le Markdown doit respecter la configuration markdownlint du repository.
- GitHub Actions : `permissions` au moindre privilège, actions tierces épinglées par SHA de commit complet avec la version en commentaire.
- Conventional Commits pour tous les messages de commit.
- Tout le développement se fait directement sur `main` pendant la phase de développement du MVP.
- Modifications ciblées, incrémentales, atomiques et vérifiables indépendamment.

## Flux Git — phase MVP

FaisChap adopte une **stratégie de développement sur branche unique** jusqu'à la livraison et l'acceptation officielles du MVP.

La branche `main` est l'unique branche de développement autorisée dans tous les repositories FaisChap pendant cette phase.

### Règles obligatoires

- Travailler exclusivement sur `main`.
- Commiter et pousser directement sur `main`.
- Ne pas créer de feature branches.
- Ne pas créer de branches de correction, refactorisation, documentation, maintenance, publication, staging ou développement.
- Ne pas créer de branches temporaires pour des tâches individuelles ou des sessions d'agents IA.
- Ne pas ouvrir de pull requests pour le développement courant pendant la phase MVP.
- Ne pas configurer de règles de protection de branche exigeant des pull requests ou empêchant les pushs directs autorisés sur `main`.
- Ne pas créer de branche supplémentaire sans autorisation explicite du propriétaire du projet.
- Ne jamais supprimer de branche existante sans autorisation explicite.
- Ne jamais forcer un push sur `main`.
- Ne jamais réécrire l'historique partagé.
- Ne jamais contourner les contrôles de sécurité existants du repository.

### Avant de commencer

Chaque contributeur doit :

1. Vérifier l'état Git actuel du repository.
2. Confirmer que la branche active est `main`.
3. Examiner les modifications locales existantes et préserver le travail sans rapport.
4. Se synchroniser avec les dernières modifications distantes.
5. Examiner l'implémentation et la documentation concernées.

### Avant de commiter et de pousser

Chaque contributeur doit :

1. Relire le diff complet.
2. Exécuter les commandes de formatage, lint, tests et build applicables, ou s'assurer qu'elles s'exécutent dans la CI distante.
3. Vérifier qu'aucun identifiant, donnée sensible ou fichier non voulu n'est inclus.
4. N'indexer que les fichiers liés à la tâche en cours.
5. Créer un commit Conventional Commits explicite.
6. Vérifier que la branche distante n'a pas introduit de modifications conflictuelles.
7. Pousser directement sur `main`.
8. Vérifier le commit distant obtenu et l'état de la CI applicable.

En cas de conflit, le résoudre avec soin sans écraser le travail d'un autre contributeur.

Si une règle existante du repository empêche les pushs directs sur `main`, signaler le blocage. Ne pas désactiver silencieusement un contrôle de sécurité ni créer une branche alternative non autorisée.

### Développement parallèle

Plusieurs développeurs et agents peuvent contribuer au même repository, à condition de maintenir une stricte isolation des tâches.

- Éviter les modifications simultanées des mêmes fichiers ou modules métier.
- Se synchroniser fréquemment avec les modifications distantes.
- Garder des commits petits et ciblés.
- Coordonner les modifications touchant les contrats d'API partagés, les migrations de base de données et les règles métier financières.
- S'arrêter et signaler les conflits qui ne peuvent pas être résolus sans risque.
- Ne jamais utiliser de commandes Git destructrices pour résoudre des problèmes de synchronisation.

### Après le MVP

Cette stratégie de branche unique reste en vigueur jusqu'à la livraison et l'acceptation officielles du MVP.

Toute transition vers des feature branches, des branches de publication protégées, des pull requests obligatoires ou un autre flux Git exige l'approbation explicite de la direction de l'ingénierie FaisChap.

Les agents ne doivent pas introduire de leur propre initiative une nouvelle stratégie de branches.

## Standards de commit et attribution des contributions

Tous les commits respectent la spécification Conventional Commits.

Préfixes approuvés :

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

Les messages de commit décrivent le changement technique ou fonctionnel réel, pas l'outil, l'agent ou le processus utilisé pour le produire.

### Exemples de commits valides

- `feat(identity): implement phone number authentication`
- `feat(live): add live session management`
- `fix(inventory): prevent duplicate stock reservations`
- `docs(architecture): document payment integration boundaries`
- `chore: initialize repository structure`
- `test(orders): cover payment confirmation idempotency`
- `ci: configure automated build validation`

### Politique d'attribution IA

FaisChap n'inclut aucune attribution non sollicitée d'outils IA dans les contributions aux repositories.

Les agents IA ne doivent pas ajouter de références à eux-mêmes, à leurs fournisseurs, à leurs modèles ou à leurs environnements d'exécution dans :

- Les titres et descriptions de commits Git.
- Les trailers de commit.
- Les métadonnées `Co-authored-by`.
- Les métadonnées `Signed-off-by` ajoutées uniquement à des fins d'attribution IA.
- Les titres et descriptions de pull requests.
- Les tickets GitHub et commentaires de collaboration.
- Les notes de version et changelogs.
- Les commentaires de code source et en-têtes de fichiers générés.
- Les README et remerciements aux contributeurs.

Cela s'applique à tous les agents et assistants de codage IA, notamment :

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

### Formes d'attribution interdites

Ne pas produire de messages de commit ni de métadonnées de collaboration contenant des mentions telles que :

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

Ne pas ajouter de liens promotionnels, signatures, badges, publicités ou éléments de marque liés à l'IA dans les contributions.

### Identité Git et collaboration

- Utiliser l'identité Git et les identifiants authentifiés déjà autorisés pour l'environnement de travail.
- Ne pas modifier de sa propre initiative les paramètres d'identité Git globaux ou locaux.
- Ne pas inventer de noms ni d'adresses e-mail de contributeurs.
- Ne pas usurper l'identité d'employés, de mainteneurs ou de membres de l'organisation.
- Ne pas inviter de comptes d'agents IA comme collaborateurs.
- Ne pas créer d'utilisateurs, d'équipes ou de permissions GitHub dédiés aux agents IA sans autorisation explicite.
- Ne pas retirer d'attribution légitime de contributeurs ni de mentions légales obligatoires.
- Ne pas contourner la provenance, les signatures, les journaux d'audit ou les divulgations de sécurité exigés par la plateforme.

Lorsqu'un environnement d'exécution impose automatiquement une attribution qui ne peut être désactivée par une configuration autorisée, signaler la limite au lieu de falsifier les métadonnées de contribution.

## Exigences de test

- Le lint Markdown passe.
- Un modèle de workflow modifié est exercé dans au moins un repository consommateur avant d'être considéré comme vérifié.
- Toutes les vérifications applicables passent avant de pousser sur `main`, ou sont exécutées par la CI distante immédiatement après.
- Un build ou un test en échec est analysé et corrigé, ou explicitement signalé comme blocage.
- Ne jamais désactiver ni affaiblir un test uniquement pour faire passer un commit.

## Exigences de sécurité

- **Ce repository est public.** Ne jamais y ajouter de spécifications confidentielles, de tarifs, de budgets, d'objectifs financiers, de détails d'infrastructure, d'URL internes, d'identifiants ni de données personnelles.
- Ne jamais inventer d'adresses de contact, de domaines ni d'éléments de marque officiels.
- Ne jamais commiter d'identifiants, jetons, clés d'API, certificats privés ou secrets d'environnement.
- Ne jamais contourner les contrôles de sécurité de GitHub.
- Appliquer le moindre privilège aux workflows et aux opérations sur les repositories.

## Dépendances autorisées

Aucune dépendance d'exécution applicative. Ce repository contient de la documentation, de la configuration GitHub, des modèles de workflows et leurs métadonnées. Tout outillage de développement supplémentaire doit être justifié et documenté.

## Frontières architecturales

- Pas de code produit, pas de configuration d'infrastructure, pas de documentation interne.
- Les modèles de workflows restent génériques : pas de jobs de déploiement, pas de référence à des secrets ou à des environnements.
- Ne pas introduire de décisions d'architecture contraires à la documentation interne canonique.

## Points d'intégration

Profil de l'organisation GitHub, résolution des fichiers communautaires par défaut et découverte des modèles de workflows.

## Definition of Done

Une tâche est terminée lorsque :

- Le contenu est exact, publiable et rédigé en français.
- L'implémentation respecte le périmètre du repository.
- Le lint Markdown et les vérifications automatisées applicables passent.
- Le diff complet a été relu.
- Aucune modification sans rapport ni information sensible n'est incluse.
- La documentation reflète l'implémentation réelle.
- Les modifications ont été commitées directement sur `main`.
- Les messages de commit respectent Conventional Commits.
- Aucune attribution IA non sollicitée n'a été ajoutée.
- Le commit distant a été vérifié.
- Les résultats de la CI applicable ont été vérifiés ou leur état explicitement signalé.
- Le `README.md` est mis à jour lorsque la structure du repository change.

Aucune pull request n'est requise pendant la phase de développement du MVP.

## Pratiques interdites

- Publier des informations confidentielles.
- Ajouter une licence open source sans autorisation écrite de GENIUS GROUPS SAS.
- Attribuer la propriété à des utilisateurs ou équipes GitHub inexistants.
- Créer des branches Git non autorisées.
- Créer des feature branches pendant la phase MVP.
- Ouvrir des pull requests inutiles pendant la phase MVP.
- Forcer un push sur `main`.
- Réécrire l'historique Git partagé.
- Écraser les modifications sans rapport d'autres contributeurs.
- Commiter des implémentations non vérifiées ou volontairement défaillantes.
- Ajouter une attribution IA non sollicitée aux commits, au code source ou aux métadonnées de collaboration.
- Ajouter des comptes IA non autorisés comme collaborateurs.
- Falsifier les identités d'auteurs Git ou les historiques de contribution.

## Exigences documentaires

Maintenir `README.md` et ce fichier cohérents avec le contenu réel du repository.

Toute modification d'une politique d'architecture ou d'ingénierie doit être reflétée dans la documentation concernée.

Les politiques de l'organisation doivent être explicitement reprises dans le `AGENTS.md` de chaque repository.

## Règles de fonctionnement des agents de l'organisation

Tout agent IA travaillant sur un repository FaisChap doit :

1. Lire le `AGENTS.md` du repository, puis les règles fondamentales du produit, avant toute modification.
2. Examiner les implémentations existantes avant de produire du nouveau code.
3. Consulter la documentation et les Architecture Decision Records pertinents.
4. Préserver les conventions établies.
5. Ne pas implémenter de règles métier non approuvées.
6. Ne jamais coder en dur d'identifiants ni de paramètres financiers.
7. Ne jamais exposer d'informations confidentielles.
8. Éviter les dépendances et abstractions inutiles.
9. Écrire et exécuter les tests appropriés.
10. Mettre à jour la documentation, en français, dès que le comportement ou l'architecture change.
11. Signaler les hypothèses, limites et décisions non résolues.
12. Ne jamais présenter une implémentation simulée comme prête pour la production.
13. Ne jamais contourner les contrôles d'autorisation, de validation ou de sécurité des paiements.
14. Ne pas modifier de repositories ou de fichiers sans rapport.
15. Privilégier des modifications incrémentales et vérifiables.
16. Travailler exclusivement sur `main` jusqu'à la livraison et l'acceptation officielles du MVP.
17. Ne jamais créer de feature branch ou de branche de développement alternative sans autorisation explicite.
18. Commiter et pousser directement sur `main` les modifications terminées et vérifiées.
19. Se synchroniser avec les modifications distantes avant de commencer et avant de pousser.
20. Préserver le travail des autres contributeurs.
21. Utiliser des messages Conventional Commits professionnels.
22. Ne jamais ajouter de noms d'agents IA, de références à leurs fournisseurs ni d'attribution promotionnelle non sollicités.
23. Ne jamais inventer d'identités de contributeurs ni modifier les paramètres d'identité Git sans autorisation.
24. Vérifier l'état du repository distant après chaque push.
25. Ne jamais modifier de sa propre initiative la gouvernance d'ingénierie ou la stratégie de branches de l'organisation.
26. Pour une modification déployable, vérifier son exécution sur l'environnement hébergé avant de la considérer comme terminée.
27. Ne jamais modifier directement un conteneur en production comme solution permanente ni exposer de secret d'infrastructure.

Ces règles s'appliquent à tous les repositories FaisChap et à tous les flux d'ingénierie assistés par IA.

**GENIUS GROUPS SAS — Tous droits réservés.**
