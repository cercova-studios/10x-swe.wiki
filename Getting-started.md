# 10x-swe

A plugin marketplace for engineering skills and independent knowledge tools. Start
with [installation](#bootstrap-a-fresh-environment), then discover skills and
compose tools for your task.

## Install plugins in Claude Code

```sh
claude plugin marketplace add cercova-studios/10x-swe
claude plugin install 10x-swe@10x-swe
claude plugin install knowledge@10x-swe
```

Choose the plugins you need. Build the CLI tools separately with the source bootstrap below.

## Run tools in a recoverable playground

Use a local Linux microVM with Nix-pinned tools and host-held checkpoints. The
[human and agent startup guide](https://github.com/cercova-studios/10x-swe/blob/main/playgrounds/README.md)
covers one-time host setup, interactive shells, commands and pipes, copied projects,
read-only references, writable host shares, rewind, review and teardown.

Requires Python 3.11+ and local Microsandbox 0.7.8 on Apple Silicon macOS or
Linux/KVM. Run `./playground install-runtime`, then `./playground doctor`.
Development dependencies are installed inside the guest. Use the workstation
bootstrap below when you want the tools installed directly on the host.

## Bootstrap a fresh environment

Requires macOS or Linux/WSL, Python 3.11+, Rust 1.88+ via [rustup](https://rustup.rs),
Go 1.22+ from [go.dev/dl](https://go.dev/dl/), and a C compiler. Linux also needs
OpenSSL development headers and pkg-config. Network access is needed to download
hash-locked build dependencies. Setup needs at least 3 GiB free on the prefix.
The default keyword profile runs locally. See [platform requirements](Platforms)
for the `fix` commands `./knowledge plan` prints when a compiler is missing.

```sh
git clone https://github.com/cercova-studios/10x-swe.git
cd 10x-swe
./knowledge plan
./knowledge setup
```

Setup prints the explicit `env.sh` activation command. It builds skill-search, bkd,
distiller and insights; installs locked Python dependencies for source-insights and
session-search; and indexes the bundled knowledge/engineering skills. It creates
empty local libraries and a receipt. It does not edit profiles/global instructions,
index sessions, import bookmarks, publish insights, discover credentials or make AI
requests. `./knowledge doctor` checks artifacts, tool entrypoints and graph freshness.
Use `--prefix /absolute/new/path` on every command for an isolated environment.

The default prefix is `~/.local/share/10x-swe/knowledge`, or
`$XDG_DATA_HOME/10x-swe/knowledge`. Existing installations stay at their original
paths; use their saved activation script.

Interrupted setup retains diagnostic/build state and can be retried with the same
source bytes. Rechecking a completed installation does not require build tools.
A completed prefix with changed source bytes requires a fresh prefix;
upgrades never replace an installation silently. Roll back by activating the prior
prefix. Never delete a prefix containing knowledge you want to retain.

## Discover and process existing skills

```sh
knowledge-intake --root codex=/absolute/path/to/existing/skills --output intake.json
# Review conflicts, duplicates, coverage and parse limitations, then explicitly index:
knowledge-intake --root codex=/absolute/path/to/existing/skills --index
skill-search search 'debug a regression' --limit 5
skill-search path 'capture reusable session learning'
skill-search graph
```

Intake reads bounded metadata/resources and hashes complete bundles. It never runs
helpers, rewrites sources or activates instructions. Exact duplicates are identified;
same-name differing versions remain separate. `--index` registers complete bundles
as namespaced, read-only, **unreviewed** graph nodes. Unresolved/ambiguous original
links are reported in node metadata. Partial inventory exits nonzero. Resolve parse
issues or inspect narrower roots; do not interpret omitted bundles as accepted.

The CLI is harness-independent. Load a selected SKILL.md using the agent's normal
skill mechanism; review existing untrusted skills before treating them as
instructions. Registering graph data does not install a harness plugin or grant
permission. Native Claude plugin metadata is available for `10x-swe` and `knowledge`;
other harnesses can load these standard skill directories explicitly. Bootstrap
does not change their configuration or invent activation paths.

## Compose tools

```sh
# Ad hoc article extraction works without bookmarks.
distiller --stdin --base-url https://example.org/article --mode json < article.html > article.json
source-insights prepare-article https://example.org/article --prepared article.json --snapshot article.html --work /absolute/new/evidence

# A fresh index is empty. Explicitly select a harness before searching its sessions.
session-search status
session-search index --agent codex
# Select session evidence explicitly; inspect the exact returned ID and coverage.
session-search export --mode naive --agent codex --role assistant --limit 1 'topic' > selected.jsonl
source-insights prepare-session session:codex:EXACT_ID --records selected.jsonl --work /absolute/new/session-evidence

# Join portable exports; each producer keeps its own store and ranking.
skill-search export --query 'topic' --limit 5 > skills.jsonl
source-insights export > insights.jsonl
cat skills.jsonl insights.jsonl | bkd --records - search 'topic' --lexical-only --list
```

Run producer commands successfully before consuming redirected files; use the
shell's `pipefail` when streaming. Preparation is not publication. Inspect evidence,
author analysis and explicitly review claims/citations/destination before publish.
The bundled Dagu session-to-insight workflow adds a digest-bound human review gate;
Dagu remains optional and external to the tools.
`source-insights validate WORK ANALYSIS` checks prepared evidence and citations
without publication. For review-only tasks, retain the recipe's review packet and
stop before the publication commands; its digest is not approval.

For a complete capture → analysis → review → publication → retrieval walkthrough,
see [session-to-insight](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/skills/source-insights/workflows/session-to-insight.md).
It includes a shell-only path; installing Dagu is unnecessary for this workflow.

Local neural models, connectors, media tools and EPUB/PDF prerequisites
are described in [the knowledge plugin](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/README.md).

## Engineering skills

Use `skill-search` to find relevant engineering skills and workflows. Load selected
SKILL.md entrypoints through your harness. Relationships help discovery; they do
not authorize delegation or execution. Preserve upstream credits when adapting skills.

MCP configuration is optional; inspect the [example](https://github.com/cercova-studios/10x-swe/blob/main/plugins/10x-swe/examples/mcp.optional.json)
before enabling servers.
