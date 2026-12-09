### Exercice 2 — Comparer les modes d'affichage

**Objectif :** comparer `block`, `inline` et `inline-block` sur plusieurs éléments.
**Durée indicative :** 25 min



#### Tableau comparatif 

|                                          | `inline` (`.g1`)                                             | `inline-block` (`.g2`)                                       | `block` (`.g3`)                                              |
| ---------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Retour à la ligne avant/après            | Non, les étiquettes se suivent dans la ligne                 | Non, elles se suivent dans la ligne (retour à la ligne seulement s'il n'y a plus de place) | Oui, avant et après : chaque étiquette est sur sa propre ligne |
| Effet de `width` / `height`              | Aucun : ignorés, l'étiquette fait la taille de son texte     | Appliqués : 80 x 40px (+ padding)                            | Appliqués : 80 x 40px (+ padding), l'étiquette ne prend plus toute la largeur |
| Marges haute et basse                    | Aucun effet (seules les marges gauche et droite agissent)    | Appliquées : elles agrandissent la ligne                     | Appliquées. Entre deux blocs voisins, elles se fusionnent : l'écart est de 10px et non 20px |
| Padding vertical sur les lignes voisines | Le fond s'agrandit mais ne repousse rien : il peut chevaucher les lignes voisines | Il agrandit la boîte donc la ligne : les lignes voisines sont repoussées | Il agrandit la boîte : les éléments voisins sont repoussés   |



#### Justification du choix de inline-block

Les trois liens doivent être côte à côte : `block` les empilerait chacun sur sa ligne donc il est exclu.  La zone cliquable doit faire 40px de haut, `inline` ignore `height`.  `inline-block` combine les deux, les liens restent sur la même ligne et `height: 40px` est respecté. Toute la zone de 40px est cliquable et `line-height: 40px` centre le texte dedans