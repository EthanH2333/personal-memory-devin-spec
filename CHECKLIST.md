# Private implementation checklist

Copy this checklist into the target workspace before recording results. For every check record the test or evidence, outcome, date and any unresolved limitation. Mark skipped checks explicitly. See [verification scenarios](docs/08-Verification.md).

## 1. Preserve the baseline

- [ ] Confirm checkout, branch, instructions, baseline results and available agent tools.
- [ ] Verify backups and restore on a copy. Rebuild the index without changing records.
- [ ] Exercise a fresh profile load and confirm no private fields enter shared logs.

## 2. Recover project context

- [ ] Resolve an alias and render brief, method, progress, decisions and failures.
- [ ] Recover a failed attempt beyond the preview cutoff when vector search returns nothing.
- [ ] Check time-aware answers, protected edits, scoped instructions and conflicting aliases.

## 3. Skills and recurring work

- [ ] Explain skill selection, handle ambiguity and record versioned outcomes.
- [ ] Draft a consolidation proposal without activating it.
- [ ] Test dependency failures, retry conditions and per-cycle reset.

## 4. Web workspace and queue

- [ ] Test Ctrl+F, focus mode, keyboard navigation and private task persistence.
- [ ] Confirm two agents cannot claim one request. Test stale results and retry.
- [ ] Verify Copy Prompt fallback without an agent connection.

## 5. Email and history

- [ ] Test repeated manual scans with synthetic messages and zero mailbox writes.
- [ ] Preview, import twice and undo a synthetic Markdown backlog.
- [ ] Verify daily headings, backlog changes, weekly summaries and evidence links.

## 6. Release review

- [ ] Exercise all four graph modes and human approvals.
- [ ] Repeat regression tests and compare baseline failures and skips.
- [ ] Record private recovery instructions, unverified integrations and next steps.

## Final evidence

- [ ] Exercise the historical correction, workload, skill collision and stale-lease examples in the guide.
- [ ] Run a fresh read-only review and resolve release blockers. Report mocked checks separately from live-host verification.
