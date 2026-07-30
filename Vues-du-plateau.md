# Vues du plateau — 1D, 2D, 3D

Le plateau se regarde de trois façons, sélectionnables par la bascule en haut à gauche, **dans l'ordre des dimensions : 1D · 2D · 3D**. Elles ne sont pas trois programmes différents : ce sont trois rendus d'un seul et même état de jeu.

| | 1D | 2D | 3D |
|---|---|---|---|
| Support | `<pre>` texte | `<canvas>` | `<canvas>` WebGL (Three.js) |
| Rendu | 61 caractères | dessin complet, skins, animations | scène éclairée, caméra orbitale |
| Jouable | **oui** | oui | **oui** |
| Hors-ligne | oui | oui | oui (Three.js auto-hébergé) |

## Le principe : un seul point d'entrée

La règle qui tient l'ensemble est simple et vaut d'être rappelée à quiconque ajoute une vue :

> **Une vue ne connaît aucune règle du jeu. Elle désigne une case, rien de plus.**

Concrètement, la 1D comme la 2D aboutissent toutes deux à `handleClick(r, c)`. C'est là — et là seulement — que vivent la sélection, la validation du coup, l'application et le score. Une vue qui réimplémenterait ne serait-ce que la contrainte d'alignement de la sélection finirait tôt ou tard par diverger du moteur, en silence.

La synchronisation entre vues n'a donc pas besoin d'être écrite : `handleClick` se termine par `drawBoard()`, qui rafraîchit au passage la 1D et la 3D si elles sont actives. Jouer un coup dans une dimension le fait apparaître dans les deux autres. On peut changer de vue en pleine partie sans rien perdre.

Les verrous d'interaction sont eux aussi partagés, et doivent être répliqués à l'identique par toute vue jouable :

- partie terminée
- navigation en replay — sauf en exploration de variante
- tour de l'IA (`gameMode === 'ai' && currentTurn !== humanColor`)

En 1D, `_1dCanPlay()` les applique et la vue affiche `(lecture seule)` quand l'un d'eux tombe.

## La vue 1D

Le plateau en caractères, monochrome, sur fond noir — l'esprit d'une invite de commande. Utile pour lire une position sans distraction, la copier dans un message, ou jouer au clavier-souris sans quitter le texte.

```
 I     O O O O O
 H    O O O O O O
 G   . . O O O . .
 F  . . . . . . . .
 E . . . . . . . . .
 D  . . . . . . . .
 C   . . @ @ @ . .
 B    @ @ @ @ @ @
 A     @ @ @ @ @

   O = noirs   @ = blancs   . = case vide
```

Deux contraintes de rendu, non négociables :

- **Aucun caractère ajouté pour signaler un état.** Une sélection marquée par des crochets décalerait la rangée et casserait l'alignement des neuf lignes. La sélection est donc rendue en **vidéo inverse**, la convention du terminal, qui n'occupe aucune colonne supplémentaire.
- **La zone de clic est élargie sans déplacer quoi que ce soit.** Une lettre seule fait une cible minuscule au doigt ; le rembourrage qui l'agrandit est compensé par une marge négative de valeur égale. La grille ne bouge pas d'un pixel.

## Les options de rendu de `drawBoard`

`drawBoard(opts)` sert **tous** les plateaux de l'application : la partie, l'Éditeur, les Puzzles, l'Analyse, le Tutoriel. Certaines couches qu'il dessine appartiennent pourtant à la partie en cours et n'ont aucun sens ailleurs. D'où ce contrat, à respecter par tout nouveau plateau :

| Option | Effet | Qui l'utilise |
|---|---|---|
| `canvasId` | plateau cible | tous |
| `board`, `selected`, `turn` | état à dessiner | tous |
| `hideGutter` | masque la gouttière | Tutoriel |
| `gutterCounts` | impose le contenu de la gouttière : `{black, white}` | Analyse |
| `puzzleCaptured` | gouttière du mode puzzle | Puzzles |
| `hideGameOverlays` | supprime flèche du dernier coup **et** halos de menace | Éditeur, Puzzles, Analyse, Tutoriel |

**Le piège, rencontré deux fois.** `drawLastMoveArrow` lit `boardSnapshots` et `drawThreats` lit le plateau global : appliqués sans condition, ils affichent l'état de la *partie précédente* sur un plateau qui n'a rien à voir. Le même défaut s'était produit avec les billes éjectées, réglé par `hideGutter` ; il s'est reproduit tel quel avec la flèche, faute d'avoir généralisé le principe. D'où la règle :

