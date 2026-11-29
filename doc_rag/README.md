# DOC-RAG — Project Introduction

> A document-centric retrieval-augmented generation system that transforms supported business documents into semantically structured evidence and generates grounded answers through hybrid retrieval and LangGraph.

## 1. Project Overview

DOC-RAG is a reusable Python system for question answering over unstructured and semi-structured business documents. It combines document processing, Vision-based semantic analysis, structured knowledge extraction, hybrid retrieval and evidence-grounded answer generation.

Its core is business-domain-independent: customer-specific business rules are not embedded in the ingestion, retrieval or generation logic. The supported file formats and processing paths define its technical scope, while application-specific workflows and access policies remain outside the core engine.

## 2. Core Design Principles

- **Vision-led semantic understanding:** page content is interpreted in its visual and structural context.
- **Context-preserving extraction:** contextual regions enrich the knowledge they explain rather than becoming unrelated retrieval units.
- **OCR as supporting evidence:** OCR supplements semantic extraction where needed; it does not replace Vision-based interpretation.
- **Semantic chunk boundaries:** knowledge regions form chunks with document, page and region lineage.
- **Separate evidence and search representations:** `content` preserves evidence, while `retrieval_content` supports search and embedding.
- **Hybrid, requirement-aware retrieval:** dense vector and BM25 lexical candidates are fused and reranked independently for each decomposed requirement.
- **Evidence-grounded generation:** answers are generated from retrieved evidence while retaining the relationship between requirements and supporting chunks.

## 3. Architecture

### 3.1 Knowledge preparation

```text
PDF / DOCX / PPTX / XLSX
  → loading and Office-to-PDF conversion where required
  → page preparation and rendering
  → Vision page-level semantic analysis
       + optional OCR supporting extraction
  → semantic builder
       → retain knowledge regions
       → associate context with knowledge
       → exclude non-knowledge as standalone candidates
  → semantic chunking
  → embeddings
  → Qdrant vector index + JSON lexical corpus
```

### 3.2 Query-time workflow

```text
Original question
  → decomposition into retrieval requirements
  → independent retrieval for each requirement
       → vector + BM25 retrieval
       → RRF fusion
       → rerank
  → global context assembly
       → rank-wise round-robin interleaving
       → cross-requirement deduplication
       → context budget
  → answer generation
```

### 3.3 Execution and output boundary

The query graph retains the original question, decomposed retrieval requirements, requirement-specific retrieval branches, the globally assembled `retrieval_context`, and the generated answer. Evidence records preserve document identity, page, region type, chunk identity and semantic metadata. This lineage allows the application layer to associate retrieved evidence with its originating document locations.

## 4. Key Capabilities

### 4.1 Document ingestion

DOC-RAG supports PDF, DOCX, PPTX and XLSX. Office documents are converted to canonical PDF for consistent page rendering and semantic processing. The Office conversion path uses Microsoft Office desktop automation through Windows COM.

### 4.2 Page-level semantic representation

Vision returns structured page regions. Each region carries a unique `region_id`, a `semantic_role`, `related_region_ids`, region type and geometry, confidence, content fields, and search-oriented `retrieval_content`.

The semantic roles are:

| Role | Meaning |
|---|---|
| `knowledge` | Substantive information that can provide evidence for a plausible question |
| `context` | Information that scopes, qualifies, identifies or interprets knowledge regions |
| `non_knowledge` | Content that provides neither substantive evidence nor useful interpretive context |

The semantic builder associates context regions with their referenced knowledge regions. Context is incorporated into the associated region's `retrieval_content`; only knowledge regions remain as standalone chunk candidates.

### 4.3 Semantic chunking and indexing

Each retained knowledge region becomes one `SemanticChunk`. A chunk preserves authoritative `content`, search-oriented `retrieval_content`, document/page/region lineage, and semantic metadata including region identity and associated context. Embeddings are generated from `retrieval_content`.

The reference application uses OpenAI embeddings (`text-embedding-3-small`, 1536 dimensions), persistent local Qdrant for dense vectors, and a JSON-backed BM25 lexical corpus.

### 4.4 Hybrid retrieval

`HybridRetriever` combines dense vector and BM25 lexical candidate lists using Reciprocal Rank Fusion (RRF), deduplicating matching chunks by `chunk_id`. Retrieval is performed independently for each decomposed retrieval requirement.

### 4.5 Rerank

The reference application uses a local Cross-Encoder (`BAAI/bge-reranker-v2-m3`) through `sentence-transformers` as the default reranker. It reranks candidates independently for each decomposed retrieval requirement. An OpenAI-based LLM reranker is available as an alternative through the same `BaseReranker` interface.

The local Cross-Encoder loads once during graph construction and is reused for subsequent rerank calls. It avoids LLM API token consumption for rerank and uses local compute; latency depends on hardware, candidate count and runtime settings. Execution device is configurable through `DOC_RAG_RERANKER_DEVICE`. A CUDA-enabled PyTorch environment can use NVIDIA GPU acceleration, while CPU execution remains supported.

