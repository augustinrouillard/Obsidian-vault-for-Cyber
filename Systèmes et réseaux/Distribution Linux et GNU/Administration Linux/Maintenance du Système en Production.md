---
share: true
---

## 1. Analyse du Système et Gestion des Journaux (Logs)

Pour superviser un système en production, on combine des outils **proactifs** et **réactifs**, l'analyse des journaux système (`logs`), l'automatisation des tâches et le suivi des ressources (RAM, CPU, processus).

Sous Debian 12, la journalisation repose sur deux mécanismes :

1. **`journald` (via `systemd`) :** centralise nativement les logs de tous les services dans une base de données binaire (`/var/log/journal`).
2. **`rsyslog` :** ancien système de journalisation en fichiers texte (`.log` dans `/var/log`). Non installé par défaut depuis Debian 12 (car `journald` conserve désormais les logs de manière persistante), mais indispensable à connaître sur les versions antérieures.

### `journald` et `journalctl`

* **Fichier de configuration :** `/etc/systemd/journald.conf`
* **Commandes courantes :**

  ```bash
  systemctl status sshd.service       # Affiche l'état du service et ses dernières lignes de log
  journalctl -u NetworkManager        # Affiche les logs complets d'une unité spécifique (-u)
  journalctl -p warning               # Filtre les messages selon le niveau de gravité (-p)
  ```

* *Note :* si `rsyslog` est installé en parallèle, on peut supprimer `/var/log/journal` (`rm -rf /var/log/journal`) pour éviter les doublons de stockage.

### `rsyslog` : Facilities et Niveaux de Priorité

`rsyslog` trie les événements selon leur origine (**facility**) et leur gravité (**priorité**) pour déclencher une action (écriture dans un fichier ou envoi vers un serveur distant) :

* **Facilities principales :** `auth` (authentification/SSH), `authpriv` (contrôle d'accès), `daemon` (services système), `kern` (noyau), `mail` (messagerie), `user` (par défaut), `local0` à `local7` (programmes personnalisés), `*` (toutes), `none` (aucune).
* **Niveaux de priorité (du plus grave au moins grave) :**
  1. `emerg` : urgence, système inutilisable
  2. `alert` : intervention immédiate nécessaire
  3. `crit` : erreur système critique
  4. `err` : erreur de fonctionnement
  5. `warning` : avertissement
  6. `notice` : événements normaux à signaler
  7. `info` : information
  8. `debug` : message de débogage

* **Exemple de configuration (`/etc/rsyslog.conf`) :**
  *(Le signe `-` devant un chemin indique une écriture asynchrone sur le disque).*

  ```text
  auth,authpriv.*                 /var/log/auth.log
  *.*;auth,authpriv.none          -/var/log/syslog
  cron.*                          /var/log/cron.log
  kern.*                          -/var/log/kern.log
  mail.*                          -/var/log/mail.log
  user.*                          -/var/log/user.log
  ```

### Générer un événement de test (`logger`)

La commande `logger` permet d'envoyer manuellement un message vers `journald` / `rsyslog` (utile dans les scripts) :

```bash
logger -p cron.info "message de test"
```

## 2. Archivage et Compression (`tar`)

> **Règle fondamentale :** Toujours se placer à la racine (`cd /`) et utiliser un **chemin relatif** (ne **jamais** mettre de `/` au début du chemin source) afin d'éviter d'écraser l'arborescence système lors de l'extraction.

L'archivage regroupe plusieurs fichiers dans un seul conteneur (`.tar`), qui peut ensuite être compressé avec **gzip** (`.tar.gz`) ou **bzip2** (`.tar.bz2`).

| Opération | Commande (exemple avec `/srv`) | Options clés |
| :--- | :--- | :--- |
| **Créer une archive non compressée** | `cd / && tar cf srv.tar srv` | `c` (*create*), `f` (*file*) |
| **Extraire une archive** | `cd /tmp && tar xf /srv.tar` | `x` (*extract*), `f` (*file*) |
| **Mettre à jour une archive existante** | `cd / && tar uf srv.tar srv` | `u` (*update*), `f` (*file*) |
| **Archiver et compresser en `gzip`** | `cd / && tar czf srv.tar.gz srv` | `z` (*gzip*) |
| **Extraire une archive `gzip`** | `tar xzf srv.tar.gz` | `x` + `z` + `f` |
| **Archiver et compresser en `bzip2`** | `cd / && tar cjf srv.tar.bz2 srv` | `j` (*bzip2*) |
| **Extraire une archive `bzip2`** | `tar xjf srv.tar.bz2` | `x` + `j` + `f` |

## 3. Planification des Tâches (`cron` et `anacron`)

### Planification utilisateur (`crontab -e`)

Chaque utilisateur peut éditer sa table de planification avec `crontab -e`. Chaque ligne comporte **6 colonnes** :

```text
*     *     *     *     *     commande_a_executer
│     │     │     │     │
│     │     │     │     └─── Jour de la semaine (0 à 7 ; 0 et 7 = dimanche)
│     │     │     └───────── Mois (1 à 12)
│     │     └─────────────── Jour du mois (1 à 31)
│     └───────────────────── Heure (0 à 23)
└─────────────────────────── Minute (0 à 59)
```

* **Opérateurs disponibles :**
  * `,` (liste) : `1,3,5` dans les jours de la semaine = lundi, mercredi, vendredi.
  * `-` (intervalle) : `10-20` dans les jours du mois = du 10 au 20.
  * `*` (joker) : toutes les valeurs possibles.
  * `/` (répétiteur / pas) : `*/2` dans les mois = tous les 2 mois (janvier, mars, mai, juillet, septembre, novembre).
* *Exemple :* `0 5 * * 1 /opt/bin/backup.sh` (tous les lundis à 5h00 du matin).

### Planification système (`/etc/crontab`)

Le fichier `/etc/crontab` ajoute une colonne **`user`** avant la commande pour préciser sous quelle identité exécuter la tâche :

```text
# m  h  dom mon dow user  command
17   *  *   *   *   root  cd / && run-parts --report /etc/cron.hourly
25   6  *   *   *   root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47   6  *   *   7   root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52   6  1   *   *   root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
```

### Rattrapage des tâches manquées (`anacron`)

Contrairement à un serveur allumé 24h/24, un poste client peut être éteint à l'heure prévue par `cron` (ex. 6h25). `anacron` (à installer séparément sur une Debian sans interface graphique) exécute les tâches périodiques manquées dès le redémarrage de la machine.

* **Fichier de configuration (`/etc/anacrontab`) :**

  ```text
  # période (jours)   délai (minutes)   identifiant     commande
  1                   5                 cron.daily      run-parts --report /etc/cron.daily
  7                   10                cron.weekly     run-parts --report /etc/cron.weekly
  @monthly            15                cron.monthly    run-parts --report /etc/cron.monthly
  ```

* **Fonctionnement :** à chaque exécution réussie (via `anacron -u cron.daily`), `anacron` inscrit la date du jour dans `/var/spool/anacron/cron.daily`. Au démarrage du système, il compare cette date avec la date actuelle : si le délai configuré (ex. `1` jour) est dépassé, il lance la tâche après le temps de décalage prévu (ex. `5` minutes).