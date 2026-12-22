# Product Backlog initial — Library Management System

> **Statut :** proposition à valider avec le Product Owner
> (ES-SARRAJ FOUAD, formateur). Sprint 0 : 3 semaines.
> Stack cible : Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js,
> PHPUnit, Git. Prototype existant : session 1, PHP MVC vanilla
> (branche `main`, `sesion-1/library-admin`).
> Règles métier confirmées : emprunt **7 jours**, maximum **3 livres**
> par adhérent, **pas d'amendes** de retard.

## 1. Règles de construction du backlog

### Format d'une User Story

> **En tant que** [utilisateur], **je veux** [besoin], **afin de** [bénéfice].

### Critères INVEST

- **I — Indépendante :** réalisable séparément autant que possible.
- **N — Négociable :** détails discutables avec le Product Owner.
- **V — Valorisable :** valeur pour l'administrateur ou le produit.
- **E — Estimable :** besoin assez compris pour être estimé.
- **S — Small :** réalisable dans un Sprint.
- **T — Testable :** critères d'acceptation vérifiables.

### Estimation en Story Points

Suite de Fibonacci : **1, 2, 3, 5, 8**. Les points mesurent l'effort
global (complexité, travail, incertitude), pas des heures.

### Priorisation MoSCoW

- **Must Have :** indispensable à la première version utilisable.
- **Should Have :** important, la première version peut fonctionner sans.
- **Could Have :** utile si la capacité le permet.
- **Won't Have :** exclu de cette version.

### Definition of Ready

Story comprise, critères d'acceptation écrits, données d'exemple
disponibles, règle métier confirmée par le Product Owner.

### Definition of Done

Fonctionne en local, validation serveur + CSRF, affichage échappé,
test PHPUnit ou test manuel documenté (cas nominal + cas d'erreur),
documentation mise à jour si le comportement change.

## 2. Epics du projet

| Epic | Objectif | User Stories |
|---|---|---|
| **EPIC-01 — Cadrage & Fondations** | Cadrer le produit et préparer la base technique Laravel. | US-01, US-02, US-03, US-04, US-05 |
| **EPIC-02 — Catalogue & Adhérents** | Gérer les adhérents, les rayons et les livres. | US-06, US-07, US-08 |
| **EPIC-03 — Emprunts & Retours** | Prêter et récupérer les livres selon les règles métier. | US-09, US-10, US-11 |
| **EPIC-04 — Sécurité & Qualité** | Protéger l'accès et fiabiliser l'application. | US-12, US-13, US-14, US-15, US-16, US-17 |

## 3. Product Backlog ordonné par priorité MoSCoW

## Must Have — indispensables pour la première version

### US-01 — Cadrage produit et technique

- **Epic :** EPIC-01 — Cadrage & Fondations
- **User Story :** En tant qu'équipe projet, je veux cadrer le produit
  (vision, personas, stack) afin de construire la bonne application.
- **Story Points :** **5** — **Fait (Sprint 0).**
- **Critères d'acceptation :**
  - Vision, note de cadrage, personas et stack technique écrits.
  - Règles métier confirmées : 7 jours, 3 livres max, pas d'amendes.

### US-02 — Installer Laravel et les migrations

- **Epic :** EPIC-01 — Cadrage & Fondations
- **User Story :** En tant que développeur, je veux un projet Laravel
  configuré avec MySQL afin de porter le prototype session 1.
- **Story Points :** **3**
- **Critères d'acceptation :**
  - Laravel installé, `.env` configuré, page d'accueil accessible.
  - Migrations des 4 tables exécutées sans erreur.
  - Tailwind CSS, Preline UI et Alpine.js intégrés aux vues Blade.

### US-03 — Schéma MySQL et données de test

- **Epic :** EPIC-01 — Cadrage & Fondations
- **User Story :** En tant que développeur, je veux le schéma des
  4 tables avec des données d'exemple afin de tester les écrans.
- **Story Points :** **3** — **Fait côté prototype (`library.sql`).**
- **Critères d'acceptation :**
  - Tables `adherent`, `rayon`, `exemplaire_livre`, `emprunt`.
  - Clés étrangères avec `ON DELETE RESTRICT`, email adhérent unique.
  - Jeu de test : adhérents, rayons, livres, emprunts en cours et en retard.

### US-04 — Maquette du dashboard

- **Epic :** EPIC-01 — Cadrage & Fondations
- **User Story :** En tant qu'administrateur, je veux voir la maquette
  du dashboard afin de valider l'interface avant le développement.
- **Story Points :** **3** — **Fait (Sprint 0).**
- **Critères d'acceptation :**
  - Maquette HTML interactive fidèle à l'UI kit.
  - Navigation sidebar : dashboard, adhérents, rayons, livres, emprunts, retours.

### US-05 — Backlog, rapport et présentation

- **Epic :** EPIC-01 — Cadrage & Fondations
- **User Story :** En tant qu'équipe projet, je veux le backlog, le
  rapport et la présentation afin de présenter le Sprint 0 au formateur.
- **Story Points :** **5** — **Fait (Sprint 0), en cours de vérification.**
- **Critères d'acceptation :**
  - Backlog au format Epics / INVEST / MoSCoW / Fibonacci.
  - Rapport et présentation cohérents avec la stack cible.

### US-06 — Gérer les adhérents

- **Epic :** EPIC-02 — Catalogue & Adhérents
- **User Story :** En tant qu'administrateur, je veux créer, modifier,
  lister et supprimer des adhérents afin de savoir qui peut emprunter.
- **Story Points :** **5**
- **Critères d'acceptation :**
  - Email unique : un doublon affiche un message clair.
  - Suppression bloquée si l'adhérent a des emprunts.
  - Validation serveur des champs obligatoires.

### US-07 — Gérer les rayons

- **Epic :** EPIC-02 — Catalogue & Adhérents
- **User Story :** En tant qu'administrateur, je veux gérer les rayons
  afin d'organiser les livres par emplacement.
- **Story Points :** **3**
- **Critères d'acceptation :**
  - CRUD complet des rayons.
  - Suppression bloquée si le rayon contient des livres.

### US-08 — Gérer les livres

- **Epic :** EPIC-02 — Catalogue & Adhérents
- **User Story :** En tant qu'administrateur, je veux gérer les livres
  et leur rayon afin de connaître le catalogue et sa disponibilité.
- **Story Points :** **5**
- **Critères d'acceptation :**
  - Chaque exemplaire appartient à un seul rayon.
  - Un livre en emprunt actif est affiché comme indisponible.
  - Suppression bloquée si le livre a un historique d'emprunts.

### US-09 — Créer un emprunt selon les règles métier

- **Epic :** EPIC-03 — Emprunts & Retours
- **User Story :** En tant qu'administrateur, je veux enregistrer un
  emprunt afin de prêter un livre à un adhérent en respectant les règles.
- **Story Points :** **8**
- **Critères d'acceptation :**
  - Seuls les livres disponibles sont proposés ; un livre déjà en
    emprunt actif ne peut pas être ré-emprunté (double emprunt bloqué,
    déjà présent dans le prototype, à durcir et tester en Laravel).
  - Un adhérent ne peut pas dépasser **3 emprunts actifs**.
  - La date de retour prévue est calculée à **7 jours**.
  - Aucune amende n'est calculée en cas de retard.

### US-10 — Enregistrer un retour

- **Epic :** EPIC-03 — Emprunts & Retours
- **User Story :** En tant qu'administrateur, je veux enregistrer le
  retour d'un livre afin de le rendre à nouveau disponible.
- **Story Points :** **3**
- **Critères d'acceptation :**
  - La date de retour réelle est enregistrée.
  - Le livre redevient disponible pour un nouvel emprunt.
  - Un retour déjà enregistré ne peut pas être refait.

### US-11 — Dashboard et retards

- **Epic :** EPIC-03 — Emprunts & Retours
- **User Story :** En tant qu'administrateur, je veux voir les chiffres
  clés et les retards afin de suivre l'activité de la bibliothèque.
- **Story Points :** **3**
- **Critères d'acceptation :**
  - Compteurs : adhérents, livres, emprunts actifs, retards.
  - Un emprunt est en retard si la date prévue est passée sans retour.

### US-12 — Authentification administrateur

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant qu'administrateur, je veux me connecter afin
  d'être le seul à accéder au dashboard.
- **Story Points :** **5**
- **Critères d'acceptation :**
  - Login/logout réels, mot de passe haché, session protégée.
  - Les pages du dashboard redirigent vers le login si non connecté.

## Should Have — importants, après la première version


### US-13 — Recherche et filtres

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant qu'administrateur, je veux rechercher et
  filtrer les listes afin de retrouver vite un livre ou un emprunt.
- **Story Points :** **5**
- **Critères d'acceptation :**
  - Recherche par titre/auteur, nom d'adhérent, nom de rayon.
  - Filtres emprunts : en cours / retournés / en retard.

### US-14 — Tests automatisés PHPUnit

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant que développeur, je veux des tests PHPUnit
  afin de prouver que les règles d'emprunt fonctionnent.
- **Story Points :** **5**
- **Critères d'acceptation :**
  - Tests : création d'emprunt, double emprunt bloqué, limite de
    3 livres, retour d'un livre.
  - La suite de tests passe sans erreur.

## Could Have — si la capacité le permet

### US-15 — Statistiques par rayon et par période

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant qu'administrateur, je veux des statistiques
  par rayon afin de voir les rayons les plus empruntés.
- **Story Points :** **3**

### US-16 — Polish UI et accessibilité

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant qu'administrateur, je veux une interface
  soignée et accessible afin de travailler confortablement.
- **Story Points :** **3**

### US-17 — Documentation d'installation finale

- **Epic :** EPIC-04 — Sécurité & Qualité
- **User Story :** En tant que formateur, je veux une documentation
  d'installation claire afin de lancer le projet sans aide.
- **Story Points :** **2**

## Won't Have — exclus de cette version

- Réservations de livres.
- Amendes de retard *(confirmé : non incluses)*.
- Comptes pour les adhérents : un seul administrateur.
- API / Sanctum, sauf décision contraire du Product Owner.

## Totaux

| Priorité | Stories | Points |
|---|---|---|
| Must Have | US-01 à US-12 | 51 |
| Should Have | US-13 à US-14 | 10 |
| Could Have | US-15 à US-17 | 8 |
| **Total** | **17 stories** | **69 points** |

Sprint 0 (US-01, US-03 prototype, US-04, US-05) : cadrage terminé,
vérification en cours avec le Product Owner.
