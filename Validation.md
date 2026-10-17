# Development archive

Historical plans, experiments, validation results and reproduction details. For
normal usage, start with [Getting started](Getting-started).

- [Implementation history](Implementation-history): retired experiment, deployment and planning notes.
- [Ecosystem plan](Knowledge-ecosystem): deliverables, dependencies and completion criteria.
- [10x-swe refresh](10x-swe-refresh): complete per-skill cleanup record.

| Report | Scope |
|---|---|
| [Local acceptance](Local-acceptance) | Initial macOS build, independent pipes, intake, review/recovery, optional limits and reproduction commands |
| [Hosted CI](Hosted-CI) | Initial Linux/macOS failure, pinned Pandoc repair and complete rerun |
| [Fresh environment](Fresh-environment-trial) | Clean HOME, existing-skill intake, keyword routing, runtime-only retries and public indexing |
| [Docs-only agent](Docs-only-agent-trial) | Real-session evidence, citation validation, explicit review stop and subsequent Linux/macOS integration |

The latest integration recorded in these reports is [run 39070041946](https://github.com/cercova-studios/10x-swe/actions/runs/39070041946) at `0fa385d`: both platforms passed, including 147 Rust tests each. Three standard tests were ignored on each platform (external mapped graph, local neural model, disposable PostgreSQL). Ignored checks remain unverified.

The real-session draft remains private and unpublished. Hosted publication checks used synthetic fixtures only. No report grants publication authority.
