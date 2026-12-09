# Cahier des charges — Esquisse

Rédigé le 2026-12-09 à partir du cadrage fait avec l'utilisatrice les 2026-12-08 et 09 (conversation `/chef`, qui reprenait les notes de la conversation Mijote du 2026-12-08).

## 1. Contexte et besoin

Les maquettes des projets (Mijote, Platine…) sont aujourd'hui dessinées par Claude dans Figma. Le plan gratuit de Figma limite les outils de lecture de son MCP (le branchement qui permet à Claude d'agir dans Figma) à 20 appels par mois (source : https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/, lue le 2026-12-08). C'est trop peu pour que Claude dessine des écrans et vérifie son travail.

Esquisse est un outil maison qui remplace Figma pour les maquettes : un seul endroit pour les maquettes de tous les projets, où Claude crée et vérifie les écrans sans quota.

Modèles existants : `~/Documents/platine/design/maquettes/generer.mjs` (génère les maquettes HTML de Platine, ensuite importées dans Figma ; pièges de l'import dans `~/Documents/platine/PROJET.md`, « Import Figma des maquettes ») et les aperçus HTML de `~/Documents/Mijote/design/variantes/`.

Piste écartée : Penpot (équivalent libre de Figma, installable soi-même, avec un MCP officiel). C'est une solution toute faite, mais l'utilisatrice préfère construire son propre outil.

## 2. Objectifs

- **Phase 1 (ce cahier des charges)** : Claude écrit les maquettes en HTML (avec Tailwind ou du CSS libre) en passant par le MCP d'Esquisse. Esquisse les range et les affiche en version téléphone et PC. L'utilisatrice les regarde et les commente.
- **Après la phase 1** : adapter les agents `design` et `front` d'ia-kit pour qu'ils utilisent Esquisse à la place de Figma, puis mettre Esquisse en ligne sur le serveur Linux personnel de l'utilisatrice.
- **Phase 2 (plus tard)** : transformer les maquettes HTML en calques modifiables (ouvrir la page dans un navigateur et lire la position, la taille, la couleur et le texte de chaque élément), puis permettre l'édition à la souris et le travail à plusieurs en direct, comme sur Figma (piste : la bibliothèque libre Yjs, qui gère les modifications simultanées). Limite connue : certains effets (3D, grain) passent mal en calques, comme lors de l'import Figma de Platine.

La phase 1 doit être construite de façon à ne pas empêcher la phase 2.

## 3. Utilisateurs et rôles

Les comptes suivent la logique de Platine (inscription, connexion, mot de passe, prénom et nom séparés ; on affiche « Prénom Nom » pour les autres, le prénom seul pour soi).

| Profil                 | Description                                       | Droits                                                             |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| Admin                  | L'utilisatrice                                    | Gère les comptes, les invitations et les réglages ; voit tout      |
| Propriétaire           | Celle ou celui qui a créé un dossier ou un projet | Tout faire dessus, dont le partager                                |
| Peut modifier          | Personne invitée sur un dossier ou un projet      | Ranger, renommer, déplacer, supprimer, créer des écrans, commenter |
| Peut voir et commenter | Personne invitée sur un dossier ou un projet      | Regarder les écrans et poser des épingles                          |
| Claude                 | Agit au nom d'une personne, par le MCP            | Exactement les droits de cette personne                            |

Règles :

- Les comptes se créent **sur invitation**. Un réglage admin permet d'ouvrir plus tard l'**inscription libre** (comme Mijote).
- Un droit se donne **sur un dossier** (il vaut alors pour tout ce qu'il contient, y compris ce qui y sera ajouté plus tard) **ou sur un projet**. Quand une personne a plusieurs droits, **le plus fort l'emporte**.
- En phase 1, « peut modifier » veut dire ranger et organiser ; la modification des maquettes à la souris arrive en phase 2.
- Chaque personne peut générer **sa propre clé MCP** dans Esquisse pour y brancher son Claude.

## 4. Fonctionnalités

### V1 (indispensable)

**Comptes**

- Connexion, invitation, inscription libre réglable par l'admin.
- Mot de passe oublié par e-mail (Brevo, comme Platine et Mijote).
- Profil, page admin (comptes, réglages).
- Génération d'une clé MCP personnelle.

**Rangement**

- Des **dossiers**, qu'on peut imbriquer (ex. un dossier « Perso » qui contient Mijote et Platine).
- Des **projets** dans les dossiers, et des **écrans** dans les projets.
- Les **variantes** d'un même écran sont groupées pour être comparées.
- Créer, renommer, déplacer et supprimer dossiers, projets et écrans, **à la souris dans Esquisse et par Claude via le MCP**.
- Partage d'un dossier ou d'un projet avec les droits ci-dessus.

**Affichage des écrans**

- Chaque écran est **une page HTML qui s'adapte à la largeur**. Esquisse l'affiche lui-même dans un **cadre téléphone et un cadre PC, côte à côte**.
- Chaque maquette s'affiche dans un **cadre isolé** : elle peut contenir du code (un menu qui s'ouvre, un onglet qui change), mais n'a aucun accès au reste d'Esquisse.

**Style et images du projet**

- Chaque projet a une **fiche de style** : les couleurs et polices communes à ses écrans, écrites une seule fois. Changer une couleur dans la fiche la change dans tous les écrans. Chaque écran peut aussi avoir ses propres couleurs en plus.
- Une page « Style du projet » affiche cette fiche (pastilles de couleurs, polices).
- Chaque projet a une **bibliothèque d'images** (photos et illustrations utilisées dans les maquettes), alimentée par Claude via le MCP.

**Épingles**

- L'utilisatrice pose une **épingle à un endroit précis** d'un écran, avec un commentaire.
- Claude lit les épingles via le MCP pour corriger l'écran.
- On peut **répondre** sous une épingle (une petite conversation, entre personnes ou avec Claude).
- Une épingle peut être **marquée comme réglée** : elle disparaît de l'écran sans être supprimée, et reste consultable dans l'historique.

**MCP (les outils de Claude)**

- Ranger : lister, créer, renommer, déplacer, supprimer dossiers, projets et écrans.
- Écrire et modifier un écran, la fiche de style, déposer une image.
- **Prendre une capture** d'un écran en téléphone et en PC, pour que Claude regarde le résultat et le corrige.
- Lire les épingles, y répondre et les marquer comme réglées.

**Écrans de test**

- Quelques écrans de Mijote et Platine, importés par Claude via le MCP, pour vérifier Esquisse sur de vraies maquettes. Claude choisit lesquels (décision de l'utilisatrice, 2026-12-09).

### Plus tard

- Historique des versions d'un écran.
- Marquer une variante comme retenue ou écartée.
- Toute la phase 2 (calques, édition à la souris, travail à plusieurs en direct).

## 5. Données

- **Personnes** : prénom, nom, e-mail, mot de passe, rôle (admin ou non), clés MCP.
- **Invitations** et **réglages** (inscription libre ouverte ou non).
- **Dossiers** (imbriqués), **projets**, **écrans** (le contenu HTML) et leurs **variantes**.
- **Fiche de style** de chaque projet, **images** de chaque projet.
- **Droits** : qui a quel droit sur quel dossier ou projet.
- **Épingles** : position sur l'écran, commentaire, auteur, réponses, réglée ou non.

Données sensibles : les mots de passe et les clés MCP, stockés chiffrés comme dans Platine.

## 6. Écrans envisagés

- Connexion, invitation, mot de passe oublié, profil.
- Administration (comptes, invitations, réglages).
- Navigation dans les dossiers et projets.
- Projet : liste des écrans et des variantes.
- Écran : affichage téléphone et PC côte à côte, avec les épingles.
- Style du projet, images du projet.
- Partage d'un dossier ou d'un projet.
- Clés MCP.

## 7. Contraintes

- **Stack** : React + Vite pour le front, Node.js + Sequelize pour le back, PostgreSQL, tout dans un seul dépôt.
- **MCP** : intégré au back d'Esquisse (comme celui de Figma est intégré à Figma). Claude s'y branche avec une clé personnelle.
- **Captures** : faites par un navigateur invisible (Playwright). À installer sur le serveur au moment du déploiement (environ 300 Mo).
- **Hébergement** : sur le Mac de l'utilisatrice pendant la phase 1, puis sur son serveur Linux personnel.
- **Délai** : aucun, on avance au rythme de l'utilisatrice.
- **Maquettes d'Esquisse** : dessinées en HTML par l'agent `design` (pas dans Figma, à cause du quota).

## 8. Hors périmètre de la phase 1

- L'édition des maquettes à la souris, les calques, le travail à plusieurs en direct (phase 2).
- La mise en ligne (après la phase 1).
- L'import complet des maquettes existantes de Mijote et Platine : seulement quelques écrans, pour les tests.

## 9. Questions ouvertes

Aucune pour l'instant.
