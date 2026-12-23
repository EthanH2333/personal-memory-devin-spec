# 07 | Web experience and Desktop handoff

Use the existing browser frontend as the primary interface. Keep Tkinter operational with regression coverage only. English only. Choose a single light theme, compact navigation, readable document pages, muted separators, one accent and visible focus. Design for a full monitor with a three-monitor workstation. Test 1440 and 1920 widths, narrower windows, zoom and keyboard-only use. Avoid remote assets.

## Navigation

| Group | Destinations |
| --- | --- |
| Workspace | Home, Today, Inbox, Calendar |
| Work | Projects, Tasks, Work Log, Recurring Workflows |
| Knowledge | Memories, Wiki, Graph, Data Catalog |
| Intelligence | Skills, Insights, Improvements |
| Career | Weekly Updates, Achievements, Performance |
| Management | Review Center, Memory Health, Settings |

Use collapsible groups and consistent project scope. Open Home with a Resume last page action for a safe, still-valid location. Never restore tokenized URLs, private drafts or stale modal actions. Include a visible search field, quick capture and Agent Queue status.

- **Ctrl+F** opens global search when the app canvas has focus. Do not bind Ctrl+K. Preserve native browser find in editors, inputs, textareas and editable content. Provide a native-find preference. Escape closes overlays and restores focus. Search across permitted record types with project, time, category and source filters. Explain matching paths. Keep private results scoped to the local owner.
- **Home** uses multiple columns. Give Today’s Focus the widest area. Show priority, effort, deadline, why today and completion controls. Place Inbox, follow-ups, recurring checks and urgent issues alongside. Put recent projects, knowledge and improvements below. Focus Mode hides secondary panels. Defer custom dashboard drag-and-resize.
- **Project** offers the four views plus tasks, sources, skills and linked graph. Support Markdown editing, [[wiki links]], @mentions, quick capture, side preview and review diffs. Use stable IDs beneath display names. Make task list and board share one state. Provide accessible move controls alongside drag-and-drop, calendar and dependency timeline. Use a command palette through a visible button.
- **Graph** supports Local (default), Global, Dependency and Timeline. Add pan, zoom, filters, typed edges, effective date, evidence and a list alternative. Paginate large views and explain limits. Default to bounded neighbors. Render all modes from the same projections.
- **Review Center** separates task candidates, conflicts, knowledge changes and skill proposals. Support reversible low-risk batches. Evidence and source changes must remain visible. Include empty, loading, offline, error, partial and stale states.

## Two manual agent paths

1. **Copy Prompt** previews a self-contained request using local references. Show what will be copied, exclude secrets and let the owner paste it into Desktop. Accept a reviewed result through the same store validation path.
2. **Agent Task Queue** persists requests locally across tab closures. Provide a user prompt such as “Review my pending local requests, execute only the authorized actions and return results with evidence.” The owner invokes it in Desktop. Never display “running” until an agent claims the job.

Implement typed operations through the shared service and compatible MCP tools. Suggested operations are list, claim, heartbeat, submit result and fail. A request carries ID, action type, scoped input references, owner intent, allowed operations, creation time, status, attempt, lease, result reference and redacted error. Use an allowlist, no arbitrary shell execution. Do not accept privilege changes from request content.

States are queued → claimed → running → needs review or succeeded. Also support failed, expired and canceled. Claim atomically with a lease, reject stale completions, deduplicate submissions and allow reviewed retry. After interruption check for effects before retrying. Never replay a side effect automatically. Keep the queue independent of the web process. If Desktop cannot see the same durable store, disable claiming and show Copy Prompt with validated local result import. Never assume an MCP connection lets a web page launch Desktop.

Support resume, review mail, plan today, draft reply, inspect dependencies, maintain memories, synchronize skills, end work and weekly review. Provide brief prompts and show prerequisites. Verify every enabled button reaches a real handler.
