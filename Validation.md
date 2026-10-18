# Development archive

Historical plans, experiments, validation results and reproduction details. For
normal usage, start with [Getting started](Getting-started).

- [Implementation history](Implementation-history): retired experiment, deployment and planning notes.
- [Ecosystem plan](Knowledge-ecosystem): deliverables, dependencies and completion criteria.
- [10x-swe refresh](10x-swe-refresh): complete per-skill cleanup record.

| Report | Scope |
|---|---|
| [Recoverable playgrounds](Playground-validation) | Nix microVM setup, host shares, metadata, destructive rewind, crash recovery and Linux/macOS CI |
| [Local acceptance](Local-acceptance) | Initial macOS build, independent pipes, intake, review/recovery, optional limits and reproduction commands |
| [Hosted CI](Hosted-CI) | Initial Linux/macOS failure, pinned Pandoc repair and complete rerun |
| [Fresh environment](Fresh-environment-trial) | Clean HOME, existing-skill intake, keyword routing, runtime-only retries and public indexing |
| [Docs-only agent](Docs-only-agent-trial) | Real-session evidence, citation validation, explicit review stop and subsequent Linux/macOS integration |

The latest integration is [run 39091855134](https://github.com/cercova-studios/10x-swe/actions/runs/39091855134) at `02d15bf`: Linux and macOS passed fresh setup, pipes, intake, review gates, 147 Rust tests each and Go tests/vet. The [playground host-contract matrix](https://github.com/cercova-studios/10x-swe/actions/runs/39091852096) passed 34 tests per platform. Three native tests were ignored on each platform (explicit inventory graph fixture, local neural model, disposable PostgreSQL). Ignored checks remain unverified. See [playground validation](Playground-validation) for scope and reproduction.

The real-session draft remains private and unpublished. Hosted publication checks used synthetic fixtures only. No report grants publication authority.
