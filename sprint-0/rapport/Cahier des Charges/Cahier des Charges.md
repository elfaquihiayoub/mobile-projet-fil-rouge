# Cahier des charges — Library Management System

## 1. Contexte & enjeux

Centraliser la gestion d'une bibliothèque (catalogue, adhérents,
emprunts) pour supprimer les erreurs du suivi manuel.

## 2. Besoins fonctionnels

- Dashboard : adhérents, livres, emprunts en cours, retards.
- CRUD adhérents (email unique), rayons, livres (liés à un rayon).
- Création et consultation des emprunts ; enregistrement des retours.
- Confirmations de suppression, messages de succès/erreur.

### Hors périmètre de la première version

Catalogue public, comptes lecteurs, réservations, amendes,
notifications, authentification (Sprint 2).

## 3. Contraintes

Stack cible Laravel/MySQL/Tailwind/Preline/Alpine/PHPUnit/Git
(prototype session 1 PHP MVC vanilla sous XAMPP), interface française
responsive, un seul
administrateur, données de test fournies (`library.sql`).

## Points d'attention

Double emprunt d'un exemplaire, suppressions bloquées par clés
étrangères, sécurité des formulaires (CSRF, validation, PDO préparé).
