
### Exercice 1 — Alignement horizontal

**Objectif :** organiser plusieurs blocs sur une ligne.
**Durée indicative :** 20 min



Question 2 : 

```css
.rangee {
    display: flex;
    gap: 20px;
    border: 2px dashed #888;
    padding: 10px;
}
```

`display: flex` met les blocs sur une seule ligne. `gap: 20px` crée exactement 20px entre deux blocs voisins



Question 3 : 

- Conteneur flex : `.rangee` car c'est l'élément qui porte `display: flex`
- Éléments flex : les trois `.bloc` car ce sont les enfants directs du conteneur flex



Question 4 : 
Quand on ajoute `<div class="bloc">4</div>`, le nouveau bloc s'ajoute sur la même ligne que les 3 autres  avec 20px d'écarts. Quand on réduit la taille de la fenêtre les blocs rétrécissent.



Question 5 :
Par défaut, `flex-direction` vaut `row` :

- **Axe principal :** horizontal, de gauche à droite. C'est le long de cet axe que les blocs se placent côte à côte.
- **Axe transversal :** vertical, de haut en bas.