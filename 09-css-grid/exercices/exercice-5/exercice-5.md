### Exercice 5 — Réparer puis compléter une galerie

**Objectif :** diagnostiquer une feuille CSS Grid qui ne fonctionne pas, puis la faire évoluer.

#### 1. Erreurs trouvées

| Propriété fautive      | Pourquoi c'est faux                                          | Correction              |
| ---------------------- | ------------------------------------------------------------ | ----------------------- |
| `display: gird`        | Il y a une faute de frappe, `gird` n'existe pas donc il est ignoré, `.galerie` reste donc en `display: block` | `display: grid`         |
| `grid-template-column` | Il manque le s ,la propriété s'appelle `grid-template-columns` | `grid-template-columns` |
| `repeat(3 1fr)`        | Il manque la virgule entre les deux arguments de `repeat()`  | `repeat(3, 1fr)`        |
| `gap: 20`              | Il manque l'unité, une longueur CSS doit avoir une unité     | `gap: 20px`             |

### CSS corrigé (trois colonnes égales)

```css
.galerie {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    max-width: 900px;
    margin: 0 auto;
}
```

### Comment les erreurs ont été repérées

- Dans l'onglet « Éléments » des outils de développement, le panneau « Styles » affiche les propriétés invalides barrées avec un triangle d'avertissement : `display: gird`, `grid-template-column`, `grid-template-columns: repeat(3 1fr)` et `gap: 20`.
- L'onglet « Calculé » indique `display: block` au lieu de `grid` et l'élément n'a pas de pastille « grid » dans l'arbre HTML.
- Les erreurs se masquent entre elles, tant que `display: gird` n'est pas corrigé la grille n'existe pas. Il faut donc corriger une erreur à la fois et recontrôler après chaque correction.

## 2. Évolution : colonnes d'au moins 220px

```css
.galerie {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    max-width: 900px;
    margin: 0 auto;
}
```

- `minmax(220px, 1fr)` : chaque colonne fait au moins 220px et se partage l'espace restant à parts égales.
- `repeat(auto-fit, …)` : le navigateur met autant de colonnes qu'il peut en faire tenir, selon la largeur disponible.
- `auto-fit` plutôt que `auto-fill` : les colonnes vides sont supprimées donc les photos occupent toute la largeur.



## 4. Comportement observé

La largeur de la galerie est celle de la fenêtre moins 16px (marges par défaut de `body`), plafonnée à 900px par `max-width`.

| Largeur de la fenêtre | Colonnes | Largeur d'une photo | Disposition des 8 photos                                     |
| --------------------- | -------- | ------------------- | ------------------------------------------------------------ |
| 1200px                | 3        | environ 287px       | 3 + 3 + 2 : la dernière ligne n'a que 2 photos, la troisième case reste vide |
| 700px                 | 2        | 332px               | 4 lignes de 2 photos                                         |
| 400px                 | 1        | 384px               | 8 lignes, les photos sont empilées                           |

- À 1200px, la galerie est plafonnée à 900px par `max-width`, donc il y a au plus 3 colonnes. Sans `max-width`, il y en aurait davantage.
- Dans tous les cas, l'espace entre les photos reste de 20px et il n'y a pas de barre de défilement horizontale.