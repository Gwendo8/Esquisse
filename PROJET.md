# PROJET.md — Esquisse

Sommaire du projet : pour chaque fonctionnalité, son statut, ses fichiers principaux et le lien vers sa fiche (`fonctionnalites/`), où se trouve tout le détail. Décisions et pièges communs à tout le projet, puis journal. Règle : `regles/projet-md.md` du plugin ia-kit.
Référence fonctionnelle : `CAHIER-DES-CHARGES.md`.

## Étapes

| #   | Étape                                                                                        | Qui                  | Statut   |
| --- | -------------------------------------------------------------------------------------------- | -------------------- | -------- |
| 0   | Initialisation (squelettes, docs)                                                            | chef                 | faite    |
| 1   | Base de données                                                                              | chef (méthode bdd)   | en cours |
| 2   | Design d'Esquisse (maquettes HTML)                                                           | agent `design`       | à faire  |
| 3   | Back + MCP                                                                                   | agent `back`         | à faire  |
| 4   | Front                                                                                        | agent `front`        | à faire  |
| 5   | Import test d'écrans Mijote et Platine                                                       | Claude via le MCP    | à faire  |
| 6   | Audit                                                                                        | chef (méthode audit) | à faire  |
| 7   | Livraison (README, récapitulatif)                                                            | chef                 | à faire  |
| —   | Après la phase 1 : adapter les agents `design` et `front` d'ia-kit à Esquisse, puis déployer | —                    | à faire  |

## Fonctionnalités

### Socle (squelettes)

Statut : faite
Fichiers : `server/`, `client/`, `package.json`, `.husky/`
Fiche : [fonctionnalites/socle.md](fonctionnalites/socle.md)

### Base de données (schéma)

Statut : en cours : proposition v1 du schéma, 4 questions en attente de réponse (2026-12-09)
Fichiers : `server/src/database/schema-proposition.dbml`
Fiche : [fonctionnalites/base-de-donnees.md](fonctionnalites/base-de-donnees.md)

### Comptes

Statut : à faire
Fichiers : aucun pour l'instant
Fiche : [fonctionnalites/comptes.md](fonctionnalites/comptes.md)

### Rangement

Statut : à faire
Fichiers : aucun pour l'instant
Fiche : [fonctionnalites/rangement.md](fonctionnalites/rangement.md)

### Visionneuse

Statut : à faire
Fichiers : aucun pour l'instant
Fiche : [fonctionnalites/visionneuse.md](fonctionnalites/visionneuse.md)

### Épingles

Statut : à faire
Fichiers : aucun pour l'instant
Fiche : [fonctionnalites/epingles.md](fonctionnalites/epingles.md)

### MCP

Statut : à faire
Fichiers : aucun pour l'instant
Fiche : [fonctionnalites/mcp.md](fonctionnalites/mcp.md)

## Décisions

- **Esquisse plutôt que Figma ou Penpot** : le plan gratuit de Figma limite le MCP à 20 appels de lecture par mois ; l'utilisatrice préfère construire son outil plutôt que d'installer Penpot (2026-12-08).
- **Un écran = une page HTML qui s'adapte à la largeur**, affichée par Esquisse dans un cadre téléphone et un cadre PC : Claude n'a plus à dessiner les cadres (2026-12-09).
- **Tailwind ou CSS libre**, au choix de chaque projet (2026-12-09).
- **Maquettes d'Esquisse en HTML par l'agent `design`**, pas dans Figma, à cause du quota (2026-12-09).
- **Un seul dépôt** (`mono`) (2026-12-09).

## Pièges

(aucun pour l'instant)

## Journal

- 2026-12-08 : idée de départ (conversation Mijote).
- 2026-12-09 : cadrage avec `/chef`, `CAHIER-DES-CHARGES.md` rédigé, plan validé, squelettes serveur et client posés (lint, tests, build et santé de l'API vérifiés).
- 2026-12-09 : schéma v1 proposé, 4 questions en attente.

<!-- ia-kit:synchro arbre=65dc540b2be79cf49954b88baeda5cd761bcb3bb projet=d0161273acb51f3bafff9a20251c7cf43efe666b : point de synchro des hooks ia-kit, ne pas modifier -->
