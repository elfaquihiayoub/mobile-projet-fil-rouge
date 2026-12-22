# Vision produit — Library Management System

## 1. Vision

Donner à l'administrateur d'une bibliothèque un outil simple et fiable
pour savoir, en quelques secondes, ce que contient le catalogue, qui a
emprunté quoi, et quels retours sont en retard.

## 2. Point of View

L'administrateur a besoin d'une vue centralisée et à jour du catalogue
et des emprunts, parce que le suivi manuel (papier, tableurs) produit
des erreurs, des livres « perdus » et des retards non détectés.

## 3. Proposition de valeur

- Un seul écran d'accueil avec les chiffres clés (adhérents, livres,
  emprunts en cours, retards).
- Le cycle complet emprunt → retour sans ressaisie : on choisit
  l'adhérent et le livre dans des listes.
- Un catalogue rangé par rayons, comme dans la bibliothèque réelle.

## 4. Hors vision du MVP

Catalogue public, comptes lecteurs, réservations en ligne, amendes et
paiements, notifications automatiques, application mobile.

## 5. Objectifs produit

1. Zéro emprunt sans trace : chaque sortie et chaque retour est enregistré.
2. Retards visibles immédiatement sur le dashboard.
3. Ajout d'un livre ou d'un adhérent en moins d'une minute.

## 6. Indicateurs (validés le 22/12/2026, non encore mesurés)

1. **Retards par mois** : doit diminuer grâce à la visibilité du dashboard.
2. **Emprunts actifs et livres disponibles** : visibles en permanence
   sur le dashboard.
3. **Zéro double emprunt** : la règle n'est jamais enfreinte.

Aucun de ces chiffres n'est encore mesuré en usage réel.

## 7. Chaîne de confiance du produit

Données saisies une fois → relations garanties par les clés étrangères →
statistiques calculées depuis MySQL (jamais saisies à la main) →
l'administrateur peut faire confiance au dashboard.
