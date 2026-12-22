# User Flow — Library Management System

## 1. Arrivée sur le dashboard (Administrateur)

Ouverture de `public/` → tableau de bord : adhérents, livres, emprunts
en cours, retards. La sidebar donne accès aux 6 sections.

## 2. Gérer le catalogue (Rayons puis Livres)

Rayons → « Ajouter » → nom + emplacement → enregistrer.
Livres → « Ajouter » → titre, auteur, ISBN, état, rayon (liste
déroulante alimentée par la table `rayon`) → enregistrer.
Modification et suppression (avec confirmation) depuis les listes.

## 3. Gérer les adhérents

Adhérents → « Ajouter » → nom, prénom, email (unique), téléphone.
Fiche détail, modification, suppression confirmée.

## 4. Emprunter

Emprunts → « Nouvel emprunt » → choisir l'adhérent et le livre dans les
listes, dates d'emprunt et de retour prévue → enregistrer.
L'emprunt apparaît dans la liste des emprunts en cours.

## 5. Retourner

Retours → liste des emprunts actifs → « Enregistrer le retour » →
confirmation → `date_retour_reelle` est remplie, l'emprunt sort des
actifs et le compteur de retards se met à jour si besoin.

## 6. États et cas limites à prévoir dans les écrans

Liste vide (message dédié), erreur de validation (message sous le champ),
email déjà utilisé, suppression bloquée par une clé étrangère,
livre déjà emprunté (déjà bloqué dans le prototype, à durcir/tester US-09), retard affiché en
badge d'alerte.
