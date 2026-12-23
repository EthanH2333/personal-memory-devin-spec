# 08 | Delivery, fixtures and release gates

Deliver in this order. Keep the application runnable after each slice. Update a private progress file with completed work, changed files, evidence, remaining blockers and the exact next test. A missing external connector blocks only its live verification.

| Slice | Deliverable | Gate |
| --- | --- | --- |
| 1 | Baseline, storage split, private identity and scope | Clean restore, no sensitive log leakage |
| 2 | Four views, failure checks, links and time-aware wiki | Fresh session recovers an old reason without vector hits |
| 3 | Skill routing, recurring checklists and agent instructions | Similar names and blocked dependencies handled |
| 4 | Browser shell, private queue, focus and reminders | Two clients cannot claim one job |
| 5 | Mail review, logs, backlog and career summaries | Repeat import is safe, no outbound actions |
| 6 | Graph modes, review tools and complete regression run | Demonstrated end-to-end scenarios and rollback |

## Regression scenarios

Run these tests on synthetic fixtures. Record expected versus actual behavior and evidence. Exercise real UI controls where possible. Mark any unavailable host, GUI, browser, mailbox or reminder test unverified.

1. Save Atlas as a trial, a global rule, a trial-only method, a project-only exception to a default and unrelated Beta rules. Restart without chat history. Mention only ATL in a sentence. Recover trial identity, all applicable guidance and no Beta rule, even with sparse results and vectors disabled. Test alias ambiguity, binding conflict and changing Atlas to a new type.
2. Put a failed attempt's reason beyond character 240 and outside top search hits. Rephrase the proposed action. Retrieve its full reason and alternative. Change a prerequisite and verify the justified retry retains the original. Confirm protected edits require review.
3. Build a cyclic graph with a stale target, an archived node and a proposed supersession. Check backlinks, strict scope, bounded expansion and clean rebuild. Verify a second temporary checkout sees tracked links after sync and sees no private tasks.
4. Verify skill routing for the similar-name pair, ambiguity, scope, version changes and a prior failure. Confirm no skill runs during indexing or recommendation.
5. Import the same synthetic mailbox batch twice. Include an unanswered read message, an FYI, two actions in one thread, a later partial reply and a waiting item. Verify counts, exclusions, privacy, snooze, missed alerts, daily rollover, completion and reopening. Simulate a failed import and a disconnected VM. Verify truthful status.
6. Re-run legacy tests, including retrieval ranking, exact IDs, gated spelling, access restrictions, stdout discipline, local web protections and offline operation. Check old callers, no-op migration reruns, backup restore and task survival.

7. Give a fictional profile a role, manager and director. Start without a project, then with an alias. Assert correct private identity in both, no unconditional remote reads and no names in tracked files. Use two dates for a source replacement. Test an overlap, a late report, historical answers and protected supersession.
8. Mock two similarly named keys with conflicting grain. Surface the candidate, reject automatic equivalence and record why. Check urgent versus batched improvements. Three repeat cycles suggest an existing skill and a draft requiring review.
9. Open Home without scanning mail. Manually request two scans in one day. Simulate a missing folder, recovered cursor, team FYI and reviewed draft. Assert zero sends, zero external writes, zero scheduled jobs. Test two claimers, stale leases, closing the browser, cancellation, duplicate result and disconnected Desktop.
10. Test global search focus and escape, native find in an editor, dashboard focus mode, all four graph modes, side-panel navigation, keyboard board moves and responsive layout. Test workload overflow and no automatic weekend scheduling.
11. Import the fixture below twice. Verify counts and preview, then undo. Check three checkboxes in Done including its addendum, one waiting, two open and one deferred idea. Skip the placeholder. Keep the continuation line. Require a year hint if needed. Moving an item from Waiting On to Done in an edited copy must not create a second obligation.

```markdown
# Work Backlog
## To-do list
- [ ] Inspect sample output
## This Week
- [ ] Compare two fixtures
  Include blank identifiers.
## Next Week / Soon
- [ ] XXX
## Someday / Maybe
- [ ] Explore a chart
## Waiting On
- [ ] Await test access
## Done
### W40 (Sep 28-Oct 2)
- [X] Added a fixture
- [x] Checked the importer
### W40 addendum
- [X] Corrected one date
```

12. Feed “Compared two fixtures. Waiting for test access. Tomorrow verify blanks.” Check five daily headings with None for unsupported content, a separate delta preview and no invented impact. Run weekly synthesis twice and verify no duplicate accomplishment. Prompt files must produce zero tasks.

## Final handoff

Deliver working changes, a migration and rollback note, a short daily-use guide, updated agent instructions, synthetic fixtures and test evidence. Report what is fully automatic, what needs an agent call and what requires local configuration. Include a sample morning view and fresh-session response. Do not claim delivery, synchronization or cross-session recall from a mock alone.

Add a tool compatibility table, browser screenshots with synthetic data, tested import counts, an example of denied or unavailable capabilities, skipped tests and reasons, and a short first-run checklist. Include a fresh Desktop prompt for each manual workflow. Report separately what was implemented, tested locally, verified with a real host and left unavailable. Do not publish private evidence.

## Evidence required to close a slice

Use one row per acceptance case. Record the exact command or manual steps, expected result, observed result and private evidence location. Use Pass, Fail, Blocked or Skipped. A mocked pass covers the mocked path only. Keep the live-host result separate.

Run an independent final review in a fresh session with the following prompt.

> Read the specification and the implementation diff. Check the release scenarios against executable tests. Look for cross-project leakage, lost history after reindexing, stale queue claims, duplicate tasks, source data in logs and invented accomplishments. Report findings by severity with file and symbol, reproduction steps and expected behavior. Do not change code during this review.

Do not mark the upgrade ready if a migration loses records, agent permissions expand, an automatic mail scan occurs, private payloads appear in shared output or a legacy interface regresses. Document any remaining live-host checks clearly.
