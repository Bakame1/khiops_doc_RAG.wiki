# Périmètre documentaire

Arborescence complète et à jour de `data/` (dossiers/fichiers **réellement ingérés** vs **exclus**) :

➡️ **[doc/doc_structure.md](doc/doc_structure.md)**

Rappel des règles (voir [Pipeline d'indexation > Crawl](pipeline-indexation)) :
- **Ingérés** : doc Khiops, doc Python, exemples de code réels.
- **Exclus** : PDF, code interne, anciennes versions.

⚠️ Toute modification du périmètre doit être répercutée dans `doc/doc_structure.md` **et** suivie d'une reconstruction de l'index (`uv run python scripts/build_index.py`).