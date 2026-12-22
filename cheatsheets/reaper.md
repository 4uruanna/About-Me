# 🎧 REAPER Cheatsheet

> *REAPER 7 au quotidien : enregistrement, édition, comping, mixage, MIDI, rendu et personnalisation*

---

## 📋 Table des Matières

- [🆕 REAPER en Bref](#-reaper-en-bref)
- [🎤 Transport et Enregistrement](#-transport-et-enregistrement)
- [🔍 Navigation et Zoom](#-navigation-et-zoom)
- [👥 Pistes](#-pistes)
- [🔧 Édition des Items](#-édition-des-items)
- [📏 Sélection Temporelle, Boucle et Grille](#-sélection-temporelle-boucle-et-grille)
- [📍 Marqueurs et Régions](#-marqueurs-et-régions)
- [🎬 Prises et Comping](#-prises-et-comping)
- [🔌 Effets et Routage](#-effets-et-routage)
- [📈 Enveloppes et Automation](#-enveloppes-et-automation)
- [🎹 Éditeur MIDI](#-éditeur-midi)
- [🐭 Souris et Modificateurs](#-souris-et-modificateurs)
- [💾 Projet et Rendu](#-projet-et-rendu)
- [🧰 Personnalisation](#-personnalisation)
- [📁 Fichiers et Extensions](#-fichiers-et-extensions)
- [💡 Astuces](#-astuces)
- [📚 Ressources Utiles](#-ressources-utiles)
- [🎯 Raccourcis les Plus Utilisés](#-raccourcis-les-plus-utilisés)

---

## 🆕 REAPER en Bref

| Élément      | Détail                                                                                          |
| ------------ | ----------------------------------------------------------------------------------------------- |
| Version      | 7.86, publiée par Cockos le 13 novembre 2026                                                    |
| Systèmes     | Windows XP à 11, macOS 10.5 à 26 (Intel et ARM), Linux (x86_64, i686, armv7l, aarch64)          |
| Évaluation   | 60 jours, sans limitation de fonctions                                                          |
| Licence      | 60 $ (usage personnel, école, association ou revenu brut ≤ 20 000 $ US/an), sinon 225 $         |
| Mises à jour | Gratuites jusqu'à la 8.99 ; la licence vaut sur tous ses ordinateurs, un seul utilisé à la fois |

### 🔑 Touches et Raccourcis

Touches d'origine sous Windows et Linux, nommées en anglais comme l'interface (`Num` : pavé numérique). La liste d'actions (Action List) montre les raccourcis réellement actifs.

| Windows et Linux | `Ctrl` | `Alt` | `Win`     | `Shift` | `F11` (plein écran) |
| ---------------- | ------ | ----- | --------- | ------- | ------------------- |
| macOS            | `Cmd`  | `Opt` | `Control` | `Shift` | `Cmd+F11`           |

- `?` ouvre la liste d'actions : « Find shortcut… » montre l'action d'une touche, « Add… » attribue une touche, « Key map… » exporte, importe ou réinitialise l'ensemble.
- `Shift+F1` affiche dans le navigateur tous les raccourcis et gestes de souris actifs.
- `[`, `]`, `` ` `` et `~` supposent un clavier américain : en AZERTY, mieux vaut les réaffecter.

---

## 🎤 Transport et Enregistrement

| Raccourci ou geste                       | Action                                                       |
| ---------------------------------------- | ------------------------------------------------------------ |
| `Space` / `Enter`                        | Lance ou arrête la lecture / la met en pause ou la reprend   |
| `Ctrl+R`                                 | Lance ou arrête l'enregistrement                             |
| `R`                                      | Active ou désactive la boucle                                |
| `W` ou `Home` / `End`                    | Va au début / à la fin du projet                             |
| `Ctrl+←` / `Ctrl+→`                      | Recule / avance un peu                                       |
| `Alt+Space`                              | Lit en sautant la sélection temporelle                       |
| Glisser le triangle du curseur d'édition | Fait entendre le passage survolé, plus lentement avec `Ctrl` |

### 🎵 Enregistrer une Piste

1. Armer la piste avec son bouton d'enregistrement.
2. Clic droit sur ce bouton : choisir l'entrée (mono, stéréo ou MIDI) et activer « Monitor Input » pour s'entendre.
3. `Ctrl+R` démarre l'enregistrement, `Space` l'arrête.

- **Zone enregistrée** (menu Options) : partout avec « Record mode: Normal », dans la sélection temporelle avec « time selection auto punch », sur les items choisis avec « auto punch selected items ».
- **Son déjà présent** (Options > Overlapping recording behavior) : crée des prises (par défaut), rogne l'ancien comme une bande, ou ajoute des lanes (voir [Comping](#-prises-et-comping)).
- **Prises en boucle** : décocher Options > Loop points linked to time selection, choisir « time selection auto punch », sélectionner le passage, glisser sur la règle une boucle plus large, puis l'activer (`R`). Chaque passage ajoute une prise.
- **Métronome** : bouton de la barre d'outils (clic droit : réglages, décompte et pré-roll). Cliquer en rythme sur le bouton BPM règle le tempo.
- **Carte son** : Preferences > Audio > Device. Un bloc audio (block size) plus petit réduit la latence, mais charge le processeur.

---

## 🔍 Navigation et Zoom

| Raccourci                               | Action                                                       |
| --------------------------------------- | ------------------------------------------------------------ |
| `+` / `-`, `↑` / `↓` ou molette         | Zoome horizontalement                                        |
| `PageUp` / `PageDown` ou `Ctrl+molette` | Zoome verticalement                                          |
| `Alt+←` / `Alt+→` ou `Alt+molette`      | Fait défiler horizontalement                                 |
| `Alt+↑` / `Alt+↓` ou `Ctrl+Alt+molette` | Fait défiler verticalement                                   |
| `Ctrl+PageUp` / `Ctrl+PageDown`         | Zoome sur la sélection temporelle / montre tout le projet    |
| `Shift+↑` / `Shift+↓`                   | Agrandit / réduit l'affichage des formes d'onde              |
| `Ctrl+Shift+molette`                    | Change la hauteur des pistes sélectionnées                   |
| `` ` `` / `~`                           | Réduit / agrandit toutes les pistes                          |
| `←` / `→`                               | Déplace le curseur d'un pixel                                |
| `Tab` / `Shift+Tab`                     | Va à l'attaque (transitoire) suivante / précédente de l'item |
| `Ctrl+[` / `Ctrl+]`                     | Va au bord gauche / droit de l'item                          |
| `Ctrl+J`                                | Va à un temps, à un marqueur (`m12`) ou à une région (`r2`)  |

### 🧭 Fenêtres et Vues

| Raccourci                     | Action                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| `Ctrl+M` / `Alt+R`            | Affiche la table de mixage (Mixer) / la matrice de routage                                       |
| `Ctrl+Alt+M` / `Ctrl+Alt+T`   | Affiche la piste master / la barre de transport                                                  |
| `Ctrl+Alt+X`                  | Affiche le Media Explorer, pour écouter et importer (aussi : touche `Insert` ou glisser-déposer) |
| `Ctrl+Shift+M` / `Ctrl+Alt+P` | Affiche le Track Manager / la charge processeur des effets, piste par piste                      |
| `F4` à `F6` / `F7` à `F9`     | Rappelle une vue de pistes / une disposition de fenêtres (avec `Shift` : l'enregistre)           |
| `Ctrl+P` / `Alt+Enter`        | Ouvre les préférences / les réglages du projet                                                   |

---

## 👥 Pistes

| Raccourci                   | Action                                                                       |
| --------------------------- | ---------------------------------------------------------------------------- |
| `Ctrl+T`                    | Crée une piste (ou double-clic dans la zone vide du panneau)                 |
| `Delete`                    | Supprime les pistes et leurs items (cliquer d'abord près du numéro de piste) |
| Double-clic sur le nom      | Renomme la piste                                                             |
| `Ctrl+Alt+↑` / `Ctrl+Alt+↓` | Va à la piste précédente / suivante                                          |
| `Ctrl+↑` / `Ctrl+↓`         | Monte / baisse le volume de la piste                                         |
| `Alt+M`                     | Rend muets les pistes ou les items sélectionnés, selon le focus              |
| `Shift+G` / `Ctrl+Alt+G`    | Ouvre les réglages de groupe / la matrice des groupes                        |

### 🔇 Boutons M et S

| Clic avec  | Mute (M)                                     | Solo (S)                                      |
| ---------- | -------------------------------------------- | --------------------------------------------- |
| `Shift`    | Agit sur cette piste seule                   | Agit sur cette piste seule                    |
| `Ctrl`     | Annule tous les mutes                        | Annule tous les solos                         |
| `Alt`      | Fait entendre la sélection, coupe les autres | Met en solo sans les envois                   |
| `Ctrl+Alt` | Coupe la sélection, fait entendre les autres | Met en solo exclusif, retire les autres solos |

- **Dossier (bus)** : un clic sur le bouton `+` d'une piste en fait un dossier, deux clics sur celui de la dernière piste enfant le ferment. Les pistes enfants sortent alors par le dossier, et non plus directement par le master.
- **Groupe** : maintenir `Shift` pendant un réglage ignore le groupe.
- **VCA** : le volume de la piste meneuse s'ajoute en dB à celui des suiveuses, sans bouger leurs faders.
- **Modèle** : Track > Save tracks as track template, puis Track > Insert track from template.

---

## 🔧 Édition des Items

| Raccourci                       | Action                                                                                 |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| `S` / `Shift+S`                 | Scinde les items au curseur / aux bornes de la sélection temporelle                    |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V`  | Copie / coupe / colle les items entiers                                                |
| `Ctrl+Shift+C` / `Ctrl+Shift+X` | Copie / coupe la partie située dans la sélection temporelle                            |
| `Ctrl+D` / `Ctrl+Shift+D`       | Duplique les items / la partie située dans la sélection temporelle                     |
| `Delete` / `Ctrl+Delete`        | Supprime les items / la partie située dans la sélection temporelle                     |
| `Ctrl+Shift+G`                  | Fusionne les items dans un nouveau fichier (glue), sans effacer les originaux          |
| `X` / `Alt+X`                   | Crée un fondu enchaîné dans la sélection temporelle / active ou coupe l'auto-crossfade |
| `Ctrl+Z` / `Ctrl+Shift+Z`       | Annule / rétablit                                                                      |

> ⚠️ **Attention** : sans item sélectionné, `S` scinde tous les items au curseur (réglage dans Preferences > Editing Behavior).

### 🧩 Grouper, Déplacer, Traiter

| Raccourci                             | Action                                                                               |
| ------------------------------------- | ------------------------------------------------------------------------------------ |
| `Ctrl+A`                              | Sélectionne tout, selon le focus : items, pistes ou points d'enveloppe               |
| `G` / `U` / `Ctrl+G`                  | Groupe / dégroupe les items / sélectionne tout le groupe                             |
| `L` / `Shift+L`                       | Active le verrouillage / choisit ce qu'il protège                                    |
| `Alt+P`                               | Change de mode ripple (la suite se décale) : désactivé, par piste, toutes les pistes |
| `Num 4` / `Num 6` / `Num 8` / `Num 2` | Déplace les items à gauche / à droite / en haut / en bas                             |
| `Num 1` / `Num 3`                     | Décale le contenu à gauche / à droite, sans bouger l'item                            |
| `F2`                                  | Ouvre les propriétés : vitesse, hauteur, inversion…                                  |
| `D`                                   | Ouvre la découpe automatique (Dynamic split)                                         |
| `Shift+9` / `Shift+0`                 | Baisse / monte la hauteur d'un demi-ton                                              |
| `Ctrl+Shift+N` / `Shift+N`            | Normalise les items / plusieurs items avec un gain commun                            |

- **Menu contextuel** : Item processing > Normalize items (Peak/RMS/LUFS) vise un niveau précis, Item processing > Reverse items as new take ajoute une prise inversée, Heal splits in items recolle un item scindé.

---

## 📏 Sélection Temporelle, Boucle et Grille

| Raccourci ou geste         | Action                                                             |
| -------------------------- | ------------------------------------------------------------------ |
| Glisser dans une zone vide | Crée une sélection temporelle (au clavier : `Shift+←` / `Shift+→`) |
| Glisser sur la règle       | Crée une boucle                                                    |
| `Esc`                      | Efface la sélection et la boucle                                   |
| `Alt+S` / `Alt+G`          | Active ou coupe l'aimantation (snap) / affiche ou masque la grille |
| `Alt+L`                    | Ouvre les réglages d'aimantation et de grille                      |

- **Supprimer le passage** : clic droit > Remove contents of selection (moving later items), la suite se décale.
- **Insérer un vide** : Insert > Empty space at time selection.
- **Ne garder que le passage** : clic droit sur la règle > Crop project to selection.

---

## 📍 Marqueurs et Régions

| Raccourci ou geste                                        | Action                                                                        |
| --------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `M` / `Shift+M`                                           | Pose un marqueur / le pose et le nomme                                        |
| `Shift+R`                                                 | Crée une région à partir de la sélection temporelle                           |
| `1` à `9`, `0`                                            | Va au marqueur 1 à 10 (avec `Ctrl` : le pose ou le déplace au curseur)        |
| `[` / `]`                                                 | Va au marqueur précédent / suivant                                            |
| `Ctrl+Alt+Shift+R`                                        | Affiche le Region/Marker Manager                                              |
| `Shift+glisser` / `Alt+glisser` dans une lane de la règle | Ajoute un marqueur / dessine une région                                       |
| `Alt+clic` sur un marqueur ou une région                  | Le supprime                                                                   |
| Glisser / `Ctrl+glisser` une région                       | La déplace / la copie avec son contenu (avec `Alt` en plus : sans le contenu) |

---

## 🎬 Prises et Comping

| Raccourci ou menu                                   | Action                                                 |
| --------------------------------------------------- | ------------------------------------------------------ |
| `T` / `Shift+T`                                     | Active la prise suivante / précédente                  |
| `Ctrl+L`                                            | Affiche toutes les prises ou seulement la prise active |
| `Alt+Shift+T`                                       | Supprime toutes les prises sauf la prise active        |
| Clic droit > Take > Explode all takes to new tracks | Copie chaque prise sur sa propre piste                 |

### 🎼 Comping par Lanes (REAPER 7)

Une lane est une voie à l'intérieur d'une piste, qui reçoit une passe d'enregistrement. Le comping assemble les meilleurs passages de plusieurs lanes.

1. Clic droit sur le panneau de la piste > Fixed item lanes.
2. Options > Overlapping recording behavior > Add lanes (new lanes play exclusively), puis enregistrer plusieurs passes.
3. Clic droit sur le panneau des lanes > Comping > Comp into new empty lane : ajoute la lane de comp `C1`.
4. Glisser dans une lane source : le passage rejoint le comp, les originaux restent intacts.

| Geste                                     | Action                                              |
| ----------------------------------------- | --------------------------------------------------- |
| Clic sur une zone de comp                 | Prend le passage dans la lane située sous la souris |
| `Ctrl+Alt+clic` / `Alt+clic` sur une zone | Supprime la zone seule / la zone et son item        |
| Clic / `Ctrl+clic` sur un bouton de lane  | Joue cette lane seule / l'ajoute ou la retire       |
| Double-clic sur un bouton de lane         | Active ou désactive le comping dans cette lane      |

> ⚠️ **Attention** : `Alt+double-clic` sur un bouton de lane supprime la lane et ses items.

---

## 🔌 Effets et Routage

| Raccourci ou geste                                     | Action                                                              |
| ------------------------------------------------------ | ------------------------------------------------------------------- |
| Clic sur le bouton FX / `Shift+E`                      | Ouvre les effets de la piste / de l'item sélectionné (prise active) |
| `Shift+F`                                              | Ouvre le navigateur d'effets                                        |
| `Shift+clic` / `Ctrl+Shift+clic` sur un effet          | Le contourne (bypass) / le met hors ligne (offline)                 |
| `Ctrl+glisser` / `Alt+glisser` un effet vers une piste | Le copie / le déplace                                               |
| `Alt+clic` sur un effet                                | Le retire de la chaîne                                              |

> ⚠️ **Attention** : `Alt+clic` sur le bouton FX d'une piste retire toute sa chaîne d'effets.

- **En parallèle** : clic droit sur un effet > Run selected FX in parallel with previous FX.
- **Regrouper des effets** : les sélectionner, puis clic droit > Move FX to container.
- **Input FX** : traite le son à l'enregistrement, de façon définitive.
- **Monitoring FX** (`Shift+clic` sur le bouton FX du master) : pour l'écoute seulement, jamais dans les rendus.
- **Gel** : clic droit sur la piste > Render/freeze tracks la convertit en audio, Unfreeze tracks la rétablit.
- **Effets fournis** : ReaEQ (égaliseur), ReaComp (compresseur), ReaXComp (multibande), ReaGate (porte), ReaLimit (limiteur), ReaDelay (délai), ReaVerb (réverbération à convolution), ReaFIR (réduction de bruit en mode Subtract).
- **Formats acceptés** : VST2, VST3, CLAP, LV2 et JSFX partout, AU sous macOS, DX sous Windows.
- **Plug-in VST introuvable** : dans Preferences > Plug-ins > VST, ajouter son dossier par « Edit path list… » puis « Add path… », et cliquer sur « Re-scan ».

### 🔗 Envoi et Sidechain

Glisser le bouton Route d'une piste sur une autre crée un envoi, post-fader par défaut. Pour un sidechain :

1. Clic droit sur le fader de volume de la piste à compresser : la passer à 4 canaux.
2. Créer un envoi depuis la piste qui commande, des canaux 1/2 vers les canaux 3/4.
3. Dans ReaComp, choisir Detector input : Auxiliary Input L+R (départ conseillé : seuil -15 dB, ratio 4:1).

---

## 📈 Enveloppes et Automation

| Raccourci ou geste                                  | Action                                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `V` / `P`                                           | Affiche ou masque l'enveloppe de volume / de panoramique                              |
| `Shift+clic` / `Alt+clic` sur l'enveloppe           | Ajoute / supprime un point                                                            |
| Double-clic sur un point                            | Le remet à sa valeur par défaut                                                       |
| `Ctrl+glisser`                                      | Dessine l'enveloppe à main levée                                                      |
| `Alt+glisser` un segment                            | Règle sa courbure                                                                     |
| `Ctrl+Alt+glisser` / `Shift+glisser` un point       | Règle finement sa valeur / le déplace sans aimantation                                |
| Clic droit > Automation items > New automation item | Fait de la sélection temporelle un bloc réutilisable (tirer son bord répète sa forme) |

| Mode (clic droit sur le bouton Envelope) | Effet                                                        |
| ---------------------------------------- | ------------------------------------------------------------ |
| Trim/Read                                | Applique les enveloppes, sans bouger les commandes à l'écran |
| Read                                     | Applique les enveloppes et fait bouger les commandes         |
| Touch                                    | Écrit tant que la commande est tenue                         |
| Latch                                    | Écrit du premier réglage jusqu'à l'arrêt de la lecture       |
| Latch Preview                            | Fait essayer des réglages, écrits seulement par une action   |
| Write                                    | Écrit en continu pendant la lecture                          |

> ⚠️ **Attention** : Write écrase les enveloppes armées. Revenir en Read ou Trim/Read après chaque passe d'écriture.

---

## 🎹 Éditeur MIDI

| Raccourci ou menu                        | Action                                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------------------- |
| Insert > Virtual instrument on new track | Crée une piste armée avec son instrument, qui donne un son aux notes MIDI          |
| Insert > New MIDI Item                   | Crée un item MIDI vide sur la piste                                                |
| `Ctrl+Alt+E` ou double-clic / `E`        | Ouvre l'item dans l'éditeur MIDI / dans l'éditeur en ligne, sur la piste           |
| `Alt+1` / `Alt+2` / `Alt+3` / `Alt+4`    | Affiche piano roll / notes nommées / liste d'événements / partition                |
| `I` / `Insert`                           | Insère une note au curseur d'édition / sous la souris                              |
| `Ctrl+↑` / `Ctrl+↓`                      | Transpose d'un demi-ton (`Alt+Num 8` / `Alt+Num 2` : d'une octave)                 |
| `Ctrl+←` / `Ctrl+→`                      | Décale d'une unité de grille                                                       |
| `S` / `Q`                                | Scinde les notes au curseur / ouvre la quantification (retour : Edit > Unquantize) |
| `Alt+M` / `Ctrl+F2`                      | Rend les notes muettes / ouvre leurs propriétés (hauteur, vélocité, durée…)        |
| `Alt+B` / `F3`                           | Affiche le clavier MIDI virtuel / coupe les notes bloquées                         |

| Geste          | Dans le vide               | Sur une note                               |
| -------------- | -------------------------- | ------------------------------------------ |
| Glisser        | Dessine une note           | La déplace (par le bord : change sa durée) |
| Double-clic    | Insère une note            | La supprime                                |
| `Ctrl+glisser` | Copie la sélection         | La copie                                   |
| `Alt+glisser`  | Efface les notes survolées | Règle sa vélocité, vers le haut ou le bas  |

- **Autres gestes** : `Shift+Alt+glisser` dans le vide peint une série de notes, clic droit et glisser les sélectionne.
- **Saisie pas à pas** : Options > Use all MIDI inputs for step recording, puis jouer les notes une par une.

---

## 🐭 Souris et Modificateurs

| Geste dans l'arrangement                                  | Action                                                                     |
| --------------------------------------------------------- | -------------------------------------------------------------------------- |
| Glisser / `Ctrl+glisser` un item                          | Le déplace / le copie (avec `Shift` : sans aimantation)                    |
| `Alt+glisser` un item                                     | Fait glisser le son à l'intérieur, sans bouger l'item                      |
| Glisser / `Alt+glisser` le bord d'un item                 | Rogne ou rallonge l'item / étire ou comprime le son                        |
| Glisser un coin supérieur d'un item                       | Règle son fondu d'entrée ou de sortie                                      |
| Glisser le bord supérieur d'un item vers le bas           | Baisse son volume                                                          |
| `Ctrl+clic` / `Alt+clic` sur un fondu                     | Change sa forme / le supprime                                              |
| Clic droit et glisser                                     | Sélectionne les items encadrés (avec `Ctrl+Alt` : zoome)                   |
| Double-clic / `Ctrl+glisser` / `Alt+glisser` sur un fader | Le remet à 0 dB / le règle finement / provisoirement, jusqu'au relâchement |

### ⚡ Razor Edit

| Geste                                             | Action                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------- |
| `Alt` + clic droit et glisser                     | Trace une zone sur une ou plusieurs pistes (avec `Shift` : en ajoute une) |
| Glisser / `Ctrl+glisser` la zone                  | Déplace / copie son contenu                                               |
| `Shift+clic` / `Shift+Ctrl+Alt+clic` dans la zone | Scinde les items à ses bords / supprime son contenu                       |
| `Alt+clic` / `Shift+Alt+clic` dans la zone        | Désélectionne cette zone / toutes les zones                               |

Tous ces gestes se changent dans Preferences > Editing Behavior > Mouse Modifiers, contexte par contexte.

---

## 💾 Projet et Rendu

| Raccourci                         | Action                                                             |
| --------------------------------- | ------------------------------------------------------------------ |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S`    | Crée / ouvre / enregistre un projet                                |
| `Ctrl+Alt+S` / `Ctrl+Alt+Shift+S` | Enregistre sous un autre nom / dans une nouvelle version numérotée |
| `Ctrl+Alt+N` / `Ctrl+F4`          | Ouvre / ferme un onglet de projet                                  |
| `Ctrl+Alt+R`                      | Ouvre la fenêtre de rendu (Render)                                 |

- **Sauvegardes automatiques** : l'enregistrement à intervalle régulier est désactivé après l'installation, à activer dans Preferences > Project > Backups.
- **Projet autonome** : dans « Save project as », cocher « Create subdirectory for project » et « Copy all media into project directory ».

> ⚠️ **Attention** : File > Clean current project directory liste aussi les fichiers des autres projets du dossier. Garder un dossier par projet.

### 📤 Fenêtre Render

| Réglage                           | Usage                                                                              |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| Source                            | Master mix, pistes sélectionnées (stems), items, matrice de régions ou zones Razor |
| Bounds                            | Projet entier, sélection temporelle, régions, marqueurs ou plage libre             |
| Tail                              | Prolonge le rendu pour ne pas couper réverbérations et délais                      |
| Primary / Secondary output format | Produit deux formats en un rendu, par exemple WAV et MP3                           |
| Postprocess                       | Normalise (LUFS-I, True peak, RMS-I…), limite, ajoute des fondus                   |
| Dry run                           | Mesure le niveau sonore sans écrire de fichier                                     |
| Queue… > Add to render queue      | Fige le projet dans la file : après une modification, le retirer puis le rajouter  |

- **Bornes nommées** : les marqueurs `=START` et `=END` délimitent le rendu du projet entier.
- **Jokers du nom de fichier** : `$project`, `$track`, `$tracknumber`, `$region`, `$item`, et `$filenumber[01]` pour numéroter 01, 02… Un `/` (macOS) ou un `\` (Windows) entre deux jokers crée un sous-dossier.

```bash
# Sous macOS, remplacer reaper par /Applications/REAPER.app/Contents/MacOS/REAPER
reaper -renderproject projet.rpp        # rend le projet, puis quitte
reaper -nonewinst voix.wav script.lua   # insère le média et lance le script dans l'instance ouverte
reaper -h                               # affiche l'aide des options
```

---

## 🧰 Personnalisation

- **Action personnalisée** : Action List > New action… > New custom action, puis glisser les actions à enchaîner. Exemple, scinder sous la souris : View: Move edit cursor to mouse cursor, Item: Select item under mouse cursor, Item: Split items at edit cursor (no change selection).
- **Thèmes et menus** : Options > Themes > Theme adjuster/Color controls, Options > Customize menus/toolbars.
- **Dossier de ressources** : `%APPDATA%\REAPER` (Windows), `~/Library/Application Support/REAPER` (macOS), `~/.config/REAPER` (Linux). Il s'ouvre par Options > Show REAPER resource path…
- **Script (ReaScript)** : créé ou chargé depuis la liste d'actions. Lua et EEL2 sont intégrés, Python s'installe à part.

```lua
-- Numérote les pistes sélectionnées : « 01 Voix », « 02 Basse »…
reaper.Undo_BeginBlock()
for i = 0, reaper.CountSelectedTracks(0) - 1 do
  local piste = reaper.GetSelectedTrack(0, i)
  local _, nom = reaper.GetSetMediaTrackInfo_String(piste, "P_NAME", "", false)
  reaper.GetSetMediaTrackInfo_String(piste, "P_NAME", string.format("%02d %s", i + 1, nom), true)
end
reaper.Undo_EndBlock("Numéroter les pistes", -1)
```

### 📦 SWS et ReaPack

- [**SWS/S&M**](https://sws-extension.org/) 2.14.0 : ajoute de nombreuses actions. À partir de REAPER 7.86, déposer son `.ReaperPkg`, commun à tous les systèmes, sur la fenêtre de REAPER, puis redémarrer. Le même site garde les installateurs par système pour les versions plus anciennes.
- [**ReaPack**](https://reapack.com/user-guide) 1.2.6 : installe et met à jour scripts, effets et extensions (menu Extensions > ReaPack). Importer son `.ReaperPkg` par l'action « File: Import configuration/package… » (REAPER 7.86), ou copier son fichier dans `UserPlugins`, puis redémarrer.
- **Dépôts ReaPack** : Extensions > ReaPack > Import repositories, avec des dépôts de confiance seulement.
- **macOS** : une extension bloquée au premier lancement s'autorise dans Réglages Système > Confidentialité et sécurité.

---

## 📁 Fichiers et Extensions

| Extension                                | Contenu                                                                                  |
| ---------------------------------------- | ---------------------------------------------------------------------------------------- |
| `.RPP`                                   | Projet, au format texte                                                                  |
| `.RPP-bak` / `.RPP-UNDO`                 | Version précédente du projet / historique d'annulation, si l'option est active           |
| `.reapeaks`                              | Dessin de la forme d'onde, créé à côté du fichier audio                                  |
| `.RTrackTemplate` / `.RfxChain` / `.RPL` | Modèle de piste / chaîne d'effets / préréglages d'un effet                               |
| `.ReaperThemeZip` / `.ReaperPkg`         | Thème, à déposer dans l'arrangement / paquet de scripts, d'effets ou d'extensions (7.86) |
| `.ReaperKeyMap` / `.ReaperMenuSet`       | Raccourcis exportés / menus et barres d'outils                                           |
| `.ReaperConfigZip`                       | Configuration : Preferences > General > Export configuration                             |

---

## 💡 Astuces

- **Projet qui plante** : dans la boîte d'ouverture, cocher « Open with FX offline (recovery mode) ».
- **Remonter le temps** : `Ctrl+Alt+Z` ouvre l'historique, un double-clic sur une ligne ramène le projet à cet état.
- **Effet favori au clavier** : navigateur d'effets, clic droit sur l'effet > Create shortcut.
- **Installer sous Linux** : extraire `reaper786_linux_x86_64.tar.xz`, puis lancer `./install-reaper.sh` dans le dossier obtenu.
- **Linux, `Alt+glisser` déplace la fenêtre** : changer cette touche dans le gestionnaire de fenêtres (Xfce : Window Manager Tweaks > Accessibility).
- **Linux avec PipeWire** : `pw-jack reaper` relie REAPER à PipeWire par l'interface JACK, à choisir dans Preferences > Audio > Device (paquet `pipewire-jack` sous Debian).

---

## 📚 Ressources Utiles

- [**Guide de l'utilisateur**](https://www.reaper.fm/userguide.php) - PDF à jour de la 7.86, aussi en [version HTML](https://dlx.reaper.fm/userguide/html/)
- [**Quick Start**](https://www.reaper.fm/guides/REAPER%20Quick%20Start.pdf) - 75 tâches courantes en PDF
- [**Nouveautés de REAPER 7**](https://dlx.reaper.fm/userguide/WhatsNewReaper7Summary_r2.pdf) et [**journal des versions**](https://www.reaper.fm/whatsnew.txt)
- [**Tutoriels vidéo**](https://www.reaper.fm/videos.php) et [**forum Cockos**](https://forum.cockos.com)
- [**API ReaScript**](https://www.reaper.fm/sdk/reascript/reascripthelp.html) et [**programmation JSFX**](https://www.reaper.fm/sdk/js/js.php)
- [**Packs de langue**](https://www.reaper.fm/langpack/) (dont le français) et [**REAPER Stash**](https://stash.reaper.fm) - Partages de la communauté

---

## 🎯 Raccourcis les Plus Utilisés

```text
?               cherche une action ou un raccourci
Space           lance ou arrête la lecture
Ctrl+R          enregistre
Ctrl+T          crée une piste
S               scinde au curseur
Ctrl+D          duplique
T               passe à la prise suivante
M               pose un marqueur
Shift+F         ouvre le navigateur d'effets
Ctrl+M          affiche la table de mixage
Ctrl+Z          annule
Ctrl+Alt+R      ouvre la fenêtre de rendu
```

---

> *Version de référence : REAPER 7.86 (13 novembre 2026), touches d'origine de Windows et Linux*
