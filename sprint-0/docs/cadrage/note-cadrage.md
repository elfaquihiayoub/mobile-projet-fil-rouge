# Note de cadrage — Library Management System

## 1. Problème

Le suivi manuel des livres et des emprunts est lent et source d'erreurs :
disponibilité inconnue, retards invisibles, historique absent.

## 2. Réponse apportée par le produit

Un dashboard administrateur web (stack cible Laravel / MySQL, prototype
session 1 en PHP MVC vanilla) qui gère adhérents,
rayons, livres, emprunts et retours, avec statistiques en page d'accueil.

## 3. Acteurs

| Acteur | Rôle |
|---|---|
| Administrateur / bibliothécaire | Utilisateur unique du MVP : tout le CRUD, emprunts, retours |
| Adhérent | Enregistré dans le système, n'a pas de compte dans le MVP |

## 4. Périmètre du MVP

### Inclus

Dashboard statistique ; CRUD adhérents, rayons, livres ;
création/consultation des emprunts ; enregistrement des retours ;
validation serveur, CSRF, échappement HTML.

### Exclus du MVP

Authentification (placeholder actuel), espace public, réservations,
amendes, notifications, tests automatisés.

## 5. Modèle de données (résumé du README)

`adherent`, `rayon`, `exemplaire_livre` (→ rayon), `emprunt`
(→ adherent, → exemplaire_livre). Détail dans `src/database/library.sql`.

## 6. Contraintes

- Stack cible : Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js,
  PHPUnit, Git. Prototype session 1 : PHP MVC vanilla sous XAMPP.
- Un seul administrateur, pas de gestion multi-bibliothèques.
- Interface en français, responsive (sidebar repliable sur mobile).

## 7. Planning prévisionnel

Sprint 0 cadrage/fondations → Sprint 1 durcissement CRUD →
Sprint 2 authentification et recherche → Sprint 3 statistiques,
tests et polish. Détail : `scrum/product-backlog.md`.

## 8. Risques et points à confirmer

- Double emprunt du même exemplaire : à empêcher explicitement.
- Suppression d'un adhérent/livre ayant des emprunts : bloquée par
  `ON DELETE RESTRICT`, message utilisateur à soigner.
- Authentification absente : ne pas exposer l'app hors local avant Sprint 2.

## 9. Critère de sortie du Sprint 0

Dossier sprint-0 complet (docs, backlog, maquette, rapport, présentation),
code repris dans `src/`, installation locale documentée et vérifiable.
