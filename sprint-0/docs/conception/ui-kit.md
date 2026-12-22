# UI Kit — Library Management System

Maquette améliorée en **Tailwind CSS + Preline UI** (CDN), dans la même
identité visuelle que la présentation finale : navy / indigo / teal,
sidebar sombre, cartes blanches arrondies. Choix validés par Ayoub le
2026-12-22 (1A couleurs présentation, 2A sidebar sombre, 3A les 7 écrans).

## 1. Principes

Interface d'administration moderne, élégante et facile à lire :
une seule action principale par écran, le bouton « + Nouvel emprunt »
toujours visible dans la topbar (action principale au comptoir),
recherche globale, alertes colorées seulement quand elles comptent
(retards), messages d'erreur en français simple sous le champ.

## 2. Tokens du design

| Token | Valeur | Usage |
|---|---|---|
| Navy | `#16233f` | Sidebar sombre, titres |
| Indigo | `#6366f1` | Boutons principaux, liens actifs, accents |
| Teal | `#0d9488` | Action emprunt, succès, disponible |
| Fond | `#f1f5f9` (slate-100) | Fond de page |
| Surface | `#ffffff` | Cartes, tableaux, modales |
| Texte / secondaire | `#1e293b` / `#64748b` | Texte / texte secondaire |
| Warning / Danger | orange / `#dc2626` | Quota atteint, retards, suppression |
| Radius | `rounded-2xl` (16px) | Cartes, boutons, champs |

## 3. Composants Preline / Tailwind utilisés

| Composant | Usage Library | Story |
|---|---|---|
| Sidebar sombre + topbar | Navigation des 7 écrans, recherche globale, profil admin | US-04 |
| Cartes statistiques | Adhérents, livres disponibles, emprunts actifs, retards | US-11 |
| Tableaux + badges | Disponible / Emprunté / En cours / En retard / Actif | US-08, US-13 |
| Recherche + filtre par écran | Filtrer adhérents, rayons, livres, emprunts, retours | US-08 |
| Formulaires en modale + erreurs | CRUD, erreurs métier (quota 3, livre indisponible) | US-06, US-09 |
| Modale de confirmation | Suppression, validation d'un retour | US-10 |
| Toast de confirmation | Feedback après chaque action | US-10 |
| État vide | « Aucun résultat » quand la recherche ne trouve rien | US-08 |
| Page login | Authentification administrateur (hors maquette, 7 écrans) | US-12 |

## 4. Écrans de la maquette

`docs/conception/maquettes/index.html` — page unique, navigation JS
entre 7 écrans : Dashboard, Adhérents, Rayons, Livres, Emprunts,
Retours. Données de démonstration uniquement, aucun appel serveur.

Règles métier visibles dans le formulaire Nouvel emprunt : seuls les
livres disponibles sont proposés (double emprunt bloqué), maximum
3 livres par adhérent, date de retour calculée automatiquement à
+7 jours, aucune amende de retard.

## 5. Responsive et accessibilité

Sidebar en tiroir coulissant sur mobile (bouton ☰ + fond assombri) ;
grille statistiques 4 → 2 colonnes ; tableaux défilants
horizontalement ; focus visible (`focus:ring`) sur champs et boutons ;
contraste lisible navy/blanc.

## 6. Correspondance avec la stack cible

La maquette sert de référence visuelle pour les vues
Blade / Tailwind / Preline / Alpine.js de la version Laravel :
mêmes tokens, mêmes composants, mêmes écrans.


Écran **Connexion** ajouté : page plein écran sur fond dégradé navy, carte blanche centrée, e-mail + mot de passe (afficher/masquer), « Se souvenir de moi », « Mot de passe oublié ? », erreurs sous les champs ; « Se connecter » ouvre le dashboard et « Déconnexion » revient à la connexion. Correspond à US-12 (authentification administrateur, Must Have) ; aucun compte réel dans la maquette.
