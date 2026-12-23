# 02 | Architecture and storage

Confirm the application checkout, branch, local instructions, architecture decisions, agent definitions, current tool schemas and tests. Preserve existing work. If only this document is available, identify the missing checkout. Never clone internal data into a distribution repository. Do not publish, add remotes, push, merge or change external accounts. Use temporary synthetic workspaces for all tests.

Trace a save, resume, search, agent write and human approval end to end. Record evidence for existing versus missing features. Run baseline tests and report skips, especially real embedding and GUI fixtures. Prefer extending equivalent features. Adapt names and paths to the checkout. No team features, new hosted services, graph server or model migration.

Preserve these invariants where present.

- Git-tracked Markdown with YAML frontmatter is authoritative for knowledge. One memory per record. Preserve IDs, paths, original dates, unknown fields, history and protected records. Retain file write, append-only revision, then derived index order. Keep local SQLite disposable. Test a clean rebuild and incremental refresh after file changes.
- All clients use the shared Python store. Preserve the CLI, desktop interface, local browser UI and stdio MCP. Keep protocol stdout clean. Preserve actor enforcement, proposal review and human-only privileges. No bypass through direct file edits or new endpoints. Preserve loopback-only binding, single-use authentication, cookies, origin checks and idle shutdown.
- Keep the seven memory categories and existing tool contracts. Use optional metadata and separate typed records for tasks and skill descriptors. Maintain exact deduplication, lexical search, local ONNX embeddings, exact vector scoring, reciprocal rank fusion with tail handling, bounded pin boost and conditional spelling rescue. Preserve search diagnostics and ordinary search defaults.
- Keep the store deterministic. The connected agent handles interpretation. No LLM calls, automatic model downloads, network polling or embedded email client in the store. Keep the application useful offline. Use local assets and dependencies already available.
- Before changing persistent formats, back up authoritative records, test restore on a copy and provide a dry run. No bulk rewrite, automatic promotion of old knowledge or unnecessary re-embedding. Preserve the ability to read old data. Document rollback including private tasks.

## Compatibility checks

Expect a Python service shared by CLI, Tkinter, browser and stdio MCP. Inventory the existing tools (baseline expectation 16). Check actual field names, category validation, proposal format, revision logs and index rebuilds. Use additive optional parameters or a versioned tool if a response shape would break clients. The service owns validation and permissions. Never trust a client-supplied actor. Route protected changes through the existing human approval process.

Preserve the existing retrieval choices where present, including normalized 384-dimensional MiniLM vectors, exact NumPy search, FTS5 BM25, a separately gated trigram rescue and honest retrieval diagnostics. Keep ordinary sparse-result fallback. Exclude cross-project results from binding instructions unless explicitly applicable. Preserve a keyword-only offline path.

## Storage separation

| Area | Durable records | Recovery |
| --- | --- | --- |
| Existing authorized knowledge repository | Approved knowledge Markdown, project metadata, typed links and revision history | Rebuild all projections from the files |
| Private per-user durable area outside the checkout or disposable cache | Profile, private graph, mail references, tasks, logs, career evidence, skill locations, approvals and queue | Separate schema version, consistent backup, tested restore and explicit private export |
| Disposable local cache | Search tables, backlinks, projections, generated wiki views | Reindex from authoritative inputs without duplicating generated content |

Use a durable local SQLite file or equivalent for private state. Private links reference tracked IDs in one direction. Never serialize private backlinks into tracked content. Check all logging layers for full tool payloads before adding personal actions. Redact sensitive operations at the boundary and test with canaries. If existing audit requirements conflict, keep that channel disabled and offer a local reviewed import instead. No mail or personal details in public artifacts.

Keep existing authentication, local assets, single-use launch token, session cookie, write-origin checks and idle shutdown intact. Escape Markdown and email content, reject unsafe URLs and path escapes. Preserve transaction boundaries, report partial writes, detect stale revisions and retry index synchronization safely. Never auto-pull or push. Show local save time and last known sync evidence separately.

## Migration and failure handling

Reuse existing field names. The following operations are logical contracts, not mandatory new tables or tool names.

| Operation | Before writing | On failure |
| --- | --- | --- |
| Upgrade legacy memory | Read unknown fields intact, default scope to owning project, dry-run invalid records | Quarantine only invalid projections and identify affected IDs. Leave source files untouched |
| Update one record | Check actor, protected status, expected revision and request ID under the write lock | Return a conflict with the latest revision. Never overwrite a concurrent edit |
| Refresh projections | Track source ID, revision and content digest. Rebuild into a temporary target | Retain the last usable index, flag stale data and read authoritative records for mandatory decisions |
| Import private state | Back up private records consistently, preview row changes and assign a batch ID | Roll back the failed transaction. Preserve the original input and earlier batches |

A file write and an audit append cannot share a SQLite transaction. Inject a failure between those steps. Detect unfinished writes on restart, reconcile by operation ID and revision, and avoid duplicate audit entries. If reconciliation is ambiguous, show a repair request and preserve both versions. A stale index alone must never trigger a second source write.

Prove rollback in a temporary workspace. Create an old-format fixture with custom frontmatter, one protected record and one archived item. Upgrade twice, rebuild, restore into an empty test location and compare record IDs, texts, revisions, links, flags and task counts. Report any mismatch before touching a real profile.
