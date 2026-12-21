### Exercice 1 — Identifier les problèmes

**Objectif :** diagnostiquer pourquoi une page déborde horizontalement sur écran étroit.



### Tableau des causes identifiées

| Élément                  | Propriété et valeur                             | Problème                                                     |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------ |
| `<head>`                 | pas de `meta viewport`                          | Sur mobile, la page est affichée à environ 980px puis réduite |
| `.bandeau` et `.pied`    | `width: 100%` avec `padding: 20px 40px`         | Le padding s'ajoute à la largeur : 100 % + 80px, donc ça dépasse |
| `.page`                  | `width: 1100px`                                 | Largeur fixe, trop grande pour un petit écran                |
| `.photo`                 | `width: 900px; height: 300px`                   | Largeur fixe, et l'image sera déformée                       |
| `.activites` et `.carte` | `width: 340px` sur les cartes, sans `flex-wrap` | Les 3 cartes restent sur une ligne et deviennent trop larges ensemble |
| `.menu a`                | `width: 180px`                                  | 4 liens de 180px font trop large sur un écran étroit         |

### Largeur d'apparition du défilement horizontal
Le défilement horizontal est présent à toutes les largeurs, car `.bandeau` et `.pied` dépassent de 80px. À 375px, la page fait 1100px de large (à cause de `.page`)

### Méthode utilisée
Tout d'abord, j'ai ouvert le fichier `index.html` dans le navigateur puis activé les outils de développement avec la touche `F12`. Ensuite, je suis passé en mode appareil et j'ai réglé la largeur de la fenêtre à `375px` afin de voir le débordement horizontal. J'ai alors survolé chaque balise HTML dans l'onglet Elements pour repérer visuellement les éléments dont le cadre dépassait à droite de l'écran. Puis, j'ai inspecté les règles CSS dans l'onglet Styles et vérifié les dimensions réelles (largeur, marges internes et bordures) grâce au modèle de boîte de l'onglet Computed. Enfin, j'ai agrandi progressivement la largeur de la fenêtre en mode *Responsive* pour noter le seuil exact à partir duquel la barre de défilement horizontale disparaît, soit 1186px.