# Esquisse

Un outil pour ranger, afficher et commenter les maquettes de tous mes projets, à la place de Figma. Claude crée les écrans en HTML et les vérifie lui-même. Esquisse les range en dossiers et en projets, les affiche en version téléphone et PC côte à côte, et permet de les commenter avec des épingles. L'outil est fait pour moi et les personnes que j'invite.

**Stack** : React + Vite + Tailwind, Node.js + Express + Sequelize, PostgreSQL.

## Démarrage

Prérequis : Node.js 24 (voir `.nvmrc`) et PostgreSQL.

```bash
npm install                      # outils communs (Husky, Prettier)
cd server && npm install
cp .env.example .env             # puis adapter DATABASE_URL
cp .env.test.example .env.test   # base séparée pour les tests
npm run db:migrate               # crée les tables
npm run dev                      # API sur http://localhost:3000

cd ../client && npm install
npm run dev                      # application sur http://localhost:5173
```

## Pour aller plus loin

- `CAHIER-DES-CHARGES.md` : le besoin.
- `PROJET.md` : l'état du projet, les fonctionnalités et leurs fichiers, les décisions.
