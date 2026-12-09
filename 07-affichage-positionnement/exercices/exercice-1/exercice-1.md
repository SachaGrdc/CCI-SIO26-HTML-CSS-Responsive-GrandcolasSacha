### Exercice 1 — Observer le flux normal

**Objectif :** prévoir puis expliquer le comportement d'éléments de type bloc et en ligne dans le flux normal.
**Durée indicative :** 25 min



### 1. Mes prévisions 

Je m'attends à ce que le `span` devienne un rectangle jaune de 200 x 50 px, que le lien ai un fond bleu avec de l'espace tout autour et que les deux div soient deux bandes vertes et que toutes ces éléments se trouvent sur la même ligne et que les deux `div`  ainsi que le titre `h1` soient chacune sur des lignes différentes



### 2. Observations

#### Règles de `.a`

| Règle                 | Effet visible ? | Explication                                                  |
| --------------------- | --------------- | ------------------------------------------------------------ |
| `width: 200px`        | Non             | Un élément en ligne ignore `width`. Il ne prend que la largeur de son contenu. |
| `height: 50px`        | Non             | Un élément en ligne ignore `height`. Le fond jaune a la hauteur d'une ligne de texte. |
| `margin: 20px`        | En partie       | Les marges gauche et droite fonctionnent : le texte autour est écarté de 20px. Les marges haut et bas n'ont aucun effet sur un élément en ligne. |
| `background: #ffe066` | Oui             | Le fond s'applique, mais seulement derrière le texte « un span ». |



#### Règles de `.b`

| Règle                 | Effet visible ? | Explication                                                  |
| --------------------- | --------------- | ------------------------------------------------------------ |
| `padding: 15px`       | Oui             | Le fond bleu s'agrandit de 15px sur les 4 côtés. À gauche et à droite, le padding écarte les voisins. En haut et en bas, il agrandit seulement le fond : il ne change pas la hauteur de la ligne et ne repousse donc pas les autres éléments. |
| `background: #a5d8ff` | Oui             | Le fond s'applique sur le contenu et le padding.             |



#### Règles de `.c` et `.d`

| Règle          | Effet visible ? | Explication                                                  |
| -------------- | --------------- | ------------------------------------------------------------ |
| `height: 40px` | Oui             | Un bloc respecte `height`.                                   |
| `background`   | Oui             | Le fond s'applique sur toute la largeur, car un bloc prend toute la largeur disponible. |



#### Comparaison avec mes prévisions

Le span n'est pas un rectangle de 200 x 50 px car `width` et `height` sont ignorés, les deux `div` sont bien des bandes vertes, les éléments se trouvent bien sur la même ligne sauf `h1` comme prévu. Le lien a bien un fond bleu tout autour.



### 3. Ajout de `display: block` dans `.a`

Le span passe sur sa propre ligne et coupe le paragraphe en trois : « Avant le texte, », puis le rectangle, puis « puis un lien et du gras. » sur la ligne suivante. `width: 200px` et `height: 50px` sont maintenant pris en compte , le fond jaune est un vrai rectangle de 200 x 50 px collé à gauche. `margin: 20px` agit sur les 4 côtés donc il y a 20px de vide au-dessus et en dessous.



### 4. Classement

| Élément  | Mode par défaut |
| -------- | --------------- |
| `h1`     | block           |
| `p`      | block           |
| `div`    | block           |
| `span`   | inline          |
| `a`      | inline          |
| `strong` | inline          |