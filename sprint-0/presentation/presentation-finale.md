---
marp: true
theme: default
paginate: true
title: Library Management System — Admin Dashboard
author: Ayoub Elfaquihi
---

![OFPPT](https://raw.githubusercontent.com/elfaquihiayoub/blog-des-laureats/sprint0/presentations/assets/ofppt.png) ![Solicode](https://raw.githubusercontent.com/elfaquihiayoub/blog-des-laureats/sprint0/presentations/assets/solicode.png)


# LIBRARY MANAGEMENT SYSTEM
## Admin Dashboard — Projet fil rouge
### Sprint 0 : cadrage et fondations
Ayoub Elfaquihi — Solicode Tanger

---

## SOMMAIRE
01 Introduction · 02 Méthodologie · 03 Branche fonctionnelle
04 Branche technique · 05 Conception · 06 Réalisation · 07 Conclusion

---

## 01 · INTRODUCTION
### Le constat
Suivi papier/tableur : disponibilité inconnue, retards invisibles,
historique absent.

### La réponse
Un dashboard administrateur unique : catalogue, adhérents,
emprunts et retours centralisés, chiffres clés en page d'accueil.

---

## Objectifs du projet
- Zéro emprunt sans trace
- Retards visibles immédiatement
- Ajout livre/adhérent en moins d'une minute

---

## Périmètre du MVP
**Inclus** : dashboard, CRUD adhérents/rayons/livres, emprunts, retours.
**Hors périmètre** : catalogue public, comptes lecteurs, réservations,
amendes, notifications.

---

## 02 · MÉTHODOLOGIE DE TRAVAIL
### Scrum
Sprint 0 cadrage → Sprint 1 durcissement CRUD → Sprint 2 sécurité →
Must Have d'abord (auth incluse). Backlog : 69 points, 17 user stories
(Epics, INVEST, MoSCoW, Fibonacci).

### Design Thinking
Empathie (administrateur au comptoir) → définition du problème →
idéation → maquette → test du parcours emprunt/retour.

---

## 03 · BRANCHE FONCTIONNELLE
### Acteurs
Administrateur (utilisateur unique du MVP) ; adhérent enregistré,
sans compte dans le MVP.

---

## Parcours fonctionnels principaux
- **Cataloguer** : rayon → livre rangé dans le rayon
- **Emprunter** : adhérent + livre + dates, en listes déroulantes
- **Retourner** : depuis les emprunts actifs, en un clic confirmé

---

## Règles métier importantes
- Email adhérent unique
- Un livre appartient à un seul rayon
- Retour vide + date prévue dépassée = retard
- Suppressions protégées par clés étrangères (`RESTRICT`)
- Double emprunt déjà bloqué dans le prototype, à durcir/tester (US-09)

---

## 04 · BRANCHE TECHNIQUE
### Architecture cible
MVC maison : `public/index.php` → contrôleurs → modèles PDO → vues.
6 contrôleurs : Dashboard, Adherent, Rayon, Livre, Emprunt, Retour.

### Choix technologiques
Laravel (MVC), MySQL, Tailwind CSS, Preline UI, Alpine.js, PHPUnit, Git.
Prototype session 1 : PHP MVC vanilla, PDO requêtes préparées,
HTML/CSS/JS vanilla, XAMPP.

---

## Modèle de données · 4 tables
`adherent` · `rayon` · `exemplaire_livre` → rayon ·
`emprunt` → adherent + exemplaire_livre

---

## 05 · CONCEPTION
Maquette interactive du dashboard (`docs/conception/maquettes/`),
UI kit repris des tokens CSS réels : bleu `#2563eb`, sidebar `#111827`,
cartes statistiques, badges d'état, responsive.

---

## 06 · RÉALISATION
### Vérifié au Sprint 0
Structure complète, docs cohérentes avec le prototype session 1 sur `main`,
schéma SQL et données de test, maquette navigable.

### État d'avancement honnête
CRUD + emprunts/retours existants ; pas encore d'authentification,
pas de tests automatisés, vérification XAMPP à faire en local.

### Suite des travaux
Sprint 1 : installation Laravel, catalogue, règles d'emprunt, auth.

---

## 07 · CONCLUSION
### Un périmètre clair, un socle propre, une suite planifiée en sprints.
