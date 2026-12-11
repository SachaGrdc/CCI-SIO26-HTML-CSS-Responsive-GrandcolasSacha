## Formalisation (20 min)

Synthèse : vocabulaire (lignes, colonnes, cellules, gouttières), propriétés étudiées avec exemples, tableau comparatif Grid/Flexbox.



#### Vocabulaire

- **Lignes** : les rangées horizontales de la grille.

- **Colonnes** : les bandes verticales de la grille.

- **Cellules** : les cases formées par le croisement d'une ligne et d'une colonne.

- **Gouttières** : les espaces entre les lignes et entre les colonnes.

  

#### Propriétés étudiées

**`display: grid`** : transforme un bloc en grille.

css

```css
.grille { display: grid; }
```

**`grid-template-columns`** : définit les colonnes.

css

```css
.grille { grid-template-columns: 200px 1fr; }
```

**`grid-template-rows`** : définit les lignes.

css

```css
.grille { grid-template-rows: 100px 300px; }
```

**`gap`** : règle la taille des gouttières.

css

```css
.grille { gap: 20px; }
```

**`fr`** : représente une part de la place disponible.

css

```css
.grille { grid-template-columns: 1fr 2fr; }
```

**`repeat()`** : évite de répéter la même valeur.

css

```css
.grille { grid-template-columns: repeat(3, 1fr); }
```

**`minmax()`** : fixe une taille minimum et maximum.

css

```css
.grille { grid-template-columns: repeat(3, minmax(200px, 1fr)); }
```

**`grid-column` et `grid-row`** : permettent à un élément d'occuper plusieurs cases.

css

```css
.titre { grid-column: 1 / 3; } /* du trait 1 au trait 3, soit 2 colonnes */
```

#### Comparatif Grid / Flexbox

|                     | Grid                             | Flexbox                   |
| ------------------- | -------------------------------- | ------------------------- |
| Direction           | Lignes et colonnes en même temps | Ligne ou colonne          |
| Activation          | `display: grid`                  | `display: flex`           |
| Taille des éléments | Surtout définie par la grille    | Dépend souvent du contenu |
| Utilisation         | Structure de page, galerie       | Menu, boutons, alignement |