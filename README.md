# BUILD & MIND

*Where hardware meets intelligence.*

La chaîne : [youtube.com/@build-and-mind](https://www.youtube.com/@build-and-mind)

Chaîne YouTube en français sur l'IA locale : des machines qu'on monte soi-même, des modèles qui
tournent dessus, des assistants qu'on met au travail. Derrière le masque, dix-huit ans de
cybersécurité, côté réseau et infrastructure.

Ce dépôt contient de quoi refaire les démonstrations des vidéos : les scripts, les
configurations, les listes de pièces avec leurs prix, et les réponses aux questions qu'on nous pose
sous les vidéos.

## Les vidéos

| Vidéo | Dossier | Ce que vous y trouvez |
|---|---|---|
| 112 Go de VRAM sans payer le tarif NVIDIA : mon pari à 4 cartes AMD | [`pc-ia-a-10000-euros/`](pc-ia-a-10000-euros/README.md) | la démo hors ligne (un modèle de 295 milliards de paramètres sur quatre cartes AMD), l'interface d'agent branchée sur llama.cpp, le tri de photos par un modèle de vision, la liste complète des pièces |
| Une IA privée à 0 € sur votre PC : le piège des 16 Go | [`assistant-documents-hors-ligne/`](assistant-documents-hors-ligne/README.md) | la procédure pas à pas avec LM Studio et AnythingLLM, le script qui mesure la vitesse d'un modèle, celui qui observe les connexions de la machine, et les règles de pare-feu pour l'usage hors ligne |
| Mon PC a 112 Go de VRAM pour l'IA. Une seule carte écrit plus vite. | [`choisir-sa-carte-graphique/`](choisir-sa-carte-graphique/README.md) | les résultats des essais GPU, les commandes llama.cpp, le prompt court et les cinq questions du test de quantification |
| J'ai donné le contrôle total d'un PC neuf à une IA : elle m'a menti | [`agent-prepare-un-pc-neuf/`](agent-prepare-un-pc-neuf/README.md) | le premier message, les règles de l'agent (`AGENTS.md`) et la feuille de route de 45 tâches (`MISSION.md`), rendus génériques pour les réutiliser chez vous |

## Comment s'en servir

Chaque dossier commence par un `README` : lisez-le avant de lancer quoi que ce soit. Les scripts
sont commentés en français et affichent ce qu'ils font. Aucun ne demande de clé ni de mot de
passe. Quand un script touche au système (des paquets installés, le réseau coupé le temps d'un
test), le README le dit en premier.

Une question, un truc qui ne marche pas chez vous ? Les commentaires sous la vidéo sont lus. Une
correction ? Les *issues* et les *pull requests* sont les bienvenues.

## Licence

Code et scripts : licence MIT (voir [`LICENSE`](LICENSE)). Le nom BUILD & MIND, le logo et les
vidéos restent la propriété de la chaîne.
