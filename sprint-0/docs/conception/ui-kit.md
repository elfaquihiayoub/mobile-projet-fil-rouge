# UI Kit — Library Management System

Repris des tokens réels du prototype session 1 (`sesion-1/library-admin/public/assets/css/style.css`, branche `main`).

## 1. Principes

Interface d'administration claire et dense mais lisible : sidebar sombre,
cartes blanches, une couleur d'action unique (bleu), alertes colorées
seulement quand elles comptent (retards).

## 2. Tokens du design repris

| Token | Valeur | Usage |
|---|---|---|
| `--primary` | `#2563eb` | Boutons principaux, liens actifs |
| `--primary-dark` | `#1d4ed8` | Survol |
| `--background` | `#f6f8fb` | Fond de page |
| `--surface` | `#ffffff` | Cartes, tableaux |
| `--text` / `--muted` | `#172033` / `#6b7280` | Texte / texte secondaire |
| `--border` | `#e5e7eb` | Bordures |
| `--success` / `--warning` / `--danger` | `#16a34a` / `#d97706` / `#dc2626` | Badges, retards, suppression |
| Sidebar | `#111827` | Navigation |
| `--radius` | `8px` | Coins des cartes et boutons |

## 3. Composants

Sidebar (6 entrées + bloc administrateur), topbar avec titre et profil,
cartes statistiques (4), tableaux avec actions, badges d'état
(disponible / en cours / retard), formulaires avec erreurs par champ,
boutons primary/secondary/danger, modale de confirmation de suppression,
messages toast succès/erreur, état vide.

## 4. Interactions JavaScript de la maquette

`docs/conception/maquettes/index.html` : navigation entre sections,
recherche qui filtre le tableau des livres, compteurs du dashboard,
données de démonstration reprises du jeu de test SQL. Aucune donnée
réelle, aucun appel serveur.

## 5. Responsive et accessibilité

Grille statistiques 4 → 2 colonnes sous 960 px ; sidebar en tiroir
coulissant sur mobile ; tableaux défilants horizontalement ;
focus visible (`outline`) sur liens, boutons et champs.

## 6. Correspondance avec la stack cible

Mêmes tokens et composants que `style.css` ; la maquette sert de
référence visuelle pour les vues Blade/Tailwind/Preline/Alpine de la
version Laravel ; les tokens viennent du prototype session 1.

## Approfondissement — composants Preline / Tailwind

| Composant | Usage Library | Story |
|---|---|---|
| Sidebar + topbar | Navigation dashboard, adhérents, rayons, livres, emprunts, retours | US-04 |
| Cartes statistiques | Adhérents, livres, emprunts actifs, retards | US-11 |
| Tableaux + badges | Disponibilité, en retard, retourné | US-08, US-13 |
| Formulaires + alertes | CRUD, erreurs métier (email doublon, quota atteint) | US-06, US-09 |
| Fenêtre de confirmation Alpine.js | Suppression, retour d'un livre | US-10 |
| Page login | Authentification administrateur | US-12 |

Règles : une seule action principale par écran, messages d'erreur en
français simple, contraste lisible, responsive téléphone et ordinateur.
