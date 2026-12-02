# Politique de sécurité

FaisChap traite des données commerciales et liées aux paiements. Les problèmes de sécurité sont traités en priorité.

## Signaler une vulnérabilité

**N'ouvrez pas de ticket, de discussion ou de pull request publics pour une vulnérabilité.**

- **Membres de l'organisation :** utilisez le signalement privé de vulnérabilité de GitHub sur le repository concerné (onglet Security → Report a vulnerability) ou contactez directement un propriétaire de l'organisation.
- **Personnes externes :** utilisez le signalement privé de vulnérabilité de ce repository : <https://github.com/FaisChap/.github/security/advisories/new>.

Indiquez :

- Le repository, le composant ou l'URL concernés.
- Une description du problème et de son impact potentiel.
- Les étapes de reproduction ou une preuve de concept.
- Toute mesure d'atténuation suggérée.

N'incluez jamais de données clients réelles, d'identifiants ni d'informations de paiement dans un signalement.

## Ce à quoi vous attendre

Les signalements sont accusés et triés par les propriétaires de l'organisation. Les délais de réponse et une politique de divulgation formelle ne sont pas encore définis ; ils seront publiés ici après approbation de GENIUS GROUPS SAS.

## Périmètre

Tous les repositories de l'organisation GitHub FaisChap et les services construits à partir d'eux.

## Exigences de base pour les contributeurs

- Ne jamais commiter de secrets, identifiants, jetons, clés privées ni états Terraform.
- Ne jamais journaliser de secrets, de jetons d'authentification ni d'identifiants de paiement complets.
- Ne jamais affaiblir l'authentification, l'autorisation, la validation des entrées ni la vérification des paiements.
- Maintenir les dépendances à jour et traiter les alertes de dépendances.
- Signaler immédiatement toute exposition suspectée d'un secret afin qu'il soit renouvelé.

## Versions prises en charge

FaisChap est en phase de fondation. Aucune version publique n'existe encore.
