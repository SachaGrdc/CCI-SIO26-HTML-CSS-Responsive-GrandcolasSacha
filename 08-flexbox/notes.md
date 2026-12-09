# Séance 8 — Organiser les éléments avec Flexbox

*Fiche étudiant — 3 h — méthode : [annexe A](../12.%20-%20Annexes/A-consignes-etudiants.md)*

**Objectif général :** utiliser Flexbox pour aligner, répartir et organiser des éléments dans une mise en page.



## Recherche autonome assistée par l'IA (35 min)

- Quels problèmes Flexbox permet-il de résoudre ?
- Quelle différence existe-t-il entre l'axe principal et l'axe transversal ?
- Quelle différence existe-t-il entre `justify-content` et `align-items` ?
- Comment répartir plusieurs éléments sur une ligne ?
- Comment permettre aux éléments de revenir à la ligne lorsque l'espace manque ?



1. Flexbox sert à organiser des éléments dans une seule direction (en ligne ou en colonne). Il permet d'aligner et de centrer facilement y compris verticalement, de répartir l'espace entre les éléments et de les adapter à la taille disponible. Il remplace les anciennes techniques comme `float` ou les marges calculées à la main, on l'active sur le conteneur parent avec `display: flex`

2. L'axe principal est la direction dans laquelle les éléments sont placés : horizontal par défaut (`flex-direction: row`). L'axe transversal lui est perpendiculaire : vertical par défaut. Avec `flex-direction: column` les deux axes s'inversent. Les propriétés d'alignement dépendent de ces axes, pas de « horizontal » ou « vertical »

3. `justify-content` aligne et répartit les éléments sur l'axe principal. `align-items` les aligne sur l'axe transversal.

   ```css
   .conteneur {
     display: flex;
     justify-content: center; /* axe principal */
     align-items: center;     /* axe transversal */
   }
   ```

4. On utilise `justify-content` sur le conteneur :

   - `space-between` : le premier élément est à gauche, le dernier à droite, l'espace est réparti entre les deux.
   - `space-around` : espace égal autour de chaque élément.
   - `space-evenly` : espaces strictement identiques, bords compris.
   - `gap` fixe un écart minimum constant entre les éléments.

   Exemple : 

   ```css
   .menu {
     display: flex;
     justify-content: space-between;
     gap: 1rem;
   }
   ```

5. Il faut utiliser `flex-wrap: wrap` car de base les éléments se compriment lorsqu'il n'y a plus de place sur la ligne

   ### 