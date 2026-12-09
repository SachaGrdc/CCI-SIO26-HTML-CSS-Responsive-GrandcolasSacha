## Formalisation (20 min)

Synthèse : tableau comparatif des modes d'affichage, schéma du flux normal, tableau des valeurs de `position` et de leur référentiel.



Tableau comparatif des modes d'affichage

|                    | `block`                     | `inline`                    | `inline-block`   | `none`              |
| ------------------ | --------------------------- | --------------------------- | ---------------- | ------------------- |
| Retour à la ligne  | Oui, avant et après         | Non, reste dans la ligne    | Non              | L'élément disparaît |
| Largeur            | Toute la largeur disponible | Celle du contenu            | Celle du contenu | Aucune place prise  |
| `width` / `height` | Pris en compte              | Ignorés                     | Pris en compte   | Sans objet          |
| Marges haut/bas    | Prises en compte            | Sans effet                  | Prises en compte | Sans objet          |
| Exemples           | `div`, `p`, `h1`, `section` | `span`, `a`, `strong`, `em` | `img`, `button`  | `display: none`     |





Schéma du flux normal : 

![](medias\schema_flux_normal_css.png)



Tableau des valeurs de `position` et de leur référentiel

| Valeur     | Dans le flux ?                | Positionné par rapport à…                             | Remarque                                          |
| ---------- | ----------------------------- | ----------------------------------------------------- | ------------------------------------------------- |
| `static`   | Oui                           | Sans objet (`top`, `left`… sans effet)                | Valeur par défaut                                 |
| `relative` | Oui (sa place reste réservée) | Sa propre position normale                            | Sert aussi à « ancrer » ses enfants en `absolute` |
| `absolute` | Non                           | L'ancêtre positionné le plus proche, sinon la page    | Les autres éléments l'ignorent                    |
| `fixed`    | Non                           | La fenêtre du navigateur (viewport)                   | Ne bouge pas au défilement                        |
| `sticky`   | Oui                           | Son parent, puis il reste collé au bord au défilement | Mélange de `relative` et `fixed`                  |

