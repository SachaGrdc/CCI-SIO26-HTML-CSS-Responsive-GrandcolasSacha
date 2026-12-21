## Formalisation (20 min)

Synthèse : syntaxe de `meta viewport` et `@media`, unités fluides, démarche pour choisir un point de rupture, méthode de test.





#### Syntaxe de `meta viewport` et `@media`

**Balise HTML indispensable (à placer dans le `<head>`) :**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

`width=device-width` : aligne la largeur du viewport sur celle de l'écran de l'appareil.

`initial-scale=1.0` : fixe le niveau de zoom initial à 100 %.

**Structure d'une media query (approche Mobile-First) :**

```css
/* Styles de base (Mobile) : appliqués partout */
.grille {
  display: grid;
  grid-template-columns: 1fr; /* 1 colonne */
  gap: 1rem;
}

/* Point de rupture : écrans de 768px et plus */
@media (min-width: 768px) {
  .grille {
    grid-template-columns: repeat(2, 1fr); /* 2 colonnes */
  }
}

/* Point de rupture : écrans de 1024px et plus */
@media (min-width: 1024px) {
  .grille {
    grid-template-columns: repeat(3, 1fr); /* 3 colonnes */
  }
}
```

#### Unités fluides essentielles

| Unité       | Référence                                         | Usage recommandé                                      |
| ----------- | ------------------------------------------------- | ----------------------------------------------------- |
| `%`         | Taille du **conteneur parent**                    | Largeurs de blocs, images (`max-width: 100%`)         |
| `rem`       | Taille de police racine (`<html>`, souvent 16 px) | Typographie, marges, espacements cohérents            |
| `em`        | Taille de police de l'élément ou du parent        | Espacements proportionnels à un composant (boutons)   |
| `vw` / `vh` | 1 % de la largeur / hauteur du **viewport**       | Sections plein écran, titres fluides (avec `clamp()`) |
| `fr`        | Fraction de l'espace libre disponible             | Répartition des colonnes dans CSS Grid                |

#### Démarche pour choisir un point de rupture

Tout d'abord il faut concevoir en Mobile-First avec une mise en page fluide (1 colonne, Flexbox ou Grid), ensuite agrandir progressivement la largeur de la fenêtre dans les outils de développement du navigateur, ensuite il faut identifier la cassure, noter la largeur exacte en pixels lorsque les lignes de texte deviennent trop longues, qu'il y a trop d'espace vide ou que le design perd son équilibre, de plus il faut aussi créer la media query à cette valeur et ajuster la disposition et enfin il est nécessaire de répéter l'opération jusqu'aux grands écrans.



#### Méthode de test rapide

1. Ouvrir l'inspecteur du navigateur (`F12` ou clic droit → *Inspecter*) et activer le mode **Responsive** (icône smartphone/tablette).
2. Tester en continu : faire glisser la poignée de redimensionnement lentement de `320px` à `1440px` pour vérifier qu'aucun élément ne déborde ni ne se chevauche entre deux points de rupture.
3. Vérifier les paliers clés, tester les formats standards (`360×800`, `768×1024`, `1024×768`, `1280×720`, `1440×900`) ainsi que l'orientation paysage.
4. Valider sur un appareil réel, si possible ouvrir la page sur un vrai smartphone pour tester le confort tactile (taille des boutons, défilement au doigt) et le rendu des polices.