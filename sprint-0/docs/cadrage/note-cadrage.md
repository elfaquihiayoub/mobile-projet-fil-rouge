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
(→ adherent, → exemplaire_livre). Détail dans `sesion-1/library-admin/database/library.sql` (branche `main`).

## 6. Contraintes

- Stack cible : Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js,
  PHPUnit, Git. Prototype session 1 : PHP MVC vanilla sous XAMPP.
- Un seul administrateur, pas de gestion multi-bibliothèques.
- Interface en français, responsive (sidebar repliable sur mobile).

## 7. Planning prévisionnel

Sprint 0 cadrage (16 pts) → Must Have du backlog (51 pts, dont
l'authentification US-12) → Should Have (10) → Could Have (8).
Total 17 stories, 69 points. Détail : `scrum/product-backlog.md`.

## 8. Risques et points à confirmer

- Double emprunt : déjà bloqué dans le prototype session 1
  (livres disponibles + `isBookAvailable()`) ; à durcir et tester
  en Laravel (US-09), sans contrainte base de données pour l'instant.
- Suppression d'un adhérent/livre ayant des emprunts : bloquée par
  `ON DELETE RESTRICT`, message utilisateur à soigner.
- Authentification : Must Have (US-12), comme un vrai projet ;
  absente du prototype, ne pas exposer l'app hors local avant sa livraison.
- Tests automatisés PHPUnit : Should Have (US-14), dans la stack cible.

## 9. Critère de sortie du Sprint 0

Dossier sprint-0 complet (docs, backlog, maquette, rapport, présentation),
prototype de référence sur `main` (`sesion-1/library-admin`),
installation locale documentée et vérifiable.
