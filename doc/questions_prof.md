# Questions à poser à Mme Henrion-Gueneau

> À envoyer par mail ou à poser en TD. Chaque réponse est à noter ici avec la date.

## Rendu et calendrier
1. Quelle est la **date et l'heure limite** de dépôt sur IRIS ? Y a-t-il une pénalité en cas de retard ?
2. Dans le nom `PROJET_NOM1_NOM2.zip`, faut-il un ordre précis (alphabétique ?) et les noms en majuscules ? Pour un nom composé, comment l'écrire ?
3. L'archive doit contenir « exclusivement » `quiz.ml`, `jeu.ml` et `rapport.pdf` : peut-on y ajouter un `README` ou un fichier de données, ou est-ce interdit ?
4. Y aura-t-il une **soutenance ou une démonstration** orale, ou la note porte-t-elle uniquement sur le rendu écrit ?

## Rapport
5. Quelle **longueur** attendez-vous pour le rapport (nombre de pages minimum et maximum) ? Les annexes comptent-elles ?
6. La partie Cours doit-elle être rédigée **directement pour les lycéens** (on s'adresse à eux) ou comme un document pour un enseignant qui animerait la séance ?
7. Faut-il des **corrigés** pour les exercices papier de la partie Cours ?
8. Pour l'activité hors-ligne, attendez-vous seulement l'idée et les règles, ou aussi le **matériel prêt à imprimer** (cartes, plateau) ?
9. Doit-on inclure le **code source** dans le rapport, ou seulement des extraits commentés ?

## Thèmes du cours
10. Quels **thèmes** comptent comme « 3 thèmes différents » ? Par exemple, « types énumérés » et « pattern matching » (tous deux au Chapitre 1) comptent-ils pour 1 ou pour 2 thèmes ?
11. Le chapitre sur les **modules et foncteurs** (Chap. 3) et les **arbres** (Chap. 5) sont-ils acceptés comme thèmes ? Les chapitres vus après le CM5 aussi ?
12. Un thème doit-il apparaître **à la fois** dans le cours, le quiz et le jeu, ou suffit-il qu'il soit expliqué dans le cours ?

## Code OCaml
13. Quelle **version d'OCaml** utiliserez-vous pour compiler ? Compilez-vous avec `ocamlc -o quiz quiz.ml` comme dans le cours, ou avec `ocaml quiz.ml` / `utop` ?
14. Les **références (`ref`, `:=`, `!`) et les boucles `for` / `while`** sont-elles interdites, tolérées pour les entrées/sorties uniquement, ou pénalisées ?
15. Pour lire les réponses de l'enfant, on doit utiliser `read_line` et `print_string`, qui ont des effets de bord. Est-ce accepté tant que le reste du code est pur ? Comment souhaitez-vous qu'on justifie cela ?
16. Peut-on utiliser des notions **non vues en cours**, par exemple les **enregistrements** (`type q = { enonce : string ; ... }`), les exceptions (`try ... with`), le module `Random`, ou les fonctions de `String` comme `String.trim` et `String.uppercase_ascii` ?
17. Peut-on utiliser les fonctions toutes faites `List.map`, `List.filter`, `List.fold_left`, ou faut-il les réécrire nous-mêmes pour montrer la récursivité ?
18. Les **annotations de types** sur toutes les fonctions (`let f (x : int) : int = ...`) sont-elles obligatoires ? Et les `;;` en fin de déclaration ?
19. Les **warnings** du compilateur sont-ils pénalisés, ou seules les erreurs comptent ?
20. Pour le **bonus graphique**, quelle bibliothèque est acceptée (`Graphics`, autre) ? Si `jeu.ml` dépend d'une bibliothèque, comment doit-on indiquer la commande de compilation ?
21. Les commentaires dans le code : faut-il éviter les accents (comme dans les diapos) pour des raisons d'encodage ?

## Journal de l'IA
22. Faut-il recopier les **prompts complets** et les **réponses complètes** de l'IA, ou des extraits suffisent-ils (avec les prompts complets en annexe) ?
23. Faut-il préciser la **version exacte** du modèle (ex. « Claude Opus 5.5 ») et les dates d'utilisation ?
24. Si on utilise **plusieurs IA** (ou l'IA pour le rapport aussi), faut-il un journal séparé par outil ou un journal chronologique unique ?
25. L'IA peut-elle écrire **une partie du code final**, à condition qu'on la documente et qu'on la corrige, ou doit-elle servir seulement de point de départ que l'on réécrit nous-mêmes ?
26. L'IA peut-elle nous aider à **rédiger le rapport** lui-même (reformulation, mise en page), et faut-il le documenter aussi ?
27. Combien d'**erreurs corrigées** attendez-vous environ dans le journal ? Préférez-vous quelques analyses approfondies ou beaucoup de petites corrections ?
28. Faut-il montrer des **captures d'écran** des conversations, ou un texte recopié suffit-il ?
29. Peut-on partager le lien de la conversation (ou un export) comme preuve en annexe ?

## Travail en binôme
30. Faut-il indiquer **qui a fait quoi** dans le binôme ?
31. Peut-on mettre le projet sur un **dépôt GitHub privé** pour travailler à deux ? Faut-il vous y donner accès ?
