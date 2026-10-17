# Implementation history

Development notes retired from current capability documentation. These passages
record historical observations and proposals, not current usage instructions.

## 1. ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/ARCHITECTURE.md)

```text
The bootstrap plans first, installs into an explicitly owned prefix, and verifies
tools before reporting readiness. It does not edit shell profiles, global harness
instructions, credential stores, existing skills or source sessions. Optional
connectors, media extraction, local models and Dagu have separate
prerequisites; unavailable capabilities remain visible in doctor output.
Personal Kindle delivery, SSH configuration and device workflows are excluded.
```

## 2. plugins/knowledge/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/README.md)

```text
Setup does not install/start Dagu, a scheduler, or a web server.
```

## 3. plugins/knowledge/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/README.md)

```text
PDF reconstruction currently uses optional PDFium and an external model provider;
it is not an offline capability.
```

## 4. plugins/knowledge/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/README.md)

```text
Personal Kindle delivery, SSH aliases and device workflows are excluded. The
generic KFX adapter is retained as an optional distiller feature, with no converter
or device setup in this package.
```

## 5. plugins/knowledge/skills/knowledge-setup/SKILL.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/knowledge-setup/SKILL.md)

```text
owns its store and exchanges versioned records/files through pipes. Optional models,
connectors, Dagu and media tools are separate capabilities. Kindle delivery is
excluded. No session crawl, paid requests, imports or publication during setup.
```

## 6. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
## 12. In-flight work
S01 catalog, S02 public registry, and S03 bundle/scanner core are implemented. S04 fresh-folder install preserves graph lifecycle through the accepted local Python graph builder. Local conceptual mapping, candidate path retrieval and terminal/Obsidian views are implemented and installed. Knowledge-context retrieval remains a separate unactivated proposal; MCP is unimplemented. Documented authenticated skills.sh v1 API is unsupported; public CLI adapter can fail if its interface changes.

### J01–J04 Jev classifier and evaluation

```

## 7. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
The initial Choice-then-Noul design failed development validation: a live154-option response summed to0.99. That failure is retained, not normalized into acceptance. Independent Nouls follow the official pair-scoring pattern and have no cross-candidate sum invariant. The initial repeated Noul wording also exceeded the unchanged128KiB cap for the catalog; concise criteria v3 preserve the fit judgment and input limits. Criteria and caches are versioned anew before development and frozen holdout evaluation.

J01 adapter, J02 frozen corpus and J03 benchmark runner are implemented. J04 covers CLI integration, independent label review, development calibration, security review, scan and promotion. Existing20 observed cases supply eighteen development search requests. Criteria v4 embeds each candidate directly in its question instead of indexing a large shared candidate array. Threshold0.55 was selected on development data and frozen before32fresh holdout requests. All three methods selected20/20positive cases; both Jev modes abstained on12/12negatives while offline search abstained on0/12. This is a small synthetic pilot, not general calibration or task-success proof. API requests are capped. Changed global bundles require renewed acceptance before promotion. Local BGE comparison remains deferred; no new model or daemon was installed.


```

## 8. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
MCP remains a future interface; explicit local embedding map/query commands use the existing installed runtime.
```

## 9. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
Report unsupported features and evaluation limits in README.
```

## 10. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
The old --scope flag is removed. --remote conflicts with --only-global.
```

## 11. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
Expanded scope: map all registered canonical skills into one unified typed relationship graph.
```

## 12. plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/scripts/search-core/ARCHITECTURE.md)

```text
 Obsidian GUI behavior has not been tested. Semantic routing pilot:6/8first,8/8topfive,4/4negative abstentions,2/4extensions. No global optimality, generalized calibration or completed-task claim.

```

## 13. plugins/knowledge/skills/skill-graph/references/route-planning.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/skill-graph/references/route-planning.md)

```text
The initial twelve-task synthetic pilot put all eight expected primary skills in the semantic top five and abstained on four ordinary no-skill controls. It selected six expected primaries first and found only two of four requested extensions. These are development observations, not general calibration or successful task execution. Lexical routing performed worse. Agent verification and separate capability queries remain necessary.


```

## 14. plugins/knowledge/skills/source-insights/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/skills/source-insights/ARCHITECTURE.md)

```text
## 12. In-flight work
None. One source-insights skill and knowledge/sources library serve all supported
source types. Harness instruction pointers and skill links use these canonical paths.
```

## 15. plugins/knowledge/tools/insights/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/insights/ARCHITECTURE.md)

```text
## 12. In-flight work
Standalone consumer; canonical library schemas remain unchanged.


```

## 16. plugins/knowledge/tools/bkd/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/ARCHITECTURE.md)

```text
`database/bookmarkdrop.sql` is an administrator-reviewed PostgreSQL 16+ migration, activated on rsnair.tech production on 2026-10-11 after isolated Neon branch verification. Activation preserved all 3,336 existing public bookmark rows. The additional blog payload whitelist was separately approved and activated on 2026-10-11 by the coordinated connector chat after isolated branch and rollback/reapply checks. `database/blog-kind-upgrade.sql` and `blog-kind-rollback.sql` guard the exact function fingerprint; isolated branch checks do not establish a full restricted-role regression pass.
```

