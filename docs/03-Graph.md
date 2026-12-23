# 03 | Scope, temporal graph and data catalog

## 2. Make knowledge applicable across projects

Separate where a record was authored from where it applies. Use a single applicability resolver for resume, actions, links, skills, search explanations and the UI.

| Scope | Example | Eligibility |
| --- | --- | --- |
| Global | Preserve identifiers exactly | All contexts once explicitly shared by the owner |
| Project type | Report uncertainty for pilots | The project has a confirmed matching type |
| Project | Only Atlas uses this output format | Exact canonical project ID |
| Task | Use fixture B for this run | Current task ID until closed or expired |

Distinguish mandatory rules, defaults and advisory references. Filter first by authority, validity, scope and exclusions. A project exception may override a general default. A narrower rule cannot silently waive a binding constraint. Preserve compatible constraints together. For conflicting binding rules expose both IDs, explain the conflict and ask only for the unresolved decision. Apply specificity to compatible defaults in task, project, type, global order. Pinning controls visibility. Protection controls editing. Neither alone grants universal scope.

Legacy records inherit their owning project unless explicitly classified. Provide a review queue for suggested global knowledge and type assignments, with preview, reason, owner confirmation and undo. A reusable rule extracted from project notes must exclude project-only examples and identifiers. Store it once and link it to its origin without exposing restricted text elsewhere.

Keep general discovery with labeled cross-project fallback. Separate it from operational context. A sparse project must still receive applicable global and type knowledge. Unrelated search hits never become instructions. Apply scope before truncation and again at every graph hop. Without a project, use global knowledge and ask only when project identity materially matters.

## 3. Add a lightweight knowledge graph and a navigable wiki

Use existing project metadata and stable IDs. Add optional aliases, confirmed project type, dated facts and typed links. Store links once at the source, derive inverse links and SQLite projections locally. Use a human-reviewed project profile or an approved linked fact for identity. Support both a project and a topic inside a larger project. Preserve that distinction.

Illustrative data for a disposable fixture only. Adapt the syntax to the existing parser.

```yaml
id: project_atlas
aliases: [ATL, Atlas]
project_type: trial
links:
  - relation: has_decision
    target: mem_104
    evidence: mem_101
```

- Resolve exact IDs and unique normalized whole aliases before semantic search. If aliases collide or a mention disagrees with the selected project, present choices. Never change the active project from a weak match. A comparison may mention two projects without combining their rules.
- Support typed relations such as belongs_to, applies_to, depends_on, failed_because, resolved_by, supersedes, related_to and uses_skill. Include source, evidence, date and review state. Infer backlinks without duplicating writes. Suggestions from similarity remain pending until approved. Never let an unapproved link supersede a protected decision.
- Fetch confirmed identity and binding constraints independently of ranking. Then expand relevant neighbors one hop by default, at most two on request, with a visited set, limits and deterministic ordering. Explain every included path. Flag stale, missing, cyclic or conflicting links. Respect archival and supersession. A link to a different project does not import that project's rules.
- Add a Wiki tab with project pages, aliases, facts, four views, outgoing links, backlinks, source excerpts and an interactive local neighborhood. Clicking a node opens the record and the reason for the link. Include a keyboard-accessible list equivalent and filters. Derive pages on demand. Do not re-index generated pages as memories.

## Identity and time

Maintain an owner-reviewed private profile independent of the agent actor. Include preferred name, role, responsibilities, team, manager, director, relationships, writing preferences, environment limits and priorities. Load it even with no project. Unknown facts stay unknown. Add an editable setup screen and a diagnostic showing the current profile and workspace IDs, loaded sections and missing permissions. No real profile fields in shared startup rules.

Model projects, types, concepts, people, teams, databases, tables, datasets, columns, keys, rules, decisions, memories, skills, workflows, tasks, issues and documents. Normalize alias case, whitespace and punctuation. Match multiword phrases and reordered aliases explicitly. Keep short acronyms token-bounded. Never infer a project type from a similar-sounding alias.

Facts and edges have stable IDs, source reference, scope, review state, recorded time, optional effective start and exclusive end, last verification and supersession links. Keep dates with unknown precision unknown. Support “valid on date” separately from “known on date”. Model availability, migration overlap and decommissioning as distinct events. Never assume a replacement's availability retires its predecessor.

Auto-link directly evidenced, unambiguous ordinary relations. Queue uncertain edges, identity changes, broadening of scope and consequential claims for human review. Preserve rejections and invalidation history. Support wiki pages for projects, data, people, business terms, skills, lessons and personal working preferences. Expose links and backlinks with scope, date, evidence and correction controls.

## Personal data catalog

During authorized work capture verified metadata, grain, keys, refresh cadence, lineage, owner, field definitions, quality findings, decommission dates and source versions. Record metadata and permitted aggregate conclusions only. Surface possible mappings across projects with reasons. Verify meaning, period, types, null handling, uniqueness, cardinality, coverage and join amplification before recommending reuse. Report failed checks and unknowns. Never assume equivalence from similar names. Treat external links as references with last verification dates. Distinguish internal improvements from business-facing changes. Determine required reviews from confirmed local rules and ticket context.

## Worked example for aliases and historical retrieval

Use project Atlas with aliases “ATL”, “Atlas Import” and “Import Atlas”. Link its type to a confirmed pilot classification. The string “ATL” inside “BATTLE” must not match. If two active projects claim ATL, present both choices without changing the current project. If an explicit project ID conflicts with the phrase, ask which namespace to use.

| Evidence | Effective period | Recorded | Expected behavior |
| --- | --- | --- | --- |
| Source A approved | Jan 1 to Apr 1 exclusive | Jan 1 | Valid on Mar 20 |
| Source B available for testing | Mar 15 onward | Mar 16 | Availability alone cannot authorize production use |
| Source B approved as replacement and A retired | Apr 1 onward | Apr 5 | Current retrieval after Apr 5 uses B |

Use one synthetic year. The retirement date for A was learned on Apr 5. Preserve its earlier open-ended version. For Apr 2 with knowledge as of Apr 2, report A as the last known approved source. For Apr 2 with knowledge as of Apr 6, report B and cite the late correction. Reject a supersession cycle. A pending proposal must have no effect on the current answer.
