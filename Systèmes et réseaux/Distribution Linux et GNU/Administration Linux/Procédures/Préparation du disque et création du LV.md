---
share: true
---

. Déplacer `/var` sur un Nouveau Volume Logique

1. Partitionner le nouveau disque `/dev/sdb` avec `fdisk /dev/sdb` (partition LVM).

2. Vérifier le groupe de volumes (`vgs`) et l'étendre avec la nouvelle partition :

   ```
   vgextend debian /dev/sdb1
   
   ```

3. Créer le volume logique `monvar` avec tout l'espace libre disponible :

   ```
   lvcreate -n monvar -l +100%FREE debian
   
   ```

4. Formater le volume en `ext4` :

   ```
   mkfs.ext4 /dev/debian/monvar
   
   ```

5. Vérifier le superbloc et paramétrer les vérifications périodiques :

   ```
   tune2fs -l /dev/debian/monvar
   tune2fs -c 30 -i 30d /dev/debian/monvar
   
   ```

### Étape 2 : Migration des données en mode maintenance (*Rescue Mode*)

Le répertoire `/var` étant constamment utilisé par le système en fonctionnement, la migration s'effectue en mode maintenance :

1. Monter temporairement le nouveau volume dans `/mnt` et vérifier le montage :

   ```
   mount /dev/debian/monvar /mnt
   findmnt /mnt
   
   ```

2. Copier l'intégralité du contenu de `/var` vers `/mnt` en conservant tous les droits, propriétaires et attributs (`-a`) :

   ```
   cd /var/
   cp -a . /mnt
   
   ```

3. Démonter `/mnt` :

   ```
   umount /mnt
   
   ```

4. *(Optionnel / nettoyage avant bascule)* Vider l'ancien contenu local de `/var` une fois démonté (`umount /var` puis `rm -rf /var/*`) afin de libérer l'espace sur la partition racine.

5. Éditer `/etc/fstab` (`vi /etc/fstab`) pour déclarer le montage automatique de `/var` :

   ```
   /dev/debian/monvar   /var   ext4   defaults   0   0
   
   ```

6. Tester le montage et vérifier que `/var` pointe bien sur `/dev/mapper/debian-monvar` :

   ```
   mount /var
   findmnt /var
   
   ```

7. Redémarrer la machine (`reboot`) pour valider le démarrage complet avec le nouveau `/var`.