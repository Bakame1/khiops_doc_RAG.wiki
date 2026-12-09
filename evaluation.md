# Évaluation

## Métriques

- **Recall@k** : parmi l'ensemble des documents attendus pour une requête donnée, quelle proportion a été retrouvée parmi les k premiers résultats ?
- **Precision@k** : parmi les k résultats renvoyés, quelle proportion appartient effectivement aux documents attendus ?
- **Hit rate** : sur l'ensemble des requêtes testées, quel pourcentage obtient **au moins un** document attendu dans ses k premiers résultats ?
- **MRR (Mean Reciprocal Rank)** : à quel rang moyen apparaît le premier résultat pertinent ?

Un jeu de **38 requêtes de référence**, couvrant l'ensemble du périmètre documentaire, a été constitué à cet effet.

## Résultats — de 81,8 % à 97,4 % de hit rate

Cette évaluation a **directement guidé les choix d'architecture** :
- Sur un premier jeu de 22 requêtes, la **recherche dense seule** obtenait un hit rate de **81,8 %**.
- L'extension du jeu de test à 38 requêtes et le passage à une **recherche hybride** ont permis de porter ce taux à **97,4 %**.

→ Confirme l'apport de la composante lexicale pour les requêtes contenant des termes techniques exacts.

## Choix de l'algorithme de fusion

L'évaluation a permis de trancher entre RRF et DBSF :
- les deux méthodes obtiennent des résultats **globalement équivalents** ;
- les écarts observés restent dans la marge de bruit statistique compte tenu du volume de requêtes testées ;
- **RRF a été retenu par défaut**, en tant que standard de l'industrie ne faisant aucune hypothèse sur la distribution des scores.

Point particulièrement pertinent ici : les échelles de score du cosinus (borné entre 0 et 1) et du BM25 (non borné) ne sont pas directement comparables.

## Lancer l'évaluation

```powershell
uv run python scripts/evaluate_retrieval.py
```

> ⚠️ Les embeddings étant en local, ils doivent d'abord être rechargés — compter **plus d'une minute** avant que le script ne démarre.

Le script interroge directement `QdrantProvider` (sans passer par le protocole MCP, donc **pas besoin que le serveur soit lancé**), pour chaque requête de `evaluation/queries.json`.

Il affiche :
- un tableau détaillé par requête (rang du premier document attendu trouvé, Recall, Precision) ;
- les métriques agrégées ;
- la liste des requêtes en échec complet.

**Prérequis** : l'index doit être déjà construit (`uv run python scripts/build_index.py`).

## Ajouter un cas de test

Ajouter un objet dans `evaluation/queries.json` :

```json
{ "id": ..., "query": ..., "expected_source_files": [...] }
```

Chemins relatifs à `data/`, à vérifier avec `Test-Path`. **Pas besoin de toucher au script.**