### Exercice 2 — Corriger les dimensions

**Objectif :** remplacer les dimensions inadaptées par des dimensions fluides, sans media query.



#### Modifications effectuées

| Élément / propriété           | Avant                | Après                                             | Justification                                                |
| ----------------------------- | -------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| `*` (`box-sizing`)            | rien (`content-box`) | `border-box`                                      | Le padding est inclus dans les 100%, donc `.bandeau` et `.pied` ne dépassent plus |
| `.menu` (`flex-wrap`)         | rien (`nowrap`)      | `wrap`                                            | Les liens passent à la ligne quand il n'y a plus assez de place |
| `.menu a` (`width`)           | `180px`              | supprimée                                         | Chaque lien prend la largeur de son texte                    |
| `.page` (`width`)             | `1100px`             | `width: 100%; max-width: 1100px; padding: 0 20px` | La page rétrécit sur petit écran, s'arrête à 1100px sur grand écran et le texte ne colle pas aux bords |
| `.photo` (`width` / `height`) | `900px` / `300px`    | `max-width: 100%; height: auto`                   | L'image ne dépasse pas de son bloc et garde ses proportions. |
| `.activites` (`flex-wrap`)    | rien (`nowrap`)      | `wrap`                                            | Les cartes peuvent descendre sur une nouvelle ligne.         |
| `.carte` (`width`)            | `340px`              | `flex: 1 1 260px`                                 | Les cartes s'adaptent à la place disponible sans forcer une largeur trop grande. |

#### Tests

| Largeur | Résultat                                                     |
| ------- | ------------------------------------------------------------ |
| 320px   | Pas de scroll horizontal. Le menu passe à la ligne, l'image rétrécit et les cartes sont l'une sous l'autre. |
| 375px   | Pas de scroll horizontal. Menu sur 2 lignes, cartes empilées, image pas déformée. |
| 768px   | Pas de scroll horizontal. Menu sur 1 ligne, 2 cartes en haut et 1 en dessous. |
| 1024px  | Pas de scroll horizontal. Les 3 cartes tiennent sur une seule ligne. |
| 1440px  | Pas de scroll horizontal. Le bloc `.page` reste centré à 1100px. |