# Legal Research & Drafting Workspace

A research workspace that connects uploaded documents, legislation lookup, case-law search, and editable drafts.

**Problem.** Legal research combines exact references with broader questions. A useful workflow needs to preserve the source behind a passage, keep the relevant case files in context, and let the researcher turn findings into an editable document.

**What I built.** A Python and FastAPI backend with a Next.js interface, PDF/DOCX/text ingestion, PostgreSQL retrieval, streaming responses, and a rich-text drafting workspace.

![Simplified architecture of the research workspace, retrieval services, and drafting flow](assets/legal-research-architecture.svg)

**Engineering decisions.**

- **Preserve source structure during ingestion.** The legal PDF pipeline retains law and article identifiers, heading hierarchy, page ranges, and character offsets alongside its chunks. Retrieval results can carry this context forward.
- **Support exact and semantic retrieval.** Dedicated article lookup sits alongside vector and Turkish full-text search. Workspace retrieval combines ranked results and filters them by workspace and selected files.
- **Bound external search work.** The case-law pipeline creates query variants, removes duplicates, limits concurrency, applies request budgets, and reranks candidates. These controls make upstream behavior an explicit part of the design.
- **Keep research connected to the draft.** The assistant receives the active document and retrieved file context. Structured answer blocks can become editable content, while background job records store status, output, and citations.

**Scope.** Generated material is intended for source review and editing. This is a source-reviewed implementation case study; legal accuracy and live performance require separate evaluation. Source code and case material remain private.

**Stack:** Python · FastAPI · PostgreSQL/pgvector · Next.js · TypeScript · Tiptap · server-sent events
