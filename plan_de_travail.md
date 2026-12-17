# Plan de travail – Projet CAML-éon

Binôme : **Japhet** (KOYAKOSSO Esso Japhet) et **Mbayame** (SALL Mbayame).

Ce plan découpe le projet en étapes à faire dans l'ordre. La répartition est une **proposition** : échangez si vous voulez. Cochez `[x]` quand une étape est finie.

**Règle pour toutes les étapes** : chaque fois que l'un de vous utilise une IA, il ajoute tout de suite une entrée dans `journal_ia.md` (outil, prompt exact, réponse, ce que vous gardez ou corrigez et pourquoi). C'est la partie qui compte le plus dans la note.

---

## Phase 1 – Démarrage

### [ ] Étape 1 – Mettre le dépôt GitHub en place
- **Objectif** : travailler à deux sur les mêmes fichiers sans s'écraser.
- **À produire** : un dépôt GitHub privé avec le dossier `camleon/`, les deux membres y ont accès, chacun a cloné et compile `quiz.ml` et `jeu.ml` sur sa machine.
- **Qui** : Japhet crée le dépôt et invite Mbayame ; Mbayame clone et vérifie que `make` marche chez elle.

### [ ] Étape 2 – Poser les questions à la prof
- **Objectif** : savoir exactement ce qui est attendu avant de produire quoi que ce soit.
- **À produire** : un mail (ou des questions en TD) tiré de `questions_prof.md`, puis les réponses notées dans ce même fichier avec la date.
- **Qui** : Mbayame envoie ; Japhet recopie les réponses.

### [ ] Étape 3 – Choisir les thèmes du cours
- **Objectif** : fixer au moins 3 thèmes (parmi les chapitres 1 à 5) qui seront annoncés au début du rapport.
- **À produire** : la liste des thèmes et, pour chacun, une phrase sur où il apparaîtra (cours, quiz, jeu, activité hors-ligne).
- **Qui** : ensemble.

### [ ] Étape 4 – Choisir l'idée du mini-jeu et de l'activité hors-ligne
- **Objectif** : se mettre d'accord sur ce que fera le jeu et sur l'activité sans ordinateur, en lien avec les thèmes de l'étape 3.
- **À produire** : un court paragraphe par idée (règles, public, concept OCaml illustré).
- **Qui** : ensemble.

---

## Phase 2 – Le code

### [ ] Étape 5 – Concevoir les types sur papier
- **Objectif** : décider comment représenter une question du quiz et l'état du jeu, avant d'écrire du code.
- **À produire** : les définitions de types et la liste des fonctions principales avec leur signature (ex. `int -> string -> bool`), écrites sur papier ou en commentaire.
- **Qui** : Mbayame pour le quiz, Japhet pour le jeu ; chacun montre ses types à l'autre.

### [ ] Étape 6 – Rédiger le contenu du quiz
- **Objectif** : écrire les questions, les bonnes réponses et surtout les **indices** (le programme ne doit pas dire juste « Faux »).
- **À produire** : une liste de questions avec, pour chacune, la réponse, un indice et une explication.
- **Qui** : Mbayame écrit, Japhet relit les indices en se mettant à la place d'un lycéen.

### [ ] Étape 7 – Coder le quiz (`quiz.ml`)
- **Objectif** : un quiz qui tourne dans la console avec `print_string` et `read_line`.
- **À produire** : `quiz.ml` qui compile sans erreur, avec un commentaire avant chaque fonction principale.
- **Qui** : Mbayame.

### [ ] Étape 8 – Coder le mini-jeu (`jeu.ml`)
- **Objectif** : un jeu textuel où l'enfant répond par des mots, des chiffres ou O/N.
- **À produire** : `jeu.ml` qui compile sans erreur, avec un commentaire avant chaque fonction principale.
- **Qui** : Japhet.

### [ ] Étape 9 – Relecture croisée du code
- **Objectif** : vérifier le respect du paradigme fonctionnel (fonctions pures, pas d'effets de bord hors affichage et lecture, pas de `ref` si la prof l'interdit, types annotés).
- **À produire** : une liste de corrections, appliquées par l'auteur du fichier.
- **Qui** : Japhet relit `quiz.ml`, Mbayame relit `jeu.ml`.

---

## Phase 3 – Le rapport

### [ ] Étape 10 – Écrire la partie Cours (vulgarisée)
- **Objectif** : expliquer la programmation fonctionnelle et OCaml à des lycéens, avec des images et de petits exercices sur papier.
- **À produire** : une section par thème choisi, chacune avec une analogie, un exemple OCaml et un exercice corrigé.
- **Qui** : on se partage les thèmes (par ex. Japhet en prend 2, Mbayame en prend 2).

### [ ] Étape 11 – Écrire l'activité hors-ligne
- **Objectif** : décrire l'activité choisie à l'étape 4 pour qu'un enseignant puisse l'animer.
- **À produire** : règles, matériel, déroulé, lien avec le concept OCaml.
- **Qui** : Japhet.

### [ ] Étape 12 – Finaliser le Journal de l'IA
- **Objectif** : transformer les entrées de `journal_ia.md` en une vraie analyse critique.
- **À produire** : la section « Journal de l'IA » du rapport : outils, prompts, propositions de l'IA, erreurs repérées et corrections (avant / après).
- **Qui** : ensemble, chacun complète ses propres entrées.

### [ ] Étape 13 – Assembler le rapport PDF
- **Objectif** : un seul `rapport.pdf` propre, en suivant `rapport/plan_rapport.md`.
- **À produire** : `rapport/rapport.pdf` avec noms et prénoms en 1re page et les thèmes annoncés dès le début.
- **Qui** : Mbayame met en page, Japhet relit.

---

## Phase 4 – Rendu

### [ ] Étape 14 – Vérification finale et dépôt
- **Objectif** : rendre une archive conforme.
- **À produire** : `PROJET_NOM1_NOM2.zip` contenant uniquement `quiz.ml`, `jeu.ml` et `rapport.pdf` ; les deux `.ml` recompilés une dernière fois ; dépôt sur IRIS avant la date limite.
- **Qui** : ensemble, Japhet dépose et Mbayame vérifie que le dépôt est bien passé.
