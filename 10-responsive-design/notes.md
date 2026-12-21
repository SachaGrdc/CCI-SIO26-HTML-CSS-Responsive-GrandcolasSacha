# Séance 10 — Le responsive design et les media queries

*Fiche étudiant — 3 h — méthode : [annexe A](../12.%20-%20Annexes/A-consignes-etudiants.md)*

**Objectif général :** comprendre comment adapter une page web aux différentes tailles d'écran.





## Recherche autonome assistée par l'IA (35 min)

- Pourquoi une page doit-elle être responsive ?
- À quoi sert `meta viewport` ?
- Comment fonctionne une media query ?
- Quelle différence existe-t-il entre une largeur fixe et une largeur fluide ?
- Comment choisir un point de rupture ?
- Pourquoi faut-il tester une page à plusieurs largeurs d'écran ?





1. Parce que les gens consultent un les sites web sur différents types d'écrans (téléphone, tablette, ordinateur) en portrait ou en paysage. Sans adaptation il faut zoomer ou faire défiler horizontalement. Une page responsive utilise un seul code HTML/CSS pour tous les écrans et les moteurs de recherche la favorisent
2. La balise `meta viewport` indique aux navigateurs mobiles comment ajuster la taille et l'échelle de la page. Elle force la largeur du site à correspondre à la largeur réelle de l'écran (`width=device-width`) avec un zoom à 100 % (`initial-scale=1.0`), évitant ainsi que le téléphone n'affiche une version miniaturisée et illisible de la page bureau.
3. Une media query (`@media`) agit comme une condition logique en CSS qui applique des styles uniquement si l'appareil respecte certains critères. Le navigateur vérifie les dimensions ou l'orientation de l'écran et active automatiquement les règles CSS correspondantes dès que la condition définie (par exemple une largeur minimale de 768 pixels) est remplie.
4. Une largeur fixe utilise des unités absolues comme le pixel (`px`), ce qui fige la taille d'un élément et provoque souvent un défilement horizontal sur mobile. À l'inverse, une largeur fluide utilise des unités relatives (comme les `%` ou `vw`), permettant aux éléments de s'étirer ou de rétrécir proportionnellement à la taille de l'écran
5. Il faut choisir un point de rupture en fonction du contenu, exactement au moment où le design « casse » lorsqu'on redimensionne la fenêtre (texte illisible ou éléments qui se chevauchent). Bien que des repères standards existent (480 px, 768 px, 1024 px), c'est l'adaptation visuelle du contenu qui dicte le bon seuil et non la taille d'un appareil précis.
6. Tester sur plusieurs largeurs est indispensable car il existe une multitude de résolutions différentes au-delà des formats classiques mobile, tablette et PC. Redimensionner librement la fenêtre permet de repérer les débordements horizontaux, les images coupées ou les boutons difficiles à cliquer sur des tailles d'écran intermédiaires.