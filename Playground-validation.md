# Recoverable playground validation

For setup and commands, use the [human and agent guide](https://github.com/cercova-studios/10x-swe/blob/main/playgrounds/README.md).
This page records implementation evidence, recovery experiments and coverage limits.

## Published implementation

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
