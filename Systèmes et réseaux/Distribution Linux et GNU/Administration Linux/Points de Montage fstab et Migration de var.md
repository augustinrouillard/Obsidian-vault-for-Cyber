---
share: true
---
## 1. Principe du Montage et Fonctionnement des Inodes

* **Accessibilité d'un système de fichiers :** tant qu'une partition ou un volume logique n'est pas monté, son contenu n'est pas accessible dans l'arborescence (il existe sur le disque, mais reste invisible).

* **Principe du point de montage :** monter un système de fichiers consiste à rattacher un périphérique de stockage à un répertoire existant de l'arborescence (ex. `/srv/data`).

* **Mécanisme au niveau des inodes :**

  * Chaque système de fichiers possède son propre Superbloc (`SB`) avec son pointeur racine (inode `2`) et sa propre table d'inodes (ex. `lv-root` avec l'inode `25` pour `srv` et `1000` pour `data` ; `lv-data` / `narnia` avec son propre inode `2` et son fichier `fic` à l'inode `666`).

  * Lors du montage de `lv-data` sur `/srv/data`, le répertoire `/srv/data` devient le point d'entrée vers l'inode `2` du nouveau système de fichiers (masquant l'éventuel contenu qui se trouvait localement dans `/srv/data` avant le montage).

  * L'entrée `..` (dossier parent) depuis la racine du volume monté (`2`) renvoie vers l'inode parent sur le système hôte (`/srv`, inode `25`).

## 2. Commandes de Montage et d'Inspection

| Commande | Rôle | 
| ----- | ----- | 
| `mount -t <type> -o <options> /chemin/periph /point/montage` | Monter manuellement un système de fichiers avec son type et ses options (ex. `noexec` pour interdire l'exécution de binaires) | 
| `mount /point/de/montage` | Montage court en utilisant les paramètres déjà définis dans `/etc/fstab` | 
| `mount -a` | Monter tous les systèmes de fichiers déclarés dans `/etc/fstab` (utile pour tester le fichier après modification) | 
| `umount /point/de/montage` | Démonter un système de fichiers | 
| `findmnt` | Afficher l'arborescence des systèmes de fichiers actuellement montés (ex. `findmnt /mnt`) | 
| `blkid` | Afficher l'UUID et le type des périphériques blocs | 
| `df -h` | Afficher l'espace disque utilisé et disponible des systèmes de fichiers montés | 
| `ls -lh <fichier>` | Afficher la taille réelle (poids) d'un fichier | 
| `du -hs <dossier>` | Afficher la taille totale (poids) occupée par un répertoire et son contenu | 
| `tune2fs -l <periph>` | Afficher les informations détaillées du Superbloc (`ext2`/`ext3`/`ext4`) | 
| `tune2fs -c 30 -i 30d <periph>` | Configurer la vérification `fsck` automatique tous les `30` montages ou tous les `30` jours | 

*(Note de cours : écriture synchrone vs asynchrone de la RAM vers le disque ; distinction entre ports réseau et sockets).*

## 3. Montage Automatique : Le Fichier `/etc/fstab`

Le fichier `/etc/fstab` définit les systèmes de fichiers à monter automatiquement au démarrage (ou via la commande `mount`). L'utilisation des **UUID** (obtenus via `blkid`) est recommandée pour éviter les décalages de nommage (`/dev/sda`, `/dev/sdb`...) lors de l'ajout ou du retrait de disques.

### Structure d'une ligne `/etc/fstab`

```
<file system>   <mount point>   <type>   <options>   <dump>   <pass>

```

1. **`<file system>` :** périphérique bloc (`/dev/mapper/...`, `/dev/sr0`) ou son `UUID=...`.

2. **`<mount point>` :** répertoire cible dans l'arborescence (`/`, `/boot`, `/srv/data`, ou `none` pour le `swap`).

3. **`<type>` :** type de système de fichiers (`ext4`, `ext2`, `swap`, `udf,iso9660`).

4. **`<options>` :** paramètres de montage (`defaults`, `errors=remount-ro`, `user,noauto`, `noexec`, `sw`).

5. **`<dump>` :** sauvegarde via l'utilitaire `dump` (`0` = désactivé).

6. **`<pass>` :** ordre de vérification `fsck` au démarrage (`0` = pas de vérification, `1` = racine `/`, `2` = autres partitions).

### Exemple de configuration `/etc/fstab`

```
/dev/mapper/Tastycrousteam--vg-root   /            ext4          errors=remount-ro   0   1
UUID=4245fd37-16fe-4673-8886-e2df394a824b /boot    ext2          defaults            0   2
/dev/mapper/Tastycrousteam--vg-data   /srv/data    ext4          user,noauto         0   0
/dev/mapper/Tastycrousteam--vg-home   /home        ext4          defaults            0   2
/dev/mapper/Tastycrousteam--vg-tmp    /tmp         ext4          defaults            0   2
/dev/mapper/Tastycrousteam--vg-var    /var         ext4          defaults            0   2
/dev/mapper/Tastycrousteam--vg-swap_1 none         swap          sw                  0   0
/dev/sr0                              /media/cdrom0 udf,iso9660  user,noauto         0   0

```

*(Note : après modification de `/etc/fstab`, exécuter `systemctl daemon-reload` pour mettre à jour les unités `systemd.mount` générées).*