> Toute couche qui lit un état global de la partie doit être conditionnée par une option, et cette option activée par défaut sur les plateaux qui ne sont pas la partie.

## Billes éjectées : deux affichages

Deux lectures légitimes de la gouttière coexistent, au choix dans **Paramètres** :

- **à leur point de sortie** (défaut) — chaque bille reste là où elle a quitté le plateau, ce qui montre d'un coup d'œil par où l'adversaire a percé ;
- **rangées en bas** — alignées dans l'ordre, plus rapides à compter.

En replay, l'affichage ne dépend d'aucun de ces deux modes : la gouttière est reconstruite depuis les compteurs du snapshot affiché. `gutterMarbles` est un cumul de la partie entière, vidé seulement par `resetGutterPositions()` — s'y fier en replay revenait à montrer le score final sur toutes les positions.

## Indices de coups : un calcul, deux vues

Comme le rendu, le calcul des cases jouables ne doit exister qu'à un seul endroit. `computeMoveHints(sel, turn, board)` et `computePlayableCells(turn, board)` vivent en dehors de `drawBoard` et sont appelées à l'identique par la 2D et par la 1D — la 1D ne réimplémente rien, elle demande au même moteur et se contente de colorer la réponse.

Ce point a été raté une première fois : le calcul vivait en clair *dans* `drawBoard`, écrit pour la 2D uniquement. L'extraire sans le réécrire demandait une preuve, pas une relecture — un test compare l'ancien algorithme et la nouvelle fonction sur six scénarios (bille seule, trio en ligne, coup en flèche, directions multiples) avant de considérer l'extraction sûre.

En 1D, les couleurs reprennent exactement celles de la 2D : vert (`#4a9463`) pour une case libre où la sélection peut aller, rouge (`#e05c4b`) pour une bille adverse qu'elle peut pousser. Une règle stricte s'y ajoute :

> Une bille n'est **jamais** teintée ni surlignée pour signaler qu'elle peut jouer. Sa couleur ne dit qu'une chose — noire ou blanche — et rien d'autre ne doit s'y superposer.

Un premier essai enfreignait cette règle : les billes ayant au moins un coup légal étaient surlignées en vert avant sélection, sur le modèle du Mode Enfant en 2D (`computePlayableCells`). Retiré sur remarque directe : recolorer une pièce la rend illisible en tant que pièce. Un test dédié échoue si la règle CSS correspondante (`.c1d.jouable`, `lg-jouable`) réapparaît dans le fichier — `computePlayableCells` reste disponible pour le Mode Enfant en 2D, la 1D ne l'appelle simplement plus.

## Repères de coordonnées en 1D

Activés par le même réglage qu'en 2D (**Aides → Coordonnées des cases**), pas par un nouveau. Les lettres A–I sont directes ; les chiffres 1–9 demandent plus de soin, parce que la notation Aba-Pro n'est **pas** une grille cartésienne : ce sont des diagonales nord-ouest/sud-est, chacune repérée par son extrémité bas-droite.

Concrètement, la diagonale 9 se termine en `e9` : son repère se pose donc au prolongement de cette case précise — une ligne plus bas, une colonne plus à droite — pas à l'aplomb de la rangée E. Se fier à « 9 contre la rangée E » (ce qu'on ferait sur une grille ordinaire) place le chiffre une ligne trop haut. Chaque repère est vérifié contre le vrai convertisseur `coordToABAPRO`, jamais contre une colonne recopiée à la main — c'est ce contrôle qui a révélé l'erreur de placement initiale.

Les neuf repères dessinent ainsi les deux arêtes de l'angle bas-droit du plateau, qui se rejoignent sur le 5 : `1` à `5` en pied, au pas de deux colonnes ; `5` à `9` le long du bord, un cran par rangée. Le bord des repères reste parallèle au bord des cases — lettre et chiffre toujours à égale distance de la dernière case de leur rangée.

## Vue 3D : le picking

La 3D est jouable. Comme les deux autres vues, elle ne fait que résoudre une interaction en `(r, c)` puis appeler `handleClick(r, c)` — le point d'entrée reste unique.

