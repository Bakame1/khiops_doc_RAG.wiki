# Recherche hybride + fusion

## Le problème du dense seul

Une recherche par similarité sémantique seule présente un **angle mort documenté** : un terme technique exact (par exemple `KhiopsClassifier`) peut ne pas remonter en tête des résultats, l'embedding privilégiant le sens global du texte à la correspondance exacte de vocabulaire.

## La solution : hybride

Une recherche **hybride** combine :
- **recherche dense** (embeddings, similarité cosinus) ;
- **recherche lexicale BM25** (via `fastembed`).

Les deux classements sont fusionnés **nativement par Qdrant** via son *Query API* : chaque recherche lance un `Prefetch` dense et un `Prefetch` sparse en parallèle, puis une `FusionQuery` combine les deux classements.

## Algorithmes de fusion

Deux algorithmes sont supportés :

### RRF (Reciprocal Rank Fusion) — retenu par défaut

Ignore la valeur brute des scores, ne regarde que le **rang** de chaque document dans chaque classement (`1 / (60 + rang)`, sommé sur les deux listes).
- Un document bien classé par les deux signaux remonte en tête.
- Ignorer les scores bruts évite le problème de comparer des échelles incompatibles (cosinus borné `[0,1]` vs BM25 non borné).

### DBSF (Distribution-Based Score Fusion)

Normalise les scores de chaque liste par leur moyenne/écart-type avant de les sommer, conservant plus d'information de magnitude.

## Pourquoi RRF par défaut ?

L'évaluation (voir [Évaluation](evaluation)) a montré que les deux méthodes obtiennent des résultats **globalement équivalents**, les écarts restant dans la marge de bruit statistique. **RRF a été retenu par défaut**, en tant que standard de l'industrie ne faisant aucune hypothèse sur la distribution des scores — point particulièrement pertinent ici, les échelles du cosinus (borné `[0,1]`) et du BM25 (non borné) n'étant pas directement comparables.

## En ligne (à la requête)

Une fois les index construits, l'usage réel via le serveur MCP est **symétrique** à l'indexation :
1. la question de l'utilisateur est vectorisée de la même façon (dense + sparse) ;
2. elle est comparée aux vecteurs stockés dans Qdrant (recherche hybride) ;
3. les chunks les plus proches (donc les plus pertinents) sont renvoyés au LLM comme contexte pour répondre.