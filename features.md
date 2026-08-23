# Features

HybridRAG combines MongoDB-native retrieval, knowledge-graph context, document ingestion, conversation memory, reranking, and quality evaluation. Start with [Hybrid search](features--hybrid-search) for the primary retrieval path or [Architecture](overview--architecture) for the system-wide view.

## Feature pages

| Feature | Description |
| --- | --- |
| [Hybrid search](features--hybrid-search) | Combines vector and Atlas text retrieval with native `$rankFusion` or `$scoreFusion`, branch over-fetching, and score diagnostics. |
| [Knowledge graph](features--knowledge-graph) | Extracts entities and relations from chunks, persists a MongoDB graph, and supports local, global, hybrid, and multi-hop traversal. |
| [Filters](features--filters) | Explains the separate MQL, Atlas compound, and MongoDB 8.2 lexical prefilter syntaxes and their builders. |
| [Conversation memory](features--conversation-memory) | Stores sessions and messages in bounded MongoDB collections and compacts old turns into a running summary. |
| [Ingestion](features--ingestion) | Converts files to markdown, creates structure-aware chunks, embeds them, and stores documents and chunks atomically. |
| [Entity boosting](features--entity-boosting) | Adds query-relevant entity overlap to a base reranker's semantic relevance score. |
| [Evaluation](features--evaluation) | Runs RAGAS faithfulness, relevance, recall, and precision metrics over a JSON test set. |

## How the features connect

```mermaid
graph LR
    Sources[Files, text, and web content] --> Ingestion[Ingestion]
    Ingestion --> Chunks[(MongoDB chunks)]
    Ingestion --> KG[Knowledge graph]
    Memory[Conversation memory] --> Query[Contextual query]
    Query --> Search[Hybrid search]
    Chunks --> Search
    KG --> Search
    Filters[Filters] --> Search
    Search --> Boost[Entity boosting]
    Boost --> Answer[Generated answer]
    Answer --> Eval[Evaluation]
```

## Key source areas

| Path | Purpose |
| --- | --- |
| `src/hybridrag/enhancements/` | Search, filtering, and reranking features |
| `src/hybridrag/engine/` | Knowledge-graph extraction, storage, and query flow |
| `src/hybridrag/ingestion/` | Document conversion, chunking, embedding, and persistence |
| `src/hybridrag/memory/` | MongoDB-backed conversation sessions |
| `src/hybridrag/evaluation/` | RAGAS evaluation runner and sample dataset |
