# Labo IA (moteur en jeu) : ce qui existait déjà, ce qui manquait vraiment

À distinguer du [Solveur d'éjection forcée](Solveur) — module de preuve exhaustive
côté backend, sans évaluation. Cette page couvre le moteur qui joue réellement les
parties : `evaluateBoard`, `minimax`, `searchBestMove`, et depuis la v1.47,
« Pourquoi ce coup ? ».

## Une proposition externe a servi de test de réalité

Une proposition détaillée (« Meta IA ») suggérait de transformer le « labo IA »
avec alpha-bêta, table de transposition, tri des coups, WebWorker, une heuristique
de danger d'éjection, et un panneau d'explication. Vérifié avant de coder, poste
par poste :

| Suggéré comme manquant | État réel |
|---|---|
| Alpha-bêta + tri des coups | **Déjà là** — `minimax(depth, alpha, beta, ...)`, coups triés par le code de priorité ULA (éjections d'abord) |
| Table de transposition (Zobrist) | **Déjà là** — `ZOBRIST`, `hashBoard()` |
| WebWorker (éviter que l'UI gèle) | **Déjà là** — `AI_WORKER_CODE`, calcul en thread séparé |
| Heuristique de danger d'éjection | **Déjà là** — `dngScore` dans `evaluateBoard` |
| Bibliothèque d'ouvertures nommées avec winrate | **Contredit un principe déjà établi** — voir [Ouvertures](Ouvertures) : les noms (Belgian Daisy, etc.) désignent des positions de départ, pas des séquences ; il n'existe pas de théorie d'ouvertures façon échecs pour Abalone |
| Génération automatique de puzzles en masse | **Contredit un principe déjà établi** — voir [Solveur](Solveur) : les puzzles doivent être certifiés depuis de vraies parties, jamais générés sans vérification |
| « Pourquoi ce coup ? » (panneau d'explication) | **Réellement absent** — seule idée retenue |

> **Vérifier avant de construire coûte moins cher que de reconstruire.** Cinq des
> sept points d'une proposition détaillée décrivaient déjà l'existant ou allaient à
> l'encontre de principes déjà tranchés pour de bonnes raisons. Une recherche dans
> le fichier réel (`grep` sur les noms de fonctions) a suffi à trancher chaque
> point avant d'écrire une seule ligne — la même discipline que pour toute
> proposition externe reçue sur ce projet.

## « Pourquoi ce coup ? » — la seule pièce manquante, construite sur l'existant

`evaluateBoard(color)` décomposait déjà la position en 8 composantes (matériel,
centre, cohésion, bord adverse, capture, mobilité, isolement adverse, danger
d'éjection adverse) avant de les sommer en un seul nombre. La décomposition
existait — seule la somme sortait de la fonction.

**`evaluateBoard(color, detail)`** ajoute un second paramètre optionnel : sans lui,
comportement identique à avant (juste le total, tous les appels existants —
minimax, quiescence — inchangés) ; avec `detail=true`, renvoie l'objet complet des
8 composantes.

**`calculerExplicationCoup(move, color)`** simule le coup avec `applyMove`/
`undoMove` — les mêmes fonctions déjà utilisées des milliers de fois par coup à
l'intérieur de `minimax`, pas une nouvelle mécanique à risque — compare
l'évaluation détaillée avant/après, annule proprement. Le delta obtenu est donc
**exactement** ce qui a pesé dans la décision, jamais une estimation reconstruite
séparément qui pourrait diverger de la vraie IA.

> Calculée dans `executeAIMove()` **avant** que le coup choisi ne soit appliqué au
> plateau réel — la simulation a besoin de l'état d'avant-coup pour que la
> comparaison ait un sens.

**`formaterExplicationCoup()`** garde les 3 composantes les plus significatives par
poids absolu — au-delà, la phrase devient illisible et noie le signal utile.

## Un bug trouvé en marge, dans une fonctionnalité voisine

Le mode Coach existant (`coachEnabled`) sauvegarde son état dans `localStorage`
mais ne le relit **jamais** au démarrage — le réglage ne survit donc pas à un
rechargement de page, malgré l'appel à `setItem`. Pas corrigé ici (hors sujet du
correctif en cours), mais le nouveau réglage `aiExplainEnabled` a été fait
correctement dès le départ : restauré via `getItem` au chargement, avec
synchronisation de l'apparence du bouton.

## Vérification

750+ tests fonctionnels, dont un fichier dédié (`test_ai_explain.js`) : le mode
détaillé de `evaluateBoard` reste rétrocompatible, le plateau est identique après
simulation (comparaison **canonique**, insensible à l'ordre d'insertion des clés —
une égalité de chaîne JSON brute aurait donné un faux négatif, `delete` puis
réinsertion change l'ordre d'énumération sans changer les valeurs), le delta est
réellement mesurable, la phrase est correctement triée et limitée à 3 composantes.
Vérifié aussi par exécution réelle dans un navigateur headless : un vrai coup
choisi par l'IA, une explication calculée, une bulle affichée et lue à l'écran.

## Test des critères de KAAH

*Depuis la v2.49.* Les critères de KAAH (sumito, menace, fourchette, piège, compacité, cases, gain et perte selon le score) sont dans le moteur, éteints par défaut — voir [Réflexion de l'IA](Reflexion-IA). Les activer rend-il l'IA plus forte ? Ils ont un coût : chaque évaluation est plus lente, donc l'IA voit moins loin dans le même temps. Seul un match peut trancher.

Page **Labo**, encadré **« Test : les critères de KAAH »** :

- **Duels** « IA actuelle + critères de KAAH » contre « IA actuelle seule » — le même `duelGame` que le Labo, dans un fil de calcul à part (ni le Labo ni une partie n'en sont gênés).
- **Par cycles de 4 parties sur la même ouverture** : chaque version joue Noirs puis Blancs, et tient le rôle A puis B. L'avantage d'ouverture s'annule, et l'arbitrage des parties trop longues (fait avec l'évaluation du camp A) aussi.
- **Verdict SPRT** avec les seuils du Labo (H0 = +0 Elo, H1 = +35 Elo, α = β = 5 %), **après 16 parties au moins et en fin de cycle** — sans ce minimum, une série de victoires au début annule la variance mesurée et le verdict tombait dès la 2ᵉ partie (trouvé par les tests). « Indécis » après 400 parties.
- **Rien n'est adopté automatiquement.**
- **Limite** : 600 ms par coup, 80 coups au plus — un régime de recherche courte. Le verdict porte sur lui, pas forcément sur les niveaux 8 à 10.

