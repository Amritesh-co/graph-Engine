## Plan: Personal Knowledge Graph Engine - Multi-Agent Offline Architecture

Build a fully local, distributed-agent architecture: Multiple specialized agents (Python + TypeScript) work offline, coordinate through a local message bus, and process knowledge ingestion/enrichment/storage/query in parallel. All agents remain fully offline, coordinating only through shared local state and event queues.

### Multi-Agent Architecture Overview
**Agents** (all offline, local-only):
1. **Ingestion Agents** (Python): Chrome, Brave, Edge, Safari, Firefox, YouTube, Articles - each specialized for one source
2. **Enrichment Agent** (Python): Entity/topic/relation extraction via local Ollama, deduplication, graph materialization
3. **Storage Agent** (Python/TypeScript): Persist to Neo4j/SQLite, maintain ingestion ledger, manage checkpoints
4. **Query Agent** (TypeScript): Handle graph traversal, timeline queries, and neighborhood lookups
5. **Q&A Agent** (TypeScript): Follow-up questions with evidence path extraction and source citation
6. **Lifecycle Agent** (Python): Delete-by-source/time/topic, rebuild, export/import, audit trails
7. **Orchestrator/Coordinator** (TypeScript): Task dispatch, health monitoring, retry logic, all offline

**Local Communication** (no external APIs):
- File-based task queue (JSON ledger in SQLite, or local Redis if available)
- Event log for agent state tracking
- Shared ingestion ledger (atomic writes, idempotent reads)
- All coordination happens in-process or via local IPC

**Steps**
1. Phase 0: Multi-Agent Foundations
2. Define agent interface contract: input task schema, output result schema, error handling, timeout/retry policies
3. Build shared type contracts (TaskMessage, ResultMessage, AgentState) across all agents
4. Implement local task queue system (file-based or Redis, fully offline)
5. Create agent registry and health monitor (track which agents are alive, ready, busy)
6. Add environment diagnostics: Python 3.11+, Node 18+, Ollama running, graph backend (Neo4j or SQLite) ready
7. Build CLI for manual agent testing and simulating offline scenarios
8. Phase 1: Ingestion Agents (5 browser + YouTube + Articles)
9. Implement BrowserIngestionAgent (Chrome/Brave/Edge/Safari/Firefox) - each agent handles one source independently
10. Each agent: fetch from local DB, apply safe-copy strategy, normalize to canonical VisitEvent, push results to local queue
11. Implement VideoIngestionAgent (YouTube: metadata + transcript when available, streaming: metadata-only)
12. Implement ArticleIngestionAgent (domain allowlist, per-domain parsers, readability fallback)
13. Add agent-to-agent handoff: ingestion agents push events → Enrichment Agent consumes
14. All ingestion agents work offline, resumable from checkpoints, idempotent
15. Phase 2: Enrichment Agent (parallel with ingestion)
16. Implement EnrichmentAgent: consume ingestion events, extract entities/topics/relations via local Ollama
17. Assign confidence scores (high/medium/low), track provenance (method, source, reasoning)
18. Implement deduplication/entity resolution (URL canonicalization, fuzzy match, audit trail)
19. Materialize graph nodes/edges, push to Storage Agent queue
20. Handle contradiction detection and confidence thresholds
21. Phase 3: Storage Agent (parallel with enrichment)
22. Implement StorageAgent: consume enrichment results, persist to Neo4j or SQLite
23. Maintain ingestion ledger (timestamp, source, item count, status: pending/processing/completed/failed)
24. Implement checkpoints and idempotent upserts (detect duplicate edges, skip if already inserted)
25. Add failure recovery: if Storage Agent crashes, restart and resume from last checkpoint
26. Replicate state to fallback backend if primary fails
27. Phase 4: Query & Q&A Agents (parallel)
28. Implement QueryAgent: REST endpoints for neighborhood traversal, timeline queries, topic trails
29. Implement QAAgent: answer follow-up questions with evidence path extraction, source citations
30. Both agents operate against persisted graph (Neo4j or SQLite), fully read-only
31. Session-scoped follow-up memory (no cross-session persistence)
32. Phase 5: Lifecycle Agent (on-demand)
33. Implement LifecycleAgent: delete-by-source/time/topic/entity, full rebuild, export/import
34. Maintain audit trail of all deletions (reversible or logged)
35. Support data export for backup/migration
36. Phase 6: Orchestrator & Integration
37. Build Orchestrator: coordinate all agents, dispatch tasks, monitor health, handle offline scenarios
38. Implement retry logic for failed tasks (exponential backoff, max retries)
39. Add dead-letter queue for unprocessable tasks
40. Support pause/resume: gracefully stop all agents, resume from checkpoints
41. Phase 7: Verification, Testing, Hardening
42. Add agent unit tests (each agent in isolation with mock inputs)
43. Add integration tests (agents working together, full end-to-end workflows)
44. Add offline scenario tests (simulate network failures, agent crashes, checkpoint recovery)
45. Add performance baselines (throughput per agent, latency end-to-end)
46. Implement offline-first monitoring (no remote logging, all metrics local)

