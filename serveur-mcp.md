# Serveur MCP

## Rôle

Nous avons mis en place un serveur qui expose au LLM **deux outils MCP** :

### `search_khiops_concept`
Vectorise une question et renvoie les fragments documentaires les plus pertinents.
- embed la question → recherche Qdrant (hybride) → renvoie les chunks + métadonnées.
- **Toujours le premier appelé.**

### `read_full_document`
Permet de relire l'**intégralité** d'un fichier source déjà identifié comme pertinent par le premier outil.
- Outil de « zoom », utile quand un chunk seul est trop court pour répondre correctement (contexte tronqué, besoin de voir tout le fichier autour).

## Dépendance entre les deux outils

Le 2e outil **dépend** du premier :
- Chaque résultat de `search_khiops_concept` transporte, dans ses métadonnées, le champ `source_file` (chemin du fichier d'origine du chunk) ainsi que sa hiérarchie de titres (`heading_path`).
- C'est cette métadonnée que le LLM récupère et repasse en argument `filepath` à `read_full_document`.
- Il n'existe **aucun autre moyen** d'obtenir ce chemin.
- `read_full_document` n'a donc de sens qu'**après** un premier appel à `search_khiops_concept` (ou une connaissance préalable du chemin) ; il ne « devine » jamais un fichier, il ne fait que relire en entier un fichier déjà identifié comme pertinent.

## RAG agentique

Cette organisation correspond à un usage dit de **RAG agentique** : le serveur ne rédige pas lui-même la réponse finale, mais fournit au LLM appelant le contexte nécessaire pour construire une réponse **ancrée dans la documentation réelle**.

## Lancement

```powershell
uv run khiops-rag-mcp
# équivalent :
uv run python src/khiops_rag_mcp/mcp_server.py
uv run python -m khiops_rag_mcp.mcp_server
```

Le serveur communique en **`stdio` (JSON-RPC)** : c'est un serveur MCP « local », pas un serveur web.

Une fois lancé, il affiche `Serveur khiops-rag-mcp lancé, Ctrl+C pour l'arrêter.` (sur stderr) puis **rend la main uniquement à l'arrêt** (Ctrl+C) — il attend qu'un client MCP (VS Code, MCP Inspector, etc.) lui parle sur son entrée/sortie standard. **C'est le comportement attendu, pas un blocage anormal.**

## Tester le serveur

### Option A — MCP Inspector (rapide, sans configurer d'éditeur)
```powershell
uv run mcp dev src/khiops_rag_mcp/mcp_server.py
```
Ouvre une interface web locale permettant d'appeler `search_khiops_concept` et `read_full_document` à la main et d'inspecter les réponses.

### Option B — VS Code (usage réel)
Déclarer le serveur dans la configuration MCP de l'éditeur (ex: `.vscode/mcp.json`) :

```json
{
  "servers": {
    "khiops-rag": {
      "command": "uv",
      "args": ["run", "khiops-rag-mcp"],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

Les deux outils apparaissent alors dans le sélecteur d'outils du chat/agent.

## Construire l'index avant de lancer

```powershell
uv run python scripts/build_index.py
```

Crawl → parse → chunk → embed → upsert dans Qdrant (stockage persistant local sous `storage/qdrant_data/`). **À relancer si le contenu de `data/` change.**