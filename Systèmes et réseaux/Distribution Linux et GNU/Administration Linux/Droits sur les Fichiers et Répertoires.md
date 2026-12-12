---
share: true
---
## 1. Les Droits Ordinaires (`r`, `w`, `x`)

Les droits d'accès sont inscrits directement dans l'**inode** des fichiers et répertoires. Ils sont découpés en trois catégories :
1. **`u` (*User*) :** utilisateur propriétaire.
2. **`g` (*Group*) :** groupe propriétaire.
3. **`o` (*Other*) :** les autres utilisateurs.

*(La commande `ls -l` permet d'afficher les droits d'un fichier ou d'un répertoire).*

| Droit | Octal | Effet sur un Fichier | Effet sur un Répertoire |
| :--- | :--- | :--- | :--- |
| **Lecture (`r`)** | `4` | Lire / ouvrir le fichier *(ex. `cat`)* | Lister le contenu du dossier *(ex. `ls`)* |
| **Écriture (`w`)** | `2` | Modifier le contenu du fichier *(nécessite le droit `r`)* | Modifier le contenu du dossier : créer, copier, renommer, déplacer ou supprimer un fichier ou un sous-répertoire vide *(même s'ils appartiennent à un autre utilisateur)* |
| **Exécution (`x`)** | `1` | Exécuter un binaire ou un script shell *(nécessite le droit `r`)* | Traverser le dossier ou accéder à un fichier à l'intérieur *(ex. `cd`)* |

---

## 2. Modification des Droits et des Propriétaires

### Modifier les droits (`chmod`)
La commande `chmod` s'utilise en **notation octale** (absolue) ou **symbolique** (`[u/g/o/a][+/-/=][r/w/x/X]`).
* *Attention à l'option `-R` (récursif) :* à utiliser avec précaution afin de ne pas appliquer les mêmes droits aveuglément aux fichiers et aux dossiers.

```bash
chmod g+w,o-rx /data/commun      # Notation symbolique : ajoute w au groupe, retire r et x aux autres
chmod 770 /data/commun           # Notation octale : rwxrwx--- sur le répertoire
chmod -R 770 /data/commun        # Applique les droits récursivement au dossier et à tout son contenu
```

### Modifier le propriétaire et le groupe (`chown`)
```bash
chown penthium:users /data           # Modifie l'utilisateur propriétaire ET le groupe propriétaire
chown :users /data/commun            # Modifie uniquement le groupe propriétaire
```

> **Remarque avec `vi` :** forcer l'écriture avec `:wq!` sur un fichier en lecture seule supprime et recrée le fichier, ce qui peut modifier son propriétaire.

---

## 3. Le Masque de Création (`umask`)

L'`umask` définit les droits **retirés automatiquement** lors de la création d'un nouveau fichier ou répertoire (contrairement à `chmod` qui modifie des éléments déjà existants).
* **Droits maximaux par défaut à la création :**
  * Fichier : `0666` (`rw-rw-rw-`) — pas d'exécution par défaut.
  * Répertoire : `0777` (`rwxrwxrwx`).

| Profil / Usage | Valeur `umask` | Droits résultants Fichier (`0666`) | Droits résultants Répertoire (`0777`) |
| :--- | :--- | :--- | :--- |
| **Défaut Debian (utilisateurs & services)** | `0022` | `644` (`rw-r--r--`) | `755` (`rwxr-xr-x`) |
| **Collaboratif** | `0002` ou `0007` | `664` (`rw-rw-r--`) ou `660` (`rw-rw----`) | `775` (`rwxrwxr-x`) ou `770` (`rwxrwx---`) |
| **Personnel / Privé** | `0077` | `600` (`rw-------`) | `700` (`rwx------`) |

### Commandes et persistance
```bash
umask               # Afficher le masque courant
umask 0027          # Modifier le masque pour la session en cours
```
* Pour rendre un `umask` permanent pour un utilisateur, ajouter la commande dans son fichier `~/.bashrc` (ou dans `/etc/skel/.bashrc` pour l'appliquer par défaut à tous les futurs utilisateurs).

---

## 4. Les Droits Spéciaux (`SetUID`, `SetGID`, `Sticky bit`)

Ils ajoutent un **4e chiffre octal** devant les droits ordinaires (`chmod [u/g/o/a][+/-][s/t]`).

| Droit | Octal | Notation symbolique | Effet sur un Fichier | Effet sur un Répertoire |
| :--- | :--- | :--- | :--- | :--- |
| **SetUID** | `4000` | Colonne *user* : `s` (avec `x`) / `S` (sans `x`) | Exécution du fichier avec les droits de son **propriétaire** *(ex. `/usr/bin/passwd`)* | Non utilisé |
| **SetGID** | `2000` | Colonne *group* : `s` (avec `x`) / `S` (sans `x`) | Exécution du fichier avec les droits du **groupe** *(ex. `/usr/bin/crontab`)* | Tout fichier créé hérite du **groupe du dossier parent** ; les sous-dossiers héritent aussi du `SetGID` *(travail collaboratif)* |
| **Sticky bit** | `1000` | Colonne *others* : `t` (avec `x`) / `T` (sans `x`) | Mise en zone de swap pour un lancement plus rapide | Un fichier ne peut être **supprimé que par son propriétaire ou `root`** *(ex. `/tmp`)* |

---

## 5. Exemple : Gestion des Permissions 

```bash
# Création de l'arborescence des dossiers partagés
mkdir -p /srv/data/{public,depot,admin,documentation}
ls -l /srv/data

# Dossier admin : écriture pour le groupe admin
chown :admin /srv/data/admin
chmod g+w /srv/data/admin/

# Dossier documentation : collaboratif avec héritage du groupe (SetGID)
chown :documentation /srv/data/documentation
chmod g+ws /srv/data/documentation

# Dossier depot : boîte de dépôt protégée contre la suppression par autrui (Sticky bit)
chmod o+wt /srv/data/depot

# Dossier public : accessible en écriture à tous
chmod o+w /srv/data/public/
```