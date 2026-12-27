# HANDOFF — cas_habitatpro
Dernière mise à jour : 2026-12-26 11:58

## Objectif global
Réaliser le projet de formation HabitatPro (blocs BC01 et BC02). L'énoncé est dans Notion, pas encore en local.

## Ce qui vient d'être fait (Validé)
Rapporté par la conversation du 2026-12-05, non recontrôlé dans Notion :
- Page d'énoncé créée par Clément : « HabitatPro - Énoncé BC01 / BC02 », id `e44ff154a09a827dbc7c8151bfb5a4c5`.
- Bases d'origine « Livrables BC01 » (4 lignes) et « Livrables BC02 » (3 lignes) complétées avec Statut, Compétences, Contenu attendu, Format de remise, Lien du livrable, Échéance.
- Base centrale « Tous les livrables HabitatPro » en bas de la page, id `42dff154a09a8160b825d4a401a8bd2b` : 7 lignes, relations et rollups vers les deux bases.

Livrables attendus :
- BC01 : 1. note de cadrage (template obligatoire) ; 2. conception fonctionnelle et UX ; 3. architecture de données et options no code ; 4. vision produit et roadmap.
- BC02 : 5. URL de l'application no code en production ; 6. dossier technique ; 7. vidéo de présentation.
- Un support de soutenance est aussi demandé, sans être numéroté.

## Décisions techniques et contraintes actives
- Garder les deux bases d'origine : la base centrale les lit par rollup et ne les remplace pas. Une relation Notion ne vise qu'une base, d'où des colonnes doublées (« Statut BC01 », « Statut BC02 »).
- Aucune écriture Notion sans accord. Ne rien inventer sur le client. Méthode : `../AGENTS.md`.

## État actuel / Problèmes connus
- Tous les livrables sont « À faire », sans lien ni échéance.
- Aucun énoncé en local. `AGENTS.md` dit encore que la page Notion est vide : périmé.
- Position de la base centrale et valeurs des rollups non relues.

## Prochaine étape exacte
1. Rapatrier l'énoncé (lecture Notion) dans `01_enonce_bc01.md` et `01_enonce_bc02.md`, et les documents client dans `02_documents_client.md`.
2. Compléter `AGENTS.md` : contexte, contraintes, livrables, cours à mobiliser.
3. Commencer le livrable 1, note de cadrage.
