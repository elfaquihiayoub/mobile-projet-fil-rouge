# Procès-verbal de revue — Sprint 0 Library Management System

## 1. Objectif de la revue

Vérifier que le Sprint 0 livre un cadrage complet et un socle de code
repris proprement, avant de durcir les fonctionnalités.

## 2. Source de vérité utilisée

- Exemple de structure fourni : `mobile-projet-fil-rouge-sprint-0.zip`
  — structure reprise, contenu réécrit pour ce projet.
- Code réel : `sesion-1/library-admin` sur la branche `main` du dépôt
  `elfaquihiayoub/mobile-projet-fil-rouge`, prototype sur `main`
  (`sesion-1/library-admin`, le site complet).
- Schéma réel : `sesion-1/library-admin/database/library.sql` (4 tables).

## 3. Livrables vérifiés présents

README complet, vision, note de cadrage, stack, personas, empathie,
user-flow, UI kit, maquette HTML interactive, product backlog,
rapport (+ sous-dossiers), présentation Marp, bilan, rétrospective,
code source complet (6 contrôleurs, 4 modèles, vues, CSS/JS, SQL).

## 4. Vérifications exécutées et résultats réels

- Arborescence comparée à l'exemple : mêmes dossiers de premier niveau
  (`docs`, `presentation`, `rapport`, `scrum`, `sprints`).
- Cohérence docs ↔ code : entités, routes (`dashboard`, `adherent`,
  `rayon`, `livre`, `emprunt`, `retour`) et tokens CSS repris du code.
- **Non vérifié ici** : exécution sous XAMPP/MySQL sur le poste de
  développement (import SQL, parcours emprunt/retour). À faire en local
  et à cocher ci-dessous.

## 5. Écarts et limites constatés pendant la revue

- Pas d'authentification réelle (lien Déconnexion = placeholder).
- Double emprunt déjà bloqué dans le prototype (livres disponibles +
  `isBookAvailable()`) ; durcissement et test PHPUnit en US-09.
- Aucun test automatisé pour l'instant (PHPUnit en US-14) ; anciens
  travaux conservés sur `main` (sessions 1 à 4), non recopiés ici.
- Pas de PDF de présentation généré : source Marp fournie.

## 6. Décision de revue

Sprint 0 accepté côté cadrage. Entrée en Sprint 1 conditionnée à la
vérification locale XAMPP.

## 7. Suites immédiates

1. Importer `library.sql`, lancer l'app, tester un cycle emprunt/retour.
2. Pousser ce dossier `sprint-0/` sur la branche `sprint0` du dépôt.
3. Démarrer US-02 (installation Laravel), puis US-09 (règles d'emprunt).