### 4.6 Context assembly and answer generation

`ContextAssembler` merges requirement-specific evidence through rank-wise round-robin interleaving, removes cross-requirement duplicate chunks, and enforces a global character budget. The generator receives the original question, requirement branches and assembled evidence. Requirement provenance is used to associate selected chunks with the requirements that retrieved them, while each selected evidence chunk is supplied only once.

The LangGraph query workflow is `decompose → retrieve → assemble → generate`.

## 5. Output Contract

The query graph returns a generated natural-language answer together with retrieval and evidence metadata. The graph state retains:

- The original user question and decomposed retrieval requirements.
- Requirement-specific retrieval branches and their ranked evidence.
- The globally assembled `retrieval_context`.
- The generated answer.

Evidence records preserve document identity, page, region type, chunk identity and semantic metadata. The application layer can use this lineage to present source references and trace an answer back to its originating document locations.

## 6. Technology Stack

| Area | Technology / implementation |
|---|---|
| Runtime and data models | Python, Pydantic, dataclasses, TypedDict |
| Workflow orchestration | LangGraph |
| LLM and embedding integration | OpenAI Python SDK for LLM and embedding APIs |
| Default text model | `OPENAI_MODEL`, default `gpt-5.4-mini` |
| Default embedding model | `OPENAI_EMBEDDING_MODEL`, default `text-embedding-3-small` |
| Vector store | Qdrant local persistent mode, cosine distance |
| Lexical retrieval | BM25 via `rank-bm25` over a JSON-backed corpus |
| Default reranker | Local `sentence-transformers` Cross-Encoder (`BAAI/bge-reranker-v2-m3`), configurable for CPU or CUDA execution via `DOC_RAG_RERANKER_DEVICE` |
| Alternative reranker | OpenAI-based LLM reranker (`LLMReranker`) |
| PDF processing and rendering | PyMuPDF |
| Office parsing | python-docx, python-pptx, openpyxl |
| Office conversion | Microsoft Office automation via Windows COM / pywin32 |
| OCR | RapidOCR |
| Vision processing | OpenAI Vision API |
| Application interface | Streamlit and FastAPI |
| Configuration | python-dotenv and environment variables |

## 7. Scope and Operational Boundaries

DOC-RAG supports evidence-grounded question answering for PDF, DOCX, PPTX and XLSX through the implemented processing paths. It is not an unrestricted parser for arbitrary file formats.

The core engine is independent of a customer's business domain. Authentication, authorization, document-level access policy and business-specific workflow rules are handled by the application layer.

## 8. Project Status

The document ingestion, semantic analysis, indexing and question-answering workflows are implemented. DOC-RAG is integrated with Streamlit and FastAPI to present generated answers, supporting evidence and document-level traceability through a chat interface.

## 9. Source Package Map

| Package | Responsibility |
|---|---|
| `agent/` | LangGraph state, nodes and graph construction |
| `config/` | File-type, rendering and semantic configuration |
| `decomposition/` | Query-decomposition abstractions and OpenAI implementation |
| `generation/` | Answer-generation abstractions and OpenAI implementation |
| `indexing/` | Document-level vector and lexical index updates |
| `infrastructure/embedding/` | Embedding abstractions, factory and OpenAI implementation |
| `infrastructure/vector_store/` | Vector-store abstraction, factory and Qdrant implementation |
| `infrastructure/lexical_store/` | Lexical-store abstraction and JSON implementation |
| `ingestion/loading/` | PDF, DOCX, PPTX and XLSX loaders and loader factory |
| `ingestion/conversion/` | File conversion abstractions and Office conversion |
| `ingestion/rendering/` | Page-rendering abstractions, PDF renderer and factory |
| `ingestion/preparation/` | Document preparation and page loading/rendering orchestration |
| `ingestion/semantic/vision/` | Vision interface, OpenAI Vision engine and factory |
| `ingestion/semantic/ocr/` | OCR interface, RapidOCR/PaddleOCR engines and factory |
| `ingestion/semantic/builder/` | Semantic-region normalization and builder factory |
| `ingestion/chunking/` | Semantic chunking and region serialization |
| `models/` | Page, region, chunk, retrieval, rerank and generation contracts |
| `pipeline/` | Document ingestion and direct single-query retrieval composition |
| `retrieval/retrieve/` | Dense, lexical and hybrid retrieval |
| `retrieval/rerank/` | Rerank interface, local Cross-Encoder, LLM implementation and provider factory |
| `retrieval/assemble/` | Global context merging, deduplication and context budgeting |
| `system_prompt/` | Vision, decomposition, rerank and generation prompts |
| `application.py` | Environment loading, runtime configuration resolution, dependency composition and `create_doc_rag_graph()` |
