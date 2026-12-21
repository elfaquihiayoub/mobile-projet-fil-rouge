# Stack technique — Library Management System

## 1. Stack retenue

PHP (MVC maison), MySQL, PDO, HTML5/CSS3, JavaScript vanilla, Apache/XAMPP.
Aucune dépendance externe, aucun build : le projet tourne tel quel.

## 2. Architecture

- `src/public/index.php` : point d'entrée unique, routage par
  `?controller=&action=` vers 6 contrôleurs.
- Contrôleurs : validation, appels modèles, redirections, messages flash.
- Modèles : requêtes PDO préparées uniquement.
- Vues : PHP/HTML dans un layout commun (sidebar + topbar).
- `src/app/core/` : connexion PDO (`Database.php`) et helpers
  (échappement `e()`, URLs, CSRF).

## 3. Base de données du Sprint 0

Base `gestion_bibliotheque` (utf8mb4), 4 tables, clés étrangères avec
`ON UPDATE CASCADE / ON DELETE RESTRICT`, index sur les relations et
les dates d'emprunt. Schéma + jeu de test : `src/database/library.sql`.

## 4. Environnement de développement

Windows, VS Code, XAMPP (Apache + MySQL), navigateur moderne.
À confirmer sur le poste : version PHP et import SQL sans erreur.

## 5. Installation du socle (Sprint 0)

Voir README, section 8. Résumé : copier `src/`, importer `library.sql`,
régler `config/database.php`, ouvrir `public/`.

## 6. Commandes de référence

```powershell
# Vérifier la syntaxe PHP d'un fichier
php -l src/public/index.php
# Lancer le serveur intégré PHP (alternative à XAMPP)
php -S localhost:8000 -t src/public
```
