---
name: madata
description: Travailler dans l'espace Madata (ERP) depuis Claude à travers le serveur MCP de l'espace, publié en mode code. À lire avant le premier appel aux outils madata (search_tools, get_tool_api, call_tool, run_plan, query_records, aggregate_records) dès que la demande touche les ventes, devis, factures, impayés, clients, fournisseurs, stock, caisse, comptabilité SYSCOHADA, projets, tâches, RH, paie, ou un réglage de l'espace Madata.
---

# Madata depuis Claude

Madata est la plateforme de gestion d'entreprise (ERP) des PME d'Afrique de
l'Ouest et du Centre. Appelle-la toujours **Madata**, jamais du nom d'un autre
logiciel ou éditeur.

Le serveur MCP de l'espace publie **six outils**, pas son catalogue : l'espace
en expose plus de deux cent cinquante, soit ~35 000 jetons de descriptions et de
schémas avant que l'utilisateur ait tapé un mot. C'est le **mode code** : tu
vas chercher l'outil dont tu as besoin.

## Les six outils

| Outil | Rôle |
|---|---|
| `search_tools` | Trouve les outils par mots du métier. Rend nom, titre, signature et `call: direct\|call_tool`. |
| `get_tool_api` | Description complète, signature et schéma JSON de 1 à 20 outils. |
| `call_tool` | Exécute un outil nommé — lecture **ou** écriture. |
| `run_plan` | Enchaîne plusieurs **lectures** en un seul appel, avec filtres, tris et agrégats. |
| `query_records` | Lecture générique d'un modèle (appel direct). |
| `aggregate_records` | Agrégat générique (appel direct). |

## Le trajet

1. **`search_tools`** d'abord, avec des mots du métier — « facture impayée »,
   « stock faible », « bulletin de paie » — pas une phrase. Pas de résultat :
   reformule avec un autre mot du métier avant de conclure que ça n'existe pas.
2. **`get_tool_api`** sur les noms rendus, avant tout appel : sans le schéma, tu
   inventerais les arguments et ils seraient refusés. Un résultat marqué
   `call: direct` se passe de cette étape.
3. **`call_tool`** avec `{"name": "...", "args": {...}}`, ou **`run_plan`** dès
   que la question demande deux lectures ou plus.

N'appelle **jamais** un outil du catalogue par son nom comme s'il était dans ta
liste : seuls les six ci-dessus existent côté client, l'appel n'atteindrait pas
le serveur. Tout le reste passe par `call_tool` ou `run_plan`.

## run_plan

Chaque étape est `{"id", "tool", "args"}`. Un argument peut reprendre une étape
précédente : `{"$pluck": {"from": "s1", "path": "invoices", "field": "partner_id"}}`
pour la liste des valeurs d'un champ, `{"$from": "s1", "path": "total"}` pour
une valeur simple. `output` met en forme : `{"from", "path", "where", "sort",
"limit", "fields", "aggregate"}`.

Vocabulaire **fermé**, vérifié avant que la première étape ne soit jouée :

- opérateurs : `=` `!=` `>` `>=` `<` `<=` `in` `not in` `contains`
  `startswith` `empty` `not empty` ;
- agrégats : `sum` `avg` `min` `max` `count` ;
- références : `$from` et `$pluck`, rien d'autre.

Huit étapes au maximum, 25 secondes de budget, 500 lignes conservées d'une
étape pour la suivante. Les étapes d'**écriture sont refusées** : une écriture
reste un `call_tool` à part, pour que l'utilisateur confirme chacune.

## Écritures et droits

Les droits Madata de l'utilisateur et la portée de la clé s'appliquent à chaque
appel, y compris à travers `call_tool`. Si une écriture est refusée, c'est que
l'accès de cette personne est en **lecture seule** : invite-la à activer
« Lecture + Écriture » dans le portail Madata — ne conclus pas que l'outil
manque.

Avant une écriture conséquente (facture, devis, paiement, bulletin), annonce ce
que tu vas créer ou modifier et attends l'accord. Une société ambiguë arrête un
plan : repose la question avec `company_name`.

## Ce qui n'est pas dans les outils

Logo, utilisateurs, droits, abonnement, points de vente, applications : ils se
règlent dans le **portail Madata** (<https://madata.africa/portail> → Mon
entreprise, Utilisateurs, Marketplace, Abonnements). Une question d'usage
(« où se trouve », « je ne trouve pas l'application ») n'est ni un bug ni une
suggestion : explique la marche à suivre, et vérifie l'accès avec l'outil
`check_app_access` (par `call_tool`). Un geste d'écran sans outil dédié :
`explore_app` puis `press_button`.

## Connexion

Un espace, une connexion : les outils agissent dans l'espace où l'utilisateur
s'est authentifié, avec ses propres droits. Chaque appel est inscrit au journal
d'audit de l'espace, et la connexion se révoque depuis le portail. Si le
serveur répond une erreur d'autorisation, c'est la connexion MCP qu'il faut
rétablir (`/mcp` dans Claude Code), pas la demande qu'il faut reformuler.
