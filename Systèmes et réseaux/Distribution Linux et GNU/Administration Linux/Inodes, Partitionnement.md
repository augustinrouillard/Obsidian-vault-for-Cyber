---
share: true
---

## 1. Structure d'un Système de Fichiers (Ext / Inodes)

Un système de fichiers Linux est organisé en plusieurs zones structurées :

* **Superbloc (`SB`) :** contient les métadonnées globales du système de fichiers (taille des blocs, taille totale du système de fichiers, informations de montage, pointeurs vers les tables).
* **Table des inodes libres / Table des blocs de données libres (*Bitmaps* `BMI` / `BDI`) :** permet de suivre rapidement les inodes et blocs disponibles.
* **Table des inodes :** regroupe les fiches descriptives de chaque fichier ou répertoire (un inode fait généralement `128` ou `256` octets).
* **Blocs de données (`BD`) :** espace contenant le contenu réel des fichiers.

### Contenu d'un Inode
Chaque fichier est identifié par un **numéro d'inode** unique (ex. `666`) qui stocke ses métadonnées (mais **pas son nom**, qui est stocké dans le répertoire parent) :

* Type de fichier (fichier régulier, répertoire, lien, etc.).
* Mode / droits d'accès (en octal).
* Nombre de liens physiques (*hard links*).
* `UID` et `GID` du propriétaire.
* Taille du fichier.
* Trois champs de date (*timestamps* : accès, modification, changement d'état).
* Pointeurs vers les blocs de données :
  * **12 pointeurs directs** vers les blocs de données (ex. `@BD 2000`, `@BD 2001`).
  * **Pointeurs indirects** (simple, double, triple) pour les fichiers volumineux.

## 2. Nommage des Disques et Partitions sous Linux

* **Disques SATA / SAS (`/dev/sdX`) :**
  * `/dev/sda` : premier disque détecté (désigne le disque entier).
  * `/dev/sdb` : deuxième disque détecté.
* **Numérotation des partitions (format MBR) :**
  * Les chiffres **1 à 4** sont réservés aux **partitions principales** (primaires et étendue).
  * S'il existe une partition étendue, la numérotation des **partitions logiques** commence toujours à **5**, quel que soit le nombre de partitions primaires créées.
  * *Exemple sur `/dev/sdb` (2 primaires + 1 étendue contenant 2 logiques) :*
    * `/dev/sdb1` : première partition principale.
    * `/dev/sdb2` : deuxième partition principale.
    * `/dev/sdb3` : partition étendue.
    * `/dev/sdb5` : première partition logique.
    * `/dev/sdb6` : deuxième partition logique.

## 3. Commandes d'Observation du Stockage

| Commande | Rôle |
| :--- | :--- |
| `lsblk` | Afficher l'arborescence des disques, partitions et volumes logiques |
| `blkid` | Afficher l'UUID, le type de système de fichiers (`TYPE`) et l'étiquette (`LABEL`) |
| `fdisk -l /dev/sdb` | Lister la table des partitions d'un disque spécifique |
| `df -h` | Vérifier l'espace disque disponible sur les partitions montées |