**MVP Exit Criteria** (Multi-Agent Distributed)
1. All 7 agents successfully start, register with Orchestrator, and report healthy status
2. Ingestion agents work independently, each source generates events pushed to queue (browser, video, article)
3. Enrichment agent consumes events, produces graph nodes/edges with provenance, all offline
4. Storage agent persists to Neo4j or SQLite, maintains checkpoint ledger, recovers from failures
5. Query agent responds to graph requests; Q&A agent returns evidence paths with source citations
6. Lifecycle agent performs delete/rebuild/export operations without corruption
7. Orchestrator coordinates all agents, handles agent failures/crashes, resumes from checkpoints
8. Full end-to-end workflow: ingest → enrich → store → query, all offline, no external APIs
9. Agents can pause/resume gracefully; state remains consistent after restart
10. Performance: ingest 1000+ items without data loss, enrich with <2s latency per item, query with <500ms response

**Relevant files**
- `/Users/ignite/Developer/graph Engine/README.md` — product definition, multi-agent architecture, prerequisites, local-only guarantees.
- `/Users/ignite/Developer/graph Engine/docs/multi-agent-architecture.md` — agent contracts, task queue schema, coordination patterns, failure modes.
- `/Users/ignite/Developer/graph Engine/docs/agent-specifications.md` — each agent's interface, responsibilities, offline requirements.
- `/Users/ignite/Developer/graph Engine/docs/task-queue-protocol.md` — local message bus schema, task/result formats, idempotency guarantees.
- `/Users/ignite/Developer/graph Engine/docs/graph-schema.md` — node/edge contracts, provenance, and confidence model.
- `/Users/ignite/Developer/graph Engine/docs/source-connectors.md` — per-browser/source connector behavior and constraints.
- `/Users/ignite/Developer/graph Engine/docs/qa-behavior.md` — follow-up memory scope, citation format, uncertainty policy.
- `/Users/ignite/Developer/graph Engine/docs/data-lifecycle.md` — delete/rebuild/export/import and recovery operations.
- `/Users/ignite/Developer/graph Engine/ingestion/src/adapters/browser/` — macOS browser adapters.
- `/Users/ignite/Developer/graph Engine/ingestion/src/adapters/video/` — YouTube transcript + streaming metadata ingestion.
- `/Users/ignite/Developer/graph Engine/ingestion/src/adapters/web/` — allowlisted article extraction.
- `/Users/ignite/Developer/graph Engine/ingestion/src/enrichment/` — Ollama extraction and scoring.
- `/Users/ignite/Developer/graph Engine/ingestion/src/graph_builder/` — graph assembly and dedup/entity resolution.
- `/Users/ignite/Developer/graph Engine/ingestion/src/sync/` — backfill/watch mode orchestration and checkpoints.
- `/Users/ignite/Developer/graph Engine/api/src/` — traversal/explanation/Q&A endpoints.
- `/Users/ignite/Developer/graph Engine/app/src/` — graph UI, timeline, evidence panel, follow-up chat.
- `/Users/ignite/Developer/graph Engine/tests/` — fixtures, integration, reliability, and acceptance tests.

**Verification**
1. Run adapter fixture suites for each browser format and validate canonical output shape.
2. Run ingestion against a local test profile with active browser usage; confirm safe-copy behavior and no lock failures.
3. Validate restricted streaming behavior: metadata-only ingestion and no transcript extraction path.
4. Execute end-to-end narrative scenario and verify temporal and topical linking quality.
5. Run Q&A tests to confirm every supported answer contains path evidence and citations.
6. Run long-sync reliability tests to confirm idempotency and recovery from interrupted runs.
7. Validate data lifecycle operations: selective delete, full rebuild, and backup restore.

**Decisions**
- Runtime split: Python ingestion + TypeScript API/UI.
- Deployment mode: fully local only.
- Sources: Chrome/Chromium, Brave, Edge, Safari, Firefox, YouTube, and allowlisted article domains.
- Capture modes: one-time backfill and continuous sync.
- Streaming policy: metadata only for restricted streaming platforms.
- Local model: Ollama for extraction and Q&A.
- Graph backend: Neo4j local preferred, SQLite+snapshot fallback.

**Scope boundaries**
- Included: personal local knowledge graph, explainable linking, and evidence-based follow-up Q&A.
- Excluded: cloud inference, unrestricted DRM-content extraction, and third-party data sharing.

**Further considerations**
1. Backend choice: Neo4j improves graph queries and explainability; SQLite fallback reduces setup complexity.
2. Parser strategy: per-domain plugin approach reduces scraping breakage over generic extraction alone.
3. Trust strategy: preserve edge-level provenance and confidence to support transparent answers and debugging.