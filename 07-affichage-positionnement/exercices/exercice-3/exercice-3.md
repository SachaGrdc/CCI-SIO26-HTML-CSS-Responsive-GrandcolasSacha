### Exercice 3 — Comprendre le positionnement

**Objectif :** positionner un élément par rapport à un conteneur et expliquer son comportement.
**Durée indicative :** 25 min



Valeur de position : 

| Consigne                                                 | Élément    | `position` | Référentiel                                                  |
| -------------------------------------------------------- | ---------- | ---------- | ------------------------------------------------------------ |
| 1. Carte de 300px, bordure et fond, dans le flux normal  | `.carte`   | `relative` | Sa propre position normale (aucun décalage appliqué ici). Elle reste dans le flux et devient le point de repère du badge. |
| 2. Badge à 10px du haut et 10px de la droite de la carte | `.badge`   | `absolute` | La carte, car c'est son ancêtre positionné le plus proche. `top` et `right` se mesurent depuis le bord intérieur de la carte (à l'intérieur de la bordure), quelle que soit la place de la carte dans la page. |
| 3. Le badge ne décale pas le contenu                     | `.badge`   | `absolute` | Même valeur que la consigne 2 : un élément en `absolute` sort du flux, la carte ne lui réserve aucune place, donc le titre et les paragraphes ne bougent pas. |
| 4. Bandeau toujours visible en bas de la fenêtre         | `.bandeau` | `fixed`    | La fenêtre du navigateur (viewport) : `bottom: 0` colle le bandeau au bas de la fenêtre, même quand on défile. |
| 4 (suite). Ne pas cacher la fin du contenu               | `main`     | (aucune)   | Comme le bandeau `fixed` sort du flux, il recouvre la fin de la page. Un `padding-bottom` de 60px sur `main` (le bandeau fait 50px) laisse la place nécessaire. |
| 5. Texte décalé de 20px à droite et 10px vers le bas     | `.decale`  | `relative` | Sa propre position normale : `left: 20px` le pousse vers la droite et `top: 10px` vers le bas. Sa place d'origine reste réservée dans le flux, donc les voisins ne bougent pas. |



