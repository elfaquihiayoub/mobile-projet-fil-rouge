# Architecture du système

Architecture cible Laravel (MVC). Le schéma ci-dessous décrit le
prototype session 1 (PHP MVC vanilla, branche `main`) qui sert de
référence métier ; en Laravel : routes → contrôleurs → modèles
Eloquent → vues Blade/Tailwind/Preline/Alpine.

```
Navigateur
   │  ?controller=livre&action=index
   ▼
sesion-1/library-admin/public/index.php  (routage, session)
   ▼
Contrôleurs (validation, redirections, messages)
   ▼
Modèles (PDO, requêtes préparées)
   ▼
MySQL gestion_bibliotheque (adherent, rayon, exemplaire_livre, emprunt)

Vues PHP/HTML rendues dans le layout (sidebar + topbar),
CSS/JS servis depuis les assets du prototype.
```

Points d'attention : point d'entrée unique, aucune requête SQL dans
les vues, échappement systématique des affichages.
