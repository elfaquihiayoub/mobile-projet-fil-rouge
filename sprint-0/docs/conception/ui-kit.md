# UI Kit — Maktaba, Library Management System

Maquette reconstruite d'après le design Google Stitch
« Maktaba — Library Management System Redesign » d'Ayoub, en
**Tailwind CSS + Preline UI** (CDN). Identité civique/académique
marocaine, chaude et architecturale : vert cèdre profond, terracotta,
fond albâtre. Marque : **Maktaba** — « Bibliothèque municipale &
universitaire », sidebar « Comptoir Admin ».

## 1. Principes

Interface d'administration moderne, élégante et facile à lire :
bordures fines (hairline) plutôt qu'ombres — presque aucune ombre,
sauf les modales ; aucune bande colorée sur les cartes ; une seule
action principale par écran ; le bouton terracotta « + Nouvel
emprunt » toujours visible dans l'en-tête du dashboard ; alertes
colorées seulement quand elles comptent (retards, quota) ; erreurs
en français simple sous le champ.

## 2. Tokens du design (Stitch)

| Token | Valeur | Usage |
|---|---|---|
| Primary (vert cèdre) | `#012D1D` | Sidebar, panneau login, boutons principaux, titres |
| Primary Container | `#1B4332` | Pilule de navigation active, succès |
| Secondary (terracotta) | `#A23E18` | CTA « + Nouvel emprunt », accents, avatar, retards |
| Secondary Container | `#FFDBCF` | Badge « Emprunté » |
| Background (albâtre) | `#F9FAF6` | Fond de page et côté droit du login |
| Surface / Surface low | `#FFFFFF` / `#F3F4F1` | Cartes / en-têtes de tableau, carte règles |
| Outline variant | `#C1C8C2` | Bordures fines des cartes, tableaux, champs |
| Success / container | `#1B4332` / `#CFFBE2` | Disponible, Actif, Aujourd'hui |
| Warning / container | `#B45309` / `#FEF3C7` | Quota atteint, retard de 1 jour |
| Error / container | `#BA1A1A` / `#FFDAD6` | Retards, suppression, erreurs |
| Typographie | Space Grotesk 700 (titres, KPI), Instrument Sans (texte), Space Mono (dates, quotas) | Chiffres tabulaires (`tabular-nums`) |
| Radius | 12px champs/boutons/navigation, 16px cartes/tableaux/modales, pilules pleines | Marge de page 24px |

## 3. Composants Preline / Tailwind utilisés

| Composant | Usage Library | Story |
|---|---|---|
| Login split 40/60 | Panneau vert cèdre (marque, accroche, chiffres 410/128/7 j) + carte de connexion | US-12 |
| Sidebar vert cèdre 240px | Navigation des 6 écrans, badge terracotta « 7 » sur Retours, bloc administrateur | US-04 |
| Cartes KPI | Adhérents 128, Livres disponibles 342/410, Emprunts actifs 68, Retards 7 | US-11 |
| Tableaux + pilules de statut | Disponible / Emprunté / En cours / En retard / Quota atteint | US-08, US-13 |
| Recherche + filtre par écran | Filtrer adhérents, rayons, livres, emprunts, retours | US-08 |
| Formulaires en modale + erreurs | CRUD, erreurs métier (quota 3, livre indisponible) | US-06, US-09 |
| Modale de confirmation | Suppression ; validation d'un retour en un clic | US-10 |
| Toast de confirmation | Feedback après chaque action | US-10 |
| État vide | « Aucun résultat » quand la recherche ne trouve rien | US-08 |

## 4. Écrans de la maquette (7)

`docs/conception/maquettes/index.html` — page unique, navigation JS.
S'ouvre sur **Connexion** (US-12), puis Dashboard, Adhérents,
Rayons, Livres, Emprunts, Retours. « Se connecter » ouvre le
dashboard, « Déconnexion » revient à la connexion. Les écrans
Connexion et Dashboard reprennent le design Stitch ; les 5 autres
écrans sont construits dans le même style Maktaba. Données de
démonstration uniquement, aucun appel serveur, aucun compte réel.

Règles métier visibles dans le formulaire Nouvel emprunt : seuls les
exemplaires disponibles sont proposés (double emprunt bloqué),
maximum 3 emprunts simultanés par adhérent (quota affiché, blocage
à 3/3), date de retour calculée automatiquement à +7 jours, aucune
amende de retard.

## 5. Responsive et accessibilité

Sidebar en tiroir coulissant sur mobile (bouton ☰ + fond assombri) ;
login empilé (panneau de marque masqué sur petit écran) ; grille KPI
4 → 2 → 1 colonnes ; tableaux défilants horizontalement ; focus
visible sur champs et boutons ; contraste lisible vert cèdre/blanc.

## 6. Correspondance avec la stack cible

La maquette sert de référence visuelle pour les vues
Blade / Tailwind / Preline / Alpine.js de la version Laravel :
mêmes tokens Maktaba, mêmes composants, mêmes écrans.
