# Personas — Library Management System

## Avertissement sur les sources (à lire d'abord)

Personas construits à partir du périmètre du projet et du code existant,
pas d'entretiens réels. À valider sur le terrain.

## 1. L'administrateur / bibliothécaire

Gère le catalogue et les emprunts au quotidien. Besoin : retrouver un
livre ou un adhérent vite, enregistrer un emprunt/retour sans erreur,
voir les retards dès l'ouverture. Frustration : ressaisir les mêmes
informations, ne pas savoir si un livre est sorti.

## 2. L'adhérent (indirect dans le MVP)

Emprunte des livres au comptoir. Il n'utilise pas l'application dans le
MVP, mais ses données (nom, email, téléphone) doivent être exactes pour
pouvoir le contacter en cas de retard.

## 3. Correspondance personas et sprints

Administrateur : tous les sprints. Adhérent connecté (compte,
réservations) : hors MVP, évolution possible après le Sprint 3.

## Approfondissement — besoins par persona

### Administrateur (persona principal)
- **Objectif :** prêter et récupérer les livres sans erreur, en
  quelques clics au comptoir.
- **Frustrations :** ne pas savoir si un livre est disponible,
  découvrir un retard trop tard, ressaisir les mêmes informations.
- **Besoins :** disponibilité visible, règles automatiques
  (7 jours, 3 livres max), liste des retards, recherche rapide.
- **Scénario type :** un adhérent arrive avec 2 livres → vérification
  du quota → emprunt enregistré → date de retour affichée.

### Adhérent (persona secondaire, sans compte)
- **Objectif :** emprunter le livre voulu et connaître sa date de retour.
- **Frustrations :** livre annoncé disponible mais déjà prêté.
- **Besoins :** information fiable au comptoir, pas d'amende surprise.
- **Limite v1 :** pas de compte, pas de réservation (Won't Have).

### Formateur / Product Owner (ES-SARRAJ FOUAD)
- **Objectif :** valider le cadrage, la méthode Scrum et la stack.
- **Besoins :** backlog priorisé MoSCoW, critères d'acceptation,
  présentation claire du Sprint 0.
