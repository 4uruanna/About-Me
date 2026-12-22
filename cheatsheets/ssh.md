# 🔐 SSH Cheatsheet

> *OpenSSH au quotidien : connexions, clés, tunnels, serveur Debian, certificats et dépannage*

---

## 📋 Table des Matières

- [🔌 Connexion](#-connexion)
- [🔑 Clés SSH](#-clés-ssh)
- [🧠 Agent SSH](#-agent-ssh)
- [📝 Fichier de Configuration](#-fichier-de-configuration)
- [📁 Transfert de Fichiers](#-transfert-de-fichiers)
- [🔗 Tunnels et Redirections](#-tunnels-et-redirections)
- [🔒 Serveur sshd sur Debian](#-serveur-sshd-sur-debian)
- [📜 Fichier authorized_keys](#-fichier-authorized_keys)
- [🔍 Clés d'Hôte et known_hosts](#-clés-dhôte-et-known_hosts)
- [✅ Certificats SSH](#-certificats-ssh)
- [⚡ Séquences d'Échappement](#-séquences-déchappement)
- [🚨 Dépannage](#-dépannage)
- [💡 Astuces](#-astuces)
- [📚 Ressources Utiles](#-ressources-utiles)
- [🎯 Commandes les Plus Utilisées](#-commandes-les-plus-utilisées)

---

## 🔌 Connexion

| Commande                                     | Description                                                                           |
| -------------------------------------------- | ------------------------------------------------------------------------------------- |
| `ssh alice@serveur`                          | Ouvre un shell distant (sans `alice@` : nom de l'utilisateur local)                   |
| `ssh -p 2222 alice@serveur`                  | Utilise un autre port que le 22                                                       |
| `ssh -i ~/.ssh/id_ed25519_pro alice@serveur` | Propose cette clé en plus de celles de l'agent (`-o IdentitiesOnly=yes` : elle seule) |
| `ssh serveur 'df -h /'`                      | Exécute une commande et renvoie son code de retour (255 : échec de ssh)               |
| `ssh -t serveur 'sudo vim /etc/hosts'`       | Force un terminal, nécessaire à `sudo` (mot de passe), `vim`, `top`…                  |
| `ssh -J bastion serveur`                     | Passe par un rebond (plusieurs : `-J rebond1,rebond2`)                                |
| `ssh -o ConnectTimeout=5 serveur`            | Passe une option de `ssh_config`                                                      |
| `ssh -F ./autre_config serveur`              | Lit un autre fichier de configuration (`-F none` : aucun)                             |
| `ssh -G serveur`                             | Affiche la configuration finale, sans se connecter                                    |
| `ssh -v serveur`                             | Détaille les étapes de la connexion (jusqu'à `-vvv`)                                  |

---

## 🔑 Clés SSH

### 🔧 Génération

```bash
# Ed25519 : type par défaut depuis OpenSSH 9.5
ssh-keygen -t ed25519 -C "alice@portable"
# RSA 4096 bits, pour un équipement ancien qui ne gère pas Ed25519
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_ancien
# Clé matérielle FIDO2, PIN exigé à chaque signature (ssh-keygen -K : la récupère sur un autre poste)
ssh-keygen -t ed25519-sk -O resident -O verify-required
```

### 📤 Installation sur un Serveur

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@serveur
# Équivalent manuel
cat ~/.ssh/id_ed25519.pub | ssh alice@serveur 'umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```

`ssh-copy-id` répond « All keys were skipped » sans rien installer si une autre clé de `~/.ssh/config` ouvre déjà l'accès : ajouter `-f`.

### 🔄 Entretien

| Commande                                                     | Description                                           |
| ------------------------------------------------------------ | ----------------------------------------------------- |
| `ssh-keygen -p -f ~/.ssh/id_ed25519`                         | Ajoute, change ou supprime la phrase de passe         |
| `ssh-keygen -lf ~/.ssh/id_ed25519.pub`                       | Affiche l'empreinte SHA256 (`-E md5` : ancien format) |
| `ssh-keygen -y -f ~/.ssh/id_ed25519 > ~/.ssh/id_ed25519.pub` | Régénère la clé publique depuis la clé privée         |

### 🔒 Permissions Attendues

| Chemin                             | Droits         | Si les droits sont trop ouverts                                 |
| ---------------------------------- | -------------- | --------------------------------------------------------------- |
| Clé privée `~/.ssh/id_ed25519`     | `600`          | Clé ignorée : `UNPROTECTED PRIVATE KEY FILE!`                   |
| `~/.ssh/config`                    | `600`          | ssh s'arrête : `Bad owner or permissions`                       |
| `~/.ssh/authorized_keys` (serveur) | `600`          | Clé refusée si d'autres peuvent modifier le fichier             |
| `~/.ssh/` et `~` (serveur)         | `700` et `755` | Même refus si d'autres peuvent y écrire : `chmod go-w ~ ~/.ssh` |

---

## 🧠 Agent SSH

| Commande                                         | Description                                                          |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| `eval "$(ssh-agent -s)"`                         | Démarre un agent dans ce shell (inutile si `ssh-add -l` répond déjà) |
| `ssh-add ~/.ssh/id_ed25519`                      | Ajoute une clé (sans argument : les clés par défaut)                 |
| `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` | macOS : enregistre aussi la phrase de passe dans le trousseau        |
| `ssh-add -t 1h ~/.ssh/id_ed25519`                | Ajoute une clé pour une heure                                        |
| `ssh-add -c ~/.ssh/id_ed25519`                   | Demande une confirmation à chaque utilisation (via `ssh-askpass`)    |
| `ssh-add -l`                                     | Liste les clés chargées (`-L` : clés publiques complètes)            |
| `ssh-add -d ~/.ssh/id_ed25519`                   | Retire une clé (`ssh-add -D` : toutes)                               |

Debian 13 active un agent par utilisateur, géré par systemd : `systemctl --user status ssh-agent.socket`. Un shell ouvert par SSH ou en console ne le trouve pas seul : `export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/openssh_agent"`.

> ⚠️ **Attention** : avec `ssh -A` (`ForwardAgent yes`), l'administrateur du serveur distant peut utiliser les clés de l'agent pendant la session. Pour rebondir, préférer `-J` ou `ProxyJump`, qui n'exposent pas l'agent.

---

## 📝 Fichier de Configuration

Ordre de priorité : ligne de commande, `~/.ssh/config`, puis `/etc/ssh/ssh_config`. La **première valeur trouvée** gagne : hôtes précis en haut, `Host *` à la fin. Exception : `IdentityFile` et les redirections se cumulent.

```ssh-config
# Fichiers inclus (chemin relatif à ~/.ssh)
Include config.d/*.conf

Host bastion
    HostName bastion.example.com
    User admin
    Port 2222

# « ssh web1 » se connecte à web1.interne.example.com en passant par bastion
Host web* db1
    HostName %h.interne.example.com
    User deploy
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519_pro
    # Propose uniquement cette clé, même si l'agent en contient d'autres
    IdentitiesOnly yes

# Équipement ancien : réactive des algorithmes désactivés, pour cet hôte seulement
Host vieux-switch
    HostName 192.0.2.10
    IdentityFile ~/.ssh/id_rsa_ancien
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    KexAlgorithms +diffie-hellman-group14-sha1

# Valeurs communes, toujours en dernier
Host *
    # Charge la clé dans l'agent à la première utilisation
    AddKeysToAgent yes
    # Trousseau macOS (la première ligne évite une erreur sur les autres systèmes)
    IgnoreUnknown UseKeychain
    UseKeychain yes
    # Interroge le serveur toutes les 60 s, abandonne après 3 silences (ServerAliveCountMax)
    ServerAliveInterval 60
    # Multiplexage : réutilise la connexion, gardée 10 min après la dernière session
    # Dossier à créer une fois, sinon ssh échoue : mkdir -p -m 700 ~/.ssh/cm
    ControlMaster auto
    ControlPath ~/.ssh/cm/%C
    ControlPersist 10m
```

---

## 📁 Transfert de Fichiers

### 📤 scp et sftp

| Commande                              | Description                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------------- |
| `scp rapport.pdf serveur:`            | Envoie un fichier dans le dossier personnel distant                             |
| `scp serveur:rapport.pdf .`           | Récupère un fichier                                                             |
| `scp -r site serveur:/srv/`           | Copie un dossier (suit les liens symboliques)                                   |
| `scp -p -P 2222 rapport.pdf serveur:` | `-p` conserve dates et droits, `-P` change de port (`sftp` aussi)               |
| `scp -O rapport.pdf nas:`             | Utilise l'ancien protocole SCP (SFTP par défaut depuis OpenSSH 9.0)             |
| `sftp serveur`                        | Ouvre une session interactive (`-b lot.sftp` : exécute un fichier de commandes) |

| Dans sftp                                 | Action                                                   |
| ----------------------------------------- | -------------------------------------------------------- |
| `ls`, `cd`, `pwd`                         | Navigue sur le serveur (`lls`, `lcd`, `lpwd` : en local) |
| `get fichier`, `put fichier`              | Récupère, envoie (`-R` : dossier entier)                 |
| `reget fichier`, `reput fichier`          | Reprend un transfert interrompu                          |
| `mkdir`, `rm`, `rename`, `chmod`, `df -h` | Gère les fichiers et l'espace disque distants            |
| `!commande`, `help`, `bye`                | Exécute une commande locale, affiche l'aide, quitte      |

### 🔄 rsync et tar

`rsync` doit être installé des deux côtés. Un `/` final sur la source copie son contenu, pas le dossier lui-même.

```bash
# Synchronise le contenu de site/ dans /srv/www/
rsync -avz site/ serveur:/srv/www/
# Gros fichier : affiche la progression, reprend après coupure, autre port
rsync -avP -e 'ssh -p 2222' image.iso serveur:
# Miroir exact : simuler avec -n, puis relancer sans -n
rsync -avn --delete site/ serveur:/srv/www/
# Sans rsync : envoie le dossier site à la volée (la seconde ligne le récupère)
tar -czf - site | ssh serveur 'tar -xzf - -C /srv/www'
ssh serveur 'tar -czf - -C /srv/www site' | tar -xzf -
```

> ⚠️ **Attention** : `--delete` supprime de la destination tout ce qui n'existe pas dans la source. Toujours simuler avec `-n`.

---

## 🔗 Tunnels et Redirections

```text
-L 8080:cible:80     poste:8080   ──→ serveur ──→ cible:80       joindre un service distant
-R 9000:cible:3000   serveur:9000 ──→ poste   ──→ cible:3000     exposer un service local
-D 1080              poste:1080   ──→ serveur ──→ toute adresse  proxy SOCKS
```

| Commande                                      | Description                                                |
| --------------------------------------------- | ---------------------------------------------------------- |
| `ssh -L 5432:localhost:5432 serveur`          | Joint le PostgreSQL du serveur sur `localhost:5432`        |
| `ssh -L 8080:intranet:80 bastion`             | Joint `intranet`, visible seulement depuis `bastion`       |
| `ssh -R 9000:localhost:3000 serveur`          | Expose le port local 3000 sur le port 9000 du serveur      |
| `ssh -D 1080 serveur`                         | Ouvre un proxy SOCKS local (`-R 1080` : dans l'autre sens) |
| `ssh -S none -N -L 8080:localhost:80 serveur` | Garde le tunnel seul, sans shell (`-f` : en arrière-plan)  |
| `ssh -W cible:22 bastion`                     | Relie l'entrée et la sortie standard à `cible:22`          |

`-S none` écarte le multiplexage du bloc `Host *` plus haut : sans lui, le tunnel appartient à la connexion partagée. Il reste alors ouvert après la fin de `ssh -N`, même par `Ctrl+C`, puis se ferme après 10 min d'inactivité (`ControlPersist`).

Par défaut, ces ports n'écoutent que sur la boucle locale. Pour les ouvrir au réseau : `-L 0.0.0.0:8080:cible:80`, ou `-R 0.0.0.0:9000:cible:3000` si le serveur a `GatewayPorts clientspecified` (`yes` : toujours ouvert).

> ⚠️ **Attention** : un port ouvert au réseau est utilisable par tous, sans authentification SSH.

---

## 🔒 Serveur sshd sur Debian

### 📦 Installation et Service

| Commande                                    | Description                                                                                                            |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `sudo apt install openssh-server`           | Installe le serveur : service `ssh.service` (alias `sshd.service`)                                                     |
| `sudo sshd -t && sudo systemctl reload ssh` | Vérifie la configuration, puis l'applique sans couper les sessions                                                     |
| `sudo sshd -T`                              | Affiche la configuration que donnent les fichiers, rechargée ou non (`-C user=alice,addr=192.0.2.7` : `Match` compris) |
| `sudo journalctl -u ssh -f`                 | Suit les connexions et les refus                                                                                       |

Changer de port : l'ouvrir d'abord dans le pare-feu, puis ajouter `Port 2222` dans `sshd_config.d/` et recharger. Si `ssh.socket` est actif, c'est lui qu'il faut régler :

```bash
# Dans l'éditeur, écrire 3 lignes : [Socket], ListenStream= (vide : retire le port 22), ListenStream=2222
sudo systemctl edit ssh.socket
sudo systemctl stop ssh.service      # sinon la suite échoue ; les sessions ouvertes restent
sudo systemctl restart ssh.socket    # écoute sur le nouveau port
```

### 🔐 Durcissement

`/etc/ssh/sshd_config.d/*.conf` est lu avant le reste de `sshd_config`, par ordre alphabétique, et la première valeur gagne : `10-…` l'emporte sur un éventuel `50-cloud-init.conf`. Exception : `AllowUsers`, `AllowGroups`, `DenyUsers`, `DenyGroups` et `Port` se cumulent d'un fichier à l'autre.

```ssh-config
# /etc/ssh/sshd_config.d/10-durcissement.conf
# « forced-commands-only » si une sauvegarde se connecte en root (l'ajouter alors à AllowUsers)
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
# Seuls comptes admis (utilisateur, ou utilisateur@réseau)
AllowUsers alice deploy@192.0.2.0/24
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowAgentForwarding no
```

> ⚠️ **Attention** : une erreur ici coupe l'accès au serveur. Installer sa clé d'abord, puis garder la session ouverte tant que ces deux tests, lancés dans un second terminal, n'ont pas réussi.

```bash
# -S none : sans lui, le multiplexage réutilise la session ouverte et le test ne prouve rien
ssh -S none -o PreferredAuthentications=publickey alice@serveur    # doit se connecter
ssh -S none -o PubkeyAuthentication=no alice@serveur    # doit répondre : Permission denied (publickey).
```

Depuis OpenSSH 9.8, `PerSourcePenalties` bloque par défaut les adresses fautives : 5 s par connexion échouée, blocage dès 15 s cumulées, 10 min au plus. `PerSourcePenaltyExemptList 192.168.1.0/24` exempte un réseau.

### 🧩 Règles Match et Compte SFTP Seul

```ssh-config
# /etc/ssh/sshd_config.d/20-sftp.conf
# Match (User, Group, Address…) l'emporte sur les réglages globaux, jusqu'au Match suivant ou à la fin du fichier
Match Group sftponly
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    DisableForwarding yes
    PermitTTY no
```

```bash
# Ajouter client1 à AllowUsers, et sa clé publique dans /home/client1/.ssh/authorized_keys
sudo groupadd sftponly
sudo useradd -m -G sftponly -s /usr/sbin/nologin client1
# La racine appartient à root et reste fermée en écriture (obligatoire), le client écrit dans depot/
sudo install -d -o root -g root -m 755 /srv/sftp/client1
sudo install -d -o client1 -g client1 -m 750 /srv/sftp/client1/depot
```

---

## 📜 Fichier authorized_keys

Une clé par ligne, précédée si besoin d'options séparées par des virgules, sans espace hors des guillemets.

```text
# Sauvegarde : une seule commande possible, depuis un seul réseau
restrict,command="/usr/local/bin/sauvegarde.sh",from="192.0.2.0/24" ssh-ed25519 AAAA... sauvegarde
# Tunnel vers PostgreSQL uniquement (permitlisten : aucun port ouvert par -R), jusqu'à fin 2027
restrict,port-forwarding,permitopen="127.0.0.1:5432",permitlisten="localhost:1",command="/bin/false",expiry-time="20280101" ssh-ed25519 AAAA... tunnel
```

| Option                           | Effet                                                                   |
| -------------------------------- | ----------------------------------------------------------------------- |
| `restrict`                       | Interdit tunnels, agent, X11 et terminal, mais **pas** les commandes    |
| `pty`, `port-forwarding`         | Réautorise le terminal ou les tunnels après `restrict`                  |
| `command="…"`                    | Impose une commande ; celle demandée est dans `$SSH_ORIGINAL_COMMAND`   |
| `from="192.0.2.0/24,!192.0.2.9"` | Limite les adresses d'origine (`!` : exclut)                            |
| `expiry-time="20280101"`         | Refuse la clé dès ce jour à 0 h, heure du serveur                       |
| `permitopen="127.0.0.1:5432"`    | Limite `-L` à cette destination, écrite à l'identique (pas `localhost`) |
| `permitlisten="9000"`            | Limite `-R` à ce port                                                   |

---

## 🔍 Clés d'Hôte et known_hosts

| Commande                                           | Description                                                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `ssh-keygen -F serveur`                            | Cherche un hôte (noms hachés sur Debian : `grep` ne trouve rien)                                  |
| `ssh-keygen -R serveur`                            | Supprime un hôte : son vrai nom, pas un alias (autre port : `'[serveur]:2222'`)                   |
| `ssh-keygen -H`                                    | Hache les noms (l'ancien fichier est gardé en `.old`)                                             |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Sur le serveur : affiche l'empreinte de référence                                                 |
| `ssh-keyscan serveur \| ssh-keygen -lf -`          | Depuis le poste : affiche les empreintes présentées                                               |
| `ssh-keyscan -qH serveur >> ~/.ssh/known_hosts`    | Enregistre les clés du serveur **sans les vérifier** (`-q` : sans commentaire qui révèle son nom) |
| `sudo ssh-keygen -A`                               | Crée les clés d'hôte manquantes (VM clonée : supprimer les anciennes avant)                       |

À la première connexion, coller l'empreinte de référence (`SHA256:…`) au lieu de `yes` : ssh n'accepte que si elle correspond.

| `StrictHostKeyChecking` | Hôte inconnu         | Clé changée                     |
| ----------------------- | -------------------- | ------------------------------- |
| `ask` (défaut)          | Demande confirmation | Refuse                          |
| `accept-new`            | Ajoute sans demander | Refuse                          |
| `yes`                   | Refuse               | Refuse                          |
| `no`                    | Ajoute sans demander | Accepte, mot de passe désactivé |

> ⚠️ **Attention** : `StrictHostKeyChecking no` supprime la protection contre l'interception. Dans un script, préférer `accept-new`.

---

## ✅ Certificats SSH

Une autorité (CA) signe les clés : plus besoin de copier chaque clé publique sur chaque serveur.

```bash
# 1. Crée une autorité par usage (clés privées à protéger)
ssh-keygen -t ed25519 -f ca_utilisateurs -C "CA utilisateurs"
ssh-keygen -t ed25519 -f ca_hotes -C "CA hôtes"
# 2. Signe la clé d'alice pour le compte « alice », valable 12 h : crée id_ed25519-cert.pub
ssh-keygen -s ca_utilisateurs -I alice@portable -n alice -V +12h id_ed25519.pub
# 3. Signe la clé d'un serveur (-h) pour son nom, valable 52 semaines
ssh-keygen -s ca_hotes -I srv1 -h -n srv1.example.com -V +52w ssh_host_ed25519_key.pub
ssh-keygen -L -f id_ed25519-cert.pub    # affiche l'identité, les comptes autorisés et la validité
```

```text
# Serveur, dans /etc/ssh/sshd_config.d/30-ca.conf
TrustedUserCAKeys /etc/ssh/ca_utilisateurs.pub
HostCertificate /etc/ssh/ssh_host_ed25519_key-cert.pub
# Client, dans ~/.ssh/known_hosts
@cert-authority *.example.com ssh-ed25519 AAAA... CA hôtes
```

Le certificat est utilisé automatiquement s'il est à côté de la clé privée.

Pour révoquer une clé : `ssh-keygen -k -f revoked_keys cle.pub` (`-u` : complète la liste), copier ce fichier dans `/etc/ssh/` sur chaque serveur, puis ajouter `RevokedKeys /etc/ssh/revoked_keys` à la configuration.

> ⚠️ **Attention** : si ce fichier manque ou reste illisible, sshd refuse **toutes** les clés, et `sshd -t` ne signale rien.

---

## ⚡ Séquences d'Échappement

| Après `Entrée` | Action                                                              |
| -------------- | ------------------------------------------------------------------- |
| `~.`           | Coupe la connexion, même figée                                      |
| `~Ctrl+z`      | Met ssh en pause (`fg` : reprend)                                   |
| `~&`           | Passe ssh en arrière-plan en attendant la fin des tunnels           |
| `~#`           | Liste les connexions redirigées                                     |
| `~C`           | Ajoute (`-L`, `-R`, `-D`) ou retire (`-KL`, `-KR`, `-KD`) un tunnel |
| `~~`           | Envoie un `~` (`~~.` : coupe une session ssh imbriquée)             |
| `~?`           | Affiche l'aide                                                      |

Depuis OpenSSH 9.2, `~C` exige `EnableEscapeCommandline yes` côté client. Avec le multiplexage, `~C`, `~&` et `~Ctrl+z` sont refusés, et `~.` ne ferme que la session : pour une connexion figée, lancer aussi `ssh -O exit serveur`.

---

## 🚨 Dépannage

```bash
ssh -vvv serveur                     # côté poste
sudo journalctl -u ssh -n 50         # côté serveur : cause réelle du refus
sudo /usr/sbin/sshd -d -p 2222       # serveur de test au premier plan, une seule connexion
```

| Message                                                    | Cause                                                                            | Solution                                   |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------ |
| `Permission denied (publickey)`                            | Clé absente du serveur, mauvais compte, droits trop ouverts                      | Lire le journal du serveur                 |
| `Too many authentication failures`                         | L'agent propose trop de clés                                                     | `-o IdentitiesOnly=yes -i ~/.ssh/cle`      |
| `Load key "…": error in libcrypto`                         | Clé abîmée : fins de ligne Windows, saut de ligne final absent                   | Recopier le fichier d'origine              |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!`                  | Serveur réinstallé, ou interception                                              | Vérifier l'empreinte, puis `ssh-keygen -R` |
| `Host key verification failed`                             | Hôte inconnu ou clé changée, sans confirmation possible                          | Vérifier l'empreinte, l'enregistrer        |
| `Connection refused`                                       | `sshd` arrêté ou mauvais port                                                    | `systemctl status ssh`                     |
| `Connection timed out`                                     | Mauvaise adresse ou pare-feu                                                     | Vérifier l'adresse, ouvrir le port         |
| `Connection closed by …` ou `reset by …` dès le début      | Adresse bloquée après des échecs répétés (`ssh -v` : `Not allowed at this time`) | Attendre, ou exempter le réseau            |
| `Unable to negotiate … no matching …`                      | Serveur trop ancien (`ssh-rsa`, SHA-1)                                           | Voir `vieux-switch` plus haut              |
| `Could not open a connection to your authentication agent` | Aucun agent dans ce shell                                                        | `eval "$(ssh-agent -s)"`                   |
| `cannot listen to port: 8080`                              | Port local déjà utilisé (`-L`, `-D`)                                             | Choisir un autre port                      |
| `remote port forwarding failed for listen port 9000`       | Port pris ou interdit sur le serveur (`-R`)                                      | Changer de port, lire le journal           |
| `open failed: connect failed: Connection refused`          | Tunnel ouvert, mais rien n'écoute à l'arrivée                                    | Vérifier la cible depuis le serveur        |
| `open failed: administratively prohibited`                 | Tunnel interdit par le serveur                                                   | `AllowTcpForwarding`, `permitopen`         |
| `Timeout, server … not responding`                         | Réseau coupé, détecté par `ServerAliveInterval`                                  | Se reconnecter, utiliser `tmux`            |

OpenSSH 10.0 a supprimé les clés DSA et négocie par défaut l'échange post-quantique `mlkem768x25519-sha256` (depuis la 9.0 : `sntrup761x25519-sha512`). `ssh-rsa` (SHA-1) est désactivé depuis la 8.8, mais les clés RSA restent valables avec SHA-2.

---

## 💡 Astuces

| Commande                                                      | Description                                                                   |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ssh -O check serveur`                                        | Multiplexage : vérifie la connexion partagée (`-O exit` : la ferme)           |
| `ssh -O forward -L 8080:localhost:80 serveur`                 | Ajoute un tunnel à la connexion partagée (`-O cancel` : le retire)            |
| `ssh serveur 'bash -s -- arg1 arg2' < script.sh`              | Exécute sur le serveur un script local, avec arguments                        |
| `while read -r h; do ssh -n "$h" uptime; done < serveurs.txt` | Boucle sur une liste (sans `-n`, ssh avale la suite du fichier)               |
| `ssh -o BatchMode=yes -o ConnectTimeout=5 serveur true`       | Teste l'accès dans un script, sans jamais poser de question                   |
| `ssh -t serveur tmux new -A -s travail`                       | Ouvre ou reprend une session qui survit aux coupures (voir [tmux](./tmux.md)) |

### 🔧 Git via SSH

```bash
# Teste la connexion à GitHub (port 22 bloqué : HostName ssh.github.com et Port 443)
ssh -T git@github.com
# Clé dédiée à un dépôt : au clonage, puis dans le dépôt (-S none : la connexion partagée garderait l'autre clé)
GIT_SSH_COMMAND='ssh -S none -i ~/.ssh/id_ed25519_pro -o IdentitiesOnly=yes' git clone git@github.com:alice/projet.git
git config core.sshCommand 'ssh -S none -i ~/.ssh/id_ed25519_pro -o IdentitiesOnly=yes'
```

---

## 📚 Ressources Utiles

- [Pages de manuel OpenSSH](https://www.openssh.org/manual.html) et [notes de version](https://www.openssh.org/releasenotes.html)
- [ssh_config(5)](https://manpages.debian.org/trixie/openssh-client/ssh_config.5.en.html) et [sshd_config(5)](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html), versions de Debian 13
- [Options pour serveurs anciens](https://www.openssh.org/legacy.html) et [cryptographie post-quantique](https://www.openssh.org/pq.html)
- [Guide ANSSI pour un usage sécurisé d'OpenSSH](https://messervices.cyber.gouv.fr/documents-guides/NT_OpenSSH.pdf) (ancien : algorithmes à actualiser)
- [Clés SSH sur GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) et [SSH par le port 443](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port)
- Particularités Debian : `/usr/share/doc/openssh-client/README.Debian.gz` et `NEWS.Debian.gz`
- Services, journaux et paquets : fiches [Debian](./debian.md) et [APT](./apt.md)

---

## 🎯 Commandes les Plus Utilisées

```bash
ssh-keygen -t ed25519 -C "alice@portable"            # crée une clé
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@serveur   # l'installe sur un serveur
ssh alice@serveur                                    # se connecte
ssh -J bastion serveur                               # passe par un rebond
scp rapport.pdf serveur:                             # copie un fichier
rsync -avz site/ serveur:/srv/www/                   # synchronise un dossier
ssh -S none -N -L 8080:localhost:80 serveur          # ouvre un tunnel
ssh-keygen -R serveur                                # oublie une clé d'hôte changée
```

---

> *Version de référence : OpenSSH 10.0p1 (Debian 13 « trixie »)* 🔐
