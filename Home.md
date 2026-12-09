# Wiki — RAG pour documentation Khiops

Bienvenue dans le wiki du projet **khiops-rag-mcp**.

Ce dépôt implémente un **RAG (Retrieval-Augmented Generation)** sur la
documentation Khiops, exposé à un LLM via un **serveur MCP**. Le LLM ne devine
plus : il **cite** la vraie doc.

## Sommaire

1. **[Pourquoi un RAG ?](pourquoi-un-rag)** — le problème, la solution, le principe
2. **[Pipeline d'indexation](pipeline-indexation)** — Crawl, Parse, Chunk, Embed, Upsert Qdrant
3. **[Recherche hybride](recherche-hybride)** — dense + sparse, fusion RRF / DBSF
4. **[Serveur MCP](serveur-mcp)** — outils exposés, lancement, tests, sécurité
5. **[Évaluation](evaluation)** — métriques, jeu de 38 requêtes, résultats
6. **[Périmètre documentaire](perimetre-documentaire)** — ce qui est ingéré vs exclu
7. **[Installation](installation)** — prise en main développeur

## Vue d'ensemble

![Étapes globales de récupération des données du RAG Khiops](img/global_steps_RAG.png)