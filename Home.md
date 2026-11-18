🇬🇧 [English version](https://github.com/ocj94/Abalassembly/blob/main/docs-en/Home.en.md)

# Abalassembly — wiki

Un jeu d'Abalone complet dans un seul fichier HTML : zéro dépendance, hors-ligne, GPL v3.

## Pages

- **[Mode Enfant](Mode-Enfant)** — laisser un jeune joueur seul devant l'écran, sortie protégée.
- **[Confort & accessibilité](Accessibilite)** — réglages qui changent réellement l'affichage et le rythme.
- **[Profil de performance](Profil-de-performance)** — indicateurs définis, calculés, situés contre un corpus réel.
- **[Échanger des parties](Echanger-des-parties)** — partie par code, format APGN.
- **[Puzzles](Puzzles)** — comment la bibliothèque est vérifiée contre le moteur.
- **[Historique](Historique)** — tes parties passées, filtrables et rejouables.
- **[Analyser une partie](Analyse)** — après la partie, analyse de la position, rapport coup par coup, page Analyse ; illustré de captures.
- **[Observatoire IA](Observatoire-IA)** — ce que l'IA calcule pendant la partie, et pourquoi elle choisit son coup ; illustré de captures.
- **[Réflexion de l'IA](Reflexion-IA)** — le tableau après le coup : profondeurs, 10 premiers coups, critères, suite prévue.
- **[Empreintes historiques](Empreintes-historiques)** — rareté, trajectoire, corrélations avec la victoire.
- **[Benchmark moteur](Benchmark-moteur)** — méthodologie et chiffres réellement mesurés.
- **[Architecture](Architecture)** — quatre schémas : moteur, données, modes de jeu, tables de finale.
- **[Plans du site](Plans)** — trois planches façon plan d'architecte : vue d'ensemble, réseau de calcul, fonctionnement de l'IA.
- **[Cartes des données](Cartes-des-donnees)** — les parties, tes parties, les réglages du Labo et la partie analysée en nuages de points, en 2D ou en 3D (ACP, t-SNE).
- **[Calcul distribué](Calcul-distribue)** — le réseau de calcul du Labo (v3.18) : un ordonnanceur et des exécutants branchables, chaque partie vérifiée ; et ce qui reste exclu.
- **[Moteur multi-worker](Moteur-multi-worker)** — ce qui marche, et une vraie limite non résolue, documentée honnêtement.
- **[Ressources](Ressources)** — tout ce qui existe autour du jeu : où jouer, serveurs disparus, compétitions, programmes, articles, encyclopédies, codes des variantes de MiGs.
- **[Ne pas pousser de clé](Secrets)** — le crochet avant-commit, le contrôle en intégration continue, et pourquoi effacer un commit ne dés-fuite rien.
- **[Jouer sur un plateau physique](Plateau-physique)** — ce que la caméra et le mode AR savent déjà faire, et pourquoi une poussée se décompose en déplacements d'une seule case.
- **[Variantes](Variantes)** — jouables contre documentées seulement, à travers les trois endroits du site qui en parlent.
- **[Glossaire des fonctions](Glossaire-fonctions)** — 1236 fonctions extraites du code réel, classées par lettre avec leur section de code.

## En bref

- **Jouer** : [ocj94.github.io/Abalassembly](https://ocj94.github.io/Abalassembly/)
- **4 479 parties** embarquées, rejouables coup par coup
- **2 589 parties MiGs** republiées en [APGN](https://github.com/ocj94/Abalassembly/blob/main/APGN.fr.md), sauvées d'un serveur fermé en 2017
- **Vue à la première personne**, partie par code, analyse d'après-partie, puzzle du jour
- **12 langues** au sélecteur — anglais et hébreu avec traduction embarquée de la navigation, les autres via la traduction du navigateur ; hébreu en RTL (sidebar et mise en page basculent à droite)
- **IA multi-worker** — se partage entre plusieurs cœurs si l'appareil en offre (jusqu'à 4), sinon se comporte comme avant
- **Cache de recherche plafonné selon la RAM** — s'adapte à l'appareil plutôt que de grossir sans limite, surtout utile au niveau 10, l'ancien « Minimax » (recherche non bornée en temps)
- **Mode technique** — sur les pages qui en ont (Tables de finale, Ouvertures, Labo, Statistiques, Analyse), un bouton révèle méthode et chiffres bruts sans encombrer la vue par défaut
- **Moteur de compréhension** (page Analyse) — sur n'importe quelle position : décomposition spatiale, faiblesse de soutien, potentiel de sumito, menaces immédiates, profondeur tactique, mobilité à 2 coups, et une recherche de menace ciblée sur demande
- **Empreinte positionnelle** (même page) — capture une position comme référence, compare toute position suivante à elle (distance + détail par dimension en mode technique). Invariant au miroir gauche-droite : deux positions en miroir exact sont reconnues comme identiques
- **418 595 positions historiques** embarquées, avec pourcentile de la position courante contre ce corpus réel
- **Bibliothèque de motifs tactiques** — détection invariante par rotation, taux de victoire réel calculé sur les vraies parties
- **Graphe des positions** — transpositions réelles entre parties différentes, jusqu'à 20 plis
- **Carte tactique** — mobilité, soutien, menace et proximité du bord par bille, en overlay sur le plateau
- **Explorateur d'ouverture** navigable, avec indicateur de confiance statistique par branche
- Suite de tests versionnée : `node tests/regression.js`

## Autres pages du wiki

Écrites directement ici, sans équivalent dans le dépôt :

- **[Duel Cerveau](Duel-Cerveau)** — exercices de vitesse contre un ami, en direct : même position pour les deux, le meilleur score puis le plus rapide gagne.
- **[Référence des notations](Notation-Reference)** — AbaPro, Nacre (KAA), format de position compacte KAA, format interne AO.
- **[Vérification continue](Verification)** — les contrôles qui tournent à chaque poussée.
- **[Ouvertures](Ouvertures)** — posRef vérifié par croisement, arbre de 90 positions avec taux de gain réels.
- **[Solveur d'éjection forcée](Solveur)** — l'équivalent Abalone d'un solveur de mat ; a révélé 6 puzzles cassés dans le jeu.
- **[Labo IA (moteur en jeu)](Labo-IA)** — evaluateBoard, minimax, « Pourquoi ce coup ? », test des critères de KAAH.
- **[Vues du plateau](Vues-du-plateau)** — 1D, 2D, 3D : un seul point d'entrée, le picking 3D, et comment ajouter une vue.
- **[Règles : matériel et victoire](Regles-materiel-et-victoire)** — 14 − 6 = perdant à 8 billes ; mode Découverte ; Abalone+.
- **[Tablebases de finale](Tablebases)** — 2v2, 3v2 et 4v2 résolues exhaustivement, méthode, formats, utilisation en jeu.
- **[Architecture : notes d'août 2026](Architecture-historique)** — les deux dépôts, détection hors ligne, posRef, conventions (v1.48 à v1.50, non mises à jour).

## Liens utiles

- 🎮 [Jouer maintenant](https://ocj94.github.io/Abalassembly/)
- ❓ Aide dans le jeu : menu ☰ → Progresser → **Aide** (hors ligne)
- 📜 [Journal des modifications](https://github.com/ocj94/Abalassembly/blob/main/CHANGELOG.md)
- 🔧 [Serveur (pas encore en ligne)](https://github.com/ocj94/abalassembly-api)

---
_Page recopiée de [`docs-fr/Home.fr.md`](https://github.com/ocj94/Abalassembly/blob/main/docs-fr/Home.fr.md) : la corriger dans le dépôt, la copie suivante écraserait une modification faite ici._
