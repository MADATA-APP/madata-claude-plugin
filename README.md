# Madata pour Claude

Connecte votre espace **Madata** à Claude : ventes, devis, factures, impayés,
clients, stock, caisse, comptabilité SYSCOHADA, projets, tâches, RH et paie.

Le plugin apporte trois choses :

- **le serveur de Madata**, connecté par OAuth : vous vous authentifiez dans
  votre espace, et Claude n'a que **vos** droits Madata ;
- **le savoir-faire du mode code** : le serveur publie six
  outils au lieu de deux cent cinquante, et le savoir-faire apprend à Claude le
  trajet `search_tools` → `get_tool_api` → `call_tool` / `run_plan` ;
- **deux commandes** : `/madata-bilan` et `/madata-impayes`.

## Connexion

Au premier appel, Claude demande d'autoriser la connexion à Madata : connectez
vous dans le portail Madata, choisissez l'espace, autorisez. Les outils Madata
apparaissent ensuite dans la conversation.

## Vérifier

Demandez par exemple : « combien de factures impayées dans mon espace Madata ? »
Claude doit chercher l'outil avec `search_tools`, lire son schéma, puis appeler.

## Mode code

Le serveur publie `search_tools`, `get_tool_api`, `call_tool`, `run_plan`,
`query_records` et `aggregate_records`. Les deux cent cinquante outils de
l'espace s'atteignent par `call_tool` (lecture ou écriture) et `run_plan`
(lectures enchaînées, filtres, tris, agrégats côté serveur).

Le mode code est le réglage par défaut des espaces. Il se change dans
**Paramètres → Mia → « Mode code pour les clés MCP »**, et par clé dans l'écran
des clés MCP.

## Droits et traces

Les écritures suivent la portée de la connexion : si l'accès Mia est en lecture
seule, rien n'est jamais créé ni modifié. Chaque appel est inscrit au journal
d'audit de l'espace, et la connexion se révoque à tout moment depuis le portail
Madata (<https://madata.africa/portail>).

Utilisateurs, droits, logo, abonnement, points de vente et applications se
règlent dans le portail, pas par les outils.

---

Madata — <https://madata.africa> · contact@madata.africa

## Privacy

Politique de confidentialité : <https://madata.africa/politique-de-confidentialite>
Conditions : <https://madata.africa/cgu>
