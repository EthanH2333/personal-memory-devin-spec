# Personal Memory | Devin Desktop execution brief

**Start here.** Give Devin Desktop the combined document or open this folder beside the authorized existing application checkout. The two editions contain the same instructions. This specification supersedes earlier drafts including any scheduled mailbox scan. All examples are synthetic. Keep this portable specification separate from private implementation output.

## Paste into Devin Desktop

> Read the complete Personal Memory specification, sections 01 through 08, including the acceptance cases. If using the folder, open each numbered file in order. Inspect the existing application, current branch, local instructions, tests and architecture records. Implement the upgrade on the assigned development branch. Preserve user data and unrelated edits. Start with a baseline, then ship working vertical slices with tests. Continue through every feasible slice without stopping for a plan. Test on isolated synthetic data. Do not access real mail or production services during installation or testing. Leave external writes and publication for my review. Report evidence, gaps, configuration steps and rollback. If context runs low, save a private checkpoint and resume from the next failing acceptance case.

## Working agreement

Target one person using Desktop, likely local. Verify the actual session mode, working directory and shared store identity. No Devin CLI, external agent launcher, extra API credentials, team memory or background scheduler. Existing application CLI commands may remain. The browser cannot assume it can start an agent. Always provide both manual handoff paths in section 07.

The public folder is documentation only. If the application is absent, report that dependency. Never assemble a fresh substitute repository, mirror a private repository, add a remote or copy private files into this package. Avoid machine-specific paths, names and sample data in tracked fixtures. Private setup happens inside the application after installation.

## Reading order

- 01 — Product and boundaries
- 02 — Architecture and storage
- 03 — Graph and data catalog
- 04 — Memory and agent behavior
- 05 — Skills and workflows
- 06 — Tasks, mail, work logs and career
- 07 — Web UI and agent queue
- 08 — Delivery and acceptance tests

## Execution loop for a long Desktop session

1. Identify the private application root by its service, tests and storage code. Print the branch and a short list of relevant modules. If you see only this guide, request the application checkout. Never build inside this distribution folder.
2. Map each requirement to an existing symbol, a missing capability or an external dependency. Identify baseline test commands from the project. Run them in an isolated environment. Do not reinstall a working environment or fetch model weights silently.
3. For each slice in section 08, reproduce one acceptance failure first. Implement the smallest end-to-end path through the service and its clients. Run the focused tests, then affected regression suites. Inspect the diff and move to the next slice when safe.
4. Save the checkpoint below in private, untracked storage after each slice and before switching tasks. Avoid overwriting existing files. Keep working while the next change is authorized. An unavailable connector should leave an offline fixture test and a clearly marked live verification gap.
5. On resume, compare the saved branch and revision with the actual working tree. Recheck changed assumptions. Preserve unrelated edits and do not repeat a failed approach without recording what changed.

```text
Application branch and base revision
Slice and acceptance case
Implemented changes and affected symbols
Focused checks and actual results, including skips
Failed approach, cause, evidence and retry condition
Data or schema changes and recovery point
Remaining work, exact next test and blockers
```

**Resume prompt**

> Read the private implementation checkpoint and the relevant sections of the specification. Compare the diff with the checkpoint. Continue from the first unmet acceptance condition. Record evidence and update the checkpoint. Do not treat a previously proposed design as implemented.
