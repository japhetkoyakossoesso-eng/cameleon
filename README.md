# CAML-éon

Projet de programmation fonctionnelle (MI0C501T), L3 MIASHS à l'UT2J, année 2026/2027.
Enseignante : Elisa Henrion-Gueneau.

On est deux sur ce projet : Esso Japhet Koyakosso et Mbayame Sall.

## C'est quoi le projet ?

L'idée, c'est de se mettre à la place de médiateurs scientifiques et de préparer un petit kit pour faire découvrir OCaml et la programmation fonctionnelle à des lycéens. Il faut que ce soit ludique et qu'ils comprennent ce qu'est une fonction pure, pourquoi on ne modifie pas les données, et ce que le typage d'OCaml apporte.

## Ce qu'on doit rendre

- `quiz.ml` : un quiz dans la console. Quand l'élève se trompe, le programme lui donne un indice au lieu de juste dire « faux ».
- `jeu.ml` : un petit jeu en mode texte, où l'élève répond avec des mots, des chiffres ou O/N.
- `rapport.pdf` : un cours expliqué simplement pour des lycéens, une activité à faire sans ordinateur, et le journal de l'IA.

On doit aussi choisir au moins 3 thèmes vus en cours et les annoncer au début du rapport. On ne les a pas encore choisis.

## Comment on travaille

On code en OCaml et on utilise GitHub pour se partager le travail. On utilise aussi une IA (Claude) pour nous aider à trouver des idées ou à vérifier des choses. Tout ce qu'on lui demande d'important et ce qu'on corrige derrière est noté dans `journal_ia/`.

Le découpage du travail est dans `plan_de_travail.md`.

## Compiler

```
ocamlc -o quiz quiz.ml
./quiz
ocamlc -o jeu jeu.ml
./jeu
```

## Où on en est

- [x] Dépôt GitHub créé
- [ ] Questions envoyées à la prof
- [ ] Thèmes, jeu et activité choisis
- [ ] Quiz
- [ ] Jeu
- [ ] Rapport
- [ ] Rendu sur IRIS
