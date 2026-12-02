# FaisChap

**Infrastructure de commerce social pour l'Afrique.**
Une initiative de GENIUS GROUPS SAS.

FaisChap est un réseau social vidéo dans lequel le commerce est natif. On y regarde, on découvre, on interagit et on achète, sans rupture : chaque contenu peut devenir une opportunité commerciale et chaque créateur un vendeur. Les marchands transforment leur smartphone et leurs vidéos en vitrine interactive, et leur audience en clientèle.

## Mission

Simplifier la manière dont les consommateurs, marchands et créateurs africains découvrent, achètent, vendent et distribuent des produits.

## Vision

Construire la principale infrastructure de commerce social en Afrique en associant contenu, divertissement, communautés et transactions numériques.

## Relation avec GENIUS GROUPS SAS

FaisChap est une initiative produit lancée et opérée par GENIUS GROUPS SAS. Le marché initial est la Côte d'Ivoire, avec une ambition panafricaine à long terme.

## Écosystème produit

| Domaine | Objet |
| --- | --- |
| Flux vidéo FaisChap | Vidéos verticales sociales et commerciales |
| FaisChap Live | Live shopping interactif |
| FaisChap Market | Achat de produits depuis les contenus et les boutiques |
| FaisChap Business | Outils de gestion et de création pour les marchands |
| FaisChap Creators | Commerce des créateurs et affiliation |
| FaisChap Wholesale | Commerce de gros |
| FaisChap Ads | Visibilité commerciale sponsorisée |
| FaisChap Delivery | Orchestration logistique |

Ce sont des domaines d'un même écosystème, pas nécessairement des applications séparées. Leur disponibilité dépend de la feuille de route.

## Philosophie d'ingénierie

- **Accès immédiat et simplicité radicale.** La complexité appartient au système, la simplicité à l'utilisateur.
- **Mobile d'abord, faible bande passante d'abord.** Le produit doit fonctionner sur des réseaux mobiles instables.
- **Intégrité transactionnelle.** Argent, commandes et stocks sont traités par des opérations explicites, auditables et idempotentes.
- **Production-First.** Le code est conçu pour fonctionner dans les conditions réelles dès sa création : développer, déployer, observer, corriger, livrer.
- **La simplicité avant l'échelle.** Un monolithe modulaire aux frontières de domaine claires, découpé en services uniquement lorsque c'est justifié.
- **Sécurité dès la conception.** Moindre privilège, aucun secret dans le code source.
- **Décisions documentées.** Les choix techniques significatifs sont consignés dans des Architecture Decision Records.
- **Collaboration humains et IA.** Chaque repository porte un contexte d'ingénierie explicite pour les ingénieurs et les agents IA.

## Aperçu technique

Go, PostgreSQL et Redis côté backend ; React Native et Next.js en TypeScript côté clients ; contrats OpenAPI entre les deux ; conteneurs et GitHub Actions pour la livraison. Cette base est provisoire et évolue au fil des décisions d'architecture consignées.

## Mention de propriété

Copyright © GENIUS GROUPS SAS. Tous droits réservés.
Le code source, la documentation et les éléments de FaisChap sont propriétaires. Aucune licence n'est accordée pour les utiliser, copier, modifier ou distribuer sans autorisation écrite explicite de GENIUS GROUPS SAS.
