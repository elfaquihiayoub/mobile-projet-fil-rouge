# Carte d'empathie — Library Management System

## Avertissement sur les sources (à lire d'abord)

Carte déduite du problème et du périmètre, sans entretiens réels pour
l'instant. Les points « à confirmer » sont listés en section 4.

## 1. L'administrateur au comptoir

- **Voit** : des listes papier, des livres qui reviennent en retard.
- **Entend** : « Ce livre est-il disponible ? », « Je l'ai rendu hier. »
- **Dit** : « Je dois vérifier dans le registre. »
- **Fait** : cherche, note, recompte.
- **Douleur** : incertitude sur la disponibilité et les retards.
- **Gain attendu** : réponse immédiate depuis le dashboard.

## 2. L'adhérent

Veut savoir si un livre est disponible et jusqu'à quand il peut le
garder. Douleur : se déplacer pour un livre déjà emprunté.

## 3. Douleurs communes déduites du README

Information dispersée, pas de vue des retards, historique des emprunts
inexistant, risque de doublons (email adhérent unique dans le schéma).

## 4. À confirmer sur le terrain

Durée d'emprunt standard, règle en cas de retard, nombre d'exemplaires
par titre, besoin réel d'un catalogue public.

## 5. Conclusion

Le MVP répond à la douleur principale : centraliser et rendre visibles
catalogue, emprunts et retards pour l'administrateur.

## Approfondissement — parcours émotionnel au comptoir

| Moment | Ce que fait l'admin | Ce qu'il ressent | Réponse du produit |
|---|---|---|---|
| Arrivée adhérent | Cherche l'adhérent | Pression si file d'attente | Recherche par nom (US-13) |
| Choix du livre | Vérifie la disponibilité | Doute : déjà prêté ? | Disponibilité affichée, double emprunt bloqué (US-09) |
| Emprunt | Enregistre, annonce la date | Peur d'oublier une règle | 7 jours et quota 3 automatiques |
| Retour | Enregistre le retour | Soulagement si simple | Retour en un clic (US-10) |
| Retard | Relance l'adhérent | Gêne, pas d'amende prévue | Liste des retards au dashboard (US-11) |

Note honnête : carte construite à partir du prototype session 1 et
du user-flow confirmé, pas d'entretiens réels avec une bibliothèque.
