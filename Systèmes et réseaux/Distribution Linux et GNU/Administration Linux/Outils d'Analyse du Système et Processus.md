---
share: true
---
## 1. Informations Matérielles et Système

| Commande / Fichier | Rôle | Exemple d'utilisation |
| :--- | :--- | :--- |
| `cat /etc/debian_version` | Afficher la version exacte de Debian installée | `cat /etc/debian_version` |
| `uname -a` | Afficher la version du noyau (kernel) actif et l'architecture | `uname -a` |
| `lscpu` | Afficher les caractéristiques détaillées du processeur (architecture, cœurs, cache, virtualisation) | `lscpu` |
| `lspci` | Lister les périphériques connectés sur le bus PCI (carte réseau, contrôleur SCSI, carte graphique...) | `lspci` |
| `lsusb` | Lister les périphériques connectés sur les bus USB | `lsusb` |
| Stockage & LVM *(rappel)* | Inspecter les disques, partitions et systèmes de fichiers | `fdisk -l`, `pvs`, `vgs`, `lvs`, `df -h`, `lsblk`, `blkid` |

---

## 2. Analyse des Répertoires et des Fichiers

| Commande | Rôle | Exemple |
| :--- | :--- | :--- |
| `du -hs <dossier>` | Visualiser la taille totale (espace disque occupé) d'un répertoire | `du -hs /root` |
| `ls -l <fichier>` | Afficher les informations détaillées d'un fichier (droits, propriétaire, taille, date) | `ls -l fic` |
| `file <fichier>` | Connaître la nature / le type réel d'un fichier | `file /bin/bash` |
| `lsof <dossier>` | Lister les fichiers ouverts et les processus actifs dans un répertoire donné | `lsof /root` |

---

## 3. Performances, Mémoire et Processus

### Outils de surveillance en temps réel
* **`top` (natif) :** moniteur système en temps réel intégré par défaut (affiche la charge CPU, la RAM/Swap et la liste dynamique des processus).
* **`htop` (à installer) :** version interactive et colorée de `top` avec barres de charge visuelle et raccourcis clavier (`F2` Setup, `F3` Search, `F6` SortBy, `F9` Kill...).
* **`atop` (à installer) :** moniteur avancé permettant d'analyser l'activité système et matérielle depuis le démarrage (CPU, mémoire, disques/LVM, réseau et processus).
* **`glances` (à installer) :** outil complet en temps réel offrant de nombreuses métriques (conteneurs, capteurs, réseau, disques) avec possibilité de fonctionnement en mode client/serveur ou d'export vers des outils de supervision.

### Commandes d'informations directes (Processus et Mémoire)

| Commande | Rôle | Exemple |
| :--- | :--- | :--- |
| `ps -ef` | Lister l'ensemble des processus en cours d'exécution à un instant T | `ps -ef` |
| `pgrep -l <motif>` | Rechercher un processus (et son PID) à l'aide d'une expression régulière | `pgrep -l vi` |
| `free -h` | Afficher l'état d'utilisation de la mémoire vive (RAM), du cache et du Swap en format lisible | `free -h` |

---

## 4. Gestion des Signaux Processus (`kill`)

La commande `kill` permet d'envoyer un signal à un processus (via son `PID`) pour modifier son comportement ou l'arrêter :

| Signal | Équivalent / Action | Usage recommandé |
| :--- | :--- | :--- |
| `kill -1` (`SIGHUP`) | Rechargement de la configuration | Faire relire ses fichiers de configuration à un démon sans l'arrêter (très utile pour les services ou conteneurs) |
| `kill -2` (`SIGINT`) | Interruption clavier (`Ctrl + C`) | Interrompre proprement un processus en cours |
| `kill -15` (`SIGTERM`) | Arrêt propre *(signal par défaut)* | Demander au processus de se terminer proprement en libérant ses ressources |
| `kill -9` (`SIGKILL`) | Arrêt immédiat et forcé | **Kill violent** (à utiliser en dernier recours ; risque de corruption de données, notamment sur une base de données) |