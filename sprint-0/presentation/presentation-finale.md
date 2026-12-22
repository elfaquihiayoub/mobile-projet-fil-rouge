---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section { font-family: "Aptos", "Segoe UI", "Helvetica Neue", sans-serif; background: linear-gradient(150deg, #ffffff 0%, #f6f8fc 100%); color: #1e293b; padding: 54px 72px; line-height: 1.6; }
  section::after { color: #94a3b8; font-size: 0.72em; font-weight: 600; }
  h1, h2, h3 { color: #16233f; letter-spacing: -0.5px; }
  h2 { font-size: 1.9em; font-weight: 800; margin-bottom: 0.75em; padding-bottom: 0.32em; border-bottom: 4px solid #6366f1; display: inline-block; }
  ul, ol { font-size: 1.12em; line-height: 1.65; }
  li { margin-bottom: 0.35em; }
  strong { color: #16233f; }
  section.image-only { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px; padding: 24px; }
  section.image-only img { max-width: 96%; max-height: 66vh; object-fit: contain; }
  section.split-left { display: grid; grid-template-columns: 1.25fr 0.75fr; grid-template-rows: auto 1fr; column-gap: 32px; align-items: center; }
  section.split-left h2 { grid-column: 1 / -1; }
  section.split-left img { max-width: 100%; max-height: 74vh; object-fit: contain; justify-self: center; background: #fff; border-radius: 16px; box-shadow: 0 12px 32px rgba(22,35,63,0.12); }
  section.split-left ul { font-size: 0.92em; margin: 0; padding-left: 1.1em; }
  section table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 0.92em; background: #fff; border-radius: 14px; overflow: hidden; box-shadow: 0 8px 24px rgba(22,35,63,0.07); }
  section th, section td { border-bottom: 1px solid #e8edf5; padding: 13px 16px; text-align: left; vertical-align: top; }
  section th { background: #16233f; color: #fff; font-weight: 700; }
  section.compact ul { font-size: 1.02em; }
  section.statement blockquote { margin: 0.2em 0 0.8em; padding: 26px 32px; background: linear-gradient(135deg, #eef2ff, #f0fdfa); border-left: 6px solid #6366f1; border-radius: 16px; font-size: 1.22em; line-height: 1.55; font-weight: 600; color: #16233f; }
  section.wide-image { display: flex; flex-direction: column; }
  section.wide-image img { width: 100%; max-height: 52vh; object-fit: contain; border-radius: 16px; box-shadow: 0 12px 32px rgba(22,35,63,0.10); background: #fff; }
  section.wide-image ul { font-size: 1.02em; }
  section.gallery table { border: none; box-shadow: none; background: transparent; }
  section.gallery td { border: none; text-align: center; vertical-align: middle; padding: 4px 10px; }
  section.gallery img { max-width: 100%; max-height: 52vh; object-fit: contain; border-radius: 14px; box-shadow: 0 10px 28px rgba(22,35,63,0.14); }
  section.gallery.three img { max-height: 44vh; }
  section.gallery td.caption { color: #64748b; font-size: 0.95em; }
  section.title-slide { display: flex; flex-direction: column; align-items: center; justify-content: space-between; text-align: center; padding: 36px 72px 42px; background: linear-gradient(155deg, #0f1c38 0%, #1e2a5a 55%, #3730a3 100%); color: #e2e8f0; }
  section.title-slide .logos { display: flex; align-items: center; justify-content: space-between; width: 100%; }
  section.title-slide .logos img { height: 96px; width: auto; object-fit: contain; background: #fff; padding: 8px 14px; border-radius: 14px; box-shadow: 0 10px 26px rgba(0,0,0,0.25); }
  section.title-slide .kicker { margin: 0 0 12px; color: #a5b4fc; font-size: 0.95em; font-weight: 700; letter-spacing: 4px; text-transform: uppercase; }
  section.title-slide h1 { margin: 0; font-size: 3.7em; line-height: 1.05; letter-spacing: -1.5px; color: #ffffff; }
  section.title-slide .subtitle { margin: 16px 0 0; font-size: 1.5em; color: #cbd5e1; font-weight: 500; }
  section.title-slide .rule { width: 104px; height: 5px; border-radius: 999px; background: linear-gradient(90deg, #818cf8, #2dd4bf); margin: 24px auto 0; }
  section.title-slide .meta { display: flex; gap: 72px; justify-content: center; padding: 20px 44px; background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.18); border-radius: 16px; backdrop-filter: blur(6px); }
  section.title-slide .meta p { margin: 0; font-size: 1.05em; line-height: 1.5; }
  section.title-slide .meta .meta-label { display: block; font-size: 0.72em; font-weight: 700; letter-spacing: 1.8px; text-transform: uppercase; color: #a5b4fc; margin-bottom: 3px; }
  section.title-slide .meta strong { color: #ffffff; font-size: 1.18em; }
  section.sprints .lead { margin: 0 0 20px; font-size: 1.08em; color: #475569; }
  section.sprints .sprint-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; align-items: stretch; }
  section.sprints .sprint-card { background: #fff; border: 1px solid #e8edf5; border-top: 6px solid #6366f1; border-radius: 18px; padding: 24px; box-shadow: 0 12px 30px rgba(22,35,63,0.08); }
  section.sprints .sprint-card:nth-child(2) { border-top-color: #0d9488; }
  section.sprints .sprint-num { display: inline-block; margin-bottom: 8px; font-size: 0.78em; font-weight: 800; letter-spacing: 1.8px; text-transform: uppercase; color: #6366f1; }
  section.sprints h3 { margin: 0 0 12px; font-size: 1.25em; }
  section.sprints ul { margin: 0; padding-left: 1.1em; font-size: 0.96em; line-height: 1.6; color: #334155; }
---

<!-- _class: title-slide -->
<!-- _paginate: false -->

<div class="logos">
  <img src="images/ofppt.png" alt="Logo OFPPT" />
  <img src="images/solicode.png" alt="Logo Solicode" />
</div>

<div class="title-block">
  <p class="kicker">Projet fil rouge · Sprint 0</p>
  <h1>Library Management System</h1>
  <p class="subtitle">Dashboard administrateur de gestion de bibliothèque</p>
  <div class="rule"></div>
</div>

<div class="meta">
  <p>
    <span class="meta-label">Réalisé par</span>
    <strong>Ayoub Elfaquihi</strong>
  </p>
  <p>
    <span class="meta-label">Encadré par</span>
    <strong>ES-SARRAJ Fouad</strong>
  </p>
</div>

---

## Sommaire

1. Contexte et objectifs du projet
2. Méthodologie : Scrum, 2TUP et Design Thinking
3. Planification et branche fonctionnelle
4. Conception technique : architecture, données et classes
5. Réalisation : prototype et maquettes
6. Bilan et perspectives

---

## Introduction

**Library Management System** est un dashboard administrateur qui centralise les adhérents, les rayons, les livres, les emprunts et les retours d'une bibliothèque, avec les chiffres clés et les retards visibles dès l'accueil.

---

## Contexte du projet

Aujourd'hui, le suivi d'une bibliothèque reste souvent **manuel et dispersé** :

- La disponibilité d'un livre est inconnue sans vérifier physiquement.
- Les emprunts et les retours sont notés sur papier ou tableur, avec des erreurs.
- Les retards sont découverts trop tard, sans liste fiable.
- L'administrateur manque d'une vue d'ensemble sur le catalogue et l'activité.

**Library Management System** centralise le catalogue et le cycle emprunt → retour dans un back-office unique, structuré par une base de données relationnelle.

---

<!-- _class: wide-image -->

## Méthodologie · Scrum

![Méthode Scrum](images/scrum.png)

- Travailler par **sprints courts** : planifier, réaliser, présenter, améliorer.
- **Product Owner** : ES-SARRAJ Fouad. Backlog avec Epics, INVEST, MoSCoW, Fibonacci.

---

<!-- _class: wide-image -->

## Méthodologie · 2TUP

![Processus 2TUP](images/2tup.png)

- **Branche fonctionnelle** : besoins, empathie, cas d'utilisation.
- **Branche technique** : architecture, données, classes. Les deux se rejoignent en conception.

---

<!-- _class: wide-image -->

## Méthodologie · Design Thinking

![Design Thinking](images/design-thinking.png)

- **Empathie → Définir → Idéation → Prototype → Tester**, en itérant.
- Ici : comprendre l'administrateur au comptoir avant de construire le dashboard.

---

<!-- _class: sprints -->

## Planification

<p class="lead">Le projet est organisé en sprints, backlog de 17 User Stories, 69 points :</p>

<div class="sprint-grid">
  <div class="sprint-card">
    <span class="sprint-num">Sprint 0 · 3 semaines</span>
    <h3>Cadrage</h3>
    <ul>
      <li>Vision, personas et carte d'empathie.</li>
      <li>Maquette du dashboard et UI kit.</li>
      <li>Backlog priorisé, rapport, présentation.</li>
    </ul>
  </div>
  <div class="sprint-card">
    <span class="sprint-num">Must Have · 51 points</span>
    <h3>Première version</h3>
    <ul>
      <li>Installation Laravel et migrations.</li>
      <li>CRUD adhérents, rayons, livres.</li>
      <li>Emprunts, retours, dashboard, authentification.</li>
    </ul>
  </div>
  <div class="sprint-card">
    <span class="sprint-num">Should / Could · 18 points</span>
    <h3>Qualité et finitions</h3>
    <ul>
      <li>Recherche et filtres.</li>
      <li>Tests automatisés PHPUnit.</li>
      <li>Statistiques, polish UI, documentation.</li>
    </ul>
  </div>
</div>

---

## Branche fonctionnelle

| Acteur | Besoins | Fonctions principales |
|---|---|---|
| **Administrateur** | Gérer toute la bibliothèque | Dashboard, CRUD adhérents/rayons/livres, emprunts, retours, retards |
| **Adhérent** | Emprunter un livre disponible | Fournit son identité au comptoir, reçoit la date de retour |
| **Product Owner** | Valider le cadrage | Priorités MoSCoW, règles métier, Sprint Review |

**Périmètre du MVP** · Back-office administrateur complet avec authentification. Réservations, amendes, comptes adhérents et API sont hors de cette version.

---

<!-- _class: compact -->

## Carte d'empathie

| Axe | Administrateur | Adhérent |
|---|---|---|
| **Pense** | « Ce livre est-il disponible ? » | « Je veux ce livre aujourd'hui. » |
| **Voit** | Des listes papier incomplètes. | Un catalogue sans disponibilité claire. |
| **Ressent** | Un stress devant la file au comptoir. | Une frustration si le livre est déjà prêté. |
| **Attend** | Tout retrouver au même endroit. | Une réponse fiable et rapide. |

---

<!-- _class: statement -->

## Définition du problème

> Comment donner à l'administrateur un outil simple et fiable pour savoir, en quelques secondes, ce que contient le catalogue, qui a emprunté quoi, et quels retours sont en retard ?

- **Enjeu** · Passer d'un suivi manuel à un dashboard centralisé.
- **Cible** · Un parcours emprunt/retour simple, clair et responsive.
- **Résultat attendu** · Disponibilité fiable, retards visibles, zéro double emprunt.

---

<!-- _class: compact -->

## Idéation

**Solutions explorées**

- Tableau de bord avec compteurs : adhérents, livres, emprunts actifs, retards.
- CRUD complet : adhérents, rayons, livres.
- Emprunt guidé par les règles : 7 jours, maximum 3 livres, double emprunt bloqué.
- Retour en un clic, livre à nouveau disponible.
- Recherche et filtres dans les listes.
- Authentification administrateur, comme un vrai projet.

**Priorisation** · Must Have : catalogue, emprunts/retours, dashboard, auth. Won't Have : réservations, amendes, comptes adhérents.

---

<!-- _class: wide-image -->

## Diagramme de cas d'utilisation

![Diagramme de cas d'utilisation](images/diagramme-cas-utilisation.png)

- **Administrateur** · se connecter, gérer adhérents, rayons et livres
- **Administrateur** · créer un emprunt, enregistrer un retour, consulter les retards

---

## Stack technologique

- **Backend** · Laravel · architecture MVC · routes, formulaires, logique métier
- **Base de données** · MySQL · migrations Laravel · 4 tables relationnelles
- **Frontend** · Blade · Tailwind CSS · Preline UI · interface responsive
- **Interactions** · Alpine.js · menus, confirmations, filtres
- **Sécurité** · Sécurité native Laravel · CSRF · hachage · policies
- **Tests et versions** · PHPUnit · Git

---

## Prototype Library Management System

- **Adhérents** · Identité, coordonnées, email unique
- **Rayons** · Organisation physique du catalogue
- **Livres** · Exemplaires rattachés à un rayon, disponibilité visible
- **Emprunts** · 7 jours, maximum 3 par adhérent, double emprunt bloqué
- **Retours** · Date réelle enregistrée, livre à nouveau disponible
- **Tableau de bord** · Compteurs et liste des retards

*Prototype session 1 en PHP MVC vanilla, sur la branche `main`.*

---

## Relations des données

- **Rayon** → contient plusieurs exemplaires de livres
- **Adhérent** → effectue plusieurs emprunts
- **Exemplaire de livre** → est emprunté plusieurs fois dans le temps
- **Emprunt** → relie un adhérent et un exemplaire, avec dates prévue et réelle

---

## Structure technique

- **Prototype** · `sesion-1/library-admin/` sur `main` : contrôleurs, modèles, vues
- **Données** · `database/library.sql` : 4 tables, clés étrangères `RESTRICT`
- **Cible Laravel** · routes, contrôleurs, modèles Eloquent, vues Blade
- **Configuration** · `.env` Laravel pour la connexion MySQL

---

<!-- _class: split-left -->

## Diagramme de classes

![Diagramme de classes](images/diagramme-classes.png)

- **ADHERENT** · identité, coordonnées, email unique
- **RAYON** · classement physique du catalogue
- **EXEMPLAIRE_LIVRE** · livre rattaché à un rayon, disponibilité
- **EMPRUNT** · dates prévue et réelle, statut actif/retourné/en retard

---

<!-- _class: gallery three -->

## Maquettes et interfaces

| ![Connexion](images/maquette-connexion.png) | ![Dashboard](images/maquette-dashboard.png) | ![Livres](images/maquette-livres.png) |
|---|---|---|
| Connexion | Dashboard | Livres |

- Maquette **Maktaba** interactive (Tailwind + Preline) : 7 écrans, règles métier visibles (7 jours, max 3, double emprunt bloqué).

---

## Conclusion

- **Sprint 0 terminé** · Cadrage, vision validée, backlog de 17 User Stories (69 points), rapport en 19 chapitres.
- **Règles métier confirmées** · 7 jours, 3 livres maximum, pas d'amendes, auth Must Have, réservations Won't Have.
- **Compétences mobilisées** · Analyse des besoins, Scrum, Design Thinking, MVC, MySQL, Git.
- **Perspectives** · Réalisation Laravel du Must Have, tests PHPUnit, puis recherche et statistiques.

**Merci de votre attention.**