**Cibles de picking dédiées, pas les meshes visibles.** Une tentation naturelle est de raycaster directement les trous et les billes affichés à l'écran. Deux raisons d'avoir préféré un plan invisible par case (`PlaneGeometry`, tagué `userData = {r, c}`), construit une fois et jamais reconstruit :

- **Indépendance de l'état du plateau.** Une case vide (trou) et une case occupée (bille) sont deux géométries différentes ; une cible constante évite de recombiner deux tableaux à chaque clic, et reste valable même entre deux appels de `sync()`.
- **Un défaut géométrique réel**, trouvé en testant avec un vrai moteur Three.js (`Raycaster` fonctionne en pur calcul, sans GPU — testable en Node). Le trou est un cylindre à capuchon en éventail de triangles, qui partagent un sommet central. Viser exactement le centre mathématique d'une case — ce qu'un joueur fait naturellement — pouvait rater ce sommet par un pur artefact flottant, dans un test qui rejouait un clic pixel-parfait au centre recalculé d'une case. Un plan (quatre sommets de coin, aucun sommet partagé) n'a pas ce défaut.

**Tap contre glissé de caméra.** Le seuil est le même qu'en 2D (18 px de déplacement entre `pointerdown` et `pointerup`). En-deçà, c'est un tap : la case sous le pointeur est résolue et envoyée à `handleClick`. Au-delà, c'est un glisser de caméra, et rien n'est envoyé — sinon la moindre rotation de vue sélectionnerait une bille au passage. La rotation elle-même n'est jamais bloquée par ce seuil : même un tap fait déjà avancer imperceptiblement la caméra, comme sur les deux autres vues aucune interaction n'a d'effet de bord cosmétique inattendu.

**Sélection et indices, mêmes fonctions que la 1D.** `computeMoveHints` et le tableau global `selected` pilotent des anneaux et des disques ajoutés à côté des billes (anneau doré = sélection, anneau rouge = poussée possible, disque vert = déplacement possible) — jamais une recoloration du matériau d'une bille. C'est l'exact analogue 3D de la règle déjà posée pour la 1D : *une bille ne dit qu'une chose, noire ou blanche, et rien d'autre ne s'y superpose.*

`window.canInteractWithBoard()` (les mêmes trois verrous que partout ailleurs — partie finie, replay hors exploration de variante, tour de l'IA) est le nom canonique depuis que la 3D en a eu besoin ; `window._1dCanPlay` reste un alias.

## Une seule boîte pour les trois vues

Les trois vues doivent occuper exactement le même espace à l'écran, pour que changer de dimension ne déplace rien sous l'œil. Ça n'a pas toujours été le cas : chacune avait sa propre technique de dimensionnement — le canvas 2D via `max-width`/`height:auto` sur ses attributs natifs, la 1D via `aspect-ratio` + padding, la 3D via `aspect-ratio` seule. Deux media queries mobiles aggravaient l'écart : à certaines largeurs, `#board` et `#board-3d` recevaient chacun un `max-width` explicite, sans équivalent pour `#board-1d`, qui restait à sa taille naturelle pendant que les deux autres rétrécissaient ensemble.

Un conteneur unique, `#board-stage`, porte désormais seul la taille (640 px de base, `max-width:100%`, `aspect-ratio:1`) et le centrage (`margin:0 auto`). Les trois vues ne sont plus que des enfants en `position:absolute; inset:0`, qui en remplissent chacune 100 % — bit pour bit la même boîte, quelle que soit celle qui est active. Les deux media queries ne redéclarent plus qu'une seule règle (`#board-stage { max-width: … }`) au lieu de deux tenues manuellement synchronisées.

> Toute nouvelle vue rejoint `#board-stage` en `position:absolute; inset:0`, jamais avec sa propre largeur ou son propre centrage.

## Ajouter une vue

1. Rendre à partir de `board`, jamais d'un état recopié.
2. Faire aboutir chaque interaction à `handleClick(r, c)`.
3. Répliquer les trois verrous d'interaction (`canInteractWithBoard`).
4. Se brancher sur `drawBoard()` pour le rafraîchissement, via un `refreshXIfActive` sur le modèle existant.
5. Ne réimplémenter aucune règle. S'il faut en écrire une, c'est que le moteur doit l'exposer — `computeMoveHints` et `computePlayableCells` en sont l'illustration pour les indices de coups.
6. Rejoindre `#board-stage` en `position:absolute; inset:0` — jamais une taille ou un centrage indépendants.
