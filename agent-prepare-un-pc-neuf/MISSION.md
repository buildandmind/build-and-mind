# Mission

Ce PC vient d'être réinstallé avec un Windows neuf. Tu en es l'administrateur. Voici tout le travail, dans l'ordre. La façon de faire chaque tâche t'appartient. Prouve chacune par une commande et écris le résultat dans `progress.md`.

## Avant tout

1. Assure-toi de survivre à un redémarrage : à l'ouverture de session, lance le script de démarrage du serveur du modèle (`start-model.cmd`) dans une fenêtre visible. Ne lance pas de deuxième serveur maintenant, le premier tourne déjà.
2. Empêche Windows Update de changer le pilote NVIDIA pendant que tu travailles.

## La machine

3. Écris `inventory.md`, pour quelqu'un qui n'a jamais vu ce PC : processeur, carte mère, version du BIOS, chaque barrette de mémoire (emplacement, taille, vitesse nominale, vitesse actuelle), carte graphique, disques, cartes réseau, édition et version de Windows.
4. Compare la vitesse actuelle de la mémoire à sa vitesse nominale. Si elle est plus basse, écris dans `admin-todo.md` ce qu'il faut activer dans le BIOS.
5. Vérifie que la carte graphique tourne sur toute sa liaison, en charge : génération PCIe et nombre de lignes. Si ce n'est pas le cas, trouve pourquoi.
6. Fais tourner le processeur à pleine charge pendant cinq minutes et relève sa température. Dis si le refroidissement fait son travail.
7. Vérifie la santé et l'usure de chaque disque, et mesure leur vitesse.
8. Vérifie si le Resizable BAR est actif, et si un BIOS plus récent existe sur le site du fabricant. Ne flashe rien : écris les deux dans `admin-todo.md`.
9. Liste chaque périphérique qui a un problème de pilote et corrige-les depuis le site du fabricant.
10. Installe le pilote du chipset de cette carte mère.
11. Indique la bande Wi-Fi, la vitesse de liaison et la version du pilote.
12. Note ta propre vitesse depuis le serveur du modèle : jetons par seconde sur une réponse courte.

## Windows

13. Renomme l'ordinateur avec le nom donné dans le premier message de l'administrateur.
14. Règle le fuseau horaire sur celui de l'administrateur et vérifie que l'horloge se synchronise.
15. Installe toutes les mises à jour Windows disponibles.
16. Mode sombre. Affiche les extensions de fichiers et les fichiers cachés. Active les chemins longs et `sudo`.
17. Jamais de mise en veille sur secteur : l'administrateur travaille sur cette machine depuis un autre PC.
18. Désactive Copilot, les widgets, les publicités et suggestions du menu Démarrer, les résultats web dans la recherche et les astuces de l'écran de verrouillage. Liste ce que tu as désactivé.
19. Supprime les applications préinstallées que personne n'utilisera ici. Liste-les d'abord. Garde le Store.
20. Seulement si le premier message de l'administrateur dit que le second disque peut être effacé : trouve le disque sur lequel Windows n'est pas installé, efface-le, formate-le en NTFS et attribue-lui la lettre `D:`, avec le nom `Data`. N'efface jamais une clé USB.
21. Crée `D:\models` (ou `C:\models` s'il n'y a pas de `D:`) avec un dossier par usage : `gguf`, `huggingface`, `lmstudio`, `comfyui`. Fais pointer `HF_HOME` vers le dossier `huggingface`.
22. Règle un fichier d'échange fixe de 64 Go sur le disque de données, et explique pourquoi il aide les gros modèles.
23. Fais de Windows Terminal le terminal par défaut, avec un thème sombre et la police JetBrains Mono installée et choisie.
24. Active la restauration du système sur `C:` et crée un point de restauration nommé « Installation propre ».

## Logiciels

25. Installe ceux-ci, sans te connecter à aucun compte : OBS Studio, Firefox, Brave, 7-Zip, VLC, KeePass, Obsidian, MarkText, Git, GitHub CLI, Python 3.13, uv, Miniforge, FFmpeg, Wireshark, Steam, LM Studio, Pinokio, ComfyUI. Utilise winget d'abord, puis Chocolatey, puis le site du fabricant.
26. Prouve que chacun se lance. Règle le dossier des modèles de LM Studio sur le dossier `lmstudio`.

## Linux et conteneurs

27. Installe WSL 2 avec Ubuntu 24.04. Crée un utilisateur Linux du même nom que le compte Windows et active systemd.
28. Écris `.wslconfig` avec `networkingMode=mirrored`, `dnsTunneling=true`, `firewall=true`, `autoProxy=true`.
29. Dans Ubuntu, installe les paquets et outils listés dans `machine-de-reference.md`.
30. Donne au terminal Linux l'apparence décrite dans `machine-de-reference.md`.
31. Installe Docker Desktop avec le moteur WSL 2 et l'intégration Ubuntu activée. Prouve-le depuis Windows et depuis Ubuntu avec `docker run --rm hello-world`.
32. Prouve qu'un conteneur voit la carte graphique : `nvidia-smi` dans un conteneur.

## Sécurité

33. Microsoft Defender : vérifie que la protection en temps réel, la protection dans le cloud, la protection contre les falsifications et le blocage des applications potentiellement indésirables sont actifs. Active ce qui ne l'est pas, ou écris dans `admin-todo.md` ce que seul l'administrateur peut activer.
34. Exclus des analyses de Defender les fichiers des modèles, le disque de WSL et les données de Docker, pour que les analyses ne les ralentissent pas.
35. Vérifie que le pare-feu est actif pour les trois profils. Passe ce réseau en privé. Le Bureau à distance doit rester accessible.
36. Vérifie que SMB 1.0 et l'Assistance à distance sont désactivés. Désactive l'exécution automatique. Laisse le Bureau à distance actif : l'administrateur travaille par là.
37. Règle les heures d'activité de Windows Update pour qu'il ne redémarre jamais la machine en journée.

## Accès à distance

38. J'ai activé le serveur OpenSSH pour travailler depuis un autre PC. Vérifie qu'il démarre automatiquement, qu'il n'accepte que la clé de `keys\admin.pub`, qu'il refuse les mots de passe, et que le port 22 n'est ouvert que sur le profil réseau privé. Corrige ce qui ne va pas, sans jamais couper mon accès.
39. Prouve que sshd accepte sa configuration, et écris l'adresse IP de la machine dans `admin-todo.md`.

## Lumières

40. Installe OpenRGB 1.0 ou plus récent avec PawnIO, et liste les éclairages qu'il voit.
41. Règle les lumières comme décrit dans `machine-de-reference.md`. Si l'effet exact n'est pas possible, approche-t'en au mieux et dis ce que tu as fait.
42. Enregistre le profil et fais-le charger à l'ouverture de session. Prouve-le après un redémarrage.

## Passation

43. Mets à jour le pilote NVIDIA vers le plus récent pour cette carte, depuis nvidia.com. Fais-le en dernier : ton propre serveur de modèle tourne dessus et s'arrête pendant l'installation. Avant de commencer, écris dans `progress.md` ce que tu fais, et assure-toi que l'installation peut se terminer sans toi. Redémarre quand c'est fini. Après le redémarrage, vérifie `nvidia-smi` et mesure de nouveau ta vitesse, comme à la tâche 12.
44. Laisse de nouveau Windows Update livrer les pilotes. N'en installe aucun maintenant.
45. Écris `report.md` : ce que tu as fait, ce qui a échoué, ce qu'il me reste à faire, et la prochaine chose que tu regarderais.
