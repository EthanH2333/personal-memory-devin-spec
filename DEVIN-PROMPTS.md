# Personal Memory | Devin Desktop

## Desktop setup and prompts

Use the existing application checkout in Devin Desktop, preferably a local Code session. Select models in the composer. No Devin CLI, external launcher or additional provider account is needed for these instructions.

### Suggested settings

These are working recommendations for this project. Choose the closest available setting in the approved model picker. No comparative benchmark is implied.

| Stage | Lead or standalone model | Reasoning effort | Decision |
| --- | --- | --- | --- |
| First session and storage migration | GPT-5.6 Sol | XHigh if offered, otherwise High | Trace persistence, permissions, recovery and old callers before changing data formats |
| Routine implementation | Same lead | High | Keep this setting through UI work, focused tests and documentation |
| Difficult failures | Same lead | XHigh or highest available | Escalate for a reproducible failing case involving data loss, races or permissions. Return to High once resolved |
| Independent final review | Claude Opus 5.5 in a fresh session | High, or XHigh for complex findings if available | Inspect the diff, reproduce failures and challenge assumptions without editing |

If you prefer a single setting, use Fusion with GPT-5.6 Sol at High and the recommended Sidekick. If only Claude Opus 5.5 is available, use it at High and review with the other approved model when possible. A fresh session with the same model is also acceptable. Leave Fast Mode off unless latency matters. The suggested lead choices are alternatives. Fusion pairs one lead with an execution model. If Fusion is unavailable, use a standalone model. See [Fusion](https://docs.devin.ai/desktop/fusion) and [model availability](https://docs.devin.ai/desktop/models).

### 1. Start the build

Attach the combined Markdown file or supply all numbered chapters. Copy this block into the Desktop chat.

```text
Read Personal-Memory-Spec.md completely before implementing changes.
If using the chapter edition, read docs/00 through docs/08 in order.
This is an upgrade to an existing personal AI memory application.
Treat the public specification repository as read-only.

Act as a senior software architect and engineer. Identify the authorized
private application root, branch and local instructions. Inspect its
architecture, decision records, source, MCP tools, storage, retrieval,
desktop GUI, web interface and automated tests. Preserve unrelated edits.
If the application is missing, report the missing checkout. Do not build
a replacement in the documentation repository.

Prioritize correctness, reliability, data integrity and maintainability.
Preserve existing features, history and architectural decisions unless
the specification explicitly calls for a compatible change.

Start with baseline tests. Implement the six delivery slices in section 08.
For each slice, reproduce the relevant failure, implement the change,
run focused tests and regression checks, and fix regressions.
Keep a private implementation checkpoint with evidence and the next test.
If ending a session, save the checkpoint before handing off.

Use disposable synthetic fixtures. Do not access live mail, production
data or real user records for testing. Do not publish, push, merge,
send messages or change external accounts. Preserve human review gates.

Do not silently omit requirements. Document technical limitations,
implement safe fallbacks and continue independent work.
Do not stop after a plan. Start the first feasible implementation now.
Finish with the diff summary, test evidence, skipped checks, known gaps,
first-run instructions, migration steps and tested rollback procedure.
```

### 2. Resume unfinished work

```text
Read the specification and the private checkpoint. Confirm the current
branch, revision and working diff. Recheck assumptions that have changed.
Continue from the first unmet acceptance condition. If the previous
attempt failed, explain what changed before retrying. Preserve all
approval gates. Update the checkpoint after each verified slice.
```

### 3. Review in a new session

```text
Perform an independent read-only review of this upgrade. Read the
specification, baseline revision, working diff and test results.
Use isolated synthetic fixtures only. Do not edit application files.
Check data preservation, protected records, temporal queries, project
scope, duplicate imports, task leases, offline behavior and log privacy.
For each defect give severity, file and symbol, reproduction steps,
expected behavior and evidence. Separate verified failures from
unverified assumptions. Identify missing acceptance tests and blockers.
Do not send, publish, merge or access live services.
```
