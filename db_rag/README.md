# DB-RAG — Project Introduction

> A schema-grounded natural-language-to-SQL system that retrieves database knowledge, generates constrained SQL, validates and executes it against a relational database, and returns structured query results.

## 1. Project Overview

DB-RAG is a reusable natural-language interface to relational databases. It builds a searchable knowledge layer from physical database metadata and reviewed business descriptions, then uses retrieved schema evidence to generate SQL for querying the connected database.

Its generic reasoning policy is independent of a particular business domain. Customer-specific physical structure and business meaning are supplied through datasource configuration and knowledge artifacts rather than hardcoded into the generic SQL-generation logic.

## 2. Core Design Principles

- **Physical schema is authoritative:** generated SQL must use verifiable database objects and relationships.
- **Structure and semantics are separate:** physical metadata and reviewed business meaning are maintained as distinct knowledge artifacts.
- **Hybrid retrieval:** dense vector and BM25 lexical search provide complementary schema evidence for each decomposed retrieval requirement.
- **Balanced evidence:** independently ranked retrieval results are combined while retaining their relative ordering.
- **Normalized schema context:** column and relationship evidence is resolved into useful table-level context before SQL generation.
- **Domain-agnostic SQL generation:** schema and safety blockers are distinguished from analytical uncertainties that can be handled through explicit assumptions.
- **Adaptive retries:** generation, validation and execution failures inform subsequent attempts.
- **Candidate reuse:** retry attempts reuse the initial retrieval candidates instead of repeating the full retrieval process.
- **Database permissions are the security boundary:** a dedicated read-only database principal is required; prompt instructions and SQL checks provide defense in depth.

## 3. Architecture

### 3.1 Knowledge preparation and indexing

DB-RAG discovers physical metadata through SQLAlchemy Inspector and prepares a datasource knowledge package:

- `structure.yaml`: discovered schemas, tables, columns, data types, keys and relationships.
- `semantics.yaml`: reviewed descriptions, terminology and intended business meaning.

`SchemaCatalog` loads the approved structure and semantics for the configured schema scope. `KnowledgeDocumentBuilder` creates retrieval documents for tables, columns and relationships. `EmbeddingService` and `IndexingService` store these documents in Qdrant and the JSON-backed lexical corpus used by BM25. These indexes contain knowledge about the database, not live transactional or analytical rows.

```text
Database metadata + structure.yaml + semantics.yaml
  → SQLAlchemy Inspector / SchemaCatalog
  → table, column and relationship retrieval documents
  → embeddings and lexical corpus
  → Qdrant vector index + JSON lexical index
```

### 3.2 Query-time workflow

The LangGraph workflow is:

```text
START
  → decompose
  → retrieve_and_rerank
  → assemble_context
  → generate_sql
  → validate_sql
  → execute_sql
  → END
```

The generator receives the original question, normalized schema evidence and an authoritative `SchemaCatalog` subset. It returns a structured `SQLGenerationResult`; a separate execution service validates and executes the SQL.

### 3.3 Execution and output boundary

The connected relational database is the source of truth for business rows. Qdrant and the lexical corpus store schema knowledge rather than transactional data. DB-RAG does not require a natural-language answer-synthesis stage after SQL execution; the generated SQL and structured execution results are returned for presentation or downstream analysis.

Database access control is enforced through database permissions. A dedicated read-only principal is required for the application connection.

## 4. Key Capabilities

### 4.1 Hybrid retrieval

`HybridRetriever` combines dense vector retrieval from Qdrant and BM25 lexical retrieval from the JSON-backed corpus using Reciprocal Rank Fusion (RRF). Each decomposed retrieval requirement is processed independently to produce schema-evidence candidates.

### 4.2 Rerank

The reference application uses a local Cross-Encoder (`BAAI/bge-reranker-v2-m3`) through `sentence-transformers` as the default reranker. An OpenAI-based LLM reranker is available as an alternative. The local Cross-Encoder avoids LLM API token consumption for rerank and uses local compute; latency depends on hardware, candidate count and runtime settings. Execution device is configurable through `DB_RAG_RERANKER_DEVICE`. A CUDA-enabled PyTorch environment can use NVIDIA GPU acceleration, while CPU execution remains supported.

### 4.3 Schema context normalization and assembly

Ranked retrieval results are combined through rank-wise round-robin interleaving before schema-context assembly. `SchemaContextNormalizer` runs after rerank and resolves retrieved evidence into usable schema context:

- Table records are retained and deduplicated by exact `record_id`.
- Column-level evidence identifies its parent table, and the corresponding complete table record is included in the assembled schema context.
- Relationship evidence is retained, with available source and target table records added.
- Composite foreign-key relationship metadata is preserved.
- Other recognized knowledge records remain available to the context assembler.

`ContextAssembler` deduplicates the normalized records by `record_id` and applies the global character budget.

### 4.4 Domain-agnostic SQL generation

The generation prompt distinguishes:

- **Hard blockers:** missing verifiable physical objects, unsupported join paths, or an operation that cannot be represented as an allowed read-only query. These can require empty SQL and an explicit unresolved requirement.
- **Soft analytical uncertainties:** choices about measures, date bucketing, missing periods, statistical populations or aggregation conventions. These do not automatically prevent SQL generation when a defensible, schema-supported candidate exists. Material assumptions and limitations must be disclosed.

