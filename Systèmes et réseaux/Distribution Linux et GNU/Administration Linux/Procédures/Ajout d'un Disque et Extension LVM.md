---
share: true
---
Pour ajouter de l'espace de stockage sous Linux avec LVM, il faut suivre les étapes suivantes :

### Étape 1 : Ajout du disque physique (VMware) et détection
1. Ajouter un nouveau disque virtuel (ex. `40 Go`) dans les paramètres de la VM.
2. Vérifier sa détection sous Linux :
   ```bash
   ls /dev/sd*
   lsblk
   # ou : fdisk -l /dev/sdb
   ```

### Étape 2 : Partitionnement du disque avec `fdisk`
La norme Intel impose de créer une partition sur le disque avant de l'intégrer à LVM :
```bash
fdisk /dev/sdb
```
* `n` : créer une nouvelle partition (`p` primaire, numéro `1`, premier et dernier secteur par défaut).
* `t` : changer le type de partition vers **`8e`** (*Linux LVM*).
* `w` : enregistrer la table de partitions et quitter.
* *Vérification :* `fdisk -l /dev/sdb` affiche `/dev/sdb1` avec l'ID `8e`.

### Étape 3 : Initialisation du Volume Physique (PV) et extension du Groupe de Volumes (VG)
1. Déclarer la partition `/dev/sdb1` comme volume physique LVM :
   ```bash
   pvcreate /dev/sdb1
   ```
2. Vérifier le nom du groupe de volumes existant (`vgs`), puis l'étendre avec le nouveau PV :
   ```bash
   vgextend debian /dev/sdb1
   ```
* *Vérification :* `pvs` et `vgs` confirment l'intégration de `/dev/sdb1` et l'augmentation de l'espace libre du VG.

### Étape 4 : Création d'un nouveau Volume Logique (LV)
Créer le volume logique `var` d'une taille de `20 Go` dans le VG `debian` :
```bash
lvcreate -L 20G -n var debian
```
* *Vérification :* `lvs` affiche le volume `var` de `20,00g`.

### Étape 5 : Agrandissement d'un Volume Logique existant
Allouer `100 %` de l'espace libre restant dans le VG au volume logique `home` :
```bash
lvextend -l +100%FREE /dev/debian/home
```
* *Vérification :* `lvs` montre la nouvelle taille de `home` et `pvs` indique `0` espace libre (`PFree`).

### Étape 6 : Formatage du nouveau Volume Logique
Formater le volume `var` en `ext4` en lui attribuant l'étiquette (`LABEL`) `VAR` :
```bash
mkfs.ext4 -L VAR /dev/mapper/debian-var
```
* *Vérification :* `blkid /dev/mapper/debian-var` affiche `TYPE="ext4"` et `LABEL="VAR"`.

### Étape 7 : Agrandissement du système de fichiers
Étendre le système de fichiers `ext4` de `home` afin qu'il occupe tout l'espace nouvellement alloué au volume logique :
```bash
resize2fs /dev/mapper/debian-home
```
* *Vérification :* `df -h /home` reflète la nouvelle capacité disponible.