# Abalassembly — Wiki

Documentation de référence, complémentaire au [README](https://github.com/ocj94/Abalassembly#readme) (qui reste la meilleure porte d'entrée pour découvrir le projet).

## Pages disponibles

- **[Duel Cerveau](Duel-Cerveau)** — exercices de vitesse contre un ami, en direct (comme Brain Wars) : même position pour les deux, le meilleur score puis le plus rapide gagne
- **[Référence des notations](Notation-Reference)** — AbaPro, Nacre (KAA), format de position compacte KAA, format interne AO
- **[Architecture technique](Architecture)** — les deux dépôts, le moteur, Labo local vs distribué, détection hors-ligne, posRef
- **[Vérification continue](Verification)** — les trois contrôles qui tournent à chaque poussée
- **[Ouvertures](Ouvertures)** — posRef vérifié par croisement + arbre de 90 positions avec taux de gain réels
- **[Solveur d'éjection forcée](Solveur)** — l'équivalent Abalone d'un solveur de mat ; a révélé 6 puzzles cassés dans le jeu
- **[Labo IA (moteur en jeu)](Labo-IA)** — evaluateBoard, minimax, et "Pourquoi ce coup ?" ; ce qu'une proposition externe croyait manquant contre ce qui existait déjà ; test des critères de KAAH
- **[Réflexion de l'IA](Reflexion-IA)** — le tableau qui montre pourquoi l'IA a joué : profondeurs, 10 premiers coups, critères, suite prévue vérifiée ; les critères de KAAH dans le moteur
- **[Vues du plateau](Vues-du-plateau)** — 1D, 2D, 3D (les trois jouables) : un seul point d'entrée, le picking 3D, la boîte commune aux trois vues, et comment ajouter une vue
- **[Règles — matériel et victoire](Regles-materiel-et-victoire)** — 14 − 6 = perdant à **8** billes (pas 9 vs 9) ; mode Découverte ; Abalone+
- **[Variantes](Variantes)** — objectifs, setups Daisy, neutres / multi-joueurs, ce que couvre le site
- **[Tablebases de finale](Tablebases)** — 2v2, 3v2 et **4v2** résolues exhaustivement (4v2 : le camp fort gagne toujours, en 97 demi-coups au plus — prouvé), méthode, formats, utilisation en jeu

## Liens utiles

- 🎮 [Jouer maintenant](https://ocj94.github.io/Abalassembly/)
- ❓ Aide dans le jeu : menu ☰ → Progresser → **Aide** (11 rubriques, recherche, hors ligne)
- 🔧 [Backend (dormant)](https://github.com/ocj94/abalassembly-api)
- 📋 [Tableau de suivi](https://github.com/users/ocj94/projects/1)
