# Installation

Prise en main pour un nouveau développeur.

## Prérequis

[`uv`](https://docs.astral.sh/uv/) installé. Il gère lui-même la version de Python indiquée dans [`.python-version`](.python-version) — pas besoin de l'installer séparément.

## 1. Cloner le dépôt

Le dossier `data/` (doc Khiops + doc Python) est **versionné dans le dépôt** : rien à télécharger séparément pour la documentation source.

```powershell
git clone <url-depot>
cd khiops_doc_RAG
```

## 2. Installer les dépendances

```powershell
uv sync
```

Crée automatiquement un environnement virtuel `.venv/` et installe toutes les dépendances figées dans `uv.lock` (dont `sentence-transformers` et `qdrant-client`).

## 3. Télécharger les modèles (une seule fois)

Le serveur force le mode **hors-ligne** de Hugging Face (`HF_HUB_OFFLINE=1`, voir [`embeddings.py`](src/khiops_rag_mcp/embeddings.py)) pour ne jamais dépendre du réseau une fois en place.

Il faut donc télécharger, **une première fois et hors de ce mode forcé**, les **deux** modèles utilisés par la recherche hybride (dense + sparse BM25) :

```powershell
uv run python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')"
uv run python -c "from fastembed import SparseTextEmbedding; SparseTextEmbedding(model_name='Qdrant/bm25', cache_dir='storage/fastembed_cache')"
```

- 1re commande : met en cache le modèle dense (~470 Mo, `paraphrase-multilingual-MiniLM-L12-v2`) dans `~/.cache/huggingface/`.
- 2e commande : met en cache le modèle sparse (`Qdrant/bm25`, léger) dans `storage/fastembed_cache/`. **Sans cette étape, `build_index.py` échoue** avec `Could not load model Qdrant/bm25 from any source.` puisque `local_files_only=True` est forcé par `HF_HUB_OFFLINE`.

**Nécessite une connexion internet, une seule fois. Ensuite, tout tourne 100 % en local / hors-ligne.**

## 4. Variables d'environnement (optionnel)

Copier `.env.example` en `.env` **uniquement** si besoin d'utiliser l'API cloud Mistral (`MISTRAL_API_KEY`).

> ⚠️ Cette brique (`llm/`) n'est **pas** utilisée par les outils MCP actuels (`search_khiops_concept`, `read_full_document` renvoient du contexte brut, sans appel LLM côté serveur). Elle prépare une évolution future.

**Aucune clé n'est donc requise pour l'usage standard.**

## 5. Construire l'index puis lancer le serveur

```powershell
uv run python scripts/build_index.py
uv run khiops-rag-mcp
```

Détails sur le lancement et les tests : voir **[Serveur MCP](serveur-mcp)**.