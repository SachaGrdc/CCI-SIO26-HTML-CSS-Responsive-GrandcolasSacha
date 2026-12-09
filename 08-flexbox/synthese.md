## Formalisation (20 min)

Synthèse : schéma des axes, rôle de chaque propriété, tableau des valeurs usuelles de `justify-content` et `align-items`.



#### Schéma des axes : 

![](medias\flexbox_axes_row_et_column.png)



#### Rôle de chaque propriété

| Propriété         | S'applique à | Rôle                                                         |
| ----------------- | ------------ | ------------------------------------------------------------ |
| `display: flex`   | conteneur    | Active Flexbox ; les enfants directs deviennent des éléments flex |
| `flex-direction`  | conteneur    | Définit l'axe principal (`row` ou `column`)                  |
| `justify-content` | conteneur    | Aligne et répartit sur l'axe principal                       |
| `align-items`     | conteneur    | Aligne sur l'axe transversal                                 |
| `flex-wrap`       | conteneur    | Autorise le retour à la ligne (`wrap`)                       |
| `gap`             | conteneur    | Écart constant entre les éléments                            |
| `flex`            | élément      | Définit comment il grandit, rétrécit et sa taille de base    |



#### Valeurs usuelles de `justify-content` (axe principal)

| Valeur          | Effet                                                        |
| --------------- | ------------------------------------------------------------ |
| `flex-start`    | Éléments au début de l'axe (défaut)                          |
| `center`        | Éléments centrés                                             |
| `flex-end`      | Éléments à la fin de l'axe                                   |
| `space-between` | Premier et dernier aux extrémités, espace réparti entre les deux |
| `space-around`  | Espace égal autour de chaque élément                         |
| `space-evenly`  | Espaces strictement identiques, bords compris                |



#### Valeurs usuelles de `align-items` (axe transversal)

| Valeur       | Effet                                                        |
| ------------ | ------------------------------------------------------------ |
| `stretch`    | Les éléments s'étirent sur toute la hauteur du conteneur (défaut) |
| `flex-start` | Alignés au début de l'axe transversal                        |
| `center`     | Centrés sur l'axe transversal                                |
| `flex-end`   | Alignés à la fin de l'axe transversal                        |
| `baseline`   | Alignés sur la ligne de base de leur texte                   |