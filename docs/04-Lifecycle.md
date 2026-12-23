# 04 | Memory lifecycle and agent behavior

## 4. Restore four views and prevent repeated attempts

Extend project_resume compatibly. Return an identity header, applicable rules with scope and source IDs, the following four views, and links to relevant open tasks and skill recommendations. Keep existing pinned full text available. Render the same information for humans and as four optional Markdown exports outside indexed folders.

| View | Include |
| --- | --- |
| Brief | Confirmed identity, type, purpose, boundaries, success criteria and references |
| Method | Active patterns, inputs, ordered steps, checks, expected outputs and rationale |
| Progress | Latest valid milestone, actual artifacts, completed checks, blockers and next action |
| Decisions & Failures | Rules, decisions, pitfalls, unresolved issues, evidence, rejected alternatives and retry conditions |

Use the existing categories decision, rule, pitfall, pattern, reference, milestone and issue. A view can draw from more than one category. Date entries, distinguish observed and inferred information, and include stable record references. Mark unknowns. Use compact summaries and fetch full relevant bodies before acting. Never lose a failure reason because it follows the snippet boundary. If a budget is exceeded, expose omitted counts and continuation IDs. Resolve material omissions before acting.

Implement a pre-attempt check through the store and MCP. Match component, action, aliases, links, skill version and context before optional semantic enrichment. Separate explicit prohibitions, rejected ideas, failed experiments and successful resolutions. Record expected and observed outcome, evidence, cause if known, conditions, alternative and what would permit a retry. Unchanged conditions should yield the earlier reason and a different next step. Changed conditions permit a justified retry with a linked verification plan. Uncertain matches need review. Never invent a failure from similarity.

Update applicable agent instructions and tool descriptions. On start or context loss resolve identity and resume. Before acting check attempts and skill eligibility. At a consequential failure save immediately. At milestones or handoff save a dated checkpoint, evidence, unresolved actions and next step. Search before saving, update or link existing records, respect proposals and read back successful writes. Distinguish saved locally from visible in another checkout. Show available read-only freshness information without automatic Git operations. Test whether the host actually invokes these steps. Document manual invocation if no startup hook exists.

## Agent instructions to install or adapt

Use a supported always-loaded project or user rule if available. Keep that rule short and free of private facts. Include a manual prompt fallback. Verify that a new session can actually call the correct MCP server. Distinguish a rule being present from observed invocation.

> Load my private profile, applicable rules, four project views and relevant skills. Resolve aliases and show what loaded. Before proposing a repeat action, retrieve the full earlier attempt and explain the relevant conditions. Save important findings, failures and decisions immediately. Save milestone checkpoints and reconcile open items at handoff. Read back the references. If you lack access, identify the missing input rather than guessing.

Access ticket, code hosting, documentation, mailbox or data systems only on relevant tasks through approved existing connections. Do not fan out on startup. Validate stale knowledge against available authoritative sources. Explain cross-project relevance, carry out authorized read-only checks and present evidence before importing a conclusion. Interrupt for urgent risks. Batch ordinary improvement ideas in an Improvement Inbox.

## Maintenance

Allow ordinary, well-supported updates with reversible supersession. Never let an agent-created edge silently override protected knowledge. Use existing human approvals for important decisions. Keep active rules regardless of age. Lower ranking for stale advisory facts and label uncertainty. Default current answers omit expired or superseded advice. Historical views keep provenance. Do not delete memories on age or low use.

Provide a manual Run Memory Maintenance handoff for exact duplicates, near-duplicates, contradictions, missing links, expired references, global candidates, repeat workflows, skill opportunities and possibly resolved issues. Show counts, before/after evidence, reversible changes and the unresolved review queue. Keep evidence for negative outcomes. Distinguish an end-work request from a guaranteed close hook. Recover from interruption using the latest verified checkpoint.

## Concrete resume and pre-attempt contract

Implement the equivalent of the following structured result through the existing service. Preserve legacy response fields. The example shows a synthetic abbreviated response.

```json
{
  "project_id": "project_atlas",
  "profile": {"loaded": true, "missing_fields": ["director"]},
  "brief": {"goal": "Preserve identifiers", "sources": ["mem_101"]},
  "method": {"step": "Read keys as text", "sources": ["mem_102"]},
  "progress": {"next": "Test round-trip export", "sources": ["mem_103"]},
  "decisions_failures": [{
    "id": "mem_104", "action": "cast_key_to_number",
    "reason": "0012 became 12", "component": "import",
    "alternative": "Keep the source key as text"
  }],
  "omitted": {"count": 0, "next_cursor": null}
}
```

For “Could we normalize this key as an integer?” retrieve mem_104 even when the search stub returns an empty list. Use an explicit action alias in the fixture. Fetch full evidence by ID. With no matching alias or evidence, report uncertainty and offer candidates. Never promise universal paraphrase recognition.

| Check result | Agent behavior |
| --- | --- |
| Explicit active prohibition | Stop that action, cite the binding rule and continue an allowed alternative |
| Known failure, unchanged conditions | Cite the prior outcome and use the recorded alternative |
| Prior failure with materially changed conditions | Describe the change and run an authorized isolated test before reuse |
| Plausible match only | Inspect evidence, ask only if the ambiguity affects the decision |
| No known match | Continue within authorization and record the observed result |

Return a typed error for missing profile, ambiguous project, incomplete evidence or protected write. Include a recovery action. Distinguish no prior failures from unavailable history. Keep request text, personal fields and tool payloads out of diagnostics.
