# Confier un PC neuf à un agent IA local

Les consignes données à l'agent dans la vidéo « J'ai donné le contrôle total d'un PC neuf à une IA : elle m'a menti », rendues génériques pour être réutilisées : ce qui ne concernait que notre machine est retiré.

Pour que l'agent efface le second disque (tâche 20), il faut l'écrire dans le premier message. Sans ça, il n'y touche pas.

- `premier-message.txt` : le premier message tapé dans le harnais (DeepSeek Harness), en accès complet.
- `AGENTS.md` : la façon de travailler et les limites à ne jamais franchir.
- `MISSION.md` : la feuille de route de 45 tâches, avec la règle centrale : chaque tâche se prouve par une commande, et ce qui bloque est noté à part.
- `machine-de-reference.md` : l'environnement à reproduire (Linux, terminal, lumières).

Après chaque redémarrage, on relance le harnais avec : `On est de retour. Lis progress.md et continue.`

À adapter à votre machine avant de lancer quoi que ce soit, et à faire tourner sur un PC dédié, sans données personnelles, avec un point de restauration créé à la main avant le premier tour.
