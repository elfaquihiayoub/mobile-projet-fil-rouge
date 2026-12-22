---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section { font-family: "Aptos", "Segoe UI", sans-serif; background: #f8fafc; color: #172033; padding: 48px 64px; }
  h1, h2 { color: #243b6b; }
  h1 { font-size: 2.4em; }
  h2 { font-size: 1.8em; margin-bottom: 0.7em; }
  ul { font-size: 1.1em; line-height: 1.55; }
  section.image-only { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px; padding: 24px; }
  section.image-only img { max-width: 96%; max-height: 66vh; width: auto; height: auto; object-fit: contain; }
  section.split-left { display: grid; grid-template-columns: 1.25fr 0.75fr; grid-template-rows: auto 1fr; column-gap: 28px; align-items: center; }
  section.split-left h2 { grid-column: 1 / -1; align-self: start; margin-bottom: 0.35em; }
  section.split-left img { max-width: 100%; max-height: 76vh; width: auto; height: auto; object-fit: contain; justify-self: center; background: #ffffff; border-radius: 10px; box-shadow: 0 4px 18px rgba(23, 32, 51, 0.12); }
  section.split-left ul { font-size: 0.8em; line-height: 1.5; margin: 0; padding-left: 1.1em; }
  section table { width: 100%; border-collapse: collapse; font-size: 0.9em; margin-top: 0.3em; }
  section th, section td { border: 1px solid #d7deea; padding: 8px 12px; text-align: left; vertical-align: top; }
  section th { background: #eef2f8; color: #243b6b; }
  section.compact ul { font-size: 1em; line-height: 1.55; }
  section.statement blockquote { margin: 0.2em 0 0.7em; padding: 20px 26px; background: #eef2f8; border-left: 6px solid #4f46e5; border-radius: 8px; font-size: 1.15em; line-height: 1.5; font-weight: 600; }
  section.wide-image { display: flex; flex-direction: column; }
  section.wide-image img { width: 100%; max-height: 50vh; object-fit: contain; }
  section.wide-image ul { font-size: 1em; line-height: 1.5; }
  section.gallery table { border: none; }
  section.gallery td { border: none; text-align: center; vertical-align: middle; padding: 4px 10px; }
  section.gallery img { max-width: 100%; max-height: 52vh; object-fit: contain; border-radius: 8px; box-shadow: 0 4px 16px rgba(23, 32, 51, 0.14); }
  section.gallery.three img { max-height: 44vh; }
  section.gallery td.caption { color: #475569; font-size: 0.95em; }
  section.title-slide { display: flex; flex-direction: column; align-items: center; justify-content: space-between; text-align: center; padding: 34px 70px 40px; background: linear-gradient(160deg, #f8fafc 0%, #eef2ff 100%); }
  section.title-slide .logos { display: flex; align-items: center; justify-content: space-between; width: 100%; }
  section.title-slide .logos img { height: 104px; width: auto; object-fit: contain; border-radius: 12px; box-shadow: 0 6px 18px rgba(36, 59, 107, 0.12); }
  section.title-slide .kicker { margin: 0 0 10px; color: #4f46e5; font-size: 0.95em; font-weight: 700; letter-spacing: 3px; text-transform: uppercase; }
  section.title-slide h1 { margin: 0; font-size: 3.6em; line-height: 1.05; letter-spacing: -1px; }
  section.title-slide .subtitle { margin: 14px 0 0; font-size: 1.5em; color: #475569; font-weight: 500; }
  section.title-slide .rule { width: 96px; height: 5px; border-radius: 999px; background: #4f46e5; margin: 22px auto 0; }
  section.title-slide .meta { display: flex; gap: 64px; align-items: flex-start; justify-content: center; padding: 18px 40px; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 14px; box-shadow: 0 8px 24px rgba(36, 59, 107, 0.08); }
  section.title-slide .meta p { margin: 0; font-size: 1.05em; line-height: 1.5; }
  section.title-slide .meta .meta-label { display: block; font-size: 0.72em; font-weight: 700; letter-spacing: 1.6px; text-transform: uppercase; color: #64748b; margin-bottom: 2px; }
  section.title-slide .meta strong { color: #172033; font-size: 1.15em; }
  section.sprints .lead { margin: 0 0 18px; font-size: 1.05em; color: #475569; }
  section.sprints .sprint-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; align-items: stretch; }
  section.sprints .sprint-card { background: #ffffff; border: 1px solid #e2e8f0; border-top: 5px solid #4f46e5; border-radius: 12px; padding: 20px 22px; box-shadow: 0 6px 18px rgba(36, 59, 107, 0.07); }
  section.sprints .sprint-num { display: inline-block; margin-bottom: 6px; font-size: 0.78em; font-weight: 700; letter-spacing: 1.6px; text-transform: uppercase; color: #4f46e5; }
  section.sprints h3 { margin: 0 0 10px; font-size: 1.2em; color: #243b6b; }
  section.sprints ul { margin: 0; padding-left: 1.1em; font-size: 0.95em; line-height: 1.55; color: #334155; }
---

<!-- _class: title-slide -->
<!-- _paginate: false -->

<div class="logos">
  <img src="https://raw.githubusercontent.com/elfaquihiayoub/blog-des-laureats/sprint0/presentations/assets/ofppt.png" alt="Logo OFPPT" />
  <img src="https://raw.githubusercontent.com/elfaquihiayoub/blog-des-laureats/sprint0/presentations/assets/solicode.png" alt="Logo Solicode" />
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

## Méthodologie

- **Scrum** · Product Owner : ES-SARRAJ Fouad (formateur). Backlog construit avec Epics, INVEST, MoSCoW et estimation Fibonacci.
- **2TUP** · Branche fonctionnelle (besoins, empathie, cas d'utilisation) et branche technique (architecture, données, classes).
- **Design Thinking** · Empathie au comptoir, définition du problème, idéation, maquette, test du parcours emprunt/retour.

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

## Maquettes et interfaces

- Maquette HTML interactive du dashboard, fidèle à l'UI kit.
- Sidebar : dashboard, adhérents, rayons, livres, emprunts, retours.
- Cartes statistiques, tableaux avec badges de disponibilité et de retard.

*Captures à ajouter après l'amélioration de la maquette.*

---

## Conclusion

- **Sprint 0 terminé** · Cadrage, vision validée, backlog de 17 User Stories (69 points), rapport en 19 chapitres.
- **Règles métier confirmées** · 7 jours, 3 livres maximum, pas d'amendes, auth Must Have, réservations Won't Have.
- **Compétences mobilisées** · Analyse des besoins, Scrum, Design Thinking, MVC, MySQL, Git.
- **Perspectives** · Réalisation Laravel du Must Have, tests PHPUnit, puis recherche et statistiques.

**Merci de votre attention.**
