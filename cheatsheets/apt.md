# 📦 APT Cheatsheet

> *Gérer les paquets de Debian 13 « trixie » avec APT 3.0 : installation, dépôts, épinglage, dpkg et dépannage*

---

## 📋 Table des Matières

- [📦 Commandes de Base](#-commandes-de-base)
- [🔍 Recherche et Informations](#-recherche-et-informations)
- [🔄 Mises à Jour](#-mises-à-jour)
- [📌 Versions, Blocage et Épinglage](#-versions-blocage-et-épinglage)
- [🌐 Dépôts](#-dépôts)
- [🧩 Motifs APT](#-motifs-apt)
- [🔧 dpkg](#-dpkg)
- [🧹 Nettoyage](#-nettoyage)
- [🚨 Dépannage](#-dépannage)
- [🤖 Scripts et Automatisation](#-scripts-et-automatisation)
- [📁 Fichiers Importants](#-fichiers-importants)
- [💡 Astuces](#-astuces)
- [📚 Ressources Utiles](#-ressources-utiles)
- [🎯 Commandes les Plus Utilisées](#-commandes-les-plus-utilisées)

---

## 📦 Commandes de Base

Modifier le système demande `sudo`. La lecture et la simulation s'en passent.

### 📥 Installer

| Commande                                            | Description                                                                    |
| --------------------------------------------------- | ------------------------------------------------------------------------------ |
| `sudo apt update`                                   | Actualise la liste des paquets disponibles, sans rien installer                |
| `sudo apt install <paquet>`                         | Installe un paquet et ses dépendances, ou le met à jour                        |
| `sudo apt install <paquet>=<version>`               | Installe une version précise                                                   |
| `sudo apt install <paquet>/<suite>`                 | Prend le paquet dans une suite précise (ex. `trixie-backports`)                |
| `sudo apt install -t <suite> <paquet>`              | Préfère cette suite pour le paquet et pour ses dépendances                     |
| `sudo apt install ./<fichier>.deb`                  | Installe un fichier local et ses dépendances (chemin obligatoire)              |
| `sudo apt install --no-install-recommends <paquet>` | Ignore les paquets recommandés                                                 |
| `sudo apt install <paquet1> <paquet2>-`             | Installe le premier et supprime le second en une seule opération               |
| `sudo apt reinstall <paquet>`                       | Réinstalle un paquet, ou le met à jour s'il en existe une version plus récente |
| `sudo apt build-dep <paquet>`                       | Installe de quoi compiler un paquet (demande `deb-src` dans les dépôts)        |
| `apt download <paquet>`                             | Télécharge le `.deb` dans le dossier courant                                   |

Options utiles : `-s` simule sans rien modifier, `-y` répond oui aux questions, `-d` télécharge sans installer, `-V` détaille les versions, `-U` lance `update` juste avant.

### 📤 Supprimer

| Commande                                | Description                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| `sudo apt remove <paquet>`              | Supprime un paquet et garde sa configuration                                         |
| `sudo apt purge <paquet>`               | Supprime aussi sa configuration, parfois ses données, jamais les dossiers personnels |
| `sudo apt autoremove`                   | Supprime les dépendances devenues inutiles                                           |
| `sudo apt autopurge`                    | Fait de même et efface leur configuration                                            |
| `sudo apt purge --auto-remove <paquet>` | Purge un paquet, puis toutes les dépendances devenues inutiles                       |

> ⚠️ **Attention** : relire la liste d'`autoremove` avant de valider. Un programme utile, arrivé comme dépendance, peut y figurer : `apt-mark manual` le conserve.

---

## 🔍 Recherche et Informations

| Commande                            | Description                                                                        |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| `apt search <texte>`                | Cherche dans les noms et les descriptions                                          |
| `apt search -n '^nginx'`            | Cherche dans les noms seulement, ici ceux qui commencent par `nginx`               |
| `apt show <paquet>`                 | Affiche la version, les dépendances, la taille et la description                   |
| `apt list --installed`              | Liste les paquets installés                                                        |
| `apt list --upgradable`             | Liste les mises à jour disponibles                                                 |
| `apt list --manual-installed`       | Liste les paquets installés volontairement, hors dépendances                       |
| `apt list -a <paquet>`              | Liste toutes les versions disponibles                                              |
| `apt policy <paquet>`               | Affiche les versions installée et candidate, avec dépôts et priorités              |
| `apt depends <paquet>`              | Liste les dépendances d'un paquet                                                  |
| `apt rdepends --installed <paquet>` | Liste les paquets installés qui le mentionnent dans leurs dépendances              |
| `apt changelog <paquet>`            | Télécharge et affiche le journal des modifications                                 |
| `dpkg -L <paquet>`                  | Liste les fichiers d'un paquet installé                                            |
| `dpkg -S /usr/bin/ssh`              | Trouve le paquet installé qui fournit ce fichier                                   |
| `apt-file search bin/htop`          | Trouve le paquet, même non installé (installer `apt-file`, puis `sudo apt update`) |

---

## 🔄 Mises à Jour

| Commande                    | Installe de nouveaux paquets   | Supprime des paquets                           |
| --------------------------- | ------------------------------ | ---------------------------------------------- |
| `sudo apt upgrade`          | Oui, si une dépendance l'exige | Jamais                                         |
| `sudo apt full-upgrade`     | Oui, si une dépendance l'exige | Oui, si nécessaire, y compris d'anciens noyaux |
| `sudo apt-get upgrade`      | Jamais                         | Jamais                                         |
| `sudo apt-get dist-upgrade` | Oui, si une dépendance l'exige | Oui, si nécessaire                             |

```bash
sudo apt install --only-upgrade nginx   # met à jour nginx et ce qu'il exige, seulement s'il est installé
sudo needrestart -r l                   # liste les services à redémarrer (paquet needrestart)
ls /var/run/reboot-required             # existe si un redémarrage est attendu (créé par unattended-upgrades)
```

> ⚠️ **Attention** : `sudo apt upgrade <paquet>` traite ce paquet, puis met à jour **tous** les autres.

### 🤖 Mises à Jour Automatiques

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades   # active ou désactive le service
sudo unattended-upgrade --dry-run --debug   # vérifie la configuration sans rien installer
systemctl list-timers 'apt-daily*'          # affiche les prochaines exécutions
```

Par défaut, seuls les dépôts `trixie` et `trixie-security` sont suivis, pas `trixie-updates`, les backports ni les dépôts tiers. Journaux : `/var/log/unattended-upgrades/`.

```text
// /etc/apt/apt.conf.d/20auto-upgrades : fréquence en jours, "0" désactive
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
// /etc/apt/apt.conf.d/52unattended-upgrades-local : redémarre si nécessaire, sans confirmation
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

---

## 📌 Versions, Blocage et Épinglage

### 🔒 Blocage et Marquage

| Commande                                   | Description                                                        |
| ------------------------------------------ | ------------------------------------------------------------------ |
| `sudo apt-mark hold <paquet>`              | Bloque un paquet : ni mise à jour, ni suppression automatique      |
| `sudo apt-mark unhold <paquet>`            | Lève le blocage                                                    |
| `apt-mark showhold`                        | Liste les paquets bloqués                                          |
| `sudo apt-mark manual <paquet>`            | Marque un paquet comme voulu : `autoremove` le garde               |
| `sudo apt-mark auto <paquet>`              | Marque un paquet comme dépendance : `autoremove` peut le supprimer |
| `apt-mark showmanual`, `apt-mark showauto` | Liste les paquets voulus, ou ceux marqués comme dépendances        |

### 📊 Priorités

APT choisit la version de plus haute priorité, puis la plus récente. Les règles vont dans `/etc/apt/preferences.d/`, dans un fichier sans extension ou en `.pref`.

| Priorité          | Effet sur la version concernée                                                        | Valeur par défaut                                  |
| ----------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `P >= 1000`       | Installée même s'il faut revenir à une version antérieure                             | —                                                  |
| `990 <= P < 1000` | Installée même hors de la suite cible, sauf si l'installée est plus récente           | `990` : suite cible (`-t`, `APT::Default-Release`) |
| `500 <= P < 990`  | Installée, sauf si la suite cible en a une ou si l'installée est plus récente         | `500` : autres dépôts                              |
| `100 <= P < 500`  | Installée, sauf si une autre distribution en a une ou si l'installée est plus récente | `100` : version installée, backports               |
| `0 < P < 100`     | Installée seulement si le paquet est absent du système                                | `1` : dépôts `NotAutomatic` (experimental)         |
| `P < 0`           | Jamais installée                                                                      | —                                                  |
| `P = 0`           | Comportement indéfini, à éviter                                                       | —                                                  |

```text
Explanation: reste en version 20, quitte à revenir en arrière
Package: nodejs
Pin: version 20.*
Pin-Priority: 1001

Explanation: ne prend dans ce dépôt que ce qui manque ailleurs
Package: *
Pin: origin "depot.example.com"
Pin-Priority: 100
```

### ⏪ Backports

Le dépôt s'active d'abord, comme indiqué dans [Dépôts](#-dépôts). Un paquet venu des backports y prend ensuite ses mises à jour, les autres restent en stable.

```bash
sudo apt install linux-image-amd64/trixie-backports           # dépendances en stable si possible
sudo apt install -t trixie-backports linux-image-amd64        # dépendances aussi dans les backports
apt list '?narrow(?installed, ?codename(trixie-backports))'   # paquets venus des backports
```

> ⚠️ **Attention** : l'équipe de sécurité de Debian ne suit pas les paquets des backports.

---

## 🌐 Dépôts

### 📄 Format deb822

```text
# /etc/apt/sources.list.d/debian.sources
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp

# Correctifs de sécurité
Types: deb
URIs: http://deb.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp

# Backports : passer Enabled à « yes » pour les activer
Enabled: no
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp
```

> ⚠️ **Attention** : une ligne vide sépare les blocs. Si elle manque, le second écrase le premier sans message d'erreur.

| Champ           | Rôle                                                                                      |
| --------------- | ----------------------------------------------------------------------------------------- |
| `Types`         | `deb` pour les binaires, `deb-src` pour les sources, ou les deux                          |
| `URIs`          | Adresse du dépôt                                                                          |
| `Suites`        | Suites à suivre, ou chemin finissant par `/` pour un dépôt plat (alors sans `Components`) |
| `Components`    | `main`, `contrib` (libre, mais dépend de non libre), `non-free`, `non-free-firmware`      |
| `Signed-By`     | Clé qui signe le dépôt : chemin absolu, ou clé insérée dans le fichier                    |
| `Enabled`       | `no` désactive le bloc sans l'effacer                                                     |
| `Architectures` | Limite le dépôt à certaines architectures (ex. `amd64`)                                   |

### 🔑 Ajouter un Dépôt Tiers

```bash
# 1. Télécharger la clé, puis comparer son empreinte à celle de l'éditeur (paquets curl et gpg)
sudo curl -fsSL -o /etc/apt/keyrings/exemple.asc https://depot.example.com/cle.asc
sudo chmod a+r /etc/apt/keyrings/exemple.asc
gpg --show-keys /etc/apt/keyrings/exemple.asc
# 2. Déclarer le dépôt, puis actualiser les listes
sudo tee /etc/apt/sources.list.d/exemple.sources > /dev/null <<'EOF'
Types: deb
URIs: https://depot.example.com/debian
Suites: trixie
Components: main
Signed-By: /etc/apt/keyrings/exemple.asc
EOF
sudo apt update
```

La clé doit être lisible par l'utilisateur `_apt`. Son extension compte : `.asc` pour une clé en texte (`BEGIN PGP PUBLIC KEY BLOCK`), `.gpg` ou `.pgp` pour une clé binaire.

> ⚠️ **Attention** : Debian 13 ne fournit plus `apt-key` ni `add-apt-repository` (`software-properties-common`), et APT ignore `/etc/apt/trusted.gpg`. Chaque dépôt déclare sa clé avec `Signed-By`.

### 🔁 Convertir et Entretenir

| Commande                                            | Description                                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `sudo apt modernize-sources`                        | Convertit les `.list` en `.sources`, originaux en `.bak` ; options `[arch=…]` à reporter                          |
| `sudo apt edit-sources debian.sources`              | Ouvre le fichier dans l'éditeur et vérifie sa syntaxe                                                             |
| `apt policy`                                        | Liste les dépôts actifs avec leur priorité                                                                        |
| `extrepo search <mot>`, `sudo extrepo enable <nom>` | Cherche puis active un dépôt tiers connu, avec sa clé (paquet `extrepo` ; par défaut, logiciels libres seulement) |

L'ancien format sur une ligne (`deb http://… trixie main` dans un `.list`) est déprécié. Il fonctionne encore et ne sera pas supprimé avant 2029.

---

## 🧩 Motifs APT

Un motif sélectionne des paquets selon leur état. Il s'écrit entre apostrophes, avec `list`, `install`, `remove` ou `purge`.

| Motif                 | Forme longue                         | Sélectionne les paquets                          |
| --------------------- | ------------------------------------ | ------------------------------------------------ |
| `~i`                  | `?installed`                         | Installés                                        |
| `~U`                  | `?upgradable`                        | Pouvant être mis à jour                          |
| `~M`                  | `?automatic`                         | Installés comme dépendances                      |
| `~g`                  | `?garbage`                           | Que supprimerait `autoremove`                    |
| `~c`                  | `?config-files`                      | Supprimés, mais dont la configuration reste      |
| `~o`                  | `?obsolete`                          | Installés, mais absents de tous les dépôts       |
| `~nREGEX`             | `?name(REGEX)`                       | Dont le nom correspond à l'expression régulière  |
| `~DMOTIF`             | `?depends(MOTIF)`                    | Qui dépendent d'un paquet correspondant au motif |
| `!A`, `A B`, `A \| B` | `?not(A)`, `?and(A, B)`, `?or(A, B)` | Négation, ET, OU                                 |

```bash
apt list '~U ?security'         # mises à jour de sécurité en attente
apt list '~i ~D~n^libssl3'      # installés et dépendant d'un paquet dont le nom commence par libssl3
apt list '?narrow(?installed, ?not(?origin(Debian)))'   # version installée absente des dépôts Debian
```

---

## 🔧 dpkg

| Commande                                         | Description                                                                 |
| ------------------------------------------------ | --------------------------------------------------------------------------- |
| `sudo dpkg -i <fichier>.deb`                     | Installe un fichier sans chercher ses dépendances (préférer `apt install`)  |
| `dpkg -I <fichier>.deb`, `dpkg -c <fichier>.deb` | Affiche les informations, ou le contenu, d'un fichier `.deb`                |
| `dpkg -s <paquet>`                               | Affiche l'état et la description d'un paquet installé                       |
| `dpkg -l 'linux-image*'`                         | Affiche l'état des paquets dont le nom correspond                           |
| `dpkg -V <paquet>`                               | Compare les fichiers installés à leur empreinte ; muet si tout est conforme |
| `sudo dpkg-reconfigure <paquet>`                 | Repose les questions de configuration d'un paquet                           |
| `sudo dpkg --add-architecture i386`              | Autorise `sudo apt install <paquet>:i386`, après `sudo apt update`          |
| `sudo dpkg --remove-architecture i386`           | Retire l'architecture, si aucun de ses paquets ne reste installé            |

### 📊 États Affichés par `dpkg -l`

| Voulu, réel, erreur | Signification                                       |
| ------------------- | --------------------------------------------------- |
| `ii`                | Installé normalement                                |
| `hi`                | Installé et bloqué par `apt-mark hold`              |
| `rc`                | Supprimé, configuration encore présente             |
| `iU`                | Fichiers en place, configuration pas encore faite   |
| `iF`                | Configuration commencée, mais pas terminée          |
| `iHR`               | Installation interrompue, réinstallation nécessaire |

---

## 🧹 Nettoyage

| Commande                          | Description                                                               |
| --------------------------------- | ------------------------------------------------------------------------- |
| `sudo apt clean`                  | Vide le cache des paquets téléchargés                                     |
| `sudo apt autoclean`              | Ne retire du cache que les paquets qui ne sont plus téléchargeables       |
| `sudo apt distclean`              | Efface aussi les listes de paquets : `sudo apt update` devient nécessaire |
| `sudo apt purge '~c'`             | Efface les configurations laissées par les paquets supprimés              |
| `apt list '~o'`                   | Liste les paquets installés qu'aucun dépôt ne propose                     |
| `sudo find /etc -name '*.dpkg-*'` | Trouve les fichiers de configuration mis de côté par dpkg                 |

> ⚠️ **Attention** : `purge` efface en général aussi les journaux du paquet, et parfois ses données. PostgreSQL propose ainsi de supprimer ses bases (« oui » par défaut, sans question en mode `noninteractive`). Relire la liste avant de purger `~c` ou `~o`, qui contient aussi les `.deb` installés à la main.

---

## 🚨 Dépannage

`LC_ALL=C` devant une commande affiche les messages en anglais, plus faciles à rechercher. `dpkg --audit` et `sudo apt-get check` contrôlent l'état du système, avant comme après réparation.

| Message                                 | Solution                                                                                                  |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Unable to locate package`              | Nom inexact (`apt search`), liste périmée (`sudo apt update`) ou composant absent (`contrib`, `non-free`) |
| `Could not get lock… held by process N` | Attendre la fin du processus (`ps -fp N`), ne pas supprimer le verrou                                     |
| `dpkg was interrupted`                  | `sudo dpkg --configure -a`                                                                                |
| `dpkg returned an error code (1)`       | Corriger l'erreur affichée plus haut, puis `sudo dpkg --configure -a`                                     |
| `Unmet dependencies`                    | `sudo apt --fix-broken install`                                                                           |
| `you have held broken packages`         | Dépendance absente, trop ancienne ou bloquée : `apt policy` sur le nom qui suit `Depends:`                |
| `very bad inconsistent state`           | `sudo apt reinstall <paquet>`, sinon `sudo dpkg --remove --force-remove-reinstreq <paquet>`               |
| `Not upgrading` (paquets retenus)       | `apt-mark showhold`, puis `apt install -s <paquet>` pour voir la cause                                    |
| `Missing key…` ou `NO_PUBKEY…`          | Clé absente, remplacée ou mal nommée : la reprendre chez l'éditeur                                        |
| `SHA1 is not considered secure`         | Clé refusée depuis le 1er février 2026 : l'éditeur doit la renouveler                                     |
| `Missing Signed-By…`                    | Simple avis : ajouter le champ `Signed-By` au bloc cité                                                   |
| `Conflicting values… Signed-By`         | Dépôt déclaré deux fois avec deux clés : supprimer l'entrée en trop (souvent un `.list`)                  |
| `404` pendant l'installation            | Liste périmée : `sudo apt update`, puis recommencer                                                       |
| `Hash Sum mismatch`, `unexpected size`  | Miroir en cours de synchronisation : réessayer, sinon `sudo apt distclean` puis `update`                  |
| `does not have a Release file`          | Suite absente de ce dépôt : corriger `Suites` ou `URIs`                                                   |
| `Release file… is not valid yet`        | Horloge en retard : vérifier avec `timedatectl`                                                           |
| `changed its 'Label' value`             | Après vérification : `sudo apt-get update --allow-releaseinfo-change`                                     |

---

## 🤖 Scripts et Automatisation

### 🔀 apt ou apt-get

| Critère             | `apt`                                         | `apt-get`, `apt-cache`    |
| ------------------- | --------------------------------------------- | ------------------------- |
| Usage prévu         | Terminal, comportement susceptible de changer | Scripts, interface stable |
| `upgrade`           | Ajoute des paquets si nécessaire              | N'en ajoute jamais        |
| Verrou de dpkg pris | Attend                                        | Échoue aussitôt           |
| Paquets téléchargés | Effacés après l'installation                  | Gardés dans le cache      |

### 📜 Installation sans Question

```bash
#!/bin/bash
set -euo pipefail
export DEBIAN_FRONTEND=noninteractive   # aucune question de debconf
apt-get update --error-on=any           # sans cette option, réussit même si un dépôt est injoignable
# Attend le verrou de dpkg (pas celui d'update) 120 s au plus et garde les configurations locales
apt-get install -y --no-install-recommends \
    -o DPkg::Lock::Timeout=120 \
    -o Dpkg::Options::=--force-confdef \
    -o Dpkg::Options::=--force-confold \
    ca-certificates curl
```

Avec `sudo`, la variable se place juste après : `sudo DEBIAN_FRONTEND=noninteractive apt-get install -y <paquet>`. Les fichiers de configuration modifiés localement relèvent de dpkg, qui a ses propres options :

| Option de dpkg     | Effet                                                                               |
| ------------------ | ----------------------------------------------------------------------------------- |
| `--force-confold`  | Garde la version locale, la nouvelle arrive en `.dpkg-dist`                         |
| `--force-confnew`  | Installe la nouvelle version, l'ancienne devient `.dpkg-old`                        |
| `--force-confdef`  | Applique le choix par défaut, ou l'une des deux options ci-dessus s'il n'y en a pas |
| `--force-confmiss` | Recrée un fichier de configuration supprimé                                         |

### 🐳 Image Docker

```dockerfile
FROM debian:trixie-slim
# update et install dans le même RUN, sinon une liste périmée reste en cache
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
```

`apt-get clean` est inutile ici : les images officielles vident déjà le cache. Voir la fiche [Docker](./docker.md).

---

## 📁 Fichiers Importants

| Chemin                              | Contenu                                                                                 |
| ----------------------------------- | --------------------------------------------------------------------------------------- |
| `/etc/apt/sources.list.d/*.sources` | Dépôts au format deb822                                                                 |
| `/etc/apt/sources.list`             | Ancien format sur une ligne, toujours lu : à vider s'il fait doublon avec un `.sources` |
| `/etc/apt/keyrings/`                | Clés ajoutées par l'administrateur (celles des paquets : `/usr/share/keyrings/`)        |
| `/etc/apt/preferences.d/`           | Épinglage                                                                               |
| `/etc/apt/apt.conf.d/`              | Configuration (ex. `APT::Install-Recommends "false";`, `Acquire::Retries "5";`)         |
| `/etc/apt/auth.conf.d/*.conf`       | Accès aux dépôts privés, en mode 600 : `machine <hôte> login <nom> password <secret>`   |
| `/var/lib/apt/lists/`               | Listes téléchargées par `apt update` (cache des paquets : `/var/cache/apt/archives/`)   |
| `/var/lib/apt/extended_states`      | Marques « installé comme dépendance »                                                   |
| `/var/lib/dpkg/status`              | État de tous les paquets, copié chaque jour dans `/var/backups/`                        |
| `/var/log/apt/history.log`          | Opérations d'APT : date, commande, paquets (`term.log` : affichage complet)             |
| `/var/log/dpkg.log`                 | Actions de dpkg, une par ligne                                                          |

---

## 💡 Astuces

```bash
# Relire l'historique, puis les commandes des mois précédents (fichiers compressés)
grep -E '^(Start-Date|Commandline|Install|Upgrade|Remove|Purge)' /var/log/apt/history.log
zgrep -h '^Commandline' /var/log/apt/history.log*
# Reproduire une sélection de paquets sur une autre machine
apt-mark showmanual > paquets.txt
xargs -a paquets.txt sudo apt-get install
# Afficher les paquets installés les plus volumineux, en Kio
dpkg-query -W -f='${db:Status-Abbrev}${Installed-Size}\t${Package}\n' | grep '^.i' | sort -k2 -rn | head
```

- **Configuration réelle** : `apt-config dump <clé>` affiche la valeur appliquée, par exemple pour `APT::Install-Recommends`.
- **Derrière un proxy** : `Acquire::http::Proxy "http://proxy.example.com:3128";` dans `/etc/apt/apt.conf.d/80proxy`, valable aussi pour les dépôts HTTPS.
- **Pagineur** : `show`, `list`, `search` et `policy` s'ouvrent dans un pagineur. `APT_PAGER=cat apt show <paquet>` s'en passe.
- **Absents d'APT 3.0** : `apt why` et `apt history-list`, ajoutés dans la série 3.1. `apt rdepends --installed` et `history.log` en tiennent lieu.

---

## 📚 Ressources Utiles

- [**apt(8)**](https://manpages.debian.org/trixie/apt/apt.8.en.html), [**apt-get(8)**](https://manpages.debian.org/trixie/apt/apt-get.8.en.html) - Commandes et options
- [**sources.list(5)**](https://manpages.debian.org/trixie/apt/sources.list.5.en.html), [**apt-secure(8)**](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) - Dépôts, clés et signatures
- [**apt_preferences(5)**](https://manpages.debian.org/trixie/apt/apt_preferences.5.en.html), [**apt-patterns(7)**](https://manpages.debian.org/trixie/apt/apt-patterns.7.en.html) - Épinglage et motifs
- [**Notes de publication de Debian 13**](https://www.debian.org/releases/trixie/release-notes/upgrading.fr.html) - Mise à niveau, voir aussi la fiche [Debian](./debian.md)
- [**Backports**](https://backports.debian.org/Instructions/), [**PeriodicUpdates**](https://wiki.debian.org/PeriodicUpdates) - Modes d'emploi des backports et des mises à jour automatiques
- [**Référence Debian**](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html) - Chapitre sur la gestion des paquets

---

## 🎯 Commandes les Plus Utilisées

```bash
sudo apt update && sudo apt upgrade   # met à jour le système
apt search -n nginx                   # cherche un paquet par son nom
apt show nginx                        # affiche sa fiche
apt policy nginx                      # affiche ses versions et leur dépôt
sudo apt install nginx                # installe
sudo apt remove nginx                 # supprime, garde la configuration
sudo apt purge nginx                  # supprime aussi la configuration
sudo apt autoremove                   # retire les dépendances inutiles
sudo apt-mark hold nginx              # bloque la version actuelle
dpkg -S /usr/bin/ssh                  # trouve le paquet qui fournit un fichier
```

---

> *Fiche établie pour Debian 13 « trixie » : APT 3.0.4 et dpkg 1.22.22*
