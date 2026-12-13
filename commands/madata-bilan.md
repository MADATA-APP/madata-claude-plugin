---
description: "Bilan d'activité de l'espace Madata (chiffre d'affaires, marge, encaissements, impayés)"
---

Fais le point sur l'activité de mon espace Madata.

Période : celle que je donne après la commande (sans précision, le mois en
cours, comparé au mois précédent).

Passe par le serveur Madata en mode code : `search_tools` pour trouver les
outils de chiffres clés, de ventes et de factures, `get_tool_api` pour leurs
schémas, puis un **seul** `run_plan` plutôt qu'une série de lectures.

Rends :

1. chiffre d'affaires et marge de la période, avec l'écart en % sur la période
   précédente ;
2. encaissements et trésorerie ;
3. les cinq plus gros impayés, avec le retard en jours ;
4. en une ligne, ce qui mérite une action cette semaine.

Les montants en devise de l'espace, sans inventer un chiffre qu'un outil n'a
pas rendu : ce qui manque, dis-le.
