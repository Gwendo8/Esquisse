# Esquisse

Outil maison qui remplace Figma pour les maquettes de tous les projets de l'utilisatrice (Mijote, Platine…), sans quota. Claude crée les écrans en HTML via le MCP d'Esquisse et les vérifie par capture. Esquisse les range en dossiers → projets → écrans, les affiche en téléphone et PC côte à côte, et l'utilisatrice les commente avec des épingles. Le besoin complet est dans `CAHIER-DES-CHARGES.md`.

**Stack** : React + Vite + Tailwind (`client/`), Node.js + Express + Sequelize (`server/`), PostgreSQL, un seul dépôt.

## Règles du projet

- Comptes : logique de Platine (`~/Documents/platine`), invitations et réglage d'inscription libre comme Mijote (`~/Documents/Mijote`). Signaler chaque écart.
- Le MCP vit dans le back et passe par les mêmes droits que l'interface : Claude agit au nom de la personne dont c'est la clé.
- Une maquette s'affiche toujours dans un cadre isolé (iframe en bac à sable), sans accès au reste d'Esquisse.
- La phase 1 ne doit pas empêcher la phase 2 (calques modifiables, édition à la souris, travail à plusieurs).
- Les maquettes d'Esquisse elle-même sont en HTML dans `design/`, pas dans Figma.

## Démarrer

```bash
cd server && npm run dev   # API sur http://localhost:3000/api/health
cd client && npm run dev   # front sur http://localhost:5173
```

## Carte du projet

PROJET.md décrit les fonctionnalités, les fichiers qui les composent, les décisions et les pièges. Avant de chercher dans le code pour modifier ou réparer une fonctionnalité, consulte sa section dans PROJET.md pour savoir directement quels fichiers ouvrir.
