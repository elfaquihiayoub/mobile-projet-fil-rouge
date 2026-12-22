# 16 - Maquettes

Maquette HTML interactive reconstruite d'après le design Google
Stitch « Maktaba — Library Management System Redesign », construite
avec **Tailwind CSS** et **Preline UI** (CDN). Identité : marque
**Maktaba** (« Bibliothèque municipale & universitaire »), vert
cèdre `#012D1D`, terracotta `#A23E18`, fond albâtre `#F9FAF6`,
bordures fines sans ombres superflues, typographies Space Grotesk
(titres et chiffres clés), Instrument Sans (texte) et Space Mono
(dates et quotas). Fichier : `docs/conception/maquettes/index.html`
(ouvrir dans un navigateur, aucun serveur nécessaire). Données de
démonstration uniquement.

## Les 7 écrans

1. **Connexion** (US-12) — écran d'ouverture en deux colonnes :
   panneau vert cèdre avec la marque, l'accroche « La circulation
   du savoir, maîtrisée au comptoir. » et les chiffres clés
   (410 exemplaires, 128 adhérents, emprunt de 7 jours) ; carte de
   connexion administrateur (e-mail, mot de passe afficher/masquer,
   « Se souvenir de moi », « Mot de passe oublié ? », erreurs sous
   les champs). « Se connecter » ouvre le dashboard,
   « Déconnexion » revient à la connexion.
2. **Dashboard** — « Bonjour, Administrateur », recherche et bouton
   terracotta « + Nouvel emprunt » ; 4 cartes KPI (adhérents 128,
   livres disponibles 342 sur 410, emprunts actifs 68, retards 7) ;
   tableau « Retards à traiter » avec validation du retour en un
   clic, « Retours du jour » et carte « Règles de circulation »
   (7 jours, max 3 simultanés, double emprunt bloqué).
3. **Adhérents** — tableau avec recherche, quota d'emprunts visible
   (ex. 3/3) et statut (Actif / Quota atteint / En retard).
4. **Rayons** — organisation du catalogue par rayon, exemplaires
   et disponibilités.
5. **Livres** — catalogue avec pilule de disponibilité
   (Disponible / Emprunté).
6. **Emprunts** — emprunts actifs avec dates en Space Mono et
   statut (En cours / Retour aujourd'hui / En retard).
7. **Retours** — retours attendus, retards en priorité, validation
   en un clic au comptoir.

Les écrans Connexion et Dashboard reprennent le design Stitch ;
Adhérents, Rayons, Livres, Emprunts et Retours sont construits dans
le même style Maktaba (mêmes tokens, tableaux, pilules, modales).

## Choix orientés utilisateur

- L'administrateur voit d'abord ce qui demande son attention :
  retards prioritaires et retours du jour sur le dashboard.
- Bouton « + Nouvel emprunt » terracotta toujours visible dans
  l'en-tête du dashboard : c'est l'action principale au comptoir.
- Badge « 7 » sur Retours dans la sidebar : les retards ne
  passent pas inaperçus.
- Recherche globale (livre ou adhérent) + recherche/filtre dans
  chaque écran, avec état vide « Aucun résultat ».
- Pilules colorées pour les statuts, rouge/ambre réservés aux
  retards et au quota atteint.
- Formulaires en modale avec erreurs en français simple sous le
  champ ; modale de confirmation avant suppression ; toast de
  confirmation après chaque action.
- Formulaire Nouvel emprunt fidèle aux règles métier : seuls les
  exemplaires disponibles sont proposés (double emprunt bloqué),
  maximum 3 emprunts simultanés par adhérent, date de retour
  calculée automatiquement à +7 jours, aucune amende de retard.
- Responsive : sidebar en tiroir sur mobile, KPI empilés,
  tableaux défilants.

## Captures de la maquette

### Connexion

![Maquette — Connexion](../../presentation/images/maquette-connexion.png)

### Dashboard

![Maquette — Dashboard](../../presentation/images/maquette-dashboard.png)

### Adhérents

![Maquette — Adhérents](../../presentation/images/maquette-adherents.png)

### Rayons

![Maquette — Rayons](../../presentation/images/maquette-rayons.png)

### Livres

![Maquette — Livres](../../presentation/images/maquette-livres.png)

### Emprunts

![Maquette — Emprunts](../../presentation/images/maquette-emprunts.png)

### Retours

![Maquette — Retours](../../presentation/images/maquette-retours.png)
