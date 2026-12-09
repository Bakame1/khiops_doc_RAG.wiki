# Pourquoi un RAG ?

Un LLM seul ne connaît pas la documentation Khiops (trop spécifique, trop
récente, ou absente de ses données d'entraînement) : sans aide, il risque de
répondre à côté ou d'inventer.

Le **RAG (Retrieval-Augmented Generation)** consiste à aller chercher, **avant**
de répondre, les passages de doc réellement pertinents pour la question posée,
et à les fournir au LLM comme contexte.

> Le LLM ne « devine » plus, il **cite** la vraie doc.

Concrètement, notre implémentation enchaîne :

1. **Indexation hors-ligne** (une fois, ou après mise à jour de la doc) :
   crawl → parse → chunk → embed → upsert dans Qdrant.
2. **Recherche en ligne** (à chaque question) : embed de la question → recherche
   hybride dans Qdrant → renvoi des chunks pertinents au LLM via le serveur MCP.

Les pages suivantes détaillent chaque étape.