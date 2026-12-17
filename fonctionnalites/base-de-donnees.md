# Base de données (phase 1 de la méthode bdd, dialogue)

Proposition v1 du schéma : `server/src/database/schema-proposition.dbml` (pas encore validée ; une fois validée, elle devient `server/src/database/schema.dbml`). exiDraw est plein (3 documents sur 3 en gratuit) : schéma montré en texte.

Questions posées à l'utilisatrice le 2026-12-09, en attente de réponse (avis du chef entre parenthèses) :

1. Corbeille pour dossiers, projets et écrans, vidée après 30 jours ? (oui : Claude peut supprimer via le MCP)
2. Projet autorisé à la racine, sans dossier ? (oui)
3. Propriétaire de ce qu'une invitée crée dans un dossier partagé ? (la propriétaire du dossier ; à la racine, la personne qui crée)
4. Suppression d'un compte qui possède des dossiers : bloquer tant qu'ils ne sont pas donnés à quelqu'un, ou tout supprimer ? (bloquer)

Écart signalé avec Platine : pas de rôle super admin, seulement `admin` et `user` (demande de l'utilisatrice).
