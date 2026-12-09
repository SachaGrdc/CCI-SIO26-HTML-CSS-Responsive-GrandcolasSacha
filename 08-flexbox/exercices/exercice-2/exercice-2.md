### Exercice 2 — Centrage

**Objectif :** centrer un élément dans son conteneur et expliquer les propriétés utilisées.
**Durée indicative :** 30 min



#### Question 2 : 

```css
.ecran {
    display: flex;
    justify-content: center;
    align-items: center;
    box-sizing: border-box;
    width: 100%;
    height: 300px;
    border: 2px solid #333;
    background: #f1f3f5;
}
```

J'ai ajouté `box-sizing: border-box` 



#### Question 3 : 

| Propriété                 | Rôle                                                         | Axe concerné (direction `row` par défaut) |
| ------------------------- | ------------------------------------------------------------ | ----------------------------------------- |
| `display: flex`           | Fait de `.ecran` un conteneur flex et de `.boite` un élément flex. Active les axes. | Définit les deux axes                     |
| `justify-content: center` | Centre les éléments flex le long de l'axe principal.         | Axe principal : horizontal                |
| `align-items: center`     | Centre les éléments flex le long de l'axe transversal.       | Axe transversal : vertical                |



#### Question 4 :

Le centrage est conservé, ce qui change c'est le rôle de chaque propriété car les axes s'échangent, l'axe principal devient vertical, donc `justify-content: center` centre maintenant verticalement et l'axe transversal devient horizontal donc `align-items: center` centre maintenant horizontalement.

 `justify-content` ne veut pas dire « horizontal » et `align-items` ne veut pas dire « vertical ». `justify-content` agit toujours sur l'axe principal et `align-items` toujours sur l'axe transversal. C'est `flex-direction` qui décide de la direction de ces axes.



#### Question 5 :

```html
<div class="ecran colonne groupe">
    <div class="boite">Boîte 1</div>
    <div class="boite">Boîte 2</div>
</div>
```

```css
.colonne {
    flex-direction: column;
}
.groupe {
    gap: 10px;
}
```

- `flex-direction: column` place les boîtes l'une sous l'autre.
- `justify-content: center` (axe principal, vertical) centre le groupe entier dans la hauteur de `.ecran` : les deux boîtes et l'écart de 10px forment un seul bloc centré.
- `align-items: center` (axe transversal, horizontal) centre chaque boîte horizontalement.
- `gap: 10px` sépare les deux boîtes sans utiliser de marges.