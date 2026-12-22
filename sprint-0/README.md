# Library Management System — Admin Dashboard

**Projet fil rouge — Sprint 0 (cadrage et fondations)**
Auteur : Ayoub Elfaquihi — Solicode Tanger

Application web d'administration d'une bibliothèque : tableau de bord,
adhérents, rayons, livres, emprunts et retours.
Stack cible : Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js,
PHPUnit et Git (architecture MVC). Prototype session 1 : PHP MVC vanilla.

## 1. Le problème et la réponse

Dans une petite bibliothèque, le suivi des livres et des emprunts se fait
souvent sur papier ou dans des fichiers dispersés. Résultat : on ne sait pas
rapidement quels livres sont disponibles, qui les a empruntés, ni quels
retours sont en retard.

La réponse : un tableau de bord administrateur unique qui centralise le
catalogue (rayons et livres), les adhérents et le cycle emprunt → retour,
avec des statistiques visibles dès la page d'accueil.

## 2. Fonctionnalités

### Administration (périmètre actuel)

- Tableau de bord : total adhérents, total livres, emprunts en cours, retards.
- CRUD complet des adhérents (nom, prénom, email unique, téléphone).
- CRUD complet des rayons (nom, emplacement).
- CRUD complet des livres (titre, auteur, ISBN, état, rayon associé).
- Création et consultation des emprunts (adhérent + livre + dates).
- Enregistrement des retours depuis les emprunts actifs.
- Confirmations avant suppression, messages de succès/erreur.

### Hors périmètre MVP

- Espace public / catalogue en ligne pour les lecteurs.
- Comptes adhérents et réservations en ligne.
- Amendes, paiements et notifications email/SMS.
- Authentification administrateur (prévue, voir backlog Sprint 2).

## 3. Stack technique

| Couche | Choix | Pourquoi |
|---|---|---|
| Backend | Laravel (MVC) | Routes, formulaires, permissions, logique métier |
| Base de données | MySQL (`gestion_bibliotheque`) | Migrations Laravel, clés étrangères |
| Front | Blade, Tailwind CSS, Preline UI | Composants prêts, responsive |
| Interactions | Alpine.js | Menus, confirmations, filtres sans rechargement |
| Sécurité | Sécurité native Laravel | CSRF, hachage, politiques d'autorisation |
| Tests | PHPUnit | Tests automatiques des fonctions importantes |
| Versions | Git | Historique et partage du code |

Prototype existant (session 1, branche `main`) : PHP MVC vanilla,
PDO/requêtes préparées, HTML/CSS/JS vanilla, MySQL, XAMPP.

Détail : [docs/cadrage/stack-technique.md](docs/cadrage/stack-technique.md)

## 4. Architecture

```
sprint-0/
├── docs/            Analyse, cadrage, conception, vision produit
├── presentation/    Présentation finale (Marp) et bilan du Sprint 0
├── rapport/         Rapport du projet fil rouge
├── scrum/           Product backlog
├── sprints/         PV de revue et rétrospective du Sprint 0
├── (sessions)       Anciens travaux sur `main` : sesion-1, sesion-2, session-3, session-4
└── (code)          Prototype sur `main` : `sesion-1/library-admin` (PHP MVC vanilla)
    ├── app/
    │   ├── controllers/  Dashboard, Adherent, Rayon, Livre, Emprunt, Retour
    │   ├── models/       Accès PDO (Adherent, Rayon, Livre, Emprunt)
    │   ├── views/        Pages + layout (sidebar, header)
    │   └── core/         Database.php, helpers.php
    ├── config/           Connexion MySQL
    ├── database/         library.sql (schéma + données de test)
    └── public/           Point d'entrée index.php, CSS, JS
```

Flux d'une requête : `public/index.php` lit `?controller=...&action=...`,
appelle le contrôleur, qui valide, interroge le modèle (PDO), puis affiche
la vue dans le layout commun.

## 5. Modèle de données

4 tables (voir `sesion-1/library-admin/database/library.sql` sur `main`) :