## 17. plugins/knowledge/tools/bkd/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/ARCHITECTURE.md)

```text
 Winnow may be added as an explicitly enabled local decision helper later; it is not a runtime dependency.
```

## 18. plugins/knowledge/tools/bkd/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/ARCHITECTURE.md)

```text
Verification evidence and remaining gaps are in docs/verification.md.
```

## 19. plugins/knowledge/tools/bkd/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/ARCHITECTURE.md)

```text
See docs/knowledge-integration.md for exact fields and bounds.
```

## 20. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
Both binaries are in `target/release/`. This release targets macOS.
```

## 21. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
See [the record contract and checks](docs/knowledge-integration.md) and
[the composable workflow](docs/workflow.md). The former implicit bridge and its
configuration flags have been removed rather than retained as aliases.
```

## 22. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
See [the record contract](docs/knowledge-integration.md) for the piped recipe,
coverage bounds and changed-pin behavior.
```

## 23. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
No new UI framework or resident service is installed.
```

## 24. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
 Winnow-12B is not enabled or auto-started.
```

## 25. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
See [ARCHITECTURE.md](ARCHITECTURE.md) for boundaries and [verification](docs/verification.md) for evidence and unverified behavior.
```

## 26. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
The user confirmed that Safari drag sends no input in installed WezTerm 20240203 on macOS. Its native drop handler accepts file paths, not Safari URL payloads. Copy and paste the URL instead; `?` shows keys and this limitation. The HTML viewer is retained alongside the TUI for browser capture and reading.
```

## 27. plugins/knowledge/tools/bkd/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/bkd/README.md)

```text
See [the Unix composition audit](docs/unix-composition.md) and the external `examples/compose-search.zsh` demonstration. The existing combined-search subprocess bridge remains pending replacement with explicit streams.
```

## 28. plugins/knowledge/tools/distiller/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/distiller/ARCHITECTURE.md)

```text
- Device delivery, SSH configuration and personal credential-manager wrappers are
  excluded from this portable source package. Extraction and conversion stand alone.
```

## 29. plugins/knowledge/tools/distiller/ARCHITECTURE.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/distiller/ARCHITECTURE.md)

```text
 Distiller does not invoke bookmark discovery or SSH delivery.
```

## 30. plugins/knowledge/tools/distiller/README.md

[Original document](https://github.com/cercova-studios/10x-swe/blob/e66b09a02a0c09d067effbaf6579e318622b1927/plugins/knowledge/tools/distiller/README.md)

```text
This supersedes the initial Gemma cloud pilot. 
```

## plugins/knowledge/tools/bkd/ARCHITECTURE.md

```text
Eligible metadata is still scanned per query; larger-library performance is unverified.
```

## plugins/knowledge/tools/bkd/ARCHITECTURE.md

```text
Metadata/vector loading currently materializes the bounded library in memory; whole-library RSS at production scale is unverified.
```

## plugins/knowledge/tools/bkd/README.md

```text
See [retrieval checks](docs/retrieval.md) for the benchmark and limits.
```

## plugins/knowledge/skills/skill-graph/references/remote-loading.md

```text
Remote search uses the public skills.sh endpoint employed by its official CLI; the authenticated v1 API is not supported.
```

## Earlier platform notes

```text
# Platform support

The source bootstrap targets macOS and Linux. Hosted acceptance covers macOS arm64 and Linux x86_64. WSL follows the Linux path but has not been separately exercised. Native Windows is unsupported by the current installer; this is an implementation and verification limit, not a restriction imposed by independent tools or JSONL pipes.

## Why native Windows needs work

- The bootstrap imports `fcntl` and uses `flock` for installation locking.
- `knowledge` is a POSIX shell entrypoint; activation produces `env.sh`.
- Command entrypoints are executable symlinks to a Python shebang launcher.
- Python runtime and compiled executable paths assume Unix layout (`bin/python`, executables without `.exe`).
- CI uses Bash and has only Linux/macOS jobs.

See the current [bootstrap](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/bootstrap.py), [launcher](https://github.com/cercova-studios/10x-swe/blob/main/plugins/knowledge/launch.py), and [CI](https://github.com/cercova-studios/10x-swe/blob/main/.github/workflows/portable.yml).

Native support would require platform-specific locking and launchers, runtime/executable path handling, shell-appropriate activation, and Windows acceptance for setup/retries, intake, pipes and review recovery. Removing the OS guard alone is insufficient. Individual tool compatibility needs its own verification; it is not established by the package's Linux/macOS results.

```

## Earlier distiller fidelity checks

```text
Regression source: PurpleSyringa's [Vectorized clz and ctz](https://purplesyringa.moe/blog/vectorized-clz-and-ctz/),
frozen in tests/fixtures/vectorized-clz-and-ctz.html on 2026-10-12.
The CLI comparison specification is [distiller-xberg-fidelity](../../experiments/specs/distiller-xberg-quoted-fidelity/README.md).

```
