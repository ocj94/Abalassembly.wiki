# Architecture technique

## Vue d'ensemble : deux dépôts, deux rôles

| | [`Abalassembly`](https://github.com/ocj94/Abalassembly) | [`abalassembly-api`](https://github.com/ocj94/abalassembly-api) |
|---|---|---|
| Rôle | Le jeu, en ligne, actif | Backend RGPD-ready, **dormant** |
| Stack | HTML/CSS/JS, un seul fichier, zéro dépendance | Node + Fastify + PostgreSQL + Redis |
| État | https://ocj94.github.io/Abalassembly/ | Construit, testé (62 tests, CI verte), non déployé |

Le jeu n'appelle le backend que si `BACKEND.enabled = true` dans son code — ce n'est pas le cas. Tant que ce drapeau reste à `false`, le site ne collecte rien et ne contacte aucun serveur.

## Le moteur (`index.html`)

- **Génération de coups** : en ligne (pousées, sumito 2v1/3v1/3v2), latéraux (broadside), sur un plateau hexagonal à 61 cases. Coordonnées internes en `(r,c)`, converties en axiales `(q,r)` pour les calculs géométriques (rotation, voisinage).
- **Recherche IA** : alpha-bêta avec PVS/NegaScout (~5-6× plus rapide que la version naïve), table de transposition, killer moves, quiescence search. Tourne dans un **Web Worker** dédié pour ne jamais geler l'interface.
- **Évaluation** : pondération de 6 facteurs (centre, cohésion, bord, mobilité, isolement, danger) — les mêmes clés `EVAL_W` utilisées côté client ET côté serveur (Labo distribué).
- **5 dispositions officielles** : standard, belge, allemande, hollandaise, suisse — définies une fois (`LAYOUTS`), réutilisées partout (moteur, Labo, importateur).

## Labo local vs Labo distribué

Les deux partagent la même méthodologie (SPRT — test séquentiel de Wald, façon Fishtest/[OpenBench](https://github.com/AndyGrant/OpenBench)), mais à des échelles différentes :

- **Local** : tourne dans le navigateur, `localStorage`, un seul joueur. Le champion validé réécrit en direct le style « équilibré » de l'IA — l'IA que vous affrontez évolue réellement d'une session à l'autre.
- **Distribué** (`abalassembly-api`, `/lab/*`) : plusieurs joueurs contribuent au même test collectif. Chaque soumission est **vérifiée par rejeu du vrai moteur** (`src/engine.js`, extrait du code du jeu, isolé par requête pour rester sûr en concurrence) — légalité des coups, authenticité de la position de départ, cohérence du résultat annoncé. Diversité des 5 ouvertures et équilibrage de la couleur jouée par le candidat, gérés par équilibrage glouton.

**Ce qui n'est PAS vérifié côté serveur** : la réflexion de l'IA elle-même (recherche/évaluation) n'est jamais rejouée pour chaque soumission — seulement la légalité et le résultat de la partie témoin. Limite assumée, documentée dans le README du backend.

## Détection de plateau — 100 % hors-ligne

Remplace un ancien appel à une API externe (qui ne fonctionnait que dans l'environnement claude.ai) par de la géométrie pure :

1. L'utilisateur tape les 4 coins connus du plateau sur sa photo (comme un scanner de documents)
2. Calcul d'une **homographie** (transformation projective) reliant la géométrie idéale du plateau à la photo, quel que soit l'angle de prise de vue
3. Échantillonnage de la couleur à l'emplacement calculé de chacune des 61 cases
4. Classification en 2 étapes, auto-calibrée sur la photo (pas de seuil fixe) : distance chromatique au bois (bille vs case vide), puis luminosité (noir vs blanc) — robuste même si une couleur est totalement absente du plateau

Validé sur 4 scénarios synthétiques (position complète, milieu de partie éparse, une seule couleur présente, plateau vide) : 100 % de précision sur chacun.

## Position de référence (`posRef`)

Forme canonique d'une position parmi ses 12 symétries du plateau hexagonal (6 rotations à 60° × 2 avec/sans miroir). Les formules de rotation et de miroir sont vérifiées par calcul de clôture sur les 61 vraies cases — jamais recopiées à la main. Appliqué concrètement : confirme qu'aucun des 80 puzzles du jeu n'est le doublon géométrique d'un autre.

## Rendu du plateau : un contrat unique

`drawBoard(opts)` dessine **tous** les plateaux de l'application — partie, Éditeur, Puzzles, Analyse, Tutoriel — et les vues 1D et 3D se raccrochent au même cycle de rafraîchissement. Deux règles en découlent, détaillées dans **[Vues du plateau](Vues-du-plateau)** :

- **Une vue ne connaît aucune règle du jeu.** Elle désigne une case et appelle `handleClick(r, c)`, point d'entrée unique du moteur. C'est ce qui rend les vues 1D et 2D interchangeables en cours de partie sans une ligne de code de synchronisation.
- **Toute couche qui lit un état global de la partie est conditionnée par une option** (`hideGutter`, `hideGameOverlays`, `gutterCounts`), activée par défaut sur les plateaux qui ne sont pas la partie. Faute de quoi la flèche du dernier coup ou les billes éjectées de la partie précédente réapparaissent sur l'Éditeur — le défaut s'est produit deux fois, pour deux couches différentes, avant que le principe ne soit généralisé.

## Conventions de développement (pour qui contribue)

- **Jamais de constante géométrique recopiée à la main** — toujours dérivée par calcul et vérifiée par un test de clôture ou de cohérence. Deux bugs réels de la session sont nés de constantes mal recopiées (une direction opposée, une fonction de tri de ligne) — repérés uniquement grâce à des tests qui comparaient au vrai moteur plutôt que de faire confiance à la logique écrite.
- **Toute nouvelle fonctionnalité touchant au moteur est testée contre le vrai moteur**, jamais une réimplémentation isolée jugée sur sa seule cohérence interne.
- **Mono-fichier préservé** côté jeu : pas de build, pas de `node_modules`, distribution par simple copie du HTML.
