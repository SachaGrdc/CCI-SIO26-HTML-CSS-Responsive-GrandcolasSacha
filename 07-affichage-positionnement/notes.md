# Séance 7 — Les modes d'affichage et le positionnement CSS

*Fiche étudiant — 3 h — méthode : [annexe A](../12.%20-%20Annexes/A-consignes-etudiants.md)*

**Objectif général :** comprendre le comportement des éléments dans le flux normal du document et les effets des principales propriétés de positionnement.



## Recherche autonome assistée par l'IA (35 min)

- Quelle différence existe-t-il entre `block` et `inline` ?
- Pourquoi un élément en ligne ne se comporte-t-il pas comme un élément de type bloc ?
- Quelle différence existe-t-il entre `relative` et `absolute` ?
- Par rapport à quel élément un élément en position absolue est-il positionné ?
- Pourquoi le positionnement absolu ne doit-il pas être utilisé pour toute la mise en page ?



1) `block` prend toute la largeur disponible et commence sur une nouvelle ligne, on peut également lui donner une largeur, une hauteur ainsi que des marges alors que `inline` ne prend que la place nécessaire pour son contenu et reste sur la même ligne que le reste du texte
2) Parce qu'il est conçu pour s'insérer dans une ligne de texte. Il ignore donc `width` et `height` et ses marges haut et bas n'ont pas d'effet. Pour qu'il se comporte comme un bloc il faut changer son `display` (`block` ou `inline-block`)
3) `relative` reste à sa place dans la flux et on le décale par rapport à sa position normale avec `top` `left` `right` etc... 
   `absolute` sort du flux, les autres éléments font comme s'il n'existait pas et on le place à un endroit précis avec `top`, `left`, etc...
4) Par rapport à son ancêtre positionné le plus proche, c'est-à-dire un parent avec `position: relative`, `absolute`, `fixed` ou `sticky`. S'il n'y en a aucun il est positionné par rapport à la page (`<body>`). On met donc souvent `position: relative` sur le parent pour « ancrer » l'enfant
5) Les éléments sortent du flux donc ils ne poussent plus les autres, donc ils peuvent se chevaucher, le site s'adapte mal aux différentes tailles d'écran (mobile, tablette) car les positions sont fixes. Si le contenu change (texte plus long, image plus grande), la mise en page casse et c'est difficile à maintenir





