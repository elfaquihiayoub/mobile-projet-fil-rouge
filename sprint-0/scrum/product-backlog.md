# Product Backlog — Library Management System

## Definition of Ready

User story comprise, critères d'acceptation écrits, données d'exemple
disponibles dans `library.sql`.

## Definition of Done

Fonctionne en local sous XAMPP, validation serveur + CSRF, affichage
échappé, testé manuellement (cas nominal + un cas d'erreur), README ou
doc mise à jour si le comportement change.

## Sprint 0 — Cadrage et fondations (18 points)

### US-01 — Cadrage produit et technique (5 points)
Vision, note de cadrage, personas, empathie, stack. **Fait (ce dossier).**

### US-02 — Reprise du code existant dans `src/` (3 points)
Code de `sesion-1/library-admin` (branche `main`) placé dans `src/`,
structure documentée. **Fait.**

### US-03 — Schéma MySQL et données de test (3 points)
4 tables, clés étrangères, jeu de test. **Fait (`library.sql`).**

### US-04 — Maquette du dashboard (3 points)
Maquette HTML interactive fidèle à l'UI kit. **Fait.**

### US-05 — Backlog, rapport, présentation (4 points)
Ce backlog, `rapport/`, `presentation/`. **Fait.**

## Sprint 1 — Durcissement du CRUD (13 points)

### US-06 — Empêcher le double emprunt d'un exemplaire (5 points)
Un livre déjà en emprunt actif ne peut pas être ré-emprunté.

### US-07 — Messages d'erreur métier clairs (3 points)
Suppression bloquée, email dupliqué : messages compréhensibles.

### US-08 — Recherche dans les listes (5 points)
Recherche par titre/auteur, nom d'adhérent, nom de rayon.

## Sprint 2 — Sécurité et accès (13 points)

### US-09 — Authentification administrateur (8 points)
Login/logout réels, session protégée, mot de passe haché.

### US-10 — Filtres emprunts (5 points)
En cours / retournés / en retard, tri par date de retour prévue.

## Sprint 3 — Statistiques, tests, polish (16 points)

### US-11 — Statistiques par rayon et par période (5 points)
### US-12 — Tests automatisés des modèles (5 points)
### US-13 — Polish UI et accessibilité (3 points)
### US-14 — Documentation d'installation finale (3 points)

## Total

60 points. Sprint 0 terminé côté cadrage ; la vérification locale
complète (XAMPP) reste le point d'entrée du Sprint 1.
