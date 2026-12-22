# 🎨 UX/UI Cheatsheet

> *Critères ergonomiques de Christian Bastien et Dominique Scapin (INRIA, rapport technique n° 156, 1993) pour concevoir et évaluer une interface*

---

## 📋 Table des Matières

- [💡 L'Essentiel](#-lessentiel)
- [📌 Vue d'Ensemble](#-vue-densemble)
- [🧭 1. Guidage](#-1-guidage)
- [🧠 2. Charge de Travail](#-2-charge-de-travail)
- [🔑 3. Contrôle Explicite](#-3-contrôle-explicite)
- [👥 4. Adaptabilité](#-4-adaptabilité)
- [🚨 5. Gestion des Erreurs](#-5-gestion-des-erreurs)
- [🧩 6. Homogénéité / Cohérence](#-6-homogénéité--cohérence)
- [💬 7. Signifiance des Codes et Dénominations](#-7-signifiance-des-codes-et-dénominations)
- [🌍 8. Compatibilité](#-8-compatibilité)
- [🔍 Critères Faciles à Confondre](#-critères-faciles-à-confondre)
- [📝 Grille d'Évaluation](#-grille-dévaluation)
- [✅ Checklist Rapide](#-checklist-rapide)
- [🔗 Correspondances](#-correspondances)
- [📏 Repères Chiffrés](#-repères-chiffrés)
- [📚 Ressources Utiles](#-ressources-utiles)
- [🎯 Questions les Plus Utilisées](#-questions-les-plus-utilisées)

---

## 💡 L'Essentiel

| Notion                          | Signification                                                                       |
| ------------------------------- | ----------------------------------------------------------------------------------- |
| **UX** (expérience utilisateur) | Tous les aspects de l'interaction avec une entreprise, ses services et ses produits |
| **UI** (interface utilisateur)  | Composants et éléments visuels d'un produit : boutons, liens, champs, icônes        |

Une UI irréprochable peut donner une UX médiocre : une recherche parfaite dans un catalogue incomplet, par exemple (définitions du Nielsen Norman Group : [UX](https://www.nngroup.com/articles/definition-user-experience/), [UI](https://www.nngroup.com/articles/what-is-user-experience/)).

### Critères Ergonomiques

| Repère            | Détail                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------- |
| **Publication**   | Rapport technique INRIA n° 156, version 2.1 (mai 1993), puis article de revue en 1997       |
| **Origine**       | Plus de 800 recommandations d'ergonomie (selon C. Bastien), organisées par tri de cartes    |
| **Structure**     | 8 critères principaux, 18 critères élémentaires (ceux qui ne se subdivisent pas)            |
| **Usage**         | Inspecter une interface, nommer les problèmes, justifier les corrections                    |
| **Apport mesuré** | Étude pilote (1999) : 85,5 problèmes par évaluateur avec les critères, 56,5 sans (médianes) |

### Limites

- Une inspection ne remplace pas les tests utilisateurs : les problèmes propres à un métier peuvent lui échapper.
- Appliquer les critères prend plus de temps : 124 min contre 52,5 min sans (médianes, même étude, 17 évaluateurs en 3 groupes).
- Aucun critère n'est dédié à l'accessibilité ni à l'engagement : compléter avec les [WCAG](#-repères-chiffrés), règles d'accessibilité du W3C, et [ISO 9241-110](#-correspondances).

> 💡 Les définitions résument le rapport sans le citer mot à mot. Les exemples ✅ / ❌ transposent les critères aux interfaces actuelles et n'engagent pas les auteurs.

---

## 📌 Vue d'Ensemble

| N°    | Critère                                          | Question à se poser                                                                |
| ----- | ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| **1** | **Guidage**                                      |                                                                                    |
| 1.1   | Incitation                                       | Sait-on où l'on est, quoi faire et comment ?                                       |
| 1.2   | Groupement / distinction entre items             |                                                                                    |
| 1.2.1 | … par la localisation                            | Ce qui va ensemble est-il placé ensemble ?                                         |
| 1.2.2 | … par le format                                  | L'apparence distingue-t-elle ce qui est de nature différente ?                     |
| 1.3   | Feedback immédiat                                | Chaque action produit-elle une réponse rapide et claire ?                          |
| 1.4   | Lisibilité                                       | Le texte se lit-il sans effort ?                                                   |
| **2** | **Charge de travail**                            |                                                                                    |
| 2.1   | Brièveté                                         |                                                                                    |
| 2.1.1 | Concision                                        | Libellés et saisies sont-ils aussi courts que possible ?                           |
| 2.1.2 | Actions minimales                                | Peut-on atteindre le but en moins d'étapes ?                                       |
| 2.2   | Densité informationnelle                         | Tout ce qui est affiché sert-il à la tâche en cours ?                              |
| **3** | **Contrôle explicite**                           |                                                                                    |
| 3.1   | Actions explicites                               | Le système fait-il seulement ce qui est demandé, quand on le demande ?             |
| 3.2   | Contrôle utilisateur                             | Peut-on interrompre, annuler, reprendre ?                                          |
| **4** | **Adaptabilité**                                 |                                                                                    |
| 4.1   | Flexibilité                                      | Peut-on adapter l'interface et choisir sa façon de faire ?                         |
| 4.2   | Prise en compte de l'expérience de l'utilisateur | Le novice est-il guidé sans que l'expert soit freiné ?                             |
| **5** | **Gestion des erreurs**                          |                                                                                    |
| 5.1   | Protection contre les erreurs                    | L'erreur est-elle évitée, ou détectée avant ses conséquences ?                     |
| 5.2   | Qualité des messages d'erreur                    | Le message dit-il ce qui ne va pas et quoi faire ?                                 |
| 5.3   | Correction des erreurs                           | Peut-on corriger sans tout recommencer ?                                           |
| **6** | **Homogénéité / cohérence**                      | Un même contexte garde-t-il les mêmes termes, places et comportements ?            |
| **7** | **Signifiance des codes et dénominations**       | Le mot, l'icône ou le code évoque-t-il ce qu'il désigne ?                          |
| **8** | **Compatibilité**                                | L'interface suit-elle les habitudes, le vocabulaire et la tâche des utilisateurs ? |

---

## 🧭 1. Guidage

- **Définition** : moyens mis en œuvre pour conseiller, orienter, informer et conduire l'utilisateur.
- **Pourquoi** : savoir où l'on est, ce qui est possible et avec quel effet facilite l'apprentissage et limite les erreurs.

| Critère                                                | Définition                                                                            | Pourquoi                                                          |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **1.1 Incitation**                                     | Amène à agir ; fait connaître les choix possibles, l'état courant et l'aide           | Évite de mémoriser des commandes, facilite la navigation          |
| **1.2.1 Groupement / distinction par la localisation** | Place les éléments pour montrer s'ils appartiennent ou non à une même classe          | Des éléments rangés se repèrent et se retiennent mieux            |
| **1.2.2 Groupement / distinction par le format**       | Montre par l'aspect (format, couleur…) ce qui rapproche ou distingue les éléments     | Similitudes et différences visibles aident à comprendre les liens |
| **1.3 Feedback immédiat**                              | Répond au plus vite à chaque action et renseigne sur son résultat                     | Installe la confiance ; son absence déconcerte                    |
| **1.4 Lisibilité**                                     | Facilite la lecture : contraste, taille des lettres, espacements, longueur des lignes | Une présentation adaptée à la perception améliore la performance  |

| Critère | ✅ À faire                                               | ❌ À éviter                                                 |
| ------- | ------------------------------------------------------- | ---------------------------------------------------------- |
| 1.1     | Format affiché avant la saisie : « JJ/MM/AAAA »         | Format révélé par le message d'erreur                      |
| 1.1     | Libellé toujours visible, avec l'unité : « Poids (kg) » | `placeholder` seul, qui disparaît à la frappe              |
| 1.1     | Titre de page, fil d'Ariane, « Étape 2 sur 4 »          | Suite d'écrans sans titre ni progression                   |
| 1.2.1   | Libellé plus proche de son champ que des autres         | Espacement uniforme, libellé entre deux champs             |
| 1.2.1   | « Supprimer » à l'écart des actions courantes           | « Supprimer » collé à « Enregistrer »                      |
| 1.2.2   | Liens, boutons et texte visuellement distincts          | Texte souligné mais non cliquable                          |
| 1.2.2   | Statut signalé par une couleur, une icône et un mot     | Statut signalé par la couleur seule (WCAG 1.4.1)           |
| 1.3     | Bouton qui passe à « Envoi en cours… » dès le clic      | Rien ne change pendant l'appel réseau, on clique deux fois |
| 1.3     | Avancement chiffré : « 120 fichiers sur 300 »           | Animation d'attente sans fin                               |
| 1.4     | Casse normale, interligne aéré                          | Paragraphes entiers en capitales                           |
| 1.4     | Contraste net entre le texte et son fond                | Gris clair sur blanc, texte posé sur une photo             |

Contrastes minimaux et délais de réponse : voir [Repères Chiffrés](#-repères-chiffrés).

---

## 🧠 2. Charge de Travail

- **Définition** : éléments de l'interface qui réduisent la charge perceptive ou mnésique et rendent le dialogue plus efficace.
- **Pourquoi** : plus la charge de travail est élevée, plus le risque d'erreur augmente.
- **Brièveté (2.1)** : réunit la concision et les actions minimales.

| Critère                          | Définition                                                  | Pourquoi                                                                  |
| -------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| **2.1.1 Concision**              | Allège chaque élément lu ou saisi, pris séparément          | Mémoire à court terme limitée : des entrées courtes réduisent les erreurs |
| **2.1.2 Actions minimales**      | Limite le nombre d'étapes nécessaires pour atteindre un but | Des actions nombreuses et compliquées multiplient les erreurs             |
| **2.2 Densité informationnelle** | Allège l'ensemble des informations affichées                | Trop ou trop peu d'informations dégrade la performance                    |

| Critère | ✅ À faire                                                                                       | ❌ À éviter                                          |
| ------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 2.1.1   | « Exporter en CSV »                                                                             | « Cliquez ici pour lancer l'export de vos données » |
| 2.1.1   | Unité ou préfixe déjà affiché : « € », « +33 »                                                  | Unité à taper à chaque saisie                       |
| 2.1.2   | Ville proposée selon le code postal, adresse reprise par le site (`autocomplete` ne suffit pas) | Même adresse demandée deux fois (WCAG 3.3.7)        |
| 2.1.2   | Clavier numérique ouvert d'office pour un code (`inputmode`)                                    | Clavier à changer à la main sur mobile              |
| 2.1.2   | Action quotidienne accessible en un clic                                                        | Action quotidienne derrière trois niveaux de menu   |
| 2.2     | Colonnes utiles par défaut, détail à la demande                                                 | 25 colonnes affichées d'emblée                      |
| 2.2     | Référence rappelée à chaque étape du parcours                                                   | Référence à retenir d'un écran à l'autre            |
| 2.2     | Total TTC calculé                                                                               | Prix HT seul, calcul laissé à l'utilisateur         |

---

## 🔑 3. Contrôle Explicite

- **Définition** : prise en compte des actions explicites de l'utilisateur, et contrôle qu'il garde sur leur traitement.
- **Pourquoi** : des entrées définies et maîtrisées par l'utilisateur limitent les ambiguïtés et les erreurs, et favorisent l'acceptation du système.

| Critère                      | Définition                                                                | Pourquoi                                                       |
| ---------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **3.1 Actions explicites**   | Exécute seulement les opérations demandées, au moment où elles le sont    | Moins d'erreurs, fonctionnement mieux compris                  |
| **3.2 Contrôle utilisateur** | Laisse la main : interrompre, reprendre ou annuler un traitement en cours | Réactions prévisibles, apprentissage facilité, moins d'erreurs |

| Critère | ✅ À faire                                      | ❌ À éviter                                              |
| ------- | ---------------------------------------------- | ------------------------------------------------------- |
| 3.1     | Envoi déclenché par un bouton dédié            | Envoi dès le choix dans une liste (WCAG 3.2.2)          |
| 3.1     | « Enregistrer » et « Publier » séparés         | « Enregistrer » qui publie aussi                        |
| 3.1     | Options facultatives décochées                 | Newsletter ou assurance cochée d'avance                 |
| 3.2     | Import long avec un bouton « Annuler »         | Fenêtre bloquante sans issue                            |
| 3.2     | Vidéo et carrousel dotés d'un bouton « Pause » | Défilement automatique sans arrêt possible (WCAG 2.2.2) |
| 3.2     | Curseur laissé où l'utilisateur l'a placé      | Curseur déplacé tout seul pendant la frappe             |

---

## 👥 4. Adaptabilité

- **Définition** : capacité du système à réagir selon le contexte, les besoins et les préférences des utilisateurs.
- **Pourquoi** : une même interface ne peut pas convenir d'emblée à tous ses utilisateurs.

| Critère                                                  | Définition                                                                         | Pourquoi                                                                    |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **4.1 Flexibilité**                                      | Permet de personnaliser l'interface et d'atteindre un même but de plusieurs façons | Plus il y a de façons de faire, plus chacun a de chances d'en maîtriser une |
| **4.2 Prise en compte de l'expérience de l'utilisateur** | Respecte le niveau d'expérience de chacun                                          | Un guidage pas à pas aide le novice, mais ennuie ou ralentit l'expert       |

| Critère | ✅ À faire                                                     | ❌ À éviter                                                |
| ------- | ------------------------------------------------------------- | --------------------------------------------------------- |
| 4.1     | Colonnes, tri et filtres mémorisés                            | Réglages perdus à chaque visite                           |
| 4.1     | Thème du système suivi (`prefers-color-scheme`) et modifiable | Thème sombre imposé                                       |
| 4.1     | Dépôt par glisser-déposer ou par bouton « Parcourir »         | Glisser-déposer obligatoire (WCAG 2.5.7)                  |
| 4.2     | Raccourcis clavier indiqués dans les menus                    | Aucun raccourci pour une tâche répétée cent fois par jour |
| 4.2     | Visite guidée facultative, relançable depuis l'aide           | Visite guidée imposée à chaque connexion                  |
| 4.2     | Options avancées repliées mais accessibles                    | Tous les réglages experts affichés au premier usage       |

---

## 🚨 5. Gestion des Erreurs

- **Définition** : moyens d'éviter ou de réduire les erreurs, puis de les corriger lorsqu'elles surviennent.
- **Pourquoi** : chaque erreur interrompt l'activité, allonge la tâche et perturbe sa planification.

| Critère                               | Définition                                                                                | Pourquoi                                                      |
| ------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **5.1 Protection contre les erreurs** | Détecte et prévient les erreurs de saisie, de commande et les actions aux effets néfastes | Mieux vaut détecter une erreur à la saisie qu'à la validation |
| **5.2 Qualité des messages d'erreur** | Décrit l'erreur et la correction à faire : information pertinente, facile à lire, exacte  | Comprendre la cause apprend à se servir du système            |
| **5.3 Correction des erreurs**        | Donne à l'utilisateur les moyens de corriger                                              | Une erreur facile à corriger perturbe moins                   |

| Critère | ✅ À faire                                                     | ❌ À éviter                                             |
| ------- | ------------------------------------------------------------- | ------------------------------------------------------ |
| 5.1     | Champ contrôlé quand on le quitte                             | Tout contrôlé seulement à l'envoi                      |
| 5.1     | Avertissement avant de perdre une saisie non enregistrée      | Brouillon perdu sans un mot à la fermeture de l'onglet |
| 5.1     | « Supprimer 3 factures ? » avec « Supprimer » / « Conserver » | « Êtes-vous sûr ? » avec « Oui » / « Non »             |
| 5.2     | « La date de fin doit suivre la date de début »               | « Erreur 422 », « Champ invalide »                     |
| 5.2     | Ton neutre : « Ce code a expiré, demandez-en un nouveau »     | Reproche ou humour : « Oups, vous avez encore raté ! » |
| 5.2     | Message placé près du champ et lié par `aria-describedby`     | Bordure rouge sans explication                         |
| 5.3     | Saisie conservée, seul le champ fautif est à reprendre        | Formulaire vidé après une erreur                       |
| 5.3     | « Annuler » proposé juste après une suppression               | Suppression immédiate et définitive                    |

> ⚠️ **Attention** : pour un engagement juridique, une transaction financière, un examen, une modification ou une suppression de données, WCAG 3.3.4 (AA) exige un envoi réversible, vérifié ou confirmé.

---

## 🧩 6. Homogénéité / Cohérence

- **Définition** : choix de conception (codes, dénominations, formats, procédures…) conservés pour des contextes identiques, et différents pour des contextes différents.
- **Pourquoi** : ce qui est stable se reconnaît et se prévoit mieux ; le manque d'homogénéité allonge le temps de recherche.

| ✅ À faire                                                   | ❌ À éviter                                                    |
| ----------------------------------------------------------- | ------------------------------------------------------------- |
| Un seul mot par action : « Supprimer »                      | « Supprimer », « Effacer » et « Retirer » pour la même action |
| Bouton principal toujours à la même place                   | Bouton principal à droite, puis à gauche à l'étape suivante   |
| Même parcours pour créer un client, un devis ou une facture | Fenêtre modale ici, page entière là, sans raison              |
| Même format de date partout                                 | « 31/12/2026 » dans la liste, « 2026-12-31 » dans le détail   |
| Apparence différente pour une action différente             | Même icône crayon pour « Modifier » et « Signer »             |

---

## 💬 7. Signifiance des Codes et Dénominations

- **Définition** : adéquation entre l'information affichée ou saisie et ce qu'elle désigne, son référent.
- **Pourquoi** : un code parlant se retient et se reconnaît mieux ; un code obscur pousse à de mauvaises opérations.

| ✅ À faire                                      | ❌ À éviter                        |
| ---------------------------------------------- | --------------------------------- |
| Icône accompagnée d'un libellé                 | Icône abstraite seule             |
| « En attente de paiement »                     | « Statut 3 »                      |
| « Envoyer le devis »                           | « OK » ou « Soumettre »           |
| Codes parlants : `FR`, `DE`, `ES`              | Codes arbitraires : `1`, `2`, `3` |
| Abréviation expliquée à la première occurrence | Sigle interne sans définition     |

---

## 🌍 8. Compatibilité

- **Définition** : accord entre les caractéristiques des utilisateurs (mémoire, habitudes, compétences, âge, attentes…) et des tâches, et l'organisation des sorties, des entrées et du dialogue. Couvre aussi la similitude entre environnements ou applications.
- **Pourquoi** : moins il y a d'informations à traduire ou à recoder, plus le passage d'un contexte à l'autre est efficace.

| ✅ À faire                                                             | ❌ À éviter                                     |
| --------------------------------------------------------------------- | ---------------------------------------------- |
| Vocabulaire du métier : « Dossier patient »                           | Vocabulaire du code : « Entité PAT_01 »        |
| Formats locaux : 31/12/2026, 1 234,56 €                               | 12/31/2026 et 1,234.56 pour un public français |
| Champs dans l'ordre du document papier à recopier                     | Champs dans l'ordre de la base de données      |
| Conventions du système : Cmd+C sous macOS, geste de retour sur mobile | Raccourcis et gestes courants détournés        |
| Conventions du web : logo qui ramène à l'accueil                      | Fonction courante à un endroit inattendu       |

---

## 🔍 Critères Faciles à Confondre

D'après les définitions et les commentaires du rapport n° 156.

| Constat                                                         | Critère à citer                   | À ne pas confondre avec                                    |
| --------------------------------------------------------------- | --------------------------------- | ---------------------------------------------------------- |
| Format attendu absent avant la saisie                           | 1.1 Incitation                    | 5.1 Protection : contrôle automatique des saisies          |
| Aucune réaction après un clic                                   | 1.3 Feedback immédiat             | 1.1 Incitation : guide avant l'action                      |
| Retour d'action illisible                                       | 1.3 Feedback immédiat             | 1.4 Lisibilité : exclut feedback et messages d'erreur      |
| Message d'erreur trop long ou illisible                         | 5.2 Qualité des messages d'erreur | 2.1.1 Concision, 1.4 Lisibilité : excluent ces messages    |
| Message d'erreur sans solution                                  | 5.2 Qualité des messages d'erreur | 1.1 Incitation : guide en situation normale                |
| Libellé utile mais trop long                                    | 2.1.1 Concision                   | 2.2 Densité : porte sur l'ensemble de l'écran              |
| Informations superflues à l'écran                               | 2.2 Densité informationnelle      | 2.1.1 Concision : porte sur un élément isolé               |
| Trop d'étapes pour atteindre un but                             | 2.1.2 Actions minimales           | 2.1.1 Concision : longueur d'un élément, pas d'un parcours |
| Trop d'étapes pour corriger une erreur                          | 5.3 Correction des erreurs        | 2.1.2 Actions minimales : vise la tâche, pas la correction |
| Étapes en trop, car la procédure ignore la tâche réelle         | 8 Compatibilité                   | 2.1.2 Actions minimales : conséquence, pas cause           |
| Traitement lancé sans demande                                   | 3.1 Actions explicites            | 3.2 Contrôle utilisateur : traitement déjà en cours        |
| Traitement impossible à interrompre                             | 3.2 Contrôle utilisateur          | 3.1 Actions explicites : déclenchement du traitement       |
| Affichage impossible à adapter                                  | 4.1 Flexibilité                   | 4.2 Expérience : dépend du niveau, novice ou expert        |
| Procédure trop longue pour les seuls experts                    | 4.2 Expérience                    | 2.1.2 Actions minimales : vaut pour tous                   |
| Même action nommée différemment selon l'écran                   | 6 Homogénéité / cohérence         | 8 Compatibilité : compare avec l'extérieur                 |
| Écran différent du formulaire papier ou des autres applications | 8 Compatibilité                   | 6 Homogénéité : s'évalue dans l'interface                  |
| Terme inconnu des utilisateurs dans une consigne                | 8 Compatibilité                   | 1.1 Incitation : vise la présence de la consigne           |
| Code arbitraire ou obscur                                       | 7 Signifiance                     | 1.4 Lisibilité : ne juge pas le sens                       |

---

## 📝 Grille d'Évaluation

### Déroulé d'une Inspection

| Étape            | Contenu                                                                       |
| ---------------- | ----------------------------------------------------------------------------- |
| **1. Cadrer**    | Utilisateurs, tâches, contexte, écrans et appareils concernés                 |
| **2. Réunir**    | 3 à 5 évaluateurs : un seul ne trouve en moyenne que 35 % des problèmes       |
| **3. Parcourir** | Chacun de son côté, au moins deux fois : le flux général, puis chaque élément |
| **4. Noter**     | Un constat = un écran, un fait observé, un critère, une recommandation        |
| **5. Regrouper** | Mise en commun une fois toutes les évaluations finies, fusion des doublons    |
| **6. Coter**     | Sévérité attribuée séparément, puis moyenne d'au moins trois notes            |
| **7. Vérifier**  | Corrections, puis test avec de vrais utilisateurs                             |

### Échelle de Sévérité

| Note  | Signification                   | Priorité                                  |
| ----- | ------------------------------- | ----------------------------------------- |
| **0** | Pas un problème d'utilisabilité | Aucune                                    |
| **1** | Problème cosmétique             | S'il reste du temps                       |
| **2** | Problème mineur                 | Basse                                     |
| **3** | Problème majeur                 | Haute                                     |
| **4** | Catastrophe d'utilisabilité     | À corriger avant toute mise en production |

Échelle de Jakob Nielsen, déroulé inspiré du Nielsen Norman Group. La note combine fréquence, impact et persistance du problème.

### Modèle de Constats

```markdown
| N°  | Écran       | Fait observé                               | Critère               | Sévérité | Recommandation                               |
| --- | ----------- | ------------------------------------------ | --------------------- | -------- | -------------------------------------------- |
| 1   | Inscription | Format de date non indiqué avant la saisie | 1.1 Incitation        | 2        | Afficher « JJ/MM/AAAA » sous le champ        |
| 2   | Panier      | Aucune réaction visible après « Ajouter »  | 1.3 Feedback immédiat | 3        | Confirmer l'ajout, mettre à jour le compteur |
| 3   |             |                                            |                       |          |                                              |
```

> 💡 Citer le critère le plus précis (1.1 plutôt que 1), et la cause plutôt que la conséquence.

---

## ✅ Checklist Rapide

- [ ] **1.1 Incitation** : sur une page ouverte au hasard, on sait où l'on est et quoi faire ensuite
- [ ] **1.1 Incitation** : chaque champ annonce son format, son unité et son caractère obligatoire
- [ ] **1.2.1 Localisation** : en plissant les yeux, les groupes d'éléments restent reconnaissables
- [ ] **1.2.2 Format** : liens, boutons, textes et statuts se distinguent à l'œil, même en niveaux de gris
- [ ] **1.3 Feedback immédiat** : avec un réseau ralenti, chaque clic produit aussitôt une réponse visible
- [ ] **1.4 Lisibilité** : contraste mesuré d'au moins 4,5:1 (3:1 en grand texte), page lisible à 200 % de zoom
- [ ] **2.1.1 Concision** : aucun mot ne peut être retiré d'un libellé sans en perdre le sens
- [ ] **2.1.2 Actions minimales** : aucune étape superflue, aucune donnée déjà connue redemandée
- [ ] **2.2 Densité informationnelle** : chaque bloc sert à la tâche, rien n'est à retenir d'un écran à l'autre
- [ ] **3.1 Actions explicites** : changer une valeur ne déclenche aucun envoi imprévu
- [ ] **3.2 Contrôle utilisateur** : tout traitement long s'interrompt, « Retour » ne fait rien perdre
- [ ] **4.1 Flexibilité** : la tâche se fait au clavier comme à la souris, les réglages sont conservés
- [ ] **4.2 Expérience** : le novice trouve de l'aide, l'expert dispose de raccourcis
- [ ] **5.1 Protection** : une valeur vide, trop longue ou mal formée est signalée avant l'envoi
- [ ] **5.1 Protection** : fermer l'onglet en pleine saisie ne détruit rien sans avertissement
- [ ] **5.2 Messages d'erreur** : lu hors contexte, chaque message dit ce qui ne va pas et quoi faire
- [ ] **5.3 Correction** : après une erreur, seules les données fautives sont à ressaisir
- [ ] **6 Homogénéité** : trois écrans comparables partagent termes, positions et comportements
- [ ] **7 Signifiance** : montrés hors contexte, icônes, sigles et codes sont compris
- [ ] **8 Compatibilité** : aucun terme interne ; dates, nombres et unités au format du public visé
- [ ] **8 Compatibilité** : l'ordre des étapes suit celui du travail réel

---

## 🔗 Correspondances

Rapprochements indicatifs, propres à cette fiche : les référentiels n'ont ni le même découpage ni la même portée. Traduction libre pour Nielsen, libellés de la version française pour ISO.

### Heuristiques de Nielsen

| N°  | Heuristique                                               | Critères les plus proches                                |
| --- | --------------------------------------------------------- | -------------------------------------------------------- |
| 1   | Visibilité de l'état du système                           | 1.3 Feedback immédiat, 1.1 Incitation                    |
| 2   | Correspondance entre le système et le monde réel          | 8 Compatibilité, 7 Signifiance                           |
| 3   | Contrôle et liberté de l'utilisateur                      | 3.2 Contrôle utilisateur, 5.3 Correction des erreurs     |
| 4   | Cohérence et standards                                    | 6 Homogénéité (interne), 8 Compatibilité (externe)       |
| 5   | Prévention des erreurs                                    | 5.1 Protection contre les erreurs                        |
| 6   | Reconnaître plutôt que se rappeler                        | 1.1 Incitation, 2.2 Densité informationnelle             |
| 7   | Flexibilité et efficacité d'utilisation                   | 4.1 Flexibilité, 4.2 Expérience, 2.1.2 Actions minimales |
| 8   | Conception esthétique et minimaliste                      | 2.2 Densité informationnelle, 2.1.1 Concision            |
| 9   | Aider à reconnaître, diagnostiquer et réparer les erreurs | 5.2 Qualité des messages d'erreur, 5.3 Correction        |
| 10  | Aide et documentation                                     | 1.1 Incitation                                           |

### Principes ISO 9241-110:2020

| Principe                            | Traduction                                | Critères les plus proches                            |
| ----------------------------------- | ----------------------------------------- | ---------------------------------------------------- |
| *Suitability for the user's tasks*  | Adéquation aux tâches de l'utilisateur    | 2 Charge de travail, 8 Compatibilité                 |
| *Self-descriptiveness*              | Caractère autodescriptif                  | 1.1 Incitation, 1.3 Feedback immédiat, 7 Signifiance |
| *Conformity with user expectations* | Conformité aux attentes de l'utilisateur  | 6 Homogénéité, 8 Compatibilité                       |
| *Learnability*                      | Facilité d'apprentissage                  | 1 Guidage, 4.2 Expérience                            |
| *Controllability*                   | Contrôle utilisateur                      | 3 Contrôle explicite, 4.1 Flexibilité                |
| *Use error robustness*              | Robustesse face aux erreurs d'utilisation | 5 Gestion des erreurs                                |
| *User engagement*                   | Engagement de l'utilisateur               | Aucun équivalent direct                              |

---

## 📏 Repères Chiffrés

### Accessibilité

| Repère                                                        | Valeur                   | WCAG 2.2    |
| ------------------------------------------------------------- | ------------------------ | ----------- |
| Contraste du texte                                            | 4,5:1                    | 1.4.3 (AA)  |
| Contraste du grand texte (≥ 24 px, ou ≥ 18,5 px en gras)      | 3:1                      | 1.4.3 (AA)  |
| Contraste renforcé : texte / grand texte                      | 7:1 / 4,5:1              | 1.4.6 (AAA) |
| Contraste des composants et des graphiques                    | 3:1                      | 1.4.11 (AA) |
| Cible minimale (exceptions : espacement, lien dans un texte…) | 24 × 24 px CSS           | 2.5.8 (AA)  |
| Cible renforcée                                               | 44 × 44 px CSS           | 2.5.5 (AAA) |
| Agrandissement du texte sans perte                            | 200 %                    | 1.4.4 (AA)  |
| Largeur d'affichage sans défilement horizontal                | 320 px CSS               | 1.4.10 (AA) |
| Interligne que la page doit supporter                         | 1,5 × la taille du texte | 1.4.12 (AA) |
| Longueur maximale des lignes                                  | 80 caractères            | 1.4.8 (AAA) |

Niveaux : A (minimum), AA (exigé avec A par le RGAA, en France, notamment pour le service public et les grandes entreprises), AAA (le plus strict). Un contraste ne s'arrondit pas : 4,499:1 échoue. Cibles tactiles : 44 × 44 pt chez [Apple](https://developer.apple.com/design/human-interface-guidelines/buttons), 48 × 48 dp dans [Material Design](https://m3.material.io/foundations/designing/structure).

### Temps de Réponse

| Délai         | Ressenti                               | Retour à prévoir                                |
| ------------- | -------------------------------------- | ----------------------------------------------- |
| Jusqu'à 0,1 s | Réaction instantanée                   | Le résultat suffit                              |
| Jusqu'à 1 s   | Délai perçu, fil de la pensée conservé | Aucun indicateur particulier                    |
| Plus de 1 s   | Attente sensible                       | Indicateur d'activité                           |
| Plus de 10 s  | Limite de l'attention dépassée         | Pourcentage d'avancement et moyen d'interrompre |

Sources : [limites de Nielsen](https://www.nngroup.com/articles/response-times-3-important-limits/) et [indicateurs de progression](https://www.nngroup.com/articles/progress-indicators/). Pour le web, les [Core Web Vitals](https://web.dev/articles/vitals) visent INP ≤ 200 ms (réactivité), LCP ≤ 2,5 s (affichage) et CLS ≤ 0,1 (stabilité) pour au moins 75 % des visites.

---

## 📚 Ressources Utiles

- [**Rapport technique INRIA n° 156**](https://inria.hal.science/inria-00070012/en/) - Texte original des critères, sur HAL (le résumé annonce 9 critères principaux, le texte en détaille 8)
- [**Version française du rapport (PDF)**](https://formations.imt-atlantique.fr/bd_ihm/ihm/ergonomie/_index.fr.files/criteresBastienScapinFR.pdf) - Définitions, justifications, exemples et commentaires
- [**Scapin et Bastien, 1997**](https://www.researchgate.net/publication/263039319_Ergonomic_Criteria_for_Evaluating_the_Ergonomic_Quality_of_Interactive_Systems) - Conception et évaluation des critères, *Behaviour & Information Technology*
- [**Bastien, Scapin et Leulier, 1999**](https://www.sciencedirect.com/science/article/abs/pii/S0953543898000381) - Étude pilote comparant les critères et ISO/DIS 9241-10
- [**Entretien avec Christian Bastien**](https://capian.co/fr/blogue/origine-evolution-criteres-ux-interview-christian-bastien) - Origine et évolution des critères
- [**Usabilis**](https://usabilis.com/criteres-ergonomiques-bastien-et-scapin/) - Critères expliqués et illustrés en français
- [**10 heuristiques de Nielsen**](https://www.nngroup.com/articles/ten-usability-heuristics/) - Nielsen Norman Group
- [**Conduire une évaluation heuristique**](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/), [**rendement par évaluateur**](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/theory-heuristic-evaluations/) et [**cotation de la sévérité**](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/) - Nielsen Norman Group
- [**ISO 9241-110:2020**](https://www.iso.org/standard/75258.html) - Principes d'interaction (norme payante)
- [**WCAG 2.2 en français**](https://www.w3.org/Translations/WCAG22-fr/) - Traduction agréée par le W3C
- [**RGAA**](https://accessibilite.numerique.gouv.fr/) - Référentiel général d'amélioration de l'accessibilité (France) ; la version 4.1 s'appuie sur WCAG 2.1

---

## 🎯 Questions les Plus Utilisées

```text
# Se mettre à la place de l'utilisateur, écran par écran
1. Guidage               Où suis-je, que puis-je faire, que vient-il de se passer ?
2. Charge de travail     Qu'est-ce que je lis, saisis ou retiens pour rien ?
3. Contrôle explicite    Qui décide : moi ou le système ?
4. Adaptabilité          Puis-je faire à ma façon, selon mon niveau ?
5. Gestion des erreurs   Mon erreur est-elle évitée, expliquée, réparable ?
6. Homogénéité           La même chose a-t-elle partout la même forme ?
7. Signifiance           Comprend-on ce mot ou cette icône sans légende ?
8. Compatibilité         L'interface parle-t-elle ma langue et suit-elle mon travail ?
```

---

> *Références : critères ergonomiques version 2.1 (INRIA, 1993), WCAG 2.2 et ISO 9241-110:2020*
