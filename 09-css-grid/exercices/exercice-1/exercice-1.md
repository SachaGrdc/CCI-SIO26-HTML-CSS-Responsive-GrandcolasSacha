### Exercice 1 — Créer une grille

**Objectif :** disposer des éléments en colonnes de largeur égale avec CSS Grid.

**Énoncé :** à partir du HTML ci-dessous, afficher les six cartes sur **deux lignes de trois colonnes** de même largeur, séparées par un espace de 16px (horizontalement et verticalement).



Tout d'abord j'ai utilisé `display: grid`  pour transformer la section en grille, ensuite `grid-template-columns: repeat(3, 1fr)` permet de créer trois colonnes de même largeur et enfin `gap: 16px` ajoute un espace de 16px entre les cartes horizontalement et verticalement.

