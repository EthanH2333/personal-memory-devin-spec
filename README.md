# Personal Memory for Devin Desktop

An implementation guide for upgrading an existing personal memory application. It covers project recall, a time-aware knowledge graph, skill selection and a local daily workspace. **This repository contains specifications and synthetic examples.** The application lives in a separate, private checkout.

## Start with one file

[Desktop settings and full prompts](DEVIN-PROMPTS.md) · [Download prompts as plain text](https://raw.githubusercontent.com/EthanH2333/personal-memory-devin-spec/main/DEVIN-PROMPTS.md)

The combined specification includes all three prompts at the top. Use the build prompt first, the resume prompt after interruptions, and the review prompt in a fresh session.

1. Download [Personal-Memory-Spec.md](Personal-Memory-Spec.md) using the **Raw** download button, or open the [plain Markdown](https://raw.githubusercontent.com/EthanH2333/personal-memory-devin-spec/main/Personal-Memory-Spec.md).
2. Open the target application in Devin Desktop on a development branch. Attach the file as context. Keep its Git remote separate from this public repository.
3. Paste the full build prompt from the specification or use this short version. Keep the [acceptance checklist](CHECKLIST.md) in the private workspace to record results.

```text
Open the authorized existing application checkout and confirm the target development branch. Read Personal-Memory-Spec.md in full. Treat this documentation repository as read-only. Implement sections 01–08 in the application, following its local instructions. Start with baseline tests, then work through the six delivery slices. Use synthetic fixtures and preserve existing data. Save private checkpoints with evidence and the next test. Continue through all feasible work. No live mail, production queries, external writes, publication or merges during implementation. Report tests, skips, remaining setup and rollback steps.
```

## What success looks like

A fresh session recognizes a project alias and recalls why an earlier attempt failed, even if semantic search misses it. A weekly report draws on reviewed work logs. Suggested tasks stay out of the daily plan until accepted. Outlook review starts only on request.

The browser can queue a task or prepare a prompt. The owner starts the agent from Desktop. The design requires no Devin CLI or automated mailbox scan.

## Read by chapter

The numbered chapters reproduce the single file in order. Use either edition.

| Chapter | Coverage |
| --- | --- |
| [00-START-HERE](docs/00-START-HERE.md) | Devin Desktop execution brief |
| [01-Product](docs/01-Product.md) | Product and boundaries |
| [02-Architecture](docs/02-Architecture.md) | Architecture and storage |
| [03-Graph](docs/03-Graph.md) | Scope, temporal graph and data catalog |
| [04-Lifecycle](docs/04-Lifecycle.md) | Memory lifecycle and agent behavior |
| [05-Skills](docs/05-Skills.md) | Skills and recurring workflows |
| [06-Work](docs/06-Work.md) | Tasks, Outlook, work logs and career evidence |
| [07-Web-and-Queue](docs/07-Web-and-Queue.md) | Web experience and Desktop handoff |
| [08-Verification](docs/08-Verification.md) | Delivery, fixtures and release gates |

## Keep implementation data private

Use synthetic fixtures in this repository. Keep actual profiles, logs, memory records, application source, credentials, screenshots, mail and test reports in their authorized environment. Do not add this repository as a remote of the application.

The [MIT license](LICENSE) is included in this repository.

## Continuing after an interruption

Use the [checkpoint and resume prompt](docs/00-START-HERE.md) before restarting a long implementation. The [release guide](docs/08-Verification.md) includes a separate read-only review prompt. Record results only in the private workspace.
