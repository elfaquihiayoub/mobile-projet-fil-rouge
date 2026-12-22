# Rétrospective — Sprint 0 Library Management System

## 1. Ce qui a bien fonctionné

Partir d'une structure d'exemple claire a évité d'oublier des livrables
(backlog, PV, rétrospective). Le code existant était déjà en MVC propre,
donc la référence au prototype session 1 sur `main` a été directe.

## 2. Difficultés rencontrées

- Le module rayons a été reconstruit trois fois (sessions 2, 3 et 4)
  au lieu d'avancer sur l'application complète.
- Le projet Annuaire de Podcasts s'est mélangé au rapport bibliothèque
  dans la session 4 : deux projets dans le même dossier.
- Les documents pointaient vers `src/` alors que le code de référence
  est la session 1 sur `main` : documentation et code ne correspondaient
  plus.
- Pas encore de preuve d'exécution sous XAMPP, ni de tests sur
  l'application complète (seul le module rayons a des tests).

## 3. Apprentissages

Un Sprint 0 sert à décider avant de coder : périmètre MVP, modèle de
données, règles métier (retard, double emprunt) et critères de sortie.

## 4. Actions d'amélioration

- Une branche par sprint, poussée régulièrement.
- Vérifier en local avant chaque revue (pas seulement relire le code).
- Écrire les critères d'acceptation avant de commencer une user story.
