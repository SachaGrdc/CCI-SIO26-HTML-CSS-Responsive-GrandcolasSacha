

## Phase 6 — Vérification des acquis (15 min, sans IA)

Aucun assistant IA n'est autorisé. Le navigateur et les notes personnelles sont autorisés. Rédiger les réponses en markdown dans `07-affichage-et-positionnement/exercices/verification.md`.



1. Les éléments qui seront sur la même ligne seront B et C car la balise `span` est une balise inline contrairement a `div` et `p`. Au contraire A est seul sur sa ligne, D également et E n'est pas sur une ligne il n'est pas dans le flux (il est en absolute)

2. `s1` est a hauteur et largeur du texte car c'est un élément de ligne tandis que `s2` a 100px de largeur et 40 px de hauteur car il comporte l'attribut `inline-block`.

3. La largeur de D est de 150px car il prend compte de `.boite` qui fait 300px 

4. E est positionné par rapport à la page, il est en `absolute` donc les autres éléments se placent comme si il n'existait pas.

5. Les hypothèses sont vraies car A seul sur sa ligne, B  et C sont sur la même ligne, D à 150px de large. E se colle au coin supérieur droit de la fenêtre, voici le code corrigé : 

   ```css
   .boite {
       position: relative;
       width: 300px;
       border: 1px solid #333;
   }
   ```

6. Il ne faut pas utiliser `absolute` dans toute la page parce que chaque élément sort du flux, il ne repousse plus les autres, donc ils peuvent se chevaucher, les positions sont fixes donc la page s'adapte mal aux différentes tailles d'écrans, si le contenu change (texte plus long ou image plus grande) la mise en page casse et le code devient plus difficile à maintenir