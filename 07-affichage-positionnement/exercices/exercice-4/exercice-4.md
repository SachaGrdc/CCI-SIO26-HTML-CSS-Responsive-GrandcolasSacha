### Exercice 4 — Corriger un défaut de présentation

**Objectif :** analyser et corriger une page dont des éléments se chevauchent ou sortent de leur conteneur.
**Durée indicative :** 25 min



| #    | Défaut observé                                               | Cause                                                        | Correction                                                   |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1    | Le début du contenu est masqué (le titre « Bienvenue » est caché) | `.entete` est en `position: absolute` : il sort du flux, donc le contenu remonte sous l'en-tête et passe derrière lui. | Supprimer `position`, `top`, `left` et `width` : l'en-tête redevient un bloc normal, au-dessus du contenu. |
| 2    | La navigation est mal dimensionnée : les liens débordent de l'en-tête et recouvrent le contenu | `nav a` est en `display: inline`. Le padding vertical agrandit le fond bleu mais ne prend pas de place dans la ligne. De plus, `height: 80px` sur l'en-tête est trop petit pour le titre et la navigation. | Passer les liens en `display: inline-block` pour que leur padding compte, et remplacer `height: 80px` par un `padding` pour que l'en-tête s'adapte à son contenu. |
| 3    | L'encart chevauche le texte principal                        | `.encart` est en `position: absolute` avec `top: 120px` : il sort du flux et se place à un endroit fixe, par-dessus le contenu. | Supprimer `position`, `right` et `top` : l'encart suit le flux normal, donc il apparaît sous le texte principal (il vient après `main` dans le HTML). |
| 4    | Une barre horizontale parasite apparaît                      | `.pied` a `width: 100%` plus `padding: 20px` : la largeur réelle devient 100 % + 40px, ce qui dépasse de la fenêtre. | Supprimer `width: 100%` : un bloc prend déjà toute la largeur disponible, padding compris. |
| 5    | La fin du contenu est masquée                                | `.pied` est en `position: fixed; bottom: 0` : il sort du flux et recouvre le bas de la page. | Supprimer `position` et `bottom` : le pied de page se place après l'encart, à la fin du flux. |
| 6    | La largeur de l'étiquette « à lire » n'a aucun effet         | `.etiquette` est un `span`, donc un élément en ligne : il ignore `width`. | Ajouter `display: inline-block` (et `text-align: center` pour centrer le texte dans les 100px). |



#### Résultat 

Tout le contenu est dans le flux normal : en-tête, texte principal, encart puis pied de page s'affichent de haut en bas, sans chevauchement ni barre horizontale, le HTML n'a pas été modifié

