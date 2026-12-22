# Stack technique — Library Management System

Stack cible confirmée le 22/12/2026, reprise de celle du projet
Blog des Lauréats (branche `sprint0`) et adaptée à la bibliothèque.
Architecture : **MVC**.

> État réel : le prototype de la session 1 (branche `main`,
> `sesion-1/library-admin`) est en PHP MVC vanilla + MySQL/PDO.
> La stack ci-dessous est la stack cible du projet ; le code Laravel
> n'est pas encore dans ce dépôt.

## 1. Laravel

Framework backend du projet cible. Il gère les routes, les formulaires,
l'utilisateur administrateur, les permissions, la logique métier
(adhérents, rayons, livres, emprunts, retours) et les accès à la base
de données, avec des protections intégrées contre les attaques courantes.

## 2. MySQL

Système de gestion de base de données. Il conserve les adhérents, les
rayons, les exemplaires de livres et les emprunts. Les migrations
Laravel permettent de créer et de faire évoluer les tables
(`adherent`, `rayon`, `exemplaire_livre`, `emprunt`).

## 3. Tailwind CSS

Mise en forme des pages directement depuis les vues Blade. Interfaces
responsive adaptées aux ordinateurs et aux téléphones.

## 4. Preline UI

Composants visuels prêts à utiliser avec Tailwind CSS : menus, boutons,
formulaires, fenêtres de confirmation, alertes et cartes du dashboard.

## 5. Alpine.js

Interactions simples dans les pages Laravel : afficher/masquer un menu,
ouvrir une fenêtre de confirmation, filtrer des listes sans recharger
entièrement la page.

## 6. Sécurité native Laravel

Protection des formulaires (jeton CSRF), hachage des mots de passe,
sessions et politiques d'autorisation pour l'administrateur.
Sanctum n'est retenu que si une API est prévue plus tard.

## 7. PHPUnit

Tests automatiques des fonctions importantes : création d'un emprunt,
blocage du double emprunt, limite de 3 livres par adhérent, retour
d'un livre, accès aux pages réservées à l'administrateur.

## 8. Git

Suivi des modifications du code source, versions, partage du travail
et retour à une version précédente si nécessaire.

## 9. Prototype session 1 (existant)

PHP MVC vanilla, PDO avec requêtes préparées, HTML/CSS/JS vanilla,
MySQL, Apache/XAMPP. Code sur la branche `main`,
`sesion-1/library-admin` — il sert de prototype fonctionnel et de
référence métier pour la version Laravel.