The prompt also emphasizes date-series semantics, measure/grain/aggregation reasoning, exact physical identifier resolution and explicit output projections.

### 4.5 Adaptive SQL retry

The retry policy preserves each failed attempt's SQL candidate, failure stage and diagnostic, together with generation explanation, assumptions and unresolved requirements where available. This includes database execution errors: the failed SQL statement and the database error are recorded in the attempt history and supplied as feedback to the next generation attempt.

- If the first generation returns no SQL, cached candidates are reranked and schema context is rebuilt before attempt two.
- If the first attempt produces SQL but a local generation guard, SQL validation or database execution rejects it, attempt two regenerates directly using the existing schema evidence and the recorded failure feedback.
- If attempt two fails at generation, validation or execution, cached candidates are reranked using the latest failure diagnostics, schema context is rebuilt, and attempt three is generated.
- Attempt three is final; no further retry or rerank occurs.

The maximum is configurable from one to three total attempts. Decomposition, dense retrieval, BM25 retrieval and RRF are not repeated; retry rerank uses the original cached candidate pools when required.

## 5. Output Contract

The final graph state exposes:

- Generated SQL and `SQLGenerationResult` diagnostics (`explanation`, `assumptions`, `unresolved_requirements`, `tables_used`).
- SQL validation status and execution status.
- Result column names and actual result rows.
- Attempt count, retry history and failure diagnostics.
- Pipeline status and error stage/message.

The output is structured data rather than a synthesized natural-language answer. Applications can present the SQL, execution details and result set or pass the data to downstream analytics.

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
| Default reranker | Local `sentence-transformers` Cross-Encoder (`BAAI/bge-reranker-v2-m3`), configurable for CPU or CUDA execution via `DB_RAG_RERANKER_DEVICE` |
| Alternative reranker | OpenAI-based LLM reranker (`LLMReranker`) |
| Database abstraction | SQLAlchemy |
| Metadata discovery | SQLAlchemy Inspector |
| SQL Server driver | `pyodbc` with a Microsoft ODBC driver |
| Knowledge artifacts | YAML |
| Application interface | Streamlit and FastAPI |
| Data visualization | Plotly |
| Configuration | python-dotenv and environment variables |

## 7. Scope and Operational Boundaries

DB-RAG is intended for relational databases supported by SQLAlchemy and their corresponding DBAPI drivers. SQL Server is the current reference configuration, and PostgreSQL has also been tested. When using a different database engine, the corresponding SQL dialect must be selected for SQL generation so generated statements match the connected database.

The system operates over an explicitly configured schema scope and its corresponding structure and semantics artifacts. It is designed for relational database knowledge and does not directly ingest general-purpose document formats such as PDF, DOCX, PPTX, XLSX, CSV or Markdown as database sources.

SQL validation is defense in depth, not a complete SQL parser or a guarantee of analytical correctness. Database-side read-only permissions remain mandatory.

## 8. Project Status

DB-RAG implements schema discovery, knowledge preparation, hybrid retrieval, schema-context normalization, SQL generation, validation, execution and adaptive retry. It is integrated with Streamlit and FastAPI to present generated SQL, query results, supporting schema evidence and execution traceability through a chat interface. Plotly is integrated to visualize data returned by executed queries.

## 9. Source Package Map

The source tree is organized around schema discovery, knowledge preparation, retrieval, SQL generation and execution:

| Package | Responsibility |
|---|---|
| `agent/` | LangGraph state, workflow nodes, routing and graph construction |
| `decomposition/` | Query-decomposition interfaces and OpenAI implementation |
| `discovery/` | Database metadata discovery, schema selection and serialization |
| `execution/` | SQL validation and execution against the connected database |
| `generation/` | SQL-generation interfaces and OpenAI implementation |
| `indexing/` | Retrieval-document embedding and index orchestration |
| `infrastructure/embedding/` | Embedding interfaces, service and OpenAI implementation |
| `infrastructure/vector_store/` | Vector-store interface and Qdrant implementation |
| `infrastructure/lexical_store/` | Lexical-store interface and JSON implementation |
| `knowledge/` | Schema catalog and table/column/relationship retrieval-document construction |
| `models/` | Database, schema, retrieval, relationship and SQL-generation data contracts |
| `retrieval/retrieve/` | Dense, lexical and hybrid retrieval |
| `retrieval/rerank/` | Rerank interface, local Cross-Encoder, LLM API implementation and factory |
| `retrieval/normalize/` | Retrieved schema-context normalization |
| `retrieval/assemble/` | Deduplication and context-budget enforcement |
| `system_prompt/` | Decomposition, rerank and SQL-generation prompts |
| `application.py` | Dependency composition, startup readiness checks and LangGraph factory |

## 10. Application Preview

![DB-RAG chat interface](./screenshots/db_rag_screenshot_1.png)

![DB-RAG query details](./screenshots/db_rag_screenshot_2.png)

![DB-RAG data visualization](./screenshots/db_rag_screenshot_3.png)