# 16 - Maquettes

Maquette HTML interactive améliorée, construite avec **Tailwind CSS**
et **Preline UI** (CDN), dans l'identité visuelle de la présentation
finale : navy `#16233f`, indigo `#6366f1`, teal `#0d9488`, sidebar
sombre et cartes blanches arrondies. Fichier :
`docs/conception/maquettes/index.html` (ouvrir dans un navigateur,
aucun serveur nécessaire). Données de démonstration uniquement.

## Les 7 écrans

1. **Dashboard** — 4 cartes statistiques (adhérents, livres
   disponibles, emprunts actifs, retards), listes « Retards à
   traiter » et « Retours du jour » : l'administrateur voit en
   premier ce qui demande son attention.
2. **Adhérents** — tableau avec recherche, statut et nombre
   d'emprunts actifs (quota visible).
3. **Rayons** — organisation du catalogue par rayon.
4. **Livres** — catalogue avec badge de disponibilité
   (Disponible / Emprunté).
5. **Emprunts** — emprunts actifs avec dates et statut
   (En cours / En retard).
6. **Retours** — retours attendus, validation en un clic au comptoir.

## Choix orientés utilisateur

- Bouton « + Nouvel emprunt » toujours visible dans la topbar :
  c'est l'action principale au comptoir.
- Recherche globale (livre ou adhérent) + recherche/filtre dans
  chaque écran, avec état vide « Aucun résultat ».
- Badges colorés pour les statuts, rouge/orange réservés aux
  retards et au quota atteint.
- Formulaires en modale avec erreurs en français simple sous le
  champ ; modale de confirmation avant suppression ; toast de
  confirmation après chaque action.
- Formulaire Nouvel emprunt fidèle aux règles métier : seuls les
  livres disponibles sont proposés (double emprunt bloqué),
  maximum 3 livres par adhérent, date de retour calculée
  automatiquement à +7 jours, aucune amende de retard.
- Responsive : sidebar en tiroir sur mobile, tableaux défilants.

## Captures pour la présentation

Captures à réaliser depuis cette maquette et à déposer dans
`presentation/images/` (elles n'existent pas encore) :
`maquette-dashboard.png`, `maquette-livres.png`,
`maquette-emprunts.png`, puis les ajouter à la slide
« Maquettes et interfaces » de la présentation finale.


Écran **Connexion** ajouté : page plein écran sur fond dégradé navy, carte blanche centrée, e-mail + mot de passe (afficher/masquer), « Se souvenir de moi », « Mot de passe oublié ? », erreurs sous les champs ; « Se connecter » ouvre le dashboard et « Déconnexion » revient à la connexion. Correspond à US-12 (authentification administrateur, Must Have) ; aucun compte réel dans la maquette.
