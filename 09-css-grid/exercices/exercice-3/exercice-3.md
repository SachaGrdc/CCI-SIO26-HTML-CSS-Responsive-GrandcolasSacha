### Exercice 3 — Adapter les dimensions

**Objectif :** utiliser `repeat()` et `minmax()` pour des colonnes qui s'adaptent à l'espace.

**Énoncé :** réutiliser le HTML de l'exercice 1 avec 8 cartes.



#### Partie A

À 400px il y a toujours 3 colonnes de 150px, elles ne peuvent pas plus rétrécir donc la grille déborde et une barre de défilement horizontale apparaît

#### Partie B

| Largeur de la fenêtre | Nombre de colonnes |
| --------------------- | ------------------ |
| 1200px                | 5                  |
| 700px                 | 3                  |
| 400px                 | 1                  |

#### Différence entre A et B

Dans A, le nombre de colonnes est fixé à 3 même s'il n'y a pas assez de place.
Dans B, `auto-fit` laisse le navigateur choisir le nombre de colonnes selon la largeur disponible