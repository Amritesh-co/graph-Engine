# Personal Knowledge Graph Engine - Multi-Agent Offline Architecture

## Table of Contents
1. [Project Overview](#project-overview)
2. [Core Vision](#core-vision)
3. [Multi-Agent Architecture](#multi-agent-architecture)
4. [Key Features](#key-features)
5. [Tech Stack](#tech-stack)
6. [Component & Agent Breakdown](#component--agent-breakdown)
7. [Data Flow](#data-flow)
8. [Implementation Roadmap](#implementation-roadmap)
9. [Installation & Setup](#installation--setup)
10. [Usage Guide](#usage-guide)
11. [Data Schema](#data-schema)
12. [API Endpoints](#api-endpoints)
13. [Deployment](#deployment)
14. [Privacy & Security](#privacy--security)
15. [Contributing](#contributing)

---

## Project Overview

**Personal Knowledge Graph Engine** is a fully local, privacy-first tool that transforms your browsing history, videos, and articles into an interconnected, queryable knowledge graph. Unlike cloud-based alternatives, all processing, storage, and computation happens on your machine.

### Problem Statement
Today's digital consumption is fragmented:
- You watch a Netflix movie about cybersecurity
- Then read a detailed article on the same topic
- Later encounter a news report about a cyber-attack
- But no system connects these dots or helps you understand the relationships

This tool **captures everything**, **links everything**, and **explains the connections** through an interactive graph and intelligent follow-up Q&A powered by local models.

### Target Use Case
A user consumes diverse content across multiple sources and wants to:
- See temporal connections (what led to what)
- Identify topic clusters (all cybersecurity-related items)
- Understand cross-domain applications (how a movie concept applies to real-world incidents)
- Ask follow-up questions with evidence trails showing exactly why an answer is valid

---

## Core Vision

### Principles
1. **Data Locality**: No data leaves your machine. All processing, storage, and inference are local.
2. **Explainability**: Every graph link includes provenance, confidence score, and source references. No black-box inferences.
3. **Interactivity**: Explore relationships through a visual graph. Ask questions and receive answers backed by evidence paths.
4. **Reliability**: Safe ingestion of active browser databases, resume-able long-running operations, and corruption recovery.
5. **Transparency**: User controls over data lifecycle: selective deletion, full rebuild, export/import backups.

### What Makes This Different
| Aspect | Cloud Tools | This Tool |
|--------|-----------|-----------|
| Data location | Cloud servers | Local machine only |
| Processing cost | Per-query fees | Free (local resources) |
| Privacy | Third-party data sharing | 100% private |
| Model choice | Predefined LLMs | Use any local model (Ollama) |
| Customization | Limited | Fully customizable adapters/prompts |
| Offline capability | No | Fully offline after setup |
| Transparency | Opaque | Full provenance trails |
| Architecture | Monolithic | Distributed multi-agent |
| Scalability | Centralized bottleneck | Parallel agent processing |
| Fault tolerance | Single point of failure | Independent agent recovery |

---

## Multi-Agent Architecture

### Overview
The engine uses a **distributed multi-agent pattern** where specialized agents work in parallel, coordinating only through a local message bus and shared state ledger. All agents run offline with no external dependencies.

### Agent Types

#### 1. **Ingestion Agents** (Python)
- **Chrome/Chromium Agent**: Extracts history from Chrome user DB with safe-copy strategy
- **Brave Agent**: Mirrors Chrome adapter (same DB format)
- **Edge Agent**: Windows/macOS-specific path resolution, same DB schema
- **Safari Agent**: macOS-specific `~/Library/Safari/History.db` access with Full Disk Access guidance
- **Firefox Agent**: `places.sqlite` extraction with schema version handling
- **YouTube Agent**: Metadata + transcript extraction via local API, metadata-only for restricted content
- **Article Agent**: Domain allowlist validation, per-domain parsers, readability fallback

**Responsibilities per Ingestion Agent:**
- Poll source independently (safe-copy for DBs, HTTP for web)
- Normalize to canonical `VisitEvent` or `VideoEvent` or `ArticleEvent`
- Push events to task queue (Topic: `ingestion.new_items`)
- Track checkpoints, resume from last offset on restart
- All work is **fully offline** and **idempotent**

#### 2. **Enrichment Agent** (Python)
- Consumes ingestion events from task queue (Topic: `ingestion.new_items`)
- Extracts entities, topics, relations via local Ollama (no external API calls)
- Assigns confidence scores (high≥0.8, medium 0.5-0.8, low<0.5)
- Applies deduplication logic (URL canonicalization, fuzzy title match, entity alias resolution)
- Tracks provenance for every edge (extraction_method, source_items, confidence, timestamp, reasoning)
- Materializes graph nodes and edges
- Pushes results to task queue (Topic: `enrichment.ready_items`)
- **Fully offline**, handles contradictions, manages confidence thresholds

#### 3. **Storage Agent** (Python/TypeScript)
- Consumes enrichment results from task queue (Topic: `enrichment.ready_items`)
- Persists to primary backend (Neo4j Community local instance) or fallback (SQLite + JSON snapshots)
- Maintains **ingestion ledger** (timestamp, source, item_count, status: pending|processing|completed|failed)
- Implements idempotent upserts (detects duplicate edges, skips if exists)
- Maintains **checkpoints** (per source, last processed offset)
- Implements failure recovery: crash and restart resume from last checkpoint
- Replicates state to fallback backend if primary fails
- Publishes results to task queue (Topic: `storage.complete`)
- **Fully offline**, transactional consistency

#### 4. **Query Agent** (TypeScript)
- Hosts REST endpoints: neighborhood traversal, timeline queries, topic trails
- Reads from persisted graph (Neo4j or SQLite) - **read-only operations**
- No async work; responses within 500ms for typical queries
- Supports graph exploration: depth-first, breadth-first, shortest-path algorithms
- **Fully offline**, no dependencies on other agents

#### 5. **Q&A Agent** (TypeScript)
- Endpoint: POST `/api/qa` with user question and session context
- Gathers evidence from graph (retrieve neighbors, paths, topics related to question)
- Calls local Ollama with evidence + question to generate answer
- Extracts evidence path from response (which nodes/edges support this answer)
- Looks up source items for all edges in evidence path
- Formats response: answer + evidence_tree + source_citations
- Session-scoped follow-up memory (stored in client/session, not persisted server-side)
- **Fully offline**, all reasoning grounded in local graph

#### 6. **Lifecycle Agent** (Python)
- Endpoint: POST `/api/lifecycle/delete-by-source/{source}` - removes all nodes from source
- Endpoint: POST `/api/lifecycle/delete-by-time/{start}/{end}` - removes items in time window
- Endpoint: POST `/api/lifecycle/delete-by-topic/{topic}` - cascades through related edges
- Endpoint: POST `/api/lifecycle/rebuild` - full reingestion from scratch with new enrichment
- Endpoint: POST `/api/lifecycle/export` - JSON export of all nodes/edges (with provenance)
- Endpoint: POST `/api/lifecycle/import` - import nodes/edges from JSON backup
- Maintains audit trail of all operations (reversible or logged)
- **Fully offline**, idempotent where possible

#### 7. **Orchestrator/Coordinator** (TypeScript)
- **Task Dispatch**: Monitors task queue, assigns tasks to appropriate agents
- **Health Monitoring**: Periodically polls each agent for health status
- **Retry Logic**: Exponential backoff for failed tasks, max 3 retries
- **Dead-Letter Queue**: Tasks that fail all retries go to DLQ for manual review
- **Pause/Resume**: Gracefully stop all agents, save state, resume from checkpoints
- **Offline Metrics**: Collect performance metrics locally (latency, throughput, error rate)
- **Agent Registry**: Track which agents are available, their capabilities, current load
- **No external communication**: All orchestration via local IPC or file-based queues

### Local Communication Protocol

**Task Queue System** (Fully Offline):
- **Backend Options**: Local Redis (preferred), RabbitMQ, or SQLite-based file queue
- **No external message brokers**: All queues run on the same machine
- **Task Format** (JSON):
  ```json
  {
    "task_id": "uuid",
    "type": "ingestion|enrichment|storage|query|qa|lifecycle",
    "agent": "chrome|youtube|enrichment|storage|query|qa|lifecycle",
    "payload": { ... },
    "created_at": "2026-04-28T10:00:00Z",
    "status": "pending|processing|completed|failed",
    "retries": 0,
    "max_retries": 3
  }
  ```
- **Result Format** (JSON):
  ```json
  {
    "task_id": "uuid",
    "status": "completed|failed",
    "result": { ... },
    "error": null | "error message",
    "completed_at": "2026-04-28T10:00:05Z"
  }
  ```

**Event Log**:
- File-based append-only log (JSON Lines format)
- Tracks all agent state transitions
- Used for replay/debugging and audit trails
- Local only, no external storage

**Ingestion Ledger** (Persisted):
- Table in SQLite/Neo4j: `{ id, source, start_time, end_time, item_count, status, checkpoint }`
- Used for:
  - Idempotent deduplication (same source → same items = skip)
  - Checkpoint management (resume from offset)
  - Audit trail (what was ingested when)
  - Error recovery (restart failed ingestion)

---

## Key Features

### 1. Multi-Source Data Ingestion
**Supported Sources:**
- **Browsers**: Chrome/Chromium, Brave, Edge, Safari, Firefox (macOS)
- **Videos**: YouTube (with transcript), Netflix (metadata only), other streaming platforms (metadata)
- **Articles**: Allowlisted domains with domain-specific parsers and fallback readability extraction
- **Custom**: Extensible adapter framework for new sources

**Ingestion Modes:**
- One-time backfill: Import all history at once
- Continuous sync: Watch for new activity and update automatically
- Resumable: Interrupted ingestions can continue from last checkpoint

### 2. Semantic Enrichment with Local LLMs
- **Entity extraction**: Identify people, places, organizations, concepts from all sources
- **Topic modeling**: Automatically cluster related content
- **Relation extraction**: Discover connections (mentions, leads_to, applies_to, etc.)
- **Temporal context**: Order events and understand causality
- **Confidence scoring**: Distinguish extracted facts (high confidence) from inferred relationships (medium/low confidence)

### 3. Knowledge Graph Construction
**Node Types:**
- `ContentItem`: Webpage, video, article
- `Topic`: Extracted themes (cybersecurity, machine learning, etc.)
- `Entity`: Named entities (person, organization, location)
- `Event`: Timestamped occurrence (movie release, article publication, incident date)
- `ImplementationIdea`: Concepts applicable across domains

**Edge Types:**
- `MENTIONS`: Direct reference (article mentions a person)
- `RELATED_TO`: Thematic similarity (two articles on same topic)
- `TEMPORALLY_AFTER`: Sequence (article published after movie)
- `APPLIES_TO`: Cross-domain application (movie concept applies to real incident)
- `LEADS_TO`: Causal relationship (discovery leads to breakthrough)
- `SOURCE_OF`: Content origin (article is source of fact)

### 4. Interactive Graph Visualization
- **Force-directed layout**: Automatic node positioning based on relationship strength
- **Zoom & pan**: Explore local neighborhoods or entire graph
- **Filtering**: Toggle sources, topics, node types, confidence levels
- **Highlighting**: Paths, neighborhoods, related items
- **Timeline integration**: Chronological browsing of events
- **Evidence panel**: Inspect why nodes are linked (source items, extraction method, confidence)

### 5. Conversational Q&A with Evidence
- **Session-scoped memory**: Follow-up questions maintain context within a session
- **Evidence-backed answers**: Every response includes graph paths showing reasoning
- **Source attribution**: Citations point to exact articles/videos/content
- **Uncertainty handling**: When evidence is insufficient, system suggests exploration queries
- **Example queries**:
  - "What topics appeared after I watched that Netflix movie?"
  - "How does this cybersecurity concept apply to the recent attack article I read?"
  - "Show me all connections between this person and that organization"

### 6. Data Lifecycle Management
- **Selective deletion**: Delete by source, time window, topic, or entity
- **Full rebuild**: Reprocess all ingested data with new extraction rules
- **Backup & export**: Export knowledge graph as JSON, reingest from backup
- **Audit trail**: Query ingestion history, edge provenance, confidence changes
- **Unresolved links review queue**: Manual curation of ambiguous or low-confidence edges

### 7. Local-Only Processing
- **No cloud APIs required**: All extraction, embedding, and answering happen locally
- **Ollama integration**: Run open-source LLMs (Mistral, Llama, etc.) locally
- **Offline operation**: After initial setup, the system is completely offline-capable
- **Customizable prompts**: Fine-tune extraction behavior without retraining models

---

## Tech Stack

### Backend Ingestion Pipeline
| Layer | Technology | Purpose | Alternative |
|-------|-----------|---------|-------------|
| **Language** | Python 3.11+ | Core ingestion logic | Node.js |
| **Browser DB Access** | sqlite3 | Direct Chrome/Safari history | pyodbc, pysqlite |
| **Web Scraping** | Playwright | JavaScript rendering | Selenium, httpx+bs4 |
| **Content Extraction** | readability-lxml | Fallback text extraction | trafilatura, goose3 |
| **Video Metadata** | youtube-transcript-api | YouTube transcripts | yt-dlp |
| **HTTP Requests** | httpx, aiohttp | Async HTTP for articles | requests, curl |
| **Data Validation** | Pydantic | Schema enforcement | dataclasses, marshmallow |

### Semantic Processing
| Layer | Technology | Purpose | Alternative |
|-------|-----------|---------|-------------|
| **Local LLM** | Ollama + Mistral/Llama | Entity/topic extraction | LM Studio, llama.cpp |
| **Embeddings** | Ollama embedding models | Semantic similarity | HuggingFace, sentence-transformers |
| **Text Processing** | NLTK, spaCy (fallback) | Tokenization, chunking | TextBlob, gensim |
| **Graph Processing** | NetworkX | In-memory graph operations | igraph, pygraphviz |

### Graph Storage
| Layer | Technology | Purpose | Alternative |
|-------|-----------|---------|-------------|
| **Primary** | Neo4j Community | Query optimization, ACID | TigerGraph, ArangoDB |
| **Fallback** | SQLite + json | Lightweight local storage | PostgreSQL, DuckDB |
| **Snapshots** | JSON exports | Backup and migration | Parquet, Protocol Buffers |

### API & Web Layer
| Layer | Technology | Purpose | Alternative |
|-------|-----------|---------|-------------|
| **Language** | TypeScript 5.x | Type-safe API | JavaScript, Python FastAPI |
| **Framework** | Express.js or Fastify | REST API server | Hono, Remix |
| **WebSocket** | Socket.io or ws | Real-time graph updates | native WebSocket |
| **Validation** | Zod or io-ts | Runtime type validation | class-validator |

### Frontend Visualization
| Layer | Technology | Purpose | Alternative |
|-------|-----------|---------|-------------|
| **Framework** | React 18+ | UI components | Vue 3, Svelte |
| **Graph Viz** | D3.js or Cytoscape.js | Force-directed graph | Sigma.js, Vis.js |
| **State** | TanStack Query (React Query) | Data fetching & caching | SWR, Redux |
| **Styling** | Tailwind CSS | Utility-first styling | Material-UI, styled-components |
| **Chat** | React Markdown | Q&A display | react-syntax-highlighter |

### Infrastructure & Utilities
| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Process Management** | supervisor or systemd | Keep services running |
| **Logging** | Python logging + Winston | Audit trails, debugging |
| **Testing** | pytest + Jest | Unit & integration tests |
| **CI/CD** | GitHub Actions (optional) | Local testing pipeline |
| **Documentation** | Markdown + mkdocs | API docs, guides |

### System Requirements
- **OS**: macOS (arm64 or x86_64), Linux, Windows (via WSL2)
- **Python**: 3.11 or later
- **Node.js**: 18 LTS or later
- **RAM**: 8GB minimum (16GB recommended for large graphs and local LLM)
- **Disk**: 10GB+ for OS + local LLM models + graph database
- **Ollama**: Latest version with Mistral or Llama models pulled

---

## Component & Agent Breakdown

### Multi-Agent System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│       Personal Knowledge Graph Engine - Multi-Agent Architecture      │
│                      (All Offline, No External APIs)                  │
└──────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR (TypeScript)                         │
│  • Task dispatch & scheduling                                       │
│  • Agent health monitoring                                          │
│  • Retry logic (exponential backoff)                                │
│  • Dead-letter queue for unprocessable tasks                        │
│  • Graceful pause/resume coordination                               │
└────────────────────────┬────────────────────────────────────────────┘
                         │
                    ┌────┴────────────────────────────────────────┐
                    │     LOCAL TASK QUEUE (File/Redis/RabbitMQ)  │
                    │  • All Offline - No External Broker         │
                    │  • Task format: JSON (task_id, type, agent) │
                    │  • Result format: JSON (status, result)     │
                    │  • Checkpoint tracking for recovery         │
                    └────┬────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┬──────────────────┐
        │                │                │                  │
        │                │                │                  │
┌───────▼────┐  ┌────────▼────┐  ┌──────▼──┐  ┌──────────▼─────┐
│  Browser   │  │   YouTube   │  │ Article │  │ Lifecycle      │
│  Ingestion │  │  Ingestion  │  │ Adapter │  │ Agent          │
│  Agents    │  │  Agent      │  │ Agent   │  │                │
│ (Chrome,   │  │             │  │         │  │ • Delete       │
│  Brave,    │  │ • Metadata  │  │ • Fetch │  │ • Rebuild      │
│  Edge,     │  │ • Transcripts│ │ • Parse │  │ • Export/Import│
│  Safari,   │  │ • Streaming │  │ • Clean │  │ • Audit trails │
│  Firefox)  │  │   (metadata)│  │ • Dedupe│  │                │
│            │  │             │  │         │  │ [On-Demand]    │
│ [Parallel] │  │ [Parallel]  │  │[Parallel]  │                │
└────┬───────┘  └────┬────────┘  └────┬───┘  └────────────────┘
     │               │                │
     └───────────────┼────────────────┘
                     │
              ┌──────▼──────────────────────┐
              │  ENRICHMENT AGENT (Python)  │
              │                             │
              │ • Entity extraction (Ollama)│
              │ • Topic extraction          │
              │ • Relation discovery        │
              │ • Confidence scoring        │
              │ • Deduplication             │
              │ • Provenance tracking       │
              │                             │
              │ [Process sequentially]      │
              └──────┬──────────────────────┘
                     │
              ┌──────▼──────────────────────┐
              │  STORAGE AGENT (Python/TS)  │
              │                             │
              │ • Persist to Neo4j or SQLite│
              │ • Maintain ledger           │
              │ • Checkpoint management     │
              │ • Idempotent upserts        │
              │ • Fallback replication      │
              │                             │
              │ [Sequential with retries]   │
              └──────┬──────────────────────┘
                     │
         ┌───────────┴──────────────┐
         │                          │
    ┌────▼────────────┐    ┌───────▼──────────┐
    │   PRIMARY DB    │    │  FALLBACK DB     │
    │                 │    │                  │
    │  Neo4j Local    │    │  SQLite + JSON   │
    │  Community      │    │  Graph Snapshots │
    │                 │    │                  │
    │ • Nodes/Edges   │    │ • Simple schema  │
    │ • Provenance    │    │ • Export format  │
    │ • Indexes       │    │ • Migration      │
    │ • Ledger/Logs   │    │ • Backup         │
    └─────────────────┘    └──────────────────┘
            │                       │
            └───────────┬───────────┘
                        │
        ┌───────────────┼──────────────────┐
        │               │                  │
   ┌────▼───┐    ┌──────▼────┐    ┌───────▼────┐
   │ QUERY  │    │   Q&A     │    │ LIFECYCLE  │
   │ AGENT  │    │   AGENT   │    │ AGENT      │
   │        │    │           │    │            │
   │• REST  │    │• Question │    │• Audit     │
   │ APIs   │    │  answering│    │• Analytics │
   │• Graph │    │• Evidence │    │• Recovery  │
   │ Traverse   │  paths    │    │            │
   │• Timeline  │• Citations │    │[Parallel]  │
   │• Paths     │• Sessions │    │            │
   │           │ memory    │    │            │
   │[Read-Only]│[Ollama]   │    │            │
   └────────┘    └──────────┘    └────────────┘
        │               │                 │
        └───────────────┼─────────────────┘
                        │
                   ┌────▼─────┐
                   │  WEB UI   │
                   │ (React)   │
                   │           │
                   │ • Graph   │
                   │ • Timeline│
                   │ • Q&A     │
                   │ • Controls│
                   └───────────┘

┌──────────────────────────────────────────────────────────────────┐
│                     EVENT LOG (All Offline)                      │
│  • Append-only JSON Lines format                                 │
│  • All agent state transitions                                   │
│  • Replay/debugging and audit                                    │
│  • Local only, no external storage                               │
└──────────────────────────────────────────────────────────────────┘
```

### Agent Specifications

#### Ingestion Agents (Python)
Each ingestion agent is **independent**, **idempotent**, and **offline**:

**Chrome/Brave/Edge Agent:**
- Queries `~/Library/Application Support/Google/Chrome/Default/History` (Chrome/Brave)
- Queries `~/AppData/Local/Microsoft/Edge/User Data/Default/History` (Edge on Windows)
- Safe-copy strategy: Copy active DB to temp file, query temp, delete temp
- Schema: `urls` table with `id, url, title, visit_count, last_visit_time`
- Normalizes to `VisitEvent(source='chrome', url, title, timestamp, referrer)`
- Handles schema versioning across Chrome releases
- Checkpoints: Track last processed visit_id, resume from offset

**Safari Agent:**
- Queries `~/Library/Safari/History.db` with macOS Full Disk Access guidance
- Requires user to grant Full Disk Access permissions (documented in setup)
- Schema: `history_items` table with `id, url, visit_time, title`
- Normalizes to `VisitEvent(source='safari', url, title, timestamp)`
- Falls back gracefully if permissions not granted

**Firefox Agent:**
- Queries `~/Library/Application Support/Firefox/Profiles/{profile}/places.sqlite`
- Handles schema version detection (different Firefox versions)
- Schema: `moz_historyvisits` and `moz_places` tables
- Normalizes to `VisitEvent(source='firefox', url, title, timestamp)`
- Handles private browsing data (may be unavailable)

**YouTube Agent:**
- Metadata ingestion: channel name, video title, duration, upload date, description, tags
- Transcript extraction (when available): video_id → transcript via local youtube-transcript-api
- Streaming platforms (Netflix, etc.): metadata-only per policy (title, genre, synopsis, tags, watch timestamp)
- Publishes `VideoEvent(source='youtube'|'netflix'|'streaming', video_id, title, timestamp, transcript?, metadata)`

**Article Agent:**
- Domain allowlist: User-configured domains (e.g., wikipedia.org, medium.com, arxiv.org)
- Per-domain plugins: Custom parsers for known domains (extract main content, authors, publication date)
- Readability fallback: For unknown domains, use readability-lxml to extract main article text
- Publishes `ArticleEvent(source='article', url, title, text, authors, published_date, domain)`
- Deduplicates by URL canonicalization

#### Enrichment Agent (Python + Ollama)
- **Input**: Stream of `VisitEvent`, `VideoEvent`, `ArticleEvent` from task queue
- **Processing**:
  1. Chunk text into sentences/paragraphs
  2. Call local Ollama for entity extraction: extract people, organizations, locations, concepts
  3. Call local Ollama for topic extraction: identify themes, generate descriptions
  4. Call local Ollama for relation extraction: find connections between items
  5. Assign confidence scores: high (≥0.8) for direct mentions, medium (0.5-0.8) for inferred, low (<0.5) for distant associations
  6. Apply deduplication logic:
     - URL canonicalization (strip query params, fragments, trailing slashes)
     - Title similarity: Jaccard + fuzzy match on cleaned titles
     - Entity alias resolution: If entity has multiple names, map to canonical entity
  7. Track provenance: For each edge, record extraction_method, source_items, confidence, reasoning, timestamp
  8. Detect contradictions: If two edges claim opposite relations with high confidence, flag for manual review
- **Output**: Graph nodes and edges with full provenance, pushed to storage queue
- **Idempotency**: Same source items → same nodes/edges; deduplication ensures no duplicates on re-run

#### Storage Agent (Python/TypeScript)
- **Input**: Enrichment results from task queue
- **Processing**:
  1. Check ingestion ledger: Has this exact (source, date_range, item_count) been processed? Skip if so (idempotent)
  2. Begin transaction
  3. For each node: Check if exists by (type, id); create if new, update if exists with new metadata
  4. For each edge: Check if exists by (source_node, target_node, edge_type); create if new, skip if exists (idempotent)
  5. Record provenance for each edge: store extraction_method, source_item_ids, confidence, reasoning, timestamp
  6. Update checkpoint: record last processed item offset for this source
  7. Commit transaction
  8. On failure: Log error, add task to dead-letter queue for manual review
- **Fallback**: If Neo4j unavailable, write to SQLite + JSON snapshots
- **Recovery**: On restart, read last checkpoint from ledger and resume from that offset

#### Query Agent (TypeScript)
- **REST Endpoints**:
  - `GET /api/graph/neighbors?node_id=X&depth=2` - Returns neighbors at depth 2
  - `GET /api/graph/path?from=X&to=Y` - Returns shortest path
  - `GET /api/timeline?source=youtube&start=2026-01&end=2026-04` - Returns items in time range
  - `GET /api/topics?similarity=0.7` - Returns topic clusters above similarity threshold
- **Implementation**: Read-only queries against persisted graph (Neo4j Cypher or SQLite)
- **Response time**: <500ms for typical queries on local machine
- **No external dependencies**: All queries use local graph data only

#### Q&A Agent (TypeScript)
- **REST Endpoint**: `POST /api/qa` with body: `{ question: string, session_id?: string, conversation?: [{ role, content }] }`
- **Processing**:
  1. Retrieve session context (if provided): fetch previous messages for this session
  2. Query graph to gather evidence: Use question to find related nodes (entity mentions, topic matches)
  3. Traverse graph: Find paths between related nodes, collect context
  4. Call local Ollama: Generate answer with evidence prompt ("Based on these facts and connections, answer the question...")
  5. Extract evidence path: Parse Ollama response to identify which nodes/edges were cited
  6. Look up source items: For each edge in evidence path, retrieve original content (article excerpt, video segment, etc.)
  7. Format response: `{ answer: string, evidence_tree: [...], citations: [{ source_url, source_title, excerpt }] }`
- **Session memory**: Store conversation in client/browser only; server does not persist cross-session
- **Uncertainty handling**: If confidence is low, suggest alternative queries or recommend manual graph exploration
- **Fully offline**: All processing uses local graph + local Ollama, no cloud APIs

#### Lifecycle Agent (Python)
- **On-Demand Operations**:
  - `POST /api/lifecycle/delete-by-source/chrome` - Remove all nodes from Chrome source
  - `POST /api/lifecycle/delete-by-time/2025-01-01/2025-12-31` - Remove items in date range
  - `POST /api/lifecycle/delete-by-topic/cybersecurity` - Remove topic and cascade delete related edges
  - `POST /api/lifecycle/rebuild` - Full re-ingestion and re-enrichment from scratch
  - `POST /api/lifecycle/export` - Export all nodes/edges to JSON file
  - `POST /api/lifecycle/import` with file: Upload JSON to import nodes/edges
- **Audit trail**: Log all operations (what was deleted, when, by whom) in audit table
- **Reversibility**: For deletes, store backup snapshots; for rebuild, log original state
- **Idempotency**: Same delete operation run twice deletes once (safe to retry)

#### Orchestrator/Coordinator (TypeScript)
- **Responsibilities**:
  - Monitor task queue: Poll for new tasks, assign to appropriate agent
  - Health check: Periodically ping each agent for status
  - Retry logic: On task failure, exponential backoff (2s, 4s, 8s, ...) up to 3 retries
  - Dead-letter queue: Move tasks that fail all retries to DLQ for manual review
  - Pause/resume: Gracefully stop all agents (drain queues, save checkpoints), restart and resume
  - Metrics collection: Track latency per agent, throughput, error rates (all local, no remote logging)
  - Agent registry: Track which agents are available, their capabilities, current load
- **No external communication**: All coordination via local IPC (file-based queue, Redis, or in-process events)

---

## Data Flow                 │
└──────────────────────────────────────────────────────────────┘
                      │
┌─────────────────────┼──────────────────────────────────────────┐
│        UI LAYER (React + D3/Cytoscape)                         │
├─────────────────────┼──────────────────────────────────────────┤
│                     │                                          │
│  ┌──────────────────▼──────────────────────┐                  │
│  │ Interactive Graph Visualization         │                  │
│  │ • Force-directed layout                 │                  │
│  │ • Zoom, pan, filter, highlight          │                  │
│  │ • Source & confidence toggles           │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                 │
│  ┌──────────────────────────────────────────┐                  │
│  │ Timeline View                            │                  │
│  │ • Chronological browsing                 │                  │
│  │ • Event correlation                      │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                 │
│  ┌──────────────────────────────────────────┐                  │
│  │ Evidence Panel                           │                  │
│  │ • Why nodes are linked                   │                  │
│  │ • Source items, extraction method        │                  │
│  │ • Confidence score details               │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                 │
│  ┌──────────────────────────────────────────┐                  │
│  │ Follow-up Chat Panel                     │                  │
│  │ • Session-scoped Q&A                     │                  │
│  │ • Evidence-backed answers                │                  │
│  │ • Source citations                       │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                 │
│  ┌──────────────────────────────────────────┐                  │
│  │ Control Center                           │                  │
│  │ • Source toggles, sync status            │                  │
│  │ • Backfill, rebuild, export              │                  │
│  │ • Data lifecycle mgmt                    │                  │
│  └──────────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────────────┘
```

### Data Flow: Ingestion to Query

```
Browser/Video/Article
    │
    ├─ Fetch & Extract
    │   └─ Canonical Event
    │       (url, timestamp, title, source)
    │
    ├─ Enrich
    │   ├─ Entity extraction (Ollama)
    │   ├─ Topic extraction (Ollama)
    │   ├─ Relation suggestions (Ollama)
    │   └─ Temporal analysis
    │
    ├─ Graph Construction
    │   ├─ Create nodes (ContentItem, Topic, Entity, Event)
    │   ├─ Create edges (MENTIONS, RELATED_TO, etc.)
    │   └─ Score confidence & deduplicate
    │
    ├─ Persist
    │   └─ Neo4j/SQLite
    │
    ├─ Query
    │   └─ Graph traversal (shortest path, neighborhoods, etc.)
    │
    └─ Answer
        ├─ Retrieve relevant graph subgraph
        ├─ Synthesize with Ollama
        └─ Return with evidence paths
```

---

## Component Breakdown

### 1. Ingestion Adapters (Python)

#### Browser History Adapter
**Input**: Chrome/Brave/Edge/Safari/Firefox SQLite databases
**Output**: Normalized VisitEvent objects

```python
class VisitEvent:
    visited_url: str
    timestamp: datetime
    title: str
    source_browser: str  # "chrome", "safari", "brave", etc.
    referrer: Optional[str]
    metadata: Dict[str, Any]  # favicon, page_bytes, etc.
```

**Key Challenges**:
- **Safe DB Access**: Chrome/Safari lock active databases. Solution: atomic copy-before-read
- **Schema Versions**: Browser databases evolve. Solution: version detection and migration
- **Path Resolution**: Browser data is in OS-specific locations (~/Library on macOS). Solution: per-browser path registry
- **Timezone Handling**: Timestamps stored in various formats. Solution: normalize to UTC

#### Video Adapter
**YouTube Path**:
- Fetch metadata (title, channel, publish date, length)
- Pull transcript if available
- Extract topics and entities from both metadata and transcript

**Streaming Path** (Netflix, Disney+, etc.):
- Fetch visible metadata only (title, genre, synopsis, watch timestamp)
- No transcript extraction (not accessible)
- Treat as metadata-only content item

**Output**: VideoEvent with provenance (source_platform, transcript_available)

#### Article/Web Adapter
**Workflow**:
1. Check domain against allowlist
2. Load page (Playwright if JavaScript required, httpx fallback)
3. Extract main content (readability-lxml + domain-specific plugins)
4. Clean HTML (remove scripts, styles, ads)
5. Extract publication date, author, sections
6. Output: ArticleEvent with cleaned text, metadata

**Plugin System**:
- Per-domain parser rules (Medium, HN, blogs)
- Readability extraction fallback
- Custom CSS selectors for specific sites

### 2. Enrichment Pipeline (Python + Ollama)

#### Entity Extraction
**Prompt Template**:
```
Extract entities from this text. Return JSON with:
{
  "entities": [
    {"text": "...", "type": "PERSON|ORG|LOCATION|CONCEPT", "confidence": 0.95}
  ]
}

Text: [USER_TEXT]
```

**Output**: Entity nodes with type, confidence, and surface forms

#### Topic Extraction
**Prompt Template**:
```
Identify key topics from this content. Return JSON:
{
  "topics": [
    {"label": "cybersecurity", "confidence": 0.85, "description": "..."}
  ]
}

Content: [USER_CONTENT]
```

**Output**: Topic nodes, linked to ContentItem via MENTIONS edges

#### Relation Extraction
**Prompt Template**:
```
Identify relationships between these two items:
Item A: [ITEM_A_TEXT]
Item B: [ITEM_B_TEXT]

Possible relations: RELATED_TO, LEADS_TO, APPLIES_TO, CONTRADICTS, COMPLEMENTS
Return JSON:
{
  "relation": "RELATED_TO",
  "confidence": 0.72,
  "reasoning": "..."
}
```

**Output**: Edges between items with type, confidence, reasoning

#### Confidence Scoring
**Extraction Method**:
- `direct`: Fact appears verbatim in source (confidence = 0.95+)
- `inferred`: LLM-suggested link (confidence = 0.5–0.9)
- `ambiguous`: Multiple possible interpretations (confidence = 0.3–0.5)

**Thresholds for Persistence**:
- High (≥0.8): Always persist
- Medium (0.5–0.8): Persist with review flag
- Low (<0.5): Persist but marked as provisional

### 3. Graph Builder (Python)

#### Node Creation
```python
class Node:
    id: str  # UUID
    label: str  # Human-readable name
    node_type: str  # ContentItem, Topic, Entity, Event
    metadata: Dict[str, Any]  # attributes, timestamps, urls
    source_item_id: str  # link back to ingested item
    confidence: float  # 0.0–1.0
```

#### Edge Creation
```python
class Edge:
    source_id: str
    target_id: str
    relation_type: str  # MENTIONS, RELATED_TO, LEADS_TO, etc.
    confidence: float
    provenance: EdgeProvenance
    
class EdgeProvenance:
    extraction_method: str  # direct, inferred, manual
    confidence_score: float
    extraction_timestamp: datetime
    source_item_ids: List[str]  # which items led to this edge
    reasoning: Optional[str]  # why this edge exists
```

#### Entity Resolution
**Deduplication Strategy**:
1. **URL Canonicalization**: Normalize domains (www.example.com → example.com)
2. **Title Similarity**: Jaccard similarity + fuzzy string matching for entities
3. **Alias Mapping**: "OpenAI" → "Open AI", "ML" → "Machine Learning"
4. **Fuzzy Merge**: If similarity > threshold, merge nodes with audit trail

**Audit Trail**:
```python
class MergeEvent:
    merged_node_ids: List[str]
    result_node_id: str
    merge_timestamp: datetime
    merge_method: str  # similarity_score, manual, etc.
    reversible: bool  # can this merge be undone?
```

### 4. Storage Layer

#### Neo4j Schema (Preferred)
```cypher
-- Nodes
CREATE (item:ContentItem {
  id: uuid, 
  title: string, 
  url: string, 
  source: enum, 
  timestamp: datetime, 
  confidence: float
})

CREATE (topic:Topic {
  id: uuid, 
  label: string, 
  description: string, 
  confidence: float
})

CREATE (entity:Entity {
  id: uuid, 
  text: string, 
  type: enum, 
  confidence: float
})

-- Edges with properties
(item)-[r:MENTIONS {
  confidence: float, 
  extraction_method: string, 
  source_items: [uuid], 
  reasoning: string
}]->(entity)

(item)-[r:RELATED_TO {
  confidence: float, 
  similarity_score: float
}]->(item)

(item1)-[r:TEMPORALLY_AFTER {
  days_elapsed: int
}]->(item2)
```

#### SQLite Fallback Schema
```sql
-- Main tables
CREATE TABLE nodes (
  id TEXT PRIMARY KEY,
  label TEXT,
  node_type TEXT,
  metadata JSON,
  source_item_id TEXT,
  confidence REAL,
  created_at TIMESTAMP
);

CREATE TABLE edges (
  id TEXT PRIMARY KEY,
  source_id TEXT,
  target_id TEXT,
  relation_type TEXT,
  confidence REAL,
  provenance JSON,
  created_at TIMESTAMP,
  FOREIGN KEY (source_id) REFERENCES nodes(id),
  FOREIGN KEY (target_id) REFERENCES nodes(id)
);

-- Audit tables
CREATE TABLE ingestion_ledger (
  id TEXT PRIMARY KEY,
  source TEXT,
  item_count INT,
  status TEXT,
  checkpoints JSON,
  completed_at TIMESTAMP
);

CREATE TABLE edge_provenance (
  edge_id TEXT PRIMARY KEY,
  source_items JSON,
  extraction_method TEXT,
  reasoning TEXT,
  FOREIGN KEY (edge_id) REFERENCES edges(id)
);
```

#### Backup & Export
- **Format**: JSON node-link representation
- **Restore**: Atomic transaction import with conflict resolution
- **Versioning**: Timestamped backups with retention policy

### 5. API Layer (TypeScript)

#### Core Endpoints

**Graph Traversal**:
```
GET /api/graph/neighbors?node_id={id}&depth={1-3}
Returns: Node + neighboring nodes + edges, with path from query node

GET /api/graph/path?from={id1}&to={id2}
Returns: Shortest path(s) between two nodes

GET /api/graph/subgraph?topic={topic}&confidence_min={0-1}
Returns: All nodes/edges for a specific topic above confidence threshold
```

**Timeline**:
```
GET /api/timeline/events?start_date={ISO}&end_date={ISO}
Returns: Events in chronological order, grouped by topic

GET /api/timeline/sources?source={chrome|youtube|articles}
Returns: Events from specific source filtered by date range
```

**Q&A**:
```
POST /api/qa/query
Body: {
  "question": "How does this concept apply to recent events?",
  "context_node_ids": ["uuid1", "uuid2"],  // optional
  "session_id": "session-uuid"
}
Returns: {
  "answer": "...",
  "evidence_path": [
    {"node_id": "uuid", "label": "...", "confidence": 0.9},
    {"edge": "APPLIES_TO", "confidence": 0.85},
    ...
  ],
  "source_items": [
    {"id": "uuid", "title": "...", "url": "..."}
  ]
}
```

**Ingestion & Lifecycle**:
```
POST /api/ingest/backfill
Body: {"sources": ["chrome", "youtube", "articles"]}
Returns: {job_id, status, progress}

GET /api/ingest/status?job_id={job_id}
Returns: {status, items_processed, nodes_created, edges_created, errors}

DELETE /api/data/{item_type}?filter={json}
Body: {"node_ids": ["..."], "topics": ["..."], "time_range": {...}}
Returns: {deleted_count, affected_edges}

POST /api/data/rebuild
Body: {"include_sources": ["..."]}
Returns: {job_id}  // Full graph rebuild
```

### 6. Frontend UI (React)

#### Components

**Graph Viewer**:
- D3.js force-directed layout with zoom/pan
- Node color by type, size by degree
- Edge width by confidence
- Right-click context menu for node inspection

**Timeline Lane**:
- Horizontal timeline of events
- Grouped by source and topic
- Click to focus in graph view

**Evidence Panel**:
- Shows why a node link exists
- Displays reasoning from extraction
- Lists source items
- Shows confidence breakdown

**Q&A Chat**:
- Input question, shows evidence-backed answer
- Follow-up context maintained per session
- Copy evidence path and source citations
- Export conversation as JSON

**Control Center**:
- Toggle sources (show/hide Chrome history, YouTube, etc.)
- Toggle confidence levels (show only high-confidence edges)
- Run backfill, pause/resume sync
- Delete data by filter
- Export/import backup

---

## Data Flow

### 1. Multi-Agent Ingestion Flow (One-Time Backfill)
```
Orchestrator receives: POST /api/ingest/backfill [sources: [chrome, youtube, article]]
    ↓
Orchestrator creates tasks:
    ├─ Task 1: ChromeIngestionAgent.backfill() → Push to queue (Topic: browser.chrome)
    ├─ Task 2: YouTubeIngestionAgent.backfill() → Push to queue (Topic: video.youtube)
    ├─ Task 3: ArticleIngestionAgent.backfill() → Push to queue (Topic: article.web)
    └─ Orchestrator monitors task queue
    ↓
[PARALLEL PROCESSING] All 3 ingestion agents run independently:

    ChromeIngestionAgent (Agent #1)
    ├─ Safe-copy Chrome DB
    ├─ Query `urls` table from last checkpoint
    ├─ Normalize to VisitEvent schema
    ├─ Batch into groups of 50
    └─ For each batch:
    │   └─ Push to queue (Topic: ingestion.new_items) with batch_id, source, items
    │   └─ Update checkpoint in ledger
    │   └─ Report progress to Orchestrator
    └─ [All offline, idempotent]

    YouTubeIngestionAgent (Agent #2)
    ├─ Load YouTube metadata (or Streaming metadata if Netflix)
    ├─ Extract transcripts (if available) via local youtube-transcript-api
    ├─ Normalize to VideoEvent schema
    ├─ Batch into groups of 20 (fewer videos than web visits)
    └─ For each batch:
    │   └─ Push to queue (Topic: ingestion.new_items)
    │   └─ Update checkpoint
    │   └─ Report progress
    └─ [All offline]

    ArticleIngestionAgent (Agent #3)
    ├─ Load allowlisted domains from config
    ├─ For each domain, fetch articles (RSS, API, or crawl)
    ├─ Check domain-specific parser exists
    ├─ Extract text with readability fallback
    ├─ Clean HTML, extract metadata (author, date, etc.)
    ├─ Normalize to ArticleEvent schema
    ├─ Batch into groups of 30
    └─ For each batch:
    │   └─ Push to queue (Topic: ingestion.new_items)
    │   └─ Update checkpoint
    │   └─ Report progress
    └─ [All offline]

    ↓ [All 3 agents push to same queue concurrently]

EnrichmentAgent (Agent #4) [Consumes ingestion.new_items Topic]
    ├─ Poll queue for batches from any ingestion agent
    ├─ For each item in batch:
    │   ├─ Chunk text into sentences
    │   ├─ Call local Ollama for entity extraction
    │   ├─ Call local Ollama for topic extraction
    │   ├─ Call local Ollama for relation extraction (to nearby items)
    │   ├─ Assign confidence scores
    │   ├─ Deduplicate: Check URL/title/entity against existing nodes
    │   └─ If new, create node; if duplicate, skip
    ├─ Collect all nodes and edges with provenance
    ├─ Push batch to queue (Topic: enrichment.ready_items)
    └─ [Sequential, processes one batch at a time]
    └─ [All offline, local Ollama only]

StorageAgent (Agent #5) [Consumes enrichment.ready_items Topic]
    ├─ Poll queue for batches
    ├─ For each batch:
    │   ├─ Begin transaction
    │   ├─ Check ingestion ledger: (source, date_range, item_count) already processed?
    │   │   └─ If yes, skip (idempotent)
    │   ├─ For each node: Upsert to Neo4j/SQLite (create if new, skip if exists)
    │   ├─ For each edge: Upsert with provenance metadata
    │   ├─ Update checkpoint (last processed item offset for source)
    │   ├─ Commit transaction
    │   └─ Push result to queue (Topic: storage.complete) with status: OK
    ├─ On failure: Log error, push to dead-letter queue (Topic: tasks.dead_letter)
    └─ [Sequential, ACID semantics]
    └─ [All offline]

Orchestrator receives: storage.complete / tasks.dead_letter
    ├─ If OK: Increment overall progress counter
    ├─ If dead-letter: Retry exponentially (2s, 4s, 8s) up to 3 times
    │   └─ On all failures: Log to audit trail, notify user for manual review
    └─ [Monitors all agents]

Orchestrator polls agents for health every 5 seconds:
    ├─ If agent crashes: Kill its process, restart from checkpoint
    ├─ If agent hangs: Timeout after 30s, retry task to new agent
    └─ [Recovers from failures automatically]

Final result:
    └─ All items ingested → Enriched → Stored → Graph ready for queries
    └─ User sees: "Backfill complete: 10,234 items, 5,678 entities, 24,156 edges"
    └─ [All agents worked in parallel, offline, with automatic recovery]
```

### 2. Continuous Sync Flow (Parallel Agents)
```
Orchestrator runs scheduler (every 15 minutes):
    ├─ Dispatch sync task to ChromeIngestionAgent
    ├─ Dispatch sync task to YouTubeIngestionAgent
    ├─ Dispatch sync task to ArticleIngestionAgent
    └─ [All 3 agents run concurrently]
    ↓
Each agent independently:
    ├─ Query source for items since last checkpoint
    ├─ Deduplicate against ingestion ledger
    ├─ Push new items to ingestion.new_items topic
    └─ Update checkpoint
    ↓
EnrichmentAgent processes new items:
    ├─ Enrich with Ollama (same as backfill)
    ├─ Push to enrichment.ready_items
    └─ [Sequential, but fast since only new items]
    ↓
StorageAgent persists:
    ├─ Upsert to Neo4j/SQLite
    ├─ Update checkpoint
    └─ Push to storage.complete
    ↓
WebSocket notifies UI:
    └─ "New connections discovered: 42 edges"
    └─ [User sees real-time updates]
```

### 3. Query Flow (Read-Only, Offline)
```
User: GET /api/graph/neighbors?node_id=entity_123&depth=2
    ↓
QueryAgent (Agent #6) [Read-only against Neo4j/SQLite]
    ├─ Look up node in graph DB
    ├─ Traverse outgoing edges to depth 2
    ├─ Collect all reachable nodes
    ├─ Annotate with confidence, source, timestamp
    └─ Return JSON response (< 500ms)
    └─ [All offline, no external calls]
```

### 4. Q&A Flow (Multi-Agent Coordination)
```
User: POST /api/qa
Body: { question: "How does ML apply to cybersecurity?", session_id: "sess_123" }
    ↓
QAAgent (Agent #7) processes:
    ├─ Extract intents: entities (ML, cybersecurity), relation type (APPLIES_TO)
    ├─ Call QueryAgent to find related nodes:
    │   ├─ Find all nodes tagged "machine learning"
    │   ├─ Find all nodes tagged "cybersecurity"
    │   ├─ Retrieve paths connecting them (< 500ms via QueryAgent)
    │   └─ Gather evidence: 15 entities, 8 edges, 3 articles as context
    ├─ Call local Ollama to generate answer:
    │   └─ Prompt: "Based on these connections, answer: How does ML apply to cybersecurity?"
    │   └─ Include evidence nodes/edges in system prompt
    │   └─ Ollama returns: answer text + reasoning
    ├─ Extract evidence path from response:
    │   ├─ Parse which nodes/edges were cited
    │   └─ Look up source ContentItems for each edge (articles, videos)
    ├─ Format final response:
    │   ├─ answer: "ML enables anomaly detection in cybersecurity..."
    │   ├─ evidence_tree: [Node(ML) --APPLIES_TO--> Node(cybersecurity)]
    │   └─ citations: [{ url: article1, title: "...", excerpt: "..." }]
    └─ Return JSON response (< 2 sec end-to-end)
    └─ [All offline, session memory stored in client]
```

### 5. Lifecycle Flow (On-Demand, Offline)
```
User: POST /api/lifecycle/delete-by-source/chrome
    ↓
LifecycleAgent (Agent #8) processes:
    ├─ Fetch all nodes with source='chrome' from graph DB
    ├─ Fetch all edges where source_node.source='chrome' or target_node.source='chrome'
    ├─ Begin transaction
    ├─ Delete all edges (cascade)
    ├─ Delete all nodes
    ├─ Log deletion to audit table: timestamp, source, node_count, edge_count
    ├─ Commit transaction
    ├─ Backup deleted data to JSON snapshot (for recovery)
    └─ Return: "Deleted 523 nodes, 1,234 edges from Chrome source"
    └─ [All offline, transactional consistency]

User: POST /api/lifecycle/export
    ↓
LifecycleAgent exports graph:
    ├─ Query all nodes from graph DB
    ├─ Query all edges
    ├─ Convert to JSON node-link representation
    ├─ Write to file: graph_export_2026-04-28.json
    └─ User can download backup file
    └─ [All offline]

User: POST /api/lifecycle/import with file
    ↓
LifecycleAgent imports graph:
    ├─ Parse JSON file
    ├─ Begin transaction
    ├─ For each node: Upsert to graph DB (create if new, update if exists)
    ├─ For each edge: Upsert with provenance
    ├─ Commit transaction
    └─ Return: "Imported 523 nodes, 1,234 edges"
    └─ [Idempotent: running twice imports once]
```

---

## Implementation Roadmap

### Phase 0: Multi-Agent Foundations (Week 1–3)
- [ ] Set up project structure: `orchestrator/`, `agents/`, `common/`, `ui/`
- [ ] Define agent interface contract: TaskMessage, ResultMessage, AgentState
- [ ] Implement local task queue backend:
  - [ ] File-based queue (JSON ledger in SQLite), or
  - [ ] Redis (if available), or
  - [ ] RabbitMQ (if available)
- [ ] Build Orchestrator with task dispatch, health monitoring, retry logic
- [ ] Create shared type contracts (TypeScript + Python)
- [ ] Implement agent registry and service discovery (local only)
- [ ] Environment checks: Python 3.11+, Node 18+, Ollama, graph backend
- [ ] Create CLI for manual agent testing and offline simulation

**Deliverable**: Bootable multi-agent skeleton with working task queue and health monitoring

### Phase 1: Ingestion Agents (Week 4–7)
- [ ] ChromeBrowserIngestionAgent with safe-copy strategy
- [ ] Brave/Edge/Safari/Firefox agents (parallel implementation)
- [ ] YouTubeIngestionAgent with metadata + transcript support
- [ ] ArticleIngestionAgent with domain allowlist + per-domain parsers
- [ ] All agents push to ingestion.new_items topic
- [ ] All agents maintain independent checkpoints
- [ ] All agents are idempotent and offline

**Deliverable**: All 7 ingestion agents working, 10,000+ items loaded from all sources

### Phase 3: Storage & Sync (Week 9–10)
- [ ] Neo4j schema and queries
- [ ] SQLite fallback with snapshots
- [ ] Ingestion ledger with checkpoints
- [ ] Resumable backfill logic

**Deliverable**: Store graph, implement resumable backfill, test recovery from mid-run failure

### Phase 4: API & Graph Queries (Week 11–12)
- [ ] REST API server (Express/Fastify)
### Phase 2: Enrichment Agent (Week 8–10)
- [ ] EnrichmentAgent implementation in Python
- [ ] Entity extraction via Ollama (PERSON, ORG, LOCATION, CONCEPT)
- [ ] Topic extraction via Ollama
- [ ] Relation extraction via Ollama (MENTIONS, RELATED_TO, LEADS_TO, APPLIES_TO, CONTRADICTS)
- [ ] Confidence scoring logic (high/medium/low)
- [ ] Deduplication pipeline (URL canonicalization, fuzzy title match, entity alias resolution)
- [ ] Provenance tracking (method, confidence, source_items, reasoning, timestamp)
- [ ] Contradiction detection and handling
- [ ] Agent consumes from ingestion.new_items topic, produces to enrichment.ready_items topic
- [ ] Sequential processing with batching (process 10–20 items at a time)

**Deliverable**: EnrichmentAgent enriches 10,000 items, produces 5,000 entities, 2,000 topics, 50,000 edges with full provenance

### Phase 3: Storage Agent (Week 11–12)
- [ ] StorageAgent implementation (Python/TypeScript)
- [ ] Neo4j backend: schema design, connection pooling, transactional writes
- [ ] SQLite fallback: schema design, JSON snapshots, failover logic
- [ ] Ingestion ledger: track source, date range, item count, status
- [ ] Checkpoint management: track last processed offset per source
- [ ] Idempotent upserts: detect duplicates, skip if exists
- [ ] Failure recovery: crash-safe transactions, resume from checkpoint
- [ ] Agent consumes from enrichment.ready_items topic
- [ ] Agent produces results to storage.complete topic

**Deliverable**: StorageAgent persists 50,000 edges to graph, maintains checkpoints, recovers from mid-transaction failure

### Phase 4: Query Agent & Basic API (Week 13–14)
- [ ] QueryAgent implementation (TypeScript / Node.js)
- [ ] REST endpoints:
  - [ ] `GET /api/graph/neighbors?node_id=X&depth=2`
  - [ ] `GET /api/graph/path?from=X&to=Y`
  - [ ] `GET /api/timeline?source=youtube&start=2026-01&end=2026-04`
  - [ ] `GET /api/topics?similarity=0.7`
- [ ] Graph traversal algorithms (BFS, DFS, shortest-path)
- [ ] Response formatting and pagination
- [ ] Performance optimization (< 500ms per query on local graph)

**Deliverable**: API responds to 100+ queries with correct results and sub-500ms latency

### Phase 5: Q&A Agent (Week 15–16)
- [ ] QAAgent implementation (TypeScript)
- [ ] Question intent extraction
- [ ] Call QueryAgent to retrieve evidence
- [ ] Call local Ollama to generate answer
- [ ] Evidence path extraction from reasoning
- [ ] Citation formatting
- [ ] Session-scoped memory (client-side storage)
- [ ] Uncertainty handling and fallback suggestions
- [ ] REST endpoint: `POST /api/qa`

**Deliverable**: Q&A agent answers 50 questions with evidence paths and citations, 80%+ accuracy

### Phase 6: Lifecycle Agent (Week 17)
- [ ] LifecycleAgent implementation (Python)
- [ ] Delete-by-source operation: remove nodes/edges from specific source
- [ ] Delete-by-time operation: remove items in date range
- [ ] Delete-by-topic operation: remove topic and cascade edges
- [ ] Full rebuild operation: re-ingest and re-enrich all data
- [ ] Export operation: dump graph to JSON
- [ ] Import operation: load graph from JSON file
- [ ] Audit trail: log all lifecycle operations
- [ ] Backup/recovery snapshots

**Deliverable**: All lifecycle operations work, test 10 delete/rebuild/export/import cycles without corruption

### Phase 7: Orchestrator & Agent Coordination (Week 18–19)
- [ ] Orchestrator implementation (TypeScript)
- [ ] Task dispatch: send tasks to appropriate agents
- [ ] Health monitoring: periodic health checks for all 8 agents
- [ ] Retry logic: exponential backoff (2s, 4s, 8s) up to 3 retries
- [ ] Dead-letter queue: collect unprocessable tasks
- [ ] Pause/resume: graceful shutdown and recovery
- [ ] Agent registry: track agent status and capabilities
- [ ] Metrics collection: latency, throughput, error rates (all local)
- [ ] WebSocket updates: notify UI of progress in real-time

**Deliverable**: Orchestrator manages all 8 agents, runs full backfill without manual intervention

### Phase 8: Frontend UI (Week 20–21)
- [ ] React UI setup
- [ ] Graph visualization (D3.js or Cytoscape.js)
- [ ] Interactive node/edge inspection
- [ ] Timeline lane with temporal navigation
- [ ] Q&A chat panel with evidence display
- [ ] Control center:
  - [ ] Start/pause backfill
  - [ ] Toggle ingestion sources
  - [ ] Manual sync trigger
  - [ ] Data lifecycle controls (delete, rebuild, export, import)
  - [ ] Agent health dashboard
- [ ] Real-time progress updates via WebSocket

**Deliverable**: Fully functional React UI with all features, tested with 100+ user interactions

### Phase 9: Integration & Testing (Week 22–23)
- [ ] End-to-end integration tests (all 8 agents working together)
- [ ] Offline scenario tests (simulate network failures, agent crashes, DB corruption)
- [ ] Agent unit tests (each agent in isolation with mock data)
- [ ] Performance benchmarks:
  - [ ] Ingestion throughput: items/second per source
  - [ ] Enrichment latency: ms per item
  - [ ] Storage throughput: edges/second to graph DB
  - [ ] Query response time: latency percentiles (p50, p95, p99)
  - [ ] Q&A end-to-end latency: question to answer (< 2 sec)
- [ ] Reliability tests:
  - [ ] Ingestion from large browser histories (100,000+ visits)
  - [ ] Enrichment with 10,000+ entities
  - [ ] Storage with 100,000+ edges
  - [ ] Query performance on large graph
  - [ ] Recovery from various failure modes
- [ ] Documentation:
  - [ ] API documentation
  - [ ] Agent specifications
  - [ ] Deployment guide
  - [ ] Troubleshooting guide

**Deliverable**: Comprehensive test suite (>80% coverage), performance baselines established, full documentation

### Phase 10: Hardening & Release (Week 24)
- [ ] Security audit (no external APIs, no data exfiltration)
- [ ] Privacy verification (all data stays local)
- [ ] Error handling audit (graceful degradation)
- [ ] Configuration validation (user-friendly error messages)
- [ ] Multi-platform testing (macOS, Linux, Windows WSL2)
- [ ] Release preparation:
  - [ ] Version bump and changelog
  - [ ] Release notes and migration guide
  - [ ] Docker build and publish
  - [ ] Installation script
  - [ ] User documentation

**Deliverable**: Production-ready release with comprehensive documentation and testing

### MVP Release Checklist
- [ ] All 8 agents implemented and tested
- [ ] Full multi-agent orchestration working
- [ ] All data sources ingesting (5 browsers + YouTube + Articles)
- [ ] Enrichment pipeline producing high-confidence entities and relations
- [ ] Storage layer persisting to Neo4j or SQLite
- [ ] Query API responding with <500ms latency
- [ ] Q&A Agent answering with evidence paths
- [ ] Lifecycle operations working (delete, rebuild, export, import)
- [ ] Orchestrator managing agents with automatic recovery
- [ ] Frontend UI fully functional
- [ ] Full test suite passing
- [ ] All operations fully offline, no external APIs
- [ ] Performance baselines met (throughput, latency)
- [ ] Documentation complete
- [ ] Privacy audit passed

---

## Installation & Setup

### Prerequisites
- Python 3.11+ (`python3 --version`)
- Node.js 18+ LTS (`node --version`)
- macOS (tested), Linux supported, Windows via WSL2
- 8GB RAM (16GB recommended)
- 10GB+ free disk

### Step 1: Install Ollama
```bash
# Download from https://ollama.ai
# Or via Homebrew on macOS
brew install ollama

# Pull a model (Mistral recommended for speed)
ollama pull mistral

# Start Ollama server (runs on localhost:11434)
ollama serve
```

### Step 2: Clone & Setup Project
```bash
cd /Users/ignite/Developer/graph\ Engine

# Create Python virtual environment
python3 -m venv venv
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Create Node modules
mkdir -p api app
cd api && npm install && cd ..
cd app && npm install && cd ..
```

### Step 3: Initialize Databases
```bash
# Set up Neo4j (if choosing Neo4j backend)
# Option A: Local Docker
docker run -d -p 7687:7687 -p 7474:7474 neo4j:5.x

# Option B: Download from https://neo4j.com/download
# Then configure connection in config.yaml

# Option C: SQLite (no setup needed, automatic)
```

### Step 4: Configuration
```bash
# Create config.yaml in project root
cat > config.yaml <<EOF
graph_engine:
  backend: "neo4j"  # or "sqlite"
  
  neo4j:
    uri: "bolt://localhost:7687"
    user: "neo4j"
    password: "neo4j_password"
    
  sqlite:
    path: "./data/graph.db"
    
  ollama:
    endpoint: "http://localhost:11434"
    model: "mistral"
    
  ingest:
    sources:
      - "chrome"
      - "brave"
      - "edge"
      - "safari"
      - "firefox"
      - "youtube"
      - "articles"
      
    sync_interval: 900  # seconds (15 min)
    batch_size: 50
    
  article_allowlist:
    - "medium.com"
    - "github.com"
    - "stackoverflow.com"
    - "arxiv.org"
    - "news.ycombinator.com"
    
  privacy:
    local_only: true
    no_external_apis: true
    log_content: false  # never log article/video text
EOF
```

### Step 5: Run Services
```bash
# Terminal 1: Start ingestion worker
source venv/bin/activate
python ingestion/worker.py

# Terminal 2: Start API server
cd api && npm run dev

# Terminal 3: Start frontend dev server
cd app && npm run dev
```

### Step 6: Access UI
Open browser to `http://localhost:3000`

You should see:
- Empty graph (until backfill runs)
- Control center with "Backfill" button
- Timeline (empty)
- Q&A panel

Click "Backfill" to start ingestion.

---

## Usage Guide

### Basic Workflow

#### 1. Backfill Browser History
1. Open Control Center (top-right)
2. Check sources: Chrome ✓, Brave ✓, Safari ✓
3. Click "Run Backfill"
4. Monitor progress in status panel
5. Wait for completion (~5 mins for 1000 items)

#### 2. Explore Graph
1. Once backfill completes, graph auto-updates
2. Click nodes to inspect (title, metadata, confidence)
3. Hover over edges to see relation type
4. Right-click node → "Show neighbors" to expand
5. Use Timeline view to find items by date

#### 3. Ask Follow-Up Questions
1. Click any node in graph
2. Open Q&A panel (bottom-right)
3. Type: "What topics are related to this?"
4. System returns answer + evidence path
5. Click evidence to highlight path in graph

#### 4. Manage Data
1. Control Center → Data Management
2. Delete by:
   - Source (delete all YouTube videos)
   - Time range (delete last 7 days)
   - Topic (delete all cybersecurity content)
   - Confidence (delete low-confidence edges)
3. Or: Full rebuild (reprocess all items)

#### 5. Export/Backup
1. Control Center → Export
2. Choose format: JSON graph, CSV nodes/edges
3. Save backup file

### Advanced Queries

#### Find Temporal Sequences
```
Timeline view → filter by topic → arrange by date
Shows: "Movie watched → Article read 2 days later → News story 3 weeks later"
```

#### Discover Cross-Domain Applications
```
1. Search: "machine learning"
2. Expand neighborhood
3. Look for APPLIES_TO edges connecting to "cybersecurity"
4. Ask Q&A: "Give examples of how ML applies in cybersecurity based on my content"
```

#### Trace Source Attribution
```
1. Click node (e.g., "GPT-4 capabilities")
2. Evidence panel shows:
   - Source item: which article/video introduced this
   - Extraction method: "direct" or "inferred from X and Y"
   - Confidence score: 0.92
3. Click source item → view in browser
```

---

## Data Schema

### Node Types

```python
class ContentItem(Node):
    """Webpage, article, or video"""
    url: str
    title: str
    source: Literal["chrome", "brave", "edge", "safari", "firefox", "youtube", "article"]
    fetch_timestamp: datetime
    publish_date: Optional[datetime]
    content_preview: str  # first 200 chars of text
    metadata: {
        "domain": str,
        "word_count": int,
        "has_transcript": bool,  # for videos
        "author": Optional[str],
        "tags": List[str]
    }

class Topic(Node):
    """Extracted theme or category"""
    label: str  # e.g., "cybersecurity"
    description: str  # LLM-generated summary
    node_count: int  # how many items mention this topic
    confidence: float  # 0.5–1.0

class Entity(Node):
    """Named entity (person, org, place, concept)"""
    text: str
    entity_type: Literal["PERSON", "ORG", "LOCATION", "CONCEPT"]
    aliases: List[str]  # "OpenAI", "Open AI"
    metadata: {
        "wikipedia_link": Optional[str],
        "description": Optional[str],
        "mention_count": int
    }

class Event(Node):
    """Significant occurrence with timestamp"""
    label: str
    event_timestamp: datetime
    event_type: Literal["publication", "release", "incident"]
    related_entities: List[str]
```

### Edge Types

```python
class RelationEdge:
    """Relationship between any two nodes"""
    
    # MENTIONS: ContentItem → Entity
    # Example: Article mentions "OpenAI"
    # Used for: entity extraction, who's discussed where
    
    # RELATED_TO: ContentItem ↔ ContentItem / Topic ↔ Topic
    # Example: Two cybersecurity articles are related
    # Score: semantic similarity (0.5–1.0)
    
    # TEMPORALLY_AFTER: ContentItem → ContentItem
    # Example: Article A was published after Video B
    # Metadata: days_elapsed, temporal_gap_significance
    
    # APPLIES_TO: ContentItem → ContentItem
    # Example: Movie concept applies to real-world incident
    # Score: applicability strength (how well does one apply to other)
    
    # LEADS_TO: ContentItem → ContentItem / Event
    # Example: Research finding leads to breakthrough
    # Metadata: causality_strength, time_delta
    
    # SOURCE_OF: ContentItem → Fact/Claim
    # Example: Article is source of statement "X is true"
    # Used for: traceability, fact verification
    
    # CONTRADICTS: ContentItem → ContentItem
    # Example: Article A contradicts Article B
    # Metadata: contradiction_type, conflict_strength
    
    provenance: EdgeProvenance  # always present
```

### Provenance Model

```python
class EdgeProvenance:
    extraction_method: Literal["direct", "inferred"]
    
    # direct: fact appears verbatim
    # inferred: LLM-suggested link
    
    confidence: float  # 0.0–1.0
    extraction_timestamp: datetime
    source_item_ids: List[str]  # which items led to this edge
    reasoning: str  # "This article mentions X, and this video discusses X, so they're related"
    extraction_model: str  # "ollama/mistral"
    
    # Optional: manual review
    manual_review: Optional[{
        "reviewed_by": str,
        "reviewed_at": datetime,
        "verdict": Literal["confirmed", "rejected", "requires_clarification"],
        "notes": str
    }]
```

---

## API Endpoints

### Graph Exploration

```
GET /api/graph/node/{node_id}
Response: {
  "id": "uuid",
  "label": "Cybersecurity",
  "type": "Topic",
  "confidence": 0.92,
  "metadata": {...},
  "connected_edges": 42
}

GET /api/graph/neighbors?node_id={id}&depth=2&confidence_min=0.7
Response: {
  "center_node": {...},
  "neighbors": [
    {
      "node": {...},
      "edges_to_center": [
        {"type": "MENTIONS", "confidence": 0.85, "provenance": {...}}
      ]
    }
  ],
  "edge_count": 47
}

GET /api/graph/path?from={id1}&to={id2}&max_hops=5
Response: {
  "paths": [
    {
      "length": 3,
      "nodes": [node1, node2, node3],
      "edges": [edge1, edge2],
      "confidence": 0.78
    }
  ]
}

GET /api/graph/subgraph?topic={topic}&confidence_min=0.7&limit=100
Response: {
  "nodes": [...],
  "edges": [...],
  "total_nodes": 247,
  "total_edges": 1203
}
```

### Timeline

```
GET /api/timeline/range?start={ISO_date}&end={ISO_date}
Response: {
  "events": [
    {
      "timestamp": "2024-01-15T09:30:00Z",
      "items": [
        {"id": "uuid", "title": "Article", "source": "medium.com"},
        {"id": "uuid", "title": "Video", "source": "youtube"}
      ]
    }
  ]
}

GET /api/timeline/by-topic?topic=cybersecurity&days_back=30
Response: {
  "timeline": [same as above],
  "total_mentions": 42,
  "confidence_avg": 0.81
}
```

### Q&A

```
POST /api/qa/query
Request: {
  "question": "How does machine learning apply to cybersecurity?",
  "context_node_ids": ["uuid1"],  // optional
  "session_id": "session-123"
}
Response: {
  "answer": "Machine learning is used in cybersecurity for threat detection...",
  "confidence": 0.85,
  "evidence_path": [
    {
      "node": {"id": "uuid", "label": "ML", "type": "Topic"},
      "relation": "APPLIES_TO"
    },
    {
      "node": {"id": "uuid", "label": "Threat Detection", "type": "Concept"},
      "relation": "MENTIONS"
    }
  ],
  "source_items": [
    {
      "id": "uuid",
      "title": "Machine Learning in Cybersecurity",
      "url": "...",
      "excerpt": "..."
    }
  ]
}
```

### Ingestion & Control

```
POST /api/ingest/backfill
Request: {
  "sources": ["chrome", "youtube", "articles"],
  "incremental": false
}
Response: {
  "job_id": "job-123",
  "status": "running",
  "started_at": "2024-01-15T10:00:00Z"
}

GET /api/ingest/status?job_id=job-123
Response: {
  "job_id": "job-123",
  "status": "running" | "completed" | "failed",
  "progress": {
    "items_processed": 1234,
    "items_total": 5000,
    "percent": 24.7
  },
  "stats": {
    "nodes_created": 1200,
    "edges_created": 4500,
    "errors": 3
  },
  "eta_seconds": 1800
}

DELETE /api/data
Request: {
  "filters": {
    "sources": ["youtube"],  // or
    "time_range": {"before": "2024-01-01T00:00:00Z"},  // or
    "topics": ["cybersecurity"],  // or
    "confidence_below": 0.5
  }
}
Response: {
  "deleted_node_count": 42,
  "deleted_edge_count": 156,
  "affected_edges_cleaned": 89
}

POST /api/data/rebuild
Request: {
  "include_sources": ["chrome", "youtube"],
  "confidence_thresholds": {"high": 0.8, "medium": 0.5}
}
Response: {
  "job_id": "rebuild-456",
  "status": "queued"
}
```

### Export/Import

```
POST /api/export
Request: {
  "format": "json" | "csv",
  "include": ["nodes", "edges", "provenance"],
  "filters": {...}  // optional
}
Response: {
  "export_id": "export-789",
  "download_url": "/downloads/export-789.json"
}

POST /api/import
Request: FormData with file: backup.json
Response: {
  "import_id": "import-012",
  "status": "processing",
  "nodes_to_import": 1234,
  "edges_to_import": 5678
}
```

---

## Deployment

### Local Development
See Installation & Setup section.

### Self-Hosted (Always-On Server)
1. Use `supervisor` or `systemd` to keep services running
2. Set up log rotation (Python logging, Node Winston)
3. Backup database daily (Neo4j backups, SQLite snapshots)
4. Monitor resource usage (memory for LLM, disk for graph DB)

### Docker (Optional)
```dockerfile
FROM python:3.11
FROM node:18-lts

# Install dependencies...
# Copy application...
# Expose ports...
CMD ["startup.sh"]
```

### Reverse Proxy (for remote access)
Use Nginx or Caddy to proxy:
- API: `localhost:5000` → `https://yourdomain.com/api`
- UI: `localhost:3000` → `https://yourdomain.com`

**Warning**: Only expose over HTTPS and with authentication (OAuth, password), as this contains personal browsing data.

---

## Privacy & Security

### Data Locality Guarantee
✓ Browser history never leaves your machine
✓ Video/article content never sent to cloud
✓ Ollama runs locally (even if online, no data transmitted)
✓ All processing on local hardware

### No External APIs
✓ No calls to OpenAI, Google, or other services
✓ YouTube transcripts fetched directly (not via Google API)
✓ Article metadata extracted locally

### Encryption (Optional)
- At-rest: SQLite encryption via `sqlcipher` (requires rebuild)
- In-transit: HTTPS if self-hosting with reverse proxy
- Backups: Optional zip password protection

### Access Control
- Single-user by default (no multi-user authentication)
- Optional password on web UI
- File system permissions on database directory

### Data Retention
- Keep indefinitely (default)
- Or: Auto-delete items older than N days (configurable)
- Or: Selective deletion per source/topic/confidence

---

## Contributing

### Code Structure
```
graph-engine/
├── ingestion/          # Python ingestion pipeline
│   ├── adapters/       # Browser, video, article adapters
│   ├── enrichment/     # Ollama-based extraction
│   ├── graph_builder/  # Node/edge construction
│   ├── sync/           # Backfill & continuous sync
│   └── worker.py       # Main ingestion entry point
├── api/                # TypeScript Express API
│   ├── src/
│   │   ├── routes/     # API endpoint handlers
│   │   ├── services/   # Graph queries, Q&A
│   │   └── middleware/ # Auth, validation
│   └── server.ts
├── app/                # React frontend
│   ├── src/
│   │   ├── components/ # Graph viewer, timeline, chat
│   │   ├── hooks/      # Custom React hooks
│   │   └── pages/
│   └── App.tsx
├── tests/              # Pytest + Jest test suites
├── docs/               # Architecture, schema, guides
├── requirements.txt    # Python dependencies
├── package.json        # Shared Node deps
└── README.md
```

### Testing
```bash
# Python unit tests
pytest tests/test_adapters.py -v

# Integration tests
pytest tests/test_integration.py --graph-backend=neo4j

# Frontend tests
cd app && npm test

# Manual smoke test
python scripts/smoke_test.py
```

### Reporting Issues
1. Include OS, Python version, Node version
2. Describe steps to reproduce
3. Attach relevant logs (ingestion worker, API server)
4. Specify which sources were being ingested

---

## License & Acknowledgments

This project is built to keep your personal data personal.

**Inspired by**:
- Knowledge graph concepts (DBpedia, YAGO, Wikidata)
- Local-first software principles
- Privacy-preserving machine learning

**Credits**:
- Ollama for local LLM inference
- Neo4j for graph database excellence
- React + D3 communities

---

## FAQ

**Q: Can I use this across multiple computers?**
A: Currently designed for single machine. Multi-device sync would require careful encryption and conflict resolution—future enhancement.

**Q: How much data can it handle?**
A: Tested up to 50,000 items. Graph DB (Neo4j) scales to millions, but local LLM processing becomes slower. Use SQLite fallback for very large graphs.

**Q: Can I add custom sources?**
A: Yes. Implement the adapter interface and register in config. See `adapters/base.py` for template.

**Q: How do I update Ollama models?**
A: `ollama pull <model_name>` then restart API server.

**Q: Is the Q&A always accurate?**
A: No. It's grounded in your content and evidence paths, but LLM-generated reasoning can still be wrong. Always verify evidence citations.

**Q: Can I delete data permanently?**
A: Yes. Data lifecycle manager supports permanent deletion (not just soft delete). Backup first if unsure.

**Q: What if I notice wrong edges/nodes?**
A: Use evidence panel to inspect reasoning. If incorrect, delete via Data Manager or request manual review (audit trail preserved).

---

## Roadmap (Future)

- [ ] Mobile app (React Native) for on-the-go graph exploration
- [ ] Multi-device sync (end-to-end encrypted)
- [ ] Custom extraction rules (low-code editor)
- [ ] Graph comparison (A vs B over time)
- [ ] Integration with note-taking apps (Obsidian, Roam Research)
- [ ] Collaborative annotations (sharing specific subgraphs)
- [ ] Benchmarks vs cloud knowledge graph services

---

**Last Updated**: April 28, 2026

For questions, issues, or contributions, see `CONTRIBUTING.md` and `docs/` folder.

Enjoy building your personal knowledge graph! 🧠📊
