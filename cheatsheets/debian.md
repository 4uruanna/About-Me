# 🌀 Debian 13 Cheatsheet

> *Administrer Debian 13 « trixie » au quotidien : mise à niveau, services, réseau, disques et dépannage*

---

## 📋 Table des Matières

- [🆕 Debian 13 en Bref](#-debian-13-en-bref)
- [🔍 Informations Système](#-informations-système)
- [🚀 Mise à Niveau 12 vers 13](#-mise-à-niveau-12-vers-13)
- [📦 Paquets](#-paquets)
- [👥 Utilisateurs et Sudo](#-utilisateurs-et-sudo)
- [🔄 Services systemd](#-services-systemd)
- [📜 Journaux](#-journaux)
- [🌐 Réseau](#-réseau)
- [🔒 Sécurité](#-sécurité)
- [💾 Disques et Fichiers](#-disques-et-fichiers)
- [📊 Processus et Ressources](#-processus-et-ressources)
- [🌍 Langue, Clavier et Heure](#-langue-clavier-et-heure)
- [🔌 Matériel et Pilotes](#-matériel-et-pilotes)
- [🚨 Démarrage et Dépannage](#-démarrage-et-dépannage)
- [📁 Arborescence et Fichiers Importants](#-arborescence-et-fichiers-importants)
- [💡 Astuces](#-astuces)
- [📚 Ressources Utiles](#-ressources-utiles)
- [🎯 Commandes les Plus Utilisées](#-commandes-les-plus-utilisées)

> 💡 Les commandes qui modifient le système s'exécutent en root : ajouter `sudo` devant, ou ouvrir un shell root (`sudo -i` ou `su -`). Sans root, `lsof` et `fuser` ignorent les processus des autres comptes : un port occupé peut sembler libre. `ss -tulpn` montre le port, sans le nom du processus.

---

## 🆕 Debian 13 en Bref

| Élément       | Valeur                                                                                   |
| ------------- | ---------------------------------------------------------------------------------------- |
| Version       | « trixie », sortie le 9 août 2025 ; version ponctuelle 13.8 du 21 novembre 2026          |
| Support       | Complet jusqu'au 9 août 2028, LTS jusqu'au 30 juin 2030                                  |
| Architectures | amd64, arm64, armhf, ppc64el, riscv64 (nouvelle), s390x ; i386 et armel : support réduit |
| Système       | Linux 6.12 LTS, systemd 257, glibc 2.41, APT 3.0, OpenSSL 3.5, OpenSSH 10.0              |
| Développement | GCC 14.2, Python 3.13, PHP 8.4, Perl 5.40, OpenJDK 21, Rust 1.85                         |
| Serveurs      | PostgreSQL 17, MariaDB 11.8, nginx 1.26, Apache 2.4                                      |
| Bureaux       | GNOME 48, KDE Plasma 6.3, Xfce 4.20, LXQt 2.1                                            |

### Ce qui Change depuis Debian 12

| Changement                                                                 | En pratique                                                                                    |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `/tmp` est en mémoire (tmpfs), 50 % de la RAM au plus                      | Écrire les gros fichiers temporaires dans `/var/tmp`                                           |
| Fichiers inutilisés effacés après 10 jours dans `/tmp`, 30 dans `/var/tmp` | Installations neuves seulement ; à épargner : `x /tmp/garde` dans `/etc/tmpfiles.d/garde.conf` |
| `/etc/sysctl.conf` est ignoré au démarrage                                 | Écrire dans `/etc/sysctl.d/local.conf`, puis `sysctl --system`                                 |
| `last`, `lastlog` et `lastb` sont retirés                                  | Paquets `wtmpdb` et `lastlog2` ; connexions SSH refusées : `journalctl -u ssh`                 |
| Langue dans `/etc/locale.conf`, fuseau dans `/etc/localtime`               | `/etc/default/locale` n'est plus qu'un lien, `/etc/timezone` n'est plus créé                   |
| `apt-key` a disparu, les clés SSH DSA sont refusées                        | Voir [APT](./apt.md) et [SSH](./ssh.md)                                                        |
| Message `System is tainted: unmerged-bin`                                  | Sans gravité, ne rien fusionner à la main                                                      |

Pour limiter `/tmp` à 2 Go, lancer `systemctl edit tmp.mount` et ajouter sous `[Mount]` la ligne `Options=mode=1777,nosuid,nodev,size=2G`. Pour le remettre sur disque : `systemctl mask tmp.mount`. Redémarrer dans les deux cas.

---

## 🔍 Informations Système

| Commande                    | Description                                                                    |
| --------------------------- | ------------------------------------------------------------------------------ |
| `cat /etc/os-release`       | Affiche le nom de code et la version exacte (aussi dans `/etc/debian_version`) |
| `hostnamectl`               | Affiche le nom d'hôte, le système, le noyau et le matériel                     |
| `dpkg --print-architecture` | Affiche l'architecture, par exemple `amd64`                                    |
| `systemd-detect-virt`       | Indique l'hyperviseur ou le conteneur (`none` : machine physique)              |
| `fastfetch`                 | Résume le système (paquet `fastfetch`)                                         |

---

## 🚀 Mise à Niveau 12 vers 13

- Partir de Debian 12 uniquement : une version plus ancienne passe d'abord par 12.
- Réinstaller une machine i386 en amd64 si le processeur le permet : i386 n'a plus ni noyau ni installateur.
- Place libre : comparer `df -h` à ce que `apt` annonce avant de confirmer. Si `/boot` est une partition séparée : au moins 768 Mo, dont 300 Mo libres.
- Lire d'abord les [problèmes connus](https://www.debian.org/releases/trixie/release-notes/issues.fr.html) : MariaDB, RabbitMQ, Dovecot, les cartes réseau `i40e` et les VM arm64 dans le cloud demandent des étapes à part.
- Désactiver les dépôts tiers et `bookworm-backports` avant de commencer.

> ⚠️ **Attention** : à distance, prévoir une console de secours et travailler dans [tmux](./tmux.md), avec l'OpenSSH de Debian 12 à jour. Sinon, une coupure peut rendre la machine inaccessible en SSH. Si `tmux attach` échoue ensuite (`not a terminal`) : `/proc/$(pgrep 'tmux: server')/exe attach`.

```bash
# 1. Dans un shell root, mettre Debian 12 à jour et contrôler son état
apt update && apt full-upgrade
dpkg --audit                                             # paquets mal installés
apt-mark showhold                                        # paquets bloqués
apt list '?narrow(?installed, ?not(?origin(Debian)))'    # paquets hors Debian
# 2. Sauvegarder la configuration et la liste des paquets, en plus des données
tar -czf /root/avant-trixie.tar.gz /etc /var/lib/dpkg /var/lib/apt/extended_states
dpkg --get-selections '*' > /root/paquets-bookworm.txt
# 3. Passer les sources à trixie, puis mettre à niveau en deux temps
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list       # ou sources.list.d/debian.sources
apt update
apt upgrade --without-new-pkgs                           # sans ajout ni suppression
apt full-upgrade
# 4. Vérifier avant de redémarrer ; si l'interface change de nom, corriger /etc/network/interfaces
dpkg -l systemd-cryptsetup                               # requis si /etc/crypttab est utilisé
udevadm test-builtin net_setup_link /sys/class/net/enp1s0   # futur nom (sauf carte i40e)
sshd -t                                                  # puis, à distance, essayer une 2e connexion SSH
systemctl reboot

# 5. Nettoyer après le redémarrage
apt autoremove && apt list '?obsolete'                   # paquets absents de trixie
apt modernize-sources                                    # sources au format deb822
```

---

## 📦 Paquets

```bash
apt update && apt upgrade         # met à jour la liste, puis les paquets
apt install htop                  # installe un paquet
apt remove htop                   # retire le paquet, garde sa configuration
apt search ripgrep                # cherche un paquet par mot-clé
dpkg -S /usr/bin/htop             # trouve le paquet d'un fichier installé
```

Sources, versions bloquées et dépannage : voir [APT](./apt.md).

---

## 👥 Utilisateurs et Sudo

| Commande                         | Description                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------- |
| `adduser alice`                  | Crée le compte, son groupe et `/home/alice` (mode `0700`)                        |
| `adduser alice sudo`             | Donne les droits sudo à la prochaine connexion (`deluser alice sudo` les retire) |
| `deluser --remove-home alice`    | Supprime le compte, son dossier personnel et son courrier                        |
| `usermod --expiredate 1 alice`   | Désactive le compte, clés SSH comprises (`passwd -l` les laisse actives)         |
| `lslogins -u`                    | Liste les comptes d'utilisateurs, avec leur UID                                  |
| `su -`                           | Ouvre un shell root (mot de passe root)                                          |
| `sudo -i`                        | Ouvre un shell root (son propre mot de passe)                                    |
| `sudo -u postgres psql`          | Exécute une commande sous un autre compte                                        |
| `visudo -f /etc/sudoers.d/alice` | Ajoute une règle avec contrôle de la syntaxe                                     |

```bash
# Activer sudo quand un mot de passe root a été choisi à l'installation
su -                              # avec le tiret, sinon adduser reste introuvable
apt install sudo
adduser alice sudo                # puis fermer et rouvrir la session d'alice
```

Exemple de règle (un fichier dont le nom contient un point est ignoré) : `alice ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx`

---

## 🔄 Services systemd

| Commande                                    | Description                                                              |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| `systemctl status nginx`                    | Affiche l'état et les dernières lignes du journal                        |
| `systemctl restart nginx`                   | Redémarre le service (aussi : `start`, `stop`, `reload`)                 |
| `systemctl enable --now nginx`              | Active au démarrage et lance tout de suite (`disable --now` : l'inverse) |
| `systemctl mask nginx`                      | Interdit tout lancement (`unmask` l'annule)                              |
| `systemctl cat nginx`                       | Affiche l'unité et ses surcharges                                        |
| `systemctl edit nginx`                      | Crée une surcharge `override.conf`, à appliquer par `restart`            |
| `systemctl revert nginx`                    | Supprime toutes les modifications locales                                |
| `systemctl --failed`                        | Liste les unités en échec                                                |
| `systemctl list-unit-files --state=enabled` | Liste les unités activées au démarrage                                   |
| `systemctl list-timers`                     | Liste les timers et leur prochain déclenchement                          |
| `systemd-analyze blame`                     | Classe les unités par temps de démarrage                                 |
| `systemctl set-default multi-user.target`   | Configure un démarrage sans interface graphique                          |
| `loginctl enable-linger alice`              | Garde les services `--user` d'alice actifs sans session                  |

### Créer un Service et son Timer

```ini
# /etc/systemd/system/sauvegarde.service
[Unit]
Description=Sauvegarde quotidienne

[Service]
Type=oneshot
User=alice
ExecStart=/usr/local/bin/sauvegarde.sh

# /etc/systemd/system/sauvegarde.timer (Persistent rattrape une exécution manquée)
[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload                       # relit les unités créées à la main
systemctl start sauvegarde.service            # teste le script, qui doit être exécutable (chmod +x)
systemctl enable --now sauvegarde.timer       # active le timer, pas le service
systemd-analyze calendar 'Mon..Fri 08:30'     # teste une expression OnCalendar
```

Pour un programme permanent, sans timer : remplacer `Type=oneshot` par `Restart=on-failure`, ajouter une section `[Install]` avec `WantedBy=multi-user.target`, puis lancer `systemctl enable --now` sur le service.

---

## 📜 Journaux

| Commande                                         | Description                                                                      |
| ------------------------------------------------ | -------------------------------------------------------------------------------- |
| `journalctl -u nginx -f`                         | Suit le journal d'un service                                                     |
| `journalctl -xeu nginx`                          | Affiche la fin du journal, avec des explications                                 |
| `journalctl -u nginx -I`                         | Affiche la dernière exécution du service                                         |
| `journalctl -b -p err`                           | Affiche les erreurs depuis le démarrage                                          |
| `journalctl -b -1 -e`                            | Affiche la fin du démarrage précédent                                            |
| `journalctl -S 2026-12-01 -U '2026-12-02 08:00'` | Affiche une période (`-S '1 hour ago'` : la dernière heure)                      |
| `journalctl -g timeout`                          | Filtre les messages par expression régulière                                     |
| `journalctl --vacuum-size=500M`                  | Supprime les plus anciens journaux au-delà de 500 Mo (`--disk-usage` : le total) |

- Taille maximale : `SystemMaxUse=500M` sous `[Journal]` dans `/etc/systemd/journald.conf.d/taille.conf`, puis redémarrer `systemd-journald`.
- Sans root, seuls les groupes `adm` et `systemd-journal` lisent tout le journal.
- `/var/log/syslog` n'existe pas par défaut : installer `rsyslog` pour le retrouver.

---

## 🌐 Réseau

| Commande                                  | Description                                                |
| ----------------------------------------- | ---------------------------------------------------------- |
| `ip -br a`                                | Affiche les adresses de chaque interface                   |
| `ip r`                                    | Affiche les routes                                         |
| `ip route get 192.0.2.1`                  | Indique la route utilisée vers une adresse                 |
| `ip address add 192.0.2.10/24 dev enp1s0` | Ajoute une adresse, jusqu'au redémarrage                   |
| `ss -tulpn`                               | Liste les ports en écoute et leurs processus               |
| `ss -tnp state established`               | Liste les connexions TCP établies                          |
| `getent ahosts debian.org`                | Résout un nom comme le font les applications               |
| `hostnamectl hostname serveur1`           | Renomme la machine (adapter `127.0.1.1` dans `/etc/hosts`) |

### NetworkManager (bureaux graphiques)

```bash
nmcli device status                                  # état des interfaces
nmcli connection show                                # profils enregistrés
nmcli --ask device wifi connect "MonWiFi"            # demande le mot de passe Wi-Fi

# IP statique ; retour au DHCP : ipv4.method auto et "" pour les trois autres valeurs
nmcli connection modify "Connexion filaire 1" \
  ipv4.method manual ipv4.addresses 192.0.2.10/24 \
  ipv4.gateway 192.0.2.1 ipv4.dns 192.0.2.53
nmcli connection up "Connexion filaire 1"            # applique les changements
```

### ifupdown (serveurs)

```text
# /etc/network/interfaces (NetworkManager ignore les interfaces déclarées ici)
auto enp1s0
iface enp1s0 inet static
    address 192.0.2.10/24
    gateway 192.0.2.1
```

Appliquer en redémarrant, ou lancer `ifdown enp1s0` avant de modifier le fichier et `ifup enp1s0` après. Le DNS se fixe dans `/etc/resolv.conf` : `nameserver 192.0.2.53`. Les images cloud de Debian utilisent `netplan` à la place.

> ⚠️ **Attention** : à distance, `ifdown` ou une erreur dans ce fichier coupe l'accès. Prévoir une console de secours.

---

## 🔒 Sécurité

```text
# /etc/nftables.conf : refuse les entrées, sauf ICMP (ping), SSH et web
flush ruleset
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        ct state established,related accept
        iif lo accept
        meta l4proto { icmp, ipv6-icmp } accept
        ip6 saddr fe80::/10 udp dport 546 accept    # réponses DHCPv6
        tcp dport { 22, 80, 443 } accept
    }
}
```

```bash
nft -c -f /etc/nftables.conf      # vérifie le fichier sans rien appliquer
nft -f /etc/nftables.conf         # applique les règles tout de suite
systemctl enable nftables         # recharge les règles à chaque démarrage
nft list ruleset                  # affiche les règles actives
```

Plus simple, à la place de nftables : `apt install ufw`, `ufw allow ssh`, puis `ufw enable` (refuse les autres entrées).

Les ports que [Docker](./docker.md) publie (`-p 8080:80`) échappent à ces règles comme à `ufw` : écrire `-p 127.0.0.1:8080:80` pour les garder en local.

> ⚠️ **Attention** : à distance, autoriser d'abord le port réel de SSH (ici 22), puis tester une nouvelle connexion avant de fermer la session. `flush ruleset` efface aussi les règles des autres outils, dont celles de Docker.

| Commande                               | Description                                                                                                          |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `dpkg-reconfigure unattended-upgrades` | Active les mises à jour automatiques (paquet `unattended-upgrades`), voir [APT](./apt.md)                            |
| `needrestart`                          | Repère les services à relancer et un noyau en attente (paquet `needrestart`)                                         |
| `aa-status`                            | Liste les profils d'AppArmor, activé par défaut                                                                      |
| `journalctl -k -g 'apparmor="DENIED"'` | Affiche les accès bloqués par AppArmor                                                                               |
| `apt install fail2ban`                 | Bannit les IP après des échecs SSH (autre port que 22 : `port = 2222` sous `[sshd]` dans `/etc/fail2ban/jail.local`) |

Clés, durcissement de `sshd` et tunnels : voir [SSH](./ssh.md).

---

## 💾 Disques et Fichiers

| Commande                              | Description                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| `lsblk -f`                            | Affiche disques, systèmes de fichiers, UUID et montages                       |
| `df -hT`                              | Affiche l'espace libre par système de fichiers (`df -i` : les inodes)         |
| `du -xh -d 1 /var \| sort -h`         | Trie les dossiers de `/var` par taille                                        |
| `lsof +L1`                            | Liste les fichiers supprimés mais encore ouverts                              |
| `cfdisk /dev/sdb`                     | Partitionne un disque ; rien n'est écrit avant « Write » (paquet `fdisk`)     |
| `mount /dev/sdb1 /mnt`                | Monte une partition (`umount /mnt` la démonte)                                |
| `fuser -vm /mnt`                      | Liste les processus qui empêchent le démontage (paquet `psmisc`)              |
| `fsck -f /dev/sdb1`                   | Vérifie un système de fichiers démonté                                        |
| `systemctl enable --now fstrim.timer` | Active le TRIM hebdomadaire des SSD                                           |
| `chown -R alice:www-data /srv/site`   | Change le propriétaire et le groupe                                           |
| `chmod -R u=rwX,g=rX,o= /srv/site`    | Donne la lecture au groupe et rien aux autres (`X` : dossiers et exécutables) |
| `chmod g+s /srv/site`                 | Fait hériter le groupe du dossier aux nouveaux fichiers                       |
| `namei -l /srv/site/index.html`       | Affiche les droits de chaque dossier du chemin                                |
| `setfacl -m u:bob:r fichier`          | Ajoute un droit à un compte (paquet `acl`)                                    |
| `mkswap --size 2G --file /swapfile`   | Crée un fichier d'échange, activé par `swapon /swapfile`                      |
| `findmnt --verify`                    | Contrôle `/etc/fstab` avant `systemctl daemon-reload && mount -a`             |

> ⚠️ **Attention** : `mkfs.ext4 -L data /dev/sdb1` formate la partition et efface tout son contenu.

```text
# /etc/fstab (UUID donné par blkid) : nofail laisse démarrer si le disque est absent
UUID=3e6be9de-8139-11d1-9106-a43f08d823a6  /srv/data  ext4  defaults,nofail  0  2
/swapfile                                  none       swap  sw               0  0
```

---

## 📊 Processus et Ressources

| Commande                                    | Description                                                       |
| ------------------------------------------- | ----------------------------------------------------------------- |
| `htop` ou `btop`                            | Surveille le système (paquets du même nom)                        |
| `systemd-cgtop`                             | Affiche la consommation par service                               |
| `free -h`                                   | Affiche la mémoire ; lire la colonne `available`                  |
| `ps aux --sort=-%mem \| head`               | Liste les processus les plus gourmands en mémoire                 |
| `pgrep -a nginx`                            | Affiche les PID et les commandes d'un programme                   |
| `pkill -f 'node server.js'`                 | Arrête tout processus dont la ligne de commande contient ce texte |
| `lsof -nP -iTCP:8080 -sTCP:LISTEN`          | Trouve le processus qui occupe un port                            |
| `strace -f -p <PID>`                        | Trace les appels système (paquet `strace`)                        |
| `systemd-run --scope -p MemoryMax=1G <cmd>` | Lance une commande avec 1 Go de mémoire au plus                   |

---

## 🌍 Langue, Clavier et Heure

| Commande                                  | Description                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------- |
| `dpkg-reconfigure locales`                | Génère les langues et choisit celle par défaut                                        |
| `dpkg-reconfigure keyboard-configuration` | Choisit le clavier, appliqué par `systemctl restart keyboard-setup` ou au redémarrage |
| `timedatectl`                             | Affiche l'heure, le fuseau et la synchronisation (`set-ntp true` l'active)            |
| `timedatectl set-timezone Europe/Paris`   | Change le fuseau horaire                                                              |

---

## 🔌 Matériel et Pilotes

| Commande                    | Description                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `lspci -nnk`                | Liste les périphériques PCI, leurs identifiants et leur pilote (paquet `pciutils`) |
| `lsusb -t`                  | Affiche l'arbre des périphériques USB (paquet `usbutils`)                          |
| `dmesg -T -l warn+`         | Affiche les avertissements du noyau et tout message plus grave (réservé à root)    |
| `journalctl -k -g firmware` | Affiche les firmwares chargés ou manquants                                         |
| `smartctl -a /dev/sda`      | Affiche la santé d'un disque (paquet `smartmontools`)                              |
| `fwupdmgr update`           | Met à jour le BIOS et les firmwares, après `fwupdmgr refresh` (paquet `fwupd`)     |

- Firmwares (composant `non-free-firmware`) : `firmware-iwlwifi`, `firmware-realtek`, `firmware-amd-graphics`, `intel-microcode`, `amd64-microcode`.
- NVIDIA : suivre [le wiki](https://wiki.debian.org/NvidiaGraphicsDrivers), le pilote 550 de trixie n'est plus maintenu.

---

## 🚨 Démarrage et Dépannage

| Action                        | Commande ou réglage                                                       |
| ----------------------------- | ------------------------------------------------------------------------- |
| Changer un réglage de GRUB    | Modifier `/etc/default/grub` (ex. `GRUB_TIMEOUT=2`), puis `update-grub`   |
| Ajouter un paramètre au noyau | `GRUB_CMDLINE_LINUX_DEFAULT="quiet <paramètre>"`                          |
| Détecter les autres systèmes  | `GRUB_DISABLE_OS_PROBER=false` (paquet `os-prober`)                       |
| Reconstruire les initramfs    | `update-initramfs -u -k all`, après un changement dans `/etc/modprobe.d/` |

### Démarrer en Mode Secours

Dans le menu GRUB (clavier en général QWERTY) : touche `e`, ajouter un paramètre à la fin de la ligne `linux`, puis `Ctrl+X` ou `F10`.

| Paramètre                    | Effet                                                       |
| ---------------------------- | ----------------------------------------------------------- |
| `rescue`                     | Monte les disques et ouvre un shell root, sans les services |
| `emergency`                  | Ouvre un shell root avec la racine seule, en lecture seule  |
| `systemd.mask=nginx.service` | Démarre sans le service indiqué                             |
| `init=/bin/bash`             | Remplace systemd par un shell root, sans mot de passe       |

> ⚠️ **Attention** : `rescue` et `emergency` demandent le mot de passe root (clavier souvent en QWERTY avec `emergency`). S'il n'y en a pas (compte root verrouillé), ajouter aussi `SYSTEMD_SULOGIN_FORCE=1`.

### Réinitialiser le Mot de Passe Root

```bash
# Après un démarrage avec init=/bin/bash
mount -o remount,rw /             # la racine est en lecture seule
passwd                            # ou : passwd alice (clavier souvent en QWERTY ici aussi)
sync && mount -o remount,ro /
reboot -f                         # -f obligatoire : systemd ne tourne pas dans ce mode
```

### Réparer depuis un Système Live

Préparer la clé USB sur un autre poste, avec une [image live](https://www.debian.org/CD/live/) : `cp debian.iso /dev/sdX && sync` (même commande pour l'image d'installation).

> ⚠️ **Attention** : cette commande efface toute la clé. `/dev/sdX` est la clé entière, démontée, pas une partition (voir `lsblk`).

```bash
mount /dev/sda2 /mnt              # racine, puis /boot s'il est séparé (voir lsblk -f)
mount /dev/sda1 /mnt/boot/efi     # partition EFI, en UEFI seulement
for i in /dev /dev/pts /proc /sys /sys/firmware/efi/efivars /run; do
  mount -B "$i" "/mnt$i"          # erreur sur efivars : live démarré en BIOS, pas en UEFI
done
chroot /mnt
grub-install /dev/sda             # le disque entier, pas une partition
update-grub
exit
umount -R /mnt && reboot
```

---

## 📁 Arborescence et Fichiers Importants

| Chemin                     | Contenu                                           |
| -------------------------- | ------------------------------------------------- |
| `/etc/systemd/system/`     | Unités et surcharges locales                      |
| `/usr/lib/systemd/system/` | Unités des paquets, écrasées à chaque mise à jour |
| `/etc/default/`            | Réglages de GRUB, du clavier et de services       |
| `/usr/local/`, `/opt/`     | Programmes installés à la main, logiciels tiers   |
| `/var/lib/`                | Données des services et bases de données          |
| `/var/log/`                | Journaux, dont `journal/` et `apt/history.log`    |
| `/run/`                    | Fichiers d'exécution, en mémoire                  |
| `/boot/`                   | Noyaux, initramfs et GRUB                         |

`/bin`, `/sbin` et `/lib` sont des liens vers les mêmes dossiers de `/usr`.

---

## 💡 Astuces

| Habitude                              | Sur Debian 13                                       |
| ------------------------------------- | --------------------------------------------------- |
| `ifconfig`, `route`, `arp`, `netstat` | `ip a`, `ip r`, `ip neigh`, `ss`                    |
| `iptables`                            | `nft`                                               |
| `dig`, `nslookup`                     | Paquet `bind9-dnsutils`                             |
| `locate`                              | Paquet `plocate`                                    |
| `vim`                                 | Paquet `vim`, seul `vim-tiny` est installé d'office |

- Choisir l'éditeur par défaut : `update-alternatives --config editor`.
- Se passer de sudo : `run0 systemctl restart nginx`, fourni par systemd (demande le paquet `polkitd`).
- Paquet trop ancien : regarder dans les backports, voir [APT](./apt.md).
- Garder les core dumps, désactivés par défaut : installer `systemd-coredump`, puis les lire avec `coredumpctl`.

---

## 📚 Ressources Utiles

- [**Notes de publication de Debian 13**](https://www.debian.org/releases/trixie/release-notes/index.fr.html) - Nouveautés, mise à niveau et problèmes connus
- [**Manuel d'installation**](https://www.debian.org/releases/trixie/installmanual) - Par architecture
- [**Référence Debian**](https://www.debian.org/doc/manuals/debian-reference/ch05.fr.html) - Guide de l'administrateur (chapitre réseau)
- [**Debian Wiki**](https://wiki.debian.org/NetworkConfiguration) - Pages pratiques par sujet
- [**Calendrier LTS**](https://wiki.debian.org/LTS/) - Durée de support de chaque version

---

## 🎯 Commandes les Plus Utilisées

```bash
sudo apt update && sudo apt upgrade     # mettre le système à jour
systemctl status nginx                  # voir l'état d'un service
journalctl -b -p err                    # lire les erreurs depuis le démarrage
ip -br a                                # voir les adresses IP
sudo ss -tulpn                          # voir les ports en écoute
df -hT                                  # voir l'espace disque
free -h                                 # voir la mémoire
```

---

> *Fiche rédigée pour Debian 13.8 « trixie » (noyau 6.12, systemd 257, APT 3.0), décembre 2026*
