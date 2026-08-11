# Règles — matériel et condition de victoire

Clarification factuelle (règle classique d'Abalone). À ne pas confondre avec une « mort subite à 9 contre 9 ».

## Règle officielle

| | |
|--|--|
| Départ | **14** billes par camp |
| Victoire | Premier joueur à **éjecter 6** billes adverses |
| Effet | La partie s'arrête immédiatement |

### Combien de billes restent sur le plateau ?

**À l'instant de la victoire :**

| Camp | Billes encore sur le plateau |
|------|------------------------------|
| **Perdant** | **exactement 8** (= 14 − 6) |
| **Gagnant** | **9 à 14** (selon le nombre de ses propres billes déjà éjectées, 0 à 5) |

Exemples de fins possibles : **14 vs 8**, **12 vs 8**, **9 vs 8**.

**Pendant la partie** (avant la 6ᵉ éjection) chaque camp a entre **9 et 14** billes : dès qu'un camp tomberait à 8, la partie est déjà terminée.

### Ce que ce n'est *pas*

- Ce n'est **pas** « on joue jusqu'à 9 vs 9 puis le premier éjecté perd ».
- Ce n'est **pas** une obligation de finir en 9 vs 9.
- Une tablebase « 2 vs 2 » ou « 3 vs 3 » **n'est jamais atteinte** en Abalone standard : le match s'arrête quand le perdant a encore **8** billes.

## Mode Découverte (Abalassembly / Mode Enfant)

| | |
|--|--|
| Départ | **7** billes par camp |
| Victoire | Toujours **6 éjections** |
| À la fin | Le perdant a **1** bille sur le plateau (7 − 6) |

C'est uniquement dans ce mode que des classes comme **2 vs 2** et **3 vs 2** deviennent atteignables — d'où les [tablebases de finale](Tablebases) du projet.

## Abalone+ (variante d'objectif)

Sur le site : objectif porté à **10 éjections** (ou un nombre convenu entre 1 et 9). Même plateau, mêmes coups ; seule la barre de victoire change.

## Lien avec les tablebases

En standard, la plus petite classe de matériel **pendant** une partie non terminée est de l'ordre de **9 vs 9** (chacun a subi au plus 5 éjections). Même après symétries, l'espace d'états est astronomique (~10¹⁹) : une tablebase standard est hors de portée. Voir [Tablebases](Tablebases).

## Références

- Règles classiques : éjecter six billes adverses.
- Implémentation Abalassembly : `capturedByBlack >= 6` / `capturedByWhite >= 6` (sauf réglage Abalone+).
