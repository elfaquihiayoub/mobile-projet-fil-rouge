# Rapport du projet fil rouge — Library Management System

## Table des matières

Remerciements · Introduction · Contexte · Cahier des charges ·
Méthodologie · Planification · Branche fonctionnelle ·
Branche technique · Conception · Réalisation · Conclusion

## Remerciements

Voir [Remerciements/Remerciements.md](Remerciements/Remerciements.md).

## Introduction

Ce rapport présente le Sprint 0 du projet fil rouge : un système de
gestion de bibliothèque avec tableau de bord administrateur, développé
avec une stack cible Laravel/MySQL (prototype session 1 en PHP MVC
vanilla) dans le cadre de la formation Solicode Tanger.

## Contexte du projet

Les petites bibliothèques suivent souvent livres et emprunts de façon
manuelle, ce qui rend la disponibilité et les retards difficiles à
connaître. Le projet centralise ces informations dans une application
web d'administration.

## Objectif de formation (Solicode)

Appliquer Scrum et Design Thinking, concevoir un modèle de données
relationnel, et développer une application MVC complète avec PDO,
validation et sécurité de base (CSRF, échappement, requêtes préparées).

## Cahier des charges

Voir [Cahier des Charges/Cahier des Charges.md](Cahier%20des%20Charges/Cahier%20des%20Charges.md).
Résumé : dashboard statistique, CRUD adhérents/rayons/livres,
emprunts et retours, interface responsive en français.

### Hors périmètre de la première version

Catalogue public, comptes lecteurs, réservations, amendes,
notifications, authentification (planifiée Sprint 2).

## Méthodologie de travail

### Méthodologie Scrum

Backlog en user stories estimées en points, sprints thématiques,
revue et rétrospective à chaque sprint (`../scrum/`, `../sprints/`).

### Processus 2TUP

Branche fonctionnelle (besoins, acteurs, parcours) et branche
technique (architecture, stack) menées en parallèle, fusionnées dans
la conception. Voir [2TUP/](2TUP/rapport-methode-agile-template.md).

### Design Thinking

Empathie, définition, idéation, maquette, test du parcours.
Voir [design_thinking/](design_thinking/design_thinking.md).

## Planification

Sprint 0 cadrage (16 pts) → Must Have (51, auth incluse) →
Should Have (10) → Could Have (8). Total 17 stories, 69 points.

## Branche fonctionnelle

### Carte d'empathie

`../docs/analyse/empathie.md` : douleur principale = incertitude sur
disponibilité et retards au comptoir.

### Définition du problème

L'administrateur a besoin d'une vue centralisée et à jour du catalogue
et des emprunts pour répondre vite et sans erreur.

### Idéation

Dashboard à chiffres clés, listes déroulantes pour emprunter,
retour en un clic depuis les emprunts actifs, badges de retard.

### Diagramme de cas d'utilisation

Administrateur : consulter le dashboard, gérer adhérents/rayons/livres,
créer un emprunt, enregistrer un retour. (Schéma à dessiner depuis
`../docs/conception/user-flow.md`.)

## Branche technique

### Stack technologique

Stack cible : Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js,
PHPUnit, Git. Prototype session 1 : PHP MVC maison, PDO, XAMPP.
Voir [Branch_Technique/](Branch_Technique/branch_tecnique.md).

### Architecture logicielle

Point d'entrée unique, 6 contrôleurs, 4 modèles, vues avec layout
commun. Voir [architecture_du_system/](architecture_du_system/architecture_du_system.md).

### Prototype : fonctionnalités et classes

Contrôleurs Dashboard/Adherent/Rayon/Livre/Emprunt/Retour ;
modèles Adherent/Rayon/Livre/Emprunt ; helpers CSRF et échappement.

## Conception

### Diagramme de classes

4 entités : Adherent, Rayon, ExemplaireLivre, Emprunt, avec les
relations du schéma SQL. (À générer depuis `sesion-1/library-admin/database/library.sql` sur `main`.)

### Maquettes

Maquette HTML interactive : `../docs/conception/maquettes/index.html`.

## Réalisation

### Interfaces

Sidebar de navigation, dashboard 4 statistiques, tableaux CRUD,
formulaires validés, modale de suppression, toasts.

État honnête : code repris de la session 1, cadrage Sprint 0 terminé,
authentification et tests automatisés à venir.

## Conclusion

Le Sprint 0 fixe le périmètre, le modèle de données et la trajectoire
en sprints. La valeur du MVP tient en une phrase : savoir en quelques
secondes ce qui est disponible, emprunté, ou en retard.
