# Recoverable playground validation

For setup and commands, use the [human and agent guide](https://github.com/cercova-studios/10x-swe/blob/main/playgrounds/README.md).
This page records implementation evidence, recovery experiments and coverage limits.

## Microsandbox replacement (2026-10-19)

The replacement uses Microsandbox 0.7.8. [Commit 12441d8](https://github.com/cercova-studios/10x-swe/commit/12441d84a8a292fcc94f47bc98877cbefd9b52e2)
publishes it on `main`. The native microVM results below were collected on macOS
27.0.1, Apple Silicon, before rebasing onto the newer marketplace changes.
The integrated tree passed 129 local host tests, distribution hygiene, generated
adapter checks and plugin validation. Hosted checks cover the published commit
separately from the native microVM experiments.

The host installer verifies the release archive against `playgrounds/runtime.json`,
installs the binary and kernel library privately, and records individual file
hashes. First installation, repeat verification and the normal host doctor command
passed. The pinned public OCI image also downloaded with an empty home and Docker
configuration. Local execution selects the local backend and a separate client
home/configuration; no account setup is part of this workflow.

The Nix lock and independent CLI sources remain unchanged. Setup uses strict hostname
rules with TLS inspection, stops the download-enabled guest, then cold-restores
its disk with deny-all networking before importing workspace data. The host mount
archive, leases, restore journal and publication review remain outside the guest.
Only explicitly requested shares are exported; the former runtime's required
writable primary share has been removed.

### Executed recovery checks

- A fresh public `playground up` completed Nix installation, locked environment
  construction, compilation of every knowledge tool, the stopped-disk handoff to
  an offline guest, and all guest readiness checks.
- The full host suite passed 51 tests. Source-distribution hygiene, shell syntax
  and whitespace checks passed. Installer tests reject a wrong archive hash and
  changed installed files; network-policy tests reject drift before starting a guest.
- The destructive guest acceptance test deleted the workspace, tool launchers,
  profile link and workflow state. Rewind restored Git staged/unstaged content,
  ignored/untracked files, executable mode, a relative link, committed SQLite WAL
  data and workflow state.
- The restored guest ran session-search → cited source-insights review,
  skill-search + bkd record search, and distiller → source-insights preparation.
  The destination insight library remained absent. Text, all-byte binary streams,
  literal argv and exit status passed through the microVM boundary.
- The final fresh environment passed the destructive guest test again, including
  direct TCP denial as both the ordinary guest user and guest root.
- A second runtime with an initially empty image cache restored the exported
  checkpoint offline. The source VM and cached base image were not needed.
- Real read-only mounts resisted ordinary, root and root-remount writes. An
  external reference symlink did not expose an unselected host file. A hardlink
  could not cross the read-only/writable grant boundary.
- The guest deleted two writable host trees and guest data, then introduced an
  escaping symlink and FIFO. One rewind restored host contents/metadata, Git
  staging, committed SQLite WAL data and guest files.
- Terminating the host process between directory renames left one mount replaced
  and one missing. Execution refused the pending restore. Explicit `recover`
  restored every original tree and the exact previous active VM identity.
- Guest and mount review packets remained `pending-human-review`; the launcher
  performed no publication. Completed test VMs were removed and review/checkpoint
  evidence was retained.

The final guest review archive has SHA-256
`b0b0ab35d5e88101a73bfa84c360810705e28a9fc783adedaaa985175cef436d`.
The mount review archive has SHA-256
`049621e57d059faa70a34e660472870f18ad9125351d786836255428c0f27e6b`.
Both remain pending review. The installed host runtime was retained; disposable
VMs and redundant runtime caches were removed. Publishing the implementation and
these validation notes does not publish the retained insight review packets.

### Runtime integration findings

Strict hostname rules reject opaque HTTPS. Bootstrap therefore enables TLS
inspection and uses the guest trust bundle for Nix downloads rather than relaxing
the allowlist. `--disk-only` applies to full snapshots; passing it for a cold
archive fails, so cold restores omit it. macOS Unix sockets require a short runtime
directory, independently of checkpoint storage. Reserved VM identities whose
creation failed are skipped when stopping existing owned writers.

State/checkpoint contracts use version 2 and reject the former runtime's state
without modifying it. Checkpoint restore does not invoke tools in a damaged guest.
The runtime remains beta. These tests establish the listed recovery behavior,
not a complete hypervisor or filesystem-broker security audit. Other host writers
must still pause during checkpoint, rewind and review. The native Linux runner
remains parked; no runner or native Linux VM was provisioned for this replacement.

### Hosted publication checks

[Playground host contracts](https://github.com/cercova-studios/10x-swe/actions/runs/39197963584)
passed on Linux and macOS at `12441d84a8a292fcc94f47bc98877cbefd9b52e2`.
Each platform ran all 39 playground tests and shell syntax checks. These are host
orchestration and filesystem checks; they do not start microVMs on the runners.

[Plugin validation and minimum Rust version](https://github.com/cercova-studios/10x-swe/actions/runs/39197967663)
also passed at the same commit: canonical manifests, generated adapters, skill
contracts, selector tests and locked builds with Rust 1.88.0.

[Portable knowledge tools](https://github.com/cercova-studios/10x-swe/actions/runs/39197965796)
passed on Linux and macOS at the same commit. Both jobs completed fresh and repeat
source setup, independent pipes, read-only intake, citation/review gates, distribution
and graph checks, EPUB prerequisites, Rust regressions, and Go tests/vet. Each
platform passed 148 Rust tests; three optional fixtures remained ignored as
configured and are not counted as passes. No CI failures required repair.
The native Linux microVM runner remains parked.

## Original published implementation

[Commit 02d15bf](https://github.com/cercova-studios/10x-swe/commit/02d15bfb85d9779688f8840fb0bd90d81d4509bc)
adds the independent host-side `playground` launcher, locked Nix environment,
explicit shares, cold checkpoints, staged host restoration and explicit recovery.
It includes human and agent startup instructions. The earlier absolute marketplace
symlink was replaced with a repository-relative link so source import works in a
fresh environment.

The host layer owns sandbox lifecycle. The knowledge bootstrap installs the same
independent tools inside the guest; their interfaces and stores remain separate.
Publication remains an explicit action outside this launcher.

## Hosted CI

| Run | Commit | Linux | macOS | Scope |
|---|---|---|---|---|
| [39091852096](https://github.com/cercova-studios/10x-swe/actions/runs/39091852096) | `02d15bf` | Passed | Passed | 34 playground host-contract tests per platform; shell syntax |
| [39091855134](https://github.com/cercova-studios/10x-swe/actions/runs/39091855134) | `02d15bf` | Passed | Passed | Source bootstrap, independent pipes, intake, review gates and native regressions |

The host-contract workflow runs real host filesystem tests and mocked runtime
orchestration. It does not start a microVM. The full source-bootstrap matrix
completed successfully on the published commit: fresh/repeated setup, independent
pipes, read-only skill intake, evidence review gates, distribution and graph
checks, 147 Rust tests per platform, and Go tests/vet.

Three Rust tests were ignored on each platform: an explicit inventory graph
fixture, the pinned local embedding model, and a disposable PostgreSQL publication
database. Those optional checks remain unverified; ignored cases are not passes.
No hosted CI repair was needed. The separate local PyYAML prerequisite was supplied
inside a task-owned validation environment.

## Local runtime and build

| Component | Tested input |
|---|---|
| Host | macOS arm64 |
| Sandbox runtime | Docker Sandboxes `v0.48.0` |
| Guest | Linux aarch64 |
| Base image | `docker.io/docker/sandbox-templates@sha256:1560168ac5fb9ce23d413c878349334c5845c07e264cd675d7867f0c78ad1761` |
| Nix | 2.31.2, upstream archive checksum verified |
| Nixpkgs | `fe13242281a67641c0102cdb1087f0ebe586c7df`, locked NAR hash |
| Guest tools observed | Python 3.12.15, Rust 1.98.1, Go 1.26.8, Pandoc 3.7.0.2, Dagu 2.19.2 |

A fresh guest compiled the seven knowledge commands using the pinned profile.
No host Nix or compiler installation was needed. The share tests reused that
SHA-verified built environment rather than recompiling the tools. Source inputs
were frozen into an archive before guest bootstrap.

The runtime started with an unconfigured host policy. The operator initialized
deny-by-default networking and disabled global SSH-agent forwarding. The launcher
checks these settings rather than changing shared host policy implicitly.
Package downloads were allowed during the trusted repository bootstrap, then
per-VM deny-all networking was applied before workspace commands.

## Acceptance results

After rebasing onto the latest shared-skill changes, all 46 root tests passed
locally in a task-owned Python environment with the repository's hash-locked
PyYAML 6.0.3. The initial attempt with system Python lacked PyYAML and failed;
it is not counted as a pass. Distribution hygiene and shell-example syntax
checks also passed. Workstation Python and installed knowledge stores were unchanged.

The deterministic host suite covered unsafe imports, root identity changes,
external hardlinks and symlinks, conflict leases, checksum validation before
mutation, command argv/stdin/stdout/exit status, failed readiness, locks and owned
resource cleanup. macOS and Linux archive tests restored ACLs, xattrs, executable
modes, group ownership and internal links. Checkpoint tests assert that every
owned guest stops before writable contents are read.

Real microVM acceptance on macOS exercised:

1. Fresh setup and working entrypoints for `skill-search`, `session-search`, `bkd`,
   `distiller`, `insights`, `source-insights` and `knowledge-intake`.
2. Rejection of access to an unselected host sentinel, host SSH identities,
   public egress and host-network requests.
3. Readable reference files with failed writes as the guest user, guest root,
   and root after remounting. A hardlink could not cross the reference/writable
   grants. Only declared host-share paths and modes passed boundary admission.
4. Guest edits appearing immediately in two selected writable host directories.
   Fixtures included staged/unstaged Git data, ignored/untracked files, executable
   permissions, a relative symlink and committed data in a live SQLite WAL.
5. A checkpoint with the guest stopped and separately hash-bound host archives.
6. Deletion of both host trees' contents and private guest files, plus insertion
   of uncheckpointed files, an escaping symlink and a FIFO.
7. One rewind restoring both host trees and the guest files. Git staging, file
   metadata, ignored/untracked files, SQLite contents and integrity checks matched
   the saved state. Read-only references stayed unchanged.
8. Review producing an unextracted guest archive and writable host archives,
   each bound to inventories and SHA-256 hashes. The publication state remained
   `pending-human-review`.

The earlier tool-recovery test also deleted installed guest tool paths and
workflow state. Archive restore recovered those tools and stores. After deleting
the original VMs and cached saved image, loading only the retained checkpoint
archive still recovered working files, database contents and a tool command.

## Pipes and publication boundaries

The restored environment completed these independent producer/consumer workflows:

- Session export into source-insights preparation and citation-checked review.
- Skill-search and session records into combined `bkd` retrieval.
- Distiller stdin extraction into source-insights article preparation.

The synthetic fixture's destination insight library remained absent. Literal
shell metacharacters remained argv data, ordinary stdin/stdout crossed the VM
boundary, and a child exit status of 23 was preserved. No tool needed a direct
dependency on another tool's library or storage implementation.

## Abrupt host restore recovery

A separate host process stopped the owned guests, staged saved host trees, moved
the primary directory to its backup and installed its restored copy, then moved
a second root into its backup. It exited immediately with status 17 before
installing that root's replacement. No exception or `finally` cleanup ran.

The normal command path refused to execute while the journal was pending.
Explicit `recover` stopped every remaining owned VM, restored all original host
trees and the previous active identity, and preserved the candidate/staged data
for inspection. The original mount identities and complete tree fingerprints
matched their pre-operation values. A subsequent guest command succeeded.

The full combined acceptance runner includes this fault test. Recovery does not
replay the failed guest command or infer success from an accepted operation.

## Repairs found during validation

- The source import found a machine-specific absolute marketplace symlink.
  The package now uses a relative link.
- Control-plane runtime commands consumed pipeline stdin. They now use
  disconnected stdin; only guest command execution inherits the stream.
- A copied private archive arrived root-owned in the guest. The import explicitly
  grants the guest user ownership before extraction.
- Implicit SSH forwarding needed a host setting check in addition to removing
  the host socket environment variable.
- Idle runtime shutdown interfered with a long image save. Detached keep-alive
  preserves availability between operations; checkpoint still stops writers.
- A test's ordinary read-only remount also made sibling shares read-only. The
  root-remount probe now restores only that mount's bind flag. Actual reference
  write protection held throughout the experiment.
- Restoring host archives without original ownership could lose group metadata.
  Writable grants now require ownership the host user can restore; native
  extraction preserves and verifies group ownership.
- Reading mount contents before stopping guests could race active writers.
  Checkpoint admission validates roots first and reads contents after all owned
  guests stop. A regression checks that ordering.

## SPACE research applied

- [Architecture](https://github.com/perplexityai/SPACE/blob/main/docs/architecture.md):
  separate lifecycle, command and persistence lifetimes. Record resource ownership
  before creation, check guest readiness before activation, and keep host recovery
  state independent of the caller's connection. Cold filesystem checkpoints remain
  distinct from RAM suspension and remote side effects.
- [Base snapshots](https://github.com/perplexityai/SPACE/blob/main/docs/base-snapshots.md):
  reuse a known immutable environment for repeated sandbox tests instead of
  repeating tool preparation.
- [Native API hardening](https://github.com/perplexityai/SPACE/blob/main/docs/native-api-hardening.md):
  verify restored data and execution identity after injected faults, on explicitly
  disposable resources. An operation being accepted is not a recovery pass.

These informed the local lifecycle design. SPACE's service and controller stack
was not introduced into the package.

## Reproduce

From the repository root, after the guide's one-time host setup:

```sh
python3 -m unittest discover -s tests -p 'test_playground*.py' -v
bash -n playground playgrounds/bootstrap.sh
./playground up disposable-test
python3 tests/playground_acceptance.py ~/.local/state/10x-swe/playgrounds disposable-test
```

Use only a disposable playground: the acceptance test deliberately deletes its
guest workspace and installed tool paths. It stops at publication review.

Reuse a completed checkpoint directory from that run to test explicit shares:

```sh
python3 tests/playground_mount_acceptance.py /absolute/checkpoint-directory /absolute/new-test-directory
```

The output directory must not exist. The runner creates its own reference and
writable directories, performs destructive rewind and abrupt-process recovery,
retains checkpoint/review evidence and removes its owned VMs. Other host writers
must stay paused during snapshot, restore and review.

Dispatch the hosted checks explicitly:

```sh
gh workflow run playground.yml --ref main --repo cercova-studios/10x-swe
gh workflow run portable.yml --ref main --repo cercova-studios/10x-swe
```

## Evidence retention and limits

The final synthetic workspace review SHA-256 was
`b119edb5cdc27957f622e3e0fde2f47501499b938c1e96bedba44b6b367d5954`.
The manifest also binds the writable host archives. Private review/checkpoint
archives remain local; they are not uploaded into this public wiki. Test VMs and
saved-image caches were removed, and the test-started daemon was stopped.

The original full guest archive was 1.76 GiB. Cold saves have substantial time and
storage costs; these results establish recovery behavior, not fast-start or
fast-checkpoint performance. Other host writers cannot be frozen by this launcher;
leases only exclude overlapping playgrounds in the same user state namespace.
Editors holding old file/directory handles must reopen after replacement.

Native Linux host microVM lifecycle, x86_64 guest setup, a live model-driven coding
session and sudden power-loss recovery remain unverified. Hosted filesystem tests
do not substitute for those checks. Remote pushes, database writes and other
external effects need their own recovery.
