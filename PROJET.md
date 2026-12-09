# PROJET — Esquisse

Document vivant : fonctionnalités et leurs fichiers, décisions, pièges, journal. Le besoin est dans `CAHIER-DES-CHARGES.md`.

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

## Étape en cours : base de données (phase 1 de la méthode bdd, dialogue)

Proposition v1 du schéma : `server/src/database/schema-proposition.dbml` (pas encore validée ; une fois validée, elle devient `server/src/database/schema.dbml`). exiDraw est plein (3 documents sur 3 en gratuit) : schéma montré en texte.

Questions posées à l'utilisatrice le 2026-12-09, en attente de réponse (avis du chef entre parenthèses) :

1. Corbeille pour dossiers, projets et écrans, vidée après 30 jours ? (oui : Claude peut supprimer via le MCP)
2. Projet autorisé à la racine, sans dossier ? (oui)
3. Propriétaire de ce qu'une invitée crée dans un dossier partagé ? (la propriétaire du dossier ; à la racine, la personne qui crée)
4. Suppression d'un compte qui possède des dossiers : bloquer tant qu'ils ne sont pas donnés à quelqu'un, ou tout supprimer ? (bloquer)

Écart signalé avec Platine : pas de rôle super admin, seulement `admin` et `user` (demande de l'utilisatrice).

## Fonctionnalités

### Socle (squelettes)

Statut : fait.

- Serveur : `server/` (voir `server/README.md` pour les couches et les règles), santé `GET /api/health`
- Client : `client/` (voir `client/README.md` pour l'organisation par domaine)
- Racine : `package.json` (Husky, lint-staged, Prettier), `.husky/` (pre-commit, synchro de PROJET.md, commit-msg)

### Comptes

Statut : à faire. Connexion, invitations, inscription libre réglable, mot de passe oublié (Brevo), profil, admin, clés MCP.

### Rangement

Statut : à faire. Dossiers imbriqués, projets, écrans, variantes groupées ; créer, renommer, déplacer, supprimer ; partage et droits.

### Visionneuse

Statut : à faire. Écran en téléphone et PC côte à côte dans un cadre isolé ; fiche de style et bibliothèque d'images du projet.

### Épingles

Statut : à faire. Poser une épingle à un endroit précis, répondre, marquer comme réglée.

### MCP

Statut : à faire. Outils de Claude : ranger, écrire un écran, fiche de style, déposer une image, capture téléphone et PC, épingles.

## Décisions

- **Esquisse plutôt que Figma ou Penpot** : le plan gratuit de Figma limite le MCP à 20 appels de lecture par mois ; l'utilisatrice préfère construire son outil plutôt que d'installer Penpot (2026-12-08).
- **Un écran = une page HTML qui s'adapte à la largeur**, affichée par Esquisse dans un cadre téléphone et un cadre PC : Claude n'a plus à dessiner les cadres (2026-12-09).
- **Tailwind ou CSS libre**, au choix de chaque projet (2026-12-09).
- **Fiche de style par projet** : couleurs et polices communes écrites une fois ; chaque écran peut en ajouter (2026-12-09).
- **Droits sur un dossier (hérités par son contenu) ou sur un projet ; le plus fort l'emporte** (2026-12-09).
- **MCP distant intégré au back**, comme Figma : mêmes comptes et mêmes droits, un seul serveur à déployer ; une clé MCP par personne (2026-12-09).
- **Maquettes avec code autorisé, mais toujours dans un cadre isolé** : une maquette piégée ne peut pas voler la session (2026-12-09).
- **Captures par Playwright** (navigateur invisible) ; environ 300 Mo à installer sur le serveur au déploiement (2026-12-09).
- **Maquettes d'Esquisse en HTML par l'agent `design`**, pas dans Figma, à cause du quota (2026-12-09).
- **Un seul dépôt** (`mono`) (2026-12-09).

## Pièges

(aucun pour l'instant)

## Journal

- 2026-12-08 : idée de départ (conversation Mijote).
- 2026-12-09 : cadrage avec `/chef`, `CAHIER-DES-CHARGES.md` rédigé, plan validé, squelettes serveur et client posés (lint, tests, build et santé de l'API vérifiés).
- 2026-12-09 : schéma v1 proposé, 4 questions en attente.

<!-- ia-kit:synchro arbre=7ee9d7149f116e0d8d91d6596837cf7c3a7ca997 projet=6bae6b5278d189ec494f064dde18b199d60b4a2f : point de synchro des hooks ia-kit, ne pas modifier -->
