# Séance 9 — Organiser les éléments avec CSS Grid

*Fiche étudiant — 3 h — méthode : [annexe A](../12.%20-%20Annexes/A-consignes-etudiants.md)*

**Objectif général :** utiliser CSS Grid pour créer des mises en page organisées en lignes et en colonnes.



## Recherche autonome assistée par l'IA (35 min)

- Comment fonctionne CSS Grid ?
- Quelle différence existe-t-il entre Grid et Flexbox ?
- Comment créer une grille de trois colonnes ?
- Que signifie l'unité `fr` ?
- Comment fonctionne `minmax()` ?



1. CSS Grid sert à placer les éléments d'une page dans une grille avec des lignes et des colonnes. On met `display: grid` sur le bloc parent puis on indique combien de colonnes on veut. Les éléments à l'intérieur se rangent tout seuls dans les cases.

2. Flexbox gère une seule direction à la fois, en ligne ou en colonne. Grid gère les deux en même temps. 

3. Pour créer une grille de trois colonne : 

   ```css
   .grille {
     display: grid;
     grid-template-columns: 1fr 1fr 1fr;
   }
   ```

4. `fr` veut dire « fraction ». C'est une part de la place disponible. Par exemple, avec `1fr 2fr` la deuxième colonne est deux fois plus large que la première.
5. `minmax()` permet de donner une taille minimum et une taille maximum. Avec `minmax(200px, 1fr)` la colonne fait au moins 200 px et peut s'agrandir s'il reste de la place.