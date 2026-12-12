# 💾 Data Layer & Storage (`data/`)

> **Document Ingestion Landing Pad & Artifact Storage**  
> This directory manages raw user document uploads and houses all persisted knowledge graph structures, community summaries, text chunks, and compiled C++ FAISS vector indices.

---

## 📂 Directory Layout

```
data/
├── uploads/                      # Raw incoming documents (PDF, TXT, MD)
│   ├── .gitkeep                  # Preserves folder in git without committing files
│   ├── computing_history.txt     # (Example) Raw text document
│   └── document.pdf              # (Example) Raw PDF document
│
└── storage/                      # Processed knowledge artifacts & vector indices
    ├── .gitkeep                  # Preserves folder in git
    ├── knowledge_graph.json      # Complete NetworkX node-link graph (nodes, edges, weights)
    ├── communities.json          # Louvain community clusters & LLM executive summaries
    ├── chunks.json               # Sliced text chunks with character offsets & document IDs
    ├── entities.json             # Canonical deduplicated entity registry (names, types, descriptions)
    │
    └── faiss_indices/            # High-performance C++ FAISS binary search indices
        ├── entities.index        # Binary float32 vector matrix for entity names
        ├── entities_meta.json    # Companion metadata mapping row index -> entity object
        ├── chunks.index          # Binary float32 vector matrix for text chunk embeddings
        ├── chunks_meta.json      # Companion metadata mapping row index -> chunk object
        ├── communities.index     # Binary float32 vector matrix for community reports
        └── communities_meta.json # Companion metadata mapping row index -> community object
```

---

## 📄 Subfolder & File-by-File Breakdown

### 1. `data/uploads/` — Raw Ingestion Landing Pad
* **How files get here**: Uploaded via the `/index` route on the frontend using multipart HTTP POST (`/api/index/upload`).
* **Supported formats**: `.pdf` (parsed in-memory via `pypdf`) and `.txt` / `.md` (parsed with UTF-8 and Latin-1 fallback).
* **Git Policy**: All documents placed here are automatically ignored by [`.gitignore`](file:///d:/agentic%20ai/graph_rag/.gitignore) to ensure private personal documents and resumes are never accidentally pushed to public GitHub repositories. Only `.gitkeep` is tracked.

---

### 2. `data/storage/` — Structured Knowledge Artifacts
Generated automatically when you click **"Begin Indexing"** in the UI:

#### A. Human-Readable Graph & Text JSON Files

| File | Format | Purpose | Consumed By |
| :--- | :--- | :--- | :--- |
| **`knowledge_graph.json`** | JSON (Node-Link) | Contains all vertices (`id`, `label`, `type`, `community`) and directed edges (`source`, `target`, `relation`, `weight`). | **Frontend Graph Visualizer** ([`routes_graph.py`](file:///d:/agentic%20ai/graph_rag/backend/api/routes_graph.py) $\rightarrow$ [`GraphView.jsx`](file:///d:/agentic%20ai/graph_rag/frontend/src/components/GraphView.jsx)) & Local Search 2-hop BFS. |
| **`communities.json`** | JSON (Dictionary) | Contains hierarchical clusters detected by the Louvain Modularity algorithm, member entity lists, and Llama 3.2's **executive summaries**. | **Global Search** ([`global_search.py`](file:///d:/agentic%20ai/graph_rag/backend/retrieval/global_search.py)) for corpus-wide thematic queries. |
| **`chunks.json`** | JSON (Array) | Contains 600-character text segments with stable IDs (`doc_c0001`), character start/end offsets, and source filenames. | **Evidence Citation Cards** ([`SourceCard.jsx`](file:///d:/agentic%20ai/graph_rag/frontend/src/components/SourceCard.jsx)) and grounded prompt context. |
| **`entities.json`** | JSON (Dictionary) | Canonical dictionary of all unique merged entities with cosine-deduplicated alias references. | Pipeline validation and entity inspection panels. |

---

#### B. `data/storage/faiss_indices/` — High-Performance C++ Vector Indices

FAISS (Facebook AI Similarity Search) is written in **C++** for bare-metal hardware acceleration (SIMD AVX2/AVX-512 vector math). It stores dense 768-dimensional float embeddings produced by `nomic-embed-text`:

* **`.index` files (Binary C++ Dumps)**:
  * These are compiled binary matrices (`IndexFlatIP`).
  * All vectors are L2-normalized on creation:
    $$\|v\|_2 = 1 \implies \langle u, v \rangle = \cos(\theta)$$
  * Allows inner product operations to calculate exact **cosine similarity** in under $2\text{ms}$.
* **`_meta.json` files (Row Mappings)**:
  * FAISS only stores numerical matrix rows (`0, 1, 2...`).
  * The companion `_meta.json` file maps each row number back to the real Python dictionary (entity name, chunk text, or community report).

---

## 🔄 Complete Ingestion & Storage Lifecycle

```
[Raw Document in data/uploads/]
              │
              ▼ (Pipeline execution in RAM)
   ┌───────────────────────────────────────────────┐
   │ 1. loaders.py & chunking.py                   │
   │ 2. extract.py (Llama 3.2 3B in JSON mode)     │
   │ 3. entity_merge.py (nomic-embed-text cosine)  │
   │ 4. graph_build.py (NetworkX directed graph)   │
   │ 5. communities.py (Louvain Modularity)        │
   └──────────────────────┬────────────────────────┘
                          │
                          ▼ (stores.py writes to disk)
   ┌──────────────────────┴──────────────────────┐
   │                                             │
   ▼                                             ▼
[data/storage/*.json]               [data/storage/faiss_indices/*]
• knowledge_graph.json              • entities.index + meta.json
• communities.json                  • chunks.index + meta.json
• chunks.json                       • communities.index + meta.json
• entities.json
```

---

## 🧹 Maintenance & Resetting

To purge all generated knowledge and start indexing fresh from clean state, send an HTTP request or delete the storage artifacts:

* **Via REST API**:
  ```bash
  curl -X DELETE http://localhost:8000/api/index/clear
  ```
* **Via PowerShell**:
  ```powershell
  # Remove generated storage while preserving .gitkeep
  Get-ChildItem -Path data/storage -Exclude .gitkeep | Remove-Item -Recurse -Force
  Get-ChildItem -Path data/uploads -Exclude .gitkeep | Remove-Item -Force
  ```

