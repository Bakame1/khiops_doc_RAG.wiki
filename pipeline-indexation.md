# Pipeline d'indexation

Étapes exécutées par `scripts/build_index.py`, hors-ligne, une fois (ou après
mise à jour de `data/`).

![Étapes globales de récupération des données du RAG Khiops](img/global_steps_RAG.png)

## 1. Crawl

On parcourt l'arborescence de `data/` et on ne garde que les dossiers/fichiers
pertinents (doc Khiops, doc Python, exemples de code réels), en excluant
explicitement le hors-périmètre (PDF, code interne, anciennes versions).

👉 Voir [Périmètre documentaire](perimetre-documentaire) pour la liste exacte.

## 2. Parse

Chaque fichier gardé est converti en texte brut, selon son format :

- `.md` / `.rst` / `.py` : lus tels quels ;
- `.ipynb` : seules les cellules `markdown` / `code` sont extraites.

## 3. Chunk

Un fichier entier est trop long et trop hétérogène pour être utile tel quel à un
modèle d'embeddings ou à un LLM. On le découpe donc en petits morceaux cohérents :

- par titre `#` / `##` pour la doc ;
- par fonction / classe pour le code ;
- avec un léger **chevauchement** entre morceaux pour ne pas couper une idée en deux.

![Étape Chunking](img/chunking.png)

## 4. Embed — double vectorisation

Chaque fragment fait l'objet d'une **double vectorisation**, produisant deux
représentations complémentaires conservées côte à côte pour un même fragment :

- **Représentation dense** : vecteur de taille fixe (**384 valeurs**, toutes
  renseignées), obtenue à l'aide d'un modèle d'embeddings multilingue exécuté
  localement (`paraphrase-multilingual-MiniLM-L12-v2`). Capture le **sens global**
  du fragment, indépendamment du vocabulaire exact employé.
- **Représentation sparse** : paire de vecteurs de taille variable (indices des
  termes présents + poids associés, la grande majorité des dimensions restant
  implicitement nulles), obtenue via un score lexical **BM25** (bibliothèque
  `fastembed`, modèle `Qdrant/bm25`). Capture au contraire la **correspondance
  exacte des termes techniques**.

![2 chemins d'embed](img/2EmbedPaths.png)

## 5. Upsert dans Qdrant

Tous ces vecteurs (+ leurs métadonnées : fichier source, titre, type) sont
stockés dans **Qdrant**, une base de données spécialisée dans la recherche par
similarité de vecteurs, persistée localement dans `storage/qdrant_data/`.

**Qdrant est open source**, et utilisé ici en **mode « embedded » / persistant
local** (`QdrantClient(path=...)`) :

- ni serveur distant, ni conteneur Docker, ni appel réseau ;
- c'est une **librairie Python** qui lit/écrit directement des fichiers sur
  disque, un peu comme SQLite mais pour des vecteurs ;
- **rien ne sort de la machine**.

### Comment les deux vecteurs sont stockés (à l'indexation)

Les deux vecteurs n'ont pas la même structure, et Qdrant les stocke/indexe donc
différemment sous le capot, bien qu'ils appartiennent au **même `Point`**
(un `Point` par chunk) :

| Type | Structure | Indexation Qdrant |
|---|---|---|
| **Dense** | tableau **fixe** de 384 floats, toujours rempli | graphe **HNSW** (similarité cosinus) |
| **Sparse (BM25)** | paire `indices` (ids de tokens présents) / `values` (poids BM25), longueur variable | **index inversé** (token → liste de chunks) |

Sur un vocabulaire de dizaines de milliers de tokens possibles, un chunk n'en
contient réellement qu'une poignée (souvent 50-150 pour ~1000 caractères).
Tout le reste est implicitement zéro et **jamais stocké**.

Exemple pour un chunk mentionnant « KhiopsClassifier » :
`indices=[91234, 5023, 1872, ...], values=[2.3, 0.8, 1.1, ...]`.

Dans [`QdrantProvider.upsert()`](../../src/khiops_rag_mcp/vectordb/qdrant_provider.py),
chaque chunk produit **un seul `Point`** portant les deux vecteurs sous des noms
distincts (`"dense"` et `"bm25"`) :

```mermaid
flowchart LR
    C["Chunk (texte + métadonnées)"]
    C --> DE["Encodage dense<br/>SentenceTransformers"]
    C --> SE["Tokenisation BM25<br/>fastembed (Qdrant/bm25)"]

    DE --> DV["vecteur dense<br/>[0.023, -0.11, ..., 0.004]<br/>384 valeurs, toujours pleines"]
    SE --> SV["vecteur sparse<br/>indices=[91234, 5023, ...]<br/>values=[2.3, 0.8, ...]<br/>~50-150 valeurs non nulles"]

    DV --> POINT["Un seul Point Qdrant<br/>id = UUID du chunk<br/>vector : dense=..., bm25=...<br/>payload = contenu + source_file/h1/h2/heading_path/type"]
    SV --> POINT

    POINT --> COLL["Collection 'khiops_docs'<br/>index HNSW (dense) + index inversé (bm25), en parallèle"]