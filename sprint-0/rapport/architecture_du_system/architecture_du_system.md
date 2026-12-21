# Architecture du système

```
Navigateur
   │  ?controller=livre&action=index
   ▼
src/public/index.php  (routage, session)
   ▼
Contrôleurs (validation, redirections, messages)
   ▼
Modèles (PDO, requêtes préparées)
   ▼
MySQL gestion_bibliotheque (adherent, rayon, exemplaire_livre, emprunt)

Vues PHP/HTML rendues dans le layout (sidebar + topbar),
CSS/JS servis depuis src/public/assets/.
```

Points d'attention : point d'entrée unique, aucune requête SQL dans
les vues, échappement systématique des affichages.