- `adherent` (id_adherent, nom, prenom, email UNIQUE, telephone)
- `rayon` (id_rayon, nom_rayon, emplacement)
- `exemplaire_livre` (id_exemplaire, titre, auteur, isbn, etat, id_rayon → rayon)
- `emprunt` (id_emprunt, date_emprunt, date_retour_prevue, date_retour_reelle,
  id_adherent → adherent, id_exemplaire → exemplaire_livre)

Règles : un livre appartient à un seul rayon ; un emprunt relie un adhérent
et un exemplaire ; `date_retour_reelle` vide = emprunt en cours ;
date de retour prévue dépassée et retour vide = retard.
Suppressions protégées par `ON DELETE RESTRICT` sur les clés étrangères.

## 6. Sécurité et rôles

- Requêtes préparées PDO partout (pas de concaténation SQL).
- Échappement HTML des affichages (`e()` dans `helpers.php`).
- Protection CSRF sur les formulaires, validation côté serveur.
- Rôle unique pour le MVP : l'administrateur (bibliothécaire).
  L'authentification réelle reste à brancher (le lien « Déconnexion »
  de la sidebar est un placeholder) — c'est une user story du backlog.

## 7. État du projet

- Code existant repris de la session 1 (`sesion-1/library-admin` sur `main`)
  sur `main` (`sesion-1/library-admin`) : CRUD adhérents/rayons/livres, emprunts, retours,
  dashboard avec statistiques MySQL.
- Sprint 0 = cadrage complet : vision, personas, backlog, maquette,
  rapport et présentation (ce dossier).
- À vérifier en local : import SQL + parcours complet sous XAMPP
  (voir [sprints/pv-review-0.md](sprints/pv-review-0.md)).

## 8. Installation (développement local)

1. Copier `sesion-1/library-admin/` (branche `main`) dans le serveur
   local (`htdocs` sous XAMPP) ou pointer le virtual host vers son `public/`.
2. Importer `sesion-1/library-admin/database/library.sql` dans MySQL/phpMyAdmin
   (crée la base `gestion_bibliotheque` + données de test).
3. Vérifier les identifiants dans `sesion-1/library-admin/config/database.php`.
4. Démarrer Apache et MySQL, puis ouvrir
   `http://localhost/library-admin/public/` (adapter selon le dossier).

## 9. Tests

Pas encore de tests automatisés. Vérification manuelle du Sprint 0 :
import SQL, affichage du dashboard, un CRUD complet par entité,
un emprunt puis un retour, contrôle du compteur « Retards ».
Les tests automatisés sont au backlog (Sprint 3).

## 10. Méthode de travail — Scrum

Sprint 0 : cadrage et fondations. Ensuite, un sprint par bloc
fonctionnel. Backlog complet : [scrum/product-backlog.md](scrum/product-backlog.md).
Revue et rétrospective : dossier [sprints/](sprints/).

## 11. Questions fréquentes

**Pourquoi deux stacks ?** La session 1 est un prototype PHP MVC vanilla
qui a servi à maîtriser MVC et PDO à la main. La stack cible du projet
est Laravel + Alpine.js (voir section 3).
**Un livre = un exemplaire ?** Oui dans le MVP : chaque ligne de
`exemplaire_livre` est un exemplaire physique rangé dans un rayon.
**Comment un retard est-il calculé ?** Emprunt sans date de retour réelle
dont la date de retour prévue est dépassée.

## 12. Documentation du projet

- Vision : [docs/produit/vision-produit.md](docs/produit/vision-produit.md)
- Cadrage : [docs/cadrage/note-cadrage.md](docs/cadrage/note-cadrage.md)
- Personas / empathie : [docs/analyse/](docs/analyse/)
- Parcours / UI kit / maquette : [docs/conception/](docs/conception/)
- Rapport : [rapport/rapport.md](rapport/rapport.md)
- Présentation : [presentation/presentation-finale.md](presentation/presentation-finale.md)

## 13. Évolutions possibles

Authentification admin, recherche/filtres avancés, catalogue public,
réservations, rappels de retard, statistiques par rayon, API Sanctum si besoin.
