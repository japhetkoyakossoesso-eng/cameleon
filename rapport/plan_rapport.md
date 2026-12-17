# Plan du rapport – Projet CAML-éon

> Brouillon de structure, à valider par le binôme. Le PDF final sera `rapport/rapport.pdf`.

## Page de garde
- Titre : « CAML-éon : s'adapter et transmettre la programmation fonctionnelle »
- UE MI0C501T – Programmation fonctionnelle, L3 MIASHS, UT2J, 2026/2027
- **Noms et prénoms** : KOYAKOSSO Esso Japhet, SALL Mbayame (obligatoire en 1re page)
- Enseignante : Elisa Henrion-Gueneau

## 0. Thèmes du cours retenus (dès le début, obligatoire)
Au moins 3 thèmes, annoncés explicitement. Pistes (à choisir) :
1. Types énumérés et pattern matching (Chap. 1)
2. Récursivité et listes (Chap. 2)
3. Polymorphisme et type `option` (Chap. 3)
4. Ordre supérieur : `map`, `filter`, `fold` (Chap. 4)
5. Arbres binaires (Chap. 5)

Pour chaque thème : où il apparaît dans le cours vulgarisé, le quiz, le jeu et l'activité hors-ligne (petit tableau de correspondance).

## 1. Partie Cours (vulgarisée pour des lycéens)
1.1 C'est quoi un « paradigme » ? Impératif vs fonctionnel, avec une analogie (recette de cuisine / machine à transformer)
1.2 Les fonctions pures et l'absence d'effets de bord
1.3 L'immuabilité : « on ne rature pas, on réécrit une nouvelle copie »
1.4 Le typage fort d'OCaml : pourquoi `1 + 2.5` est refusé (et pourquoi c'est une protection)
1.5 Un chapitre par thème retenu, chacun avec : image/analogie, petit exemple OCaml commenté, **exercice papier** pour tester sa logique avant la machine
1.6 Corrigés des exercices papier

## 2. Activité hors-ligne
- Nom de l'activité, public, durée, matériel (cartes, plateau, jeu de rôle…)
- Règles du jeu pas à pas
- Concept(s) OCaml illustré(s) et lien explicite avec le code
- Variante plus difficile pour les élèves de spécialité NSI

## 3. Les programmes interactifs
3.1 `quiz.ml` : fonctionnement, types définis, système d'indices, exemple de partie (capture de console)
3.2 `jeu.ml` : règles, types définis, fonctions principales, exemple de partie
3.3 Respect du paradigme fonctionnel : où sont les effets de bord (uniquement les entrées/sorties), pourquoi pas de `ref`
3.4 Compilation et exécution

## 4. Journal de l'IA (pilier majeur de la note)
4.1 Outils utilisés : modèle(s) exact(s), interface, dates
4.2 Méthode : comment on a guidé l'IA (règles données, découpage des demandes)
4.3 Entrées chronologiques, pour chacune :
   - le prompt (texte exact)
   - ce que l'IA a proposé (extrait de code ou d'idée)
   - notre analyse critique : erreurs de syntaxe, concepts hors-sujet, approximations, non-respect du style du cours
   - ce qu'on a corrigé et pourquoi (avant / après)
4.4 Bilan : ce que l'IA a bien fait, ses pièges récurrents, ce qu'on a appris en la corrigeant

## 5. Conclusion
- Ce que le projet nous a appris (révision de l'examen)
- Limites et améliorations possibles (ex. bonus graphique)

## Annexes (si autorisées)
- Code source complet commenté
- Prompts complets si trop longs pour le corps du rapport
