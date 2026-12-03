---
share: true
---
## 1. Principes et Types d'Utilisateurs

Sous Linux, chaque utilisateur est identifié par un **UID** (*User ID*) et un **GID** (*Group ID*, groupe principal attribué à la connexion). Un utilisateur peut également appartenir à plusieurs **groupes secondaires**.

| Catégorie | Plage UID / GID | Rôle et bonnes pratiques |
| :--- | :--- | :--- |
| **`root`** | `UID = 0`, `GID = 0` | Administrateur système avec tous les droits. Ne pas se connecter directement en `root` ; passer par `su -`. |
| **Utilisateurs applicatifs (`daemon`)** | `1` à `999` | Comptes dédiés aux services système (`99 %` des services tournent sous leur propre identité par sécurité). |
| **Utilisateurs humains** | `> 1000` | Comptes des utilisateurs standards créés sur la machine. |

---

## 2. Gestion des Groupes

### Fichiers de référence
* **`/etc/group` :** stocke les informations publiques des groupes.
  * *Syntaxe :* `nom_du_groupe:mot_de_passe_chiffré:GID:membre1,membre2`
  * Un `x` dans le 2e champ indique que le mot de passe est stocké dans `/etc/gshadow`.
  * Le dernier champ liste uniquement les utilisateurs ayant ce groupe comme **groupe secondaire**.
* **`/etc/gshadow` :** stocke les mots de passe chiffrés et informations cachées des groupes (`*` ou `!` indique l'absence de mot de passe de groupe).

### Commandes de gestion des groupes

| Commande | Options principales | Rôle |
| :--- | :--- | :--- |
| `groupadd [groupe]` | `-g [GID]` (forcer un GID unique) | Créer un nouveau groupe |
| `groupmod [groupe]` | `-g [GID]` *(attention aux fichiers orphelins)*, `-n [nouveau_nom]` | Modifier le GID ou le nom d'un groupe |
| `groupdel [groupe]` | — | Supprimer un groupe *(doit être vide de membres)* |
| `gpasswd [groupe]` | `-a [utilisateur]` (ajouter), `-d [utilisateur]` (retirer) | Administrer les membres d'un groupe *(éviter `-g`)* |

---

## 3. Gestion des Utilisateurs

### Fichiers de référence
* **`/etc/passwd` :** contient les paramètres des comptes utilisateurs.
  * *Syntaxe :* `nom:mot_de_passe:UID:GID:infos_complètes:/repertoire/personnel:/shell`
  * `x` renvoie le mot de passe vers `/etc/shadow`.
  * `GID` correspond au **groupe principal**.
  * *Infos complètes (GECOS) :* modifiables avec `chfn`.
  * *Shell :* chemin du binaire (ex. `/bin/bash`, `/usr/sbin/nologin`), modifiable avec `chsh`.
* **`/etc/shadow` :** contient les mots de passe hachés et les règles de validité (9 champs séparés par `:`).
  * *Syntaxe :* `user:hash:dernier_changement:age_min:age_max:avertissement:inactivité:expiration:réservé`
  * **Structure du hash (`$algo$sel$empreinte`) :**
    * Algorithmes : `$1$` (MD5), `$2$` / `$2a$` (Blowfish), `$5$` (SHA-256), `$6$` (SHA-512).
    * **Sel (*salt*) :** chaîne aléatoire ajoutée au mot de passe avant hachage pour garantir que deux mots de passe identiques produisent des empreintes différentes.
  * **Gestion du vieillissement (en jours depuis le 1er janvier 1970) :**
    * *Dernier changement :* `0` force le changement à la prochaine connexion.
    * *Âge minimum / maximum :* durée minimale avant modification / durée maximale avant renouvellement obligatoire.
    * *Avertissement :* jours d'alerte avant expiration.
    * *Inactivité :* délai de grâce après expiration avant blocage définitif.
    * *Date de fin de validité :* expiration absolue du compte (ne jamais mettre `0`, utiliser `1` pour un compte expiré).

### Commandes de gestion des utilisateurs

| Commande | Options principales | Rôle |
| :--- | :--- | :--- |
| `useradd [user]` | `-m` (créer le dossier personnel depuis `/etc/skel`), `-M` (ne pas créer), `-d [chemin]`, `-u [UID]`, `-g [GID_principal]`, `-G [grp1,grp2]`, `-s [shell]`, `-r` (compte système) | Créer un compte utilisateur *(valeurs par défaut dans `/etc/default/useradd`)* |
| `usermod [user]` | `-aG [grp1,grp2]` (ajouter aux groupes secondaires sans écraser les existants), `-d [chemin] -m` (déplacer le home), `-g [GID]`, `-s [shell]`, `-e [AAAA-MM-JJ]`, `-f [jours]`, `-L` (verrouiller), `-U` (déverrouiller) | Modifier un compte existant |
| `userdel [user]` | `-r` (supprimer également le répertoire personnel) | Supprimer un compte utilisateur |
| `passwd [user]` | `-e` (expirer immédiatement le mot de passe), `-l` (verrouiller en ajoutant `!` dans `/etc/shadow`), `-u` (déverrouiller) | Définir ou gérer le mot de passe *(voir aussi `chage` pour `/etc/shadow`)* |

### Commandes essentielles à retenir
```bash
groupadd <groupe>
useradd -m -g <groupe_principal> -G <groupe_secondaire> <utilisateur>
passwd <utilisateur>
passwd -e <utilisateur>                    # Forcer le changement de mot de passe
passwd -l <utilisateur> && usermod -e 1 <utilisateur>  # Verrouiller complètement un compte
```[cite: 19, 20, 21, 22, 23, 24, 25, 26, 27]