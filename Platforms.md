# Platform support

The source bootstrap targets macOS and Linux. Hosted acceptance covers macOS arm64 and Linux x86_64. WSL follows the Linux path but has not been separately exercised. Native Windows is unsupported by the current installer; this is an implementation and verification limit, not a restriction imposed by independent tools or JSONL pipes.

## Why native Windows needs work

- The bootstrap imports `fcntl` and uses `flock` for installation locking.
- `knowledge` is a POSIX shell entrypoint; activation produces `env.sh`.
- Command entrypoints are executable symlinks to a Python shebang launcher.
- Python runtime and compiled executable paths assume Unix layout (`bin/python`, executables without `.exe`).
- CI uses Bash and has only Linux/macOS jobs.

See the current [bootstrap](https://github.com/cercova-studios/terminal-agent-plugins/blob/main/plugins/knowledge/bootstrap.py), [launcher](https://github.com/cercova-studios/terminal-agent-plugins/blob/main/plugins/knowledge/launch.py), and [CI](https://github.com/cercova-studios/terminal-agent-plugins/blob/main/.github/workflows/portable.yml).

Native support would require platform-specific locking and launchers, runtime/executable path handling, shell-appropriate activation, and Windows acceptance for setup/retries, intake, pipes and review recovery. Removing the OS guard alone is insufficient. Individual tool compatibility needs its own verification; it is not established by the package's Linux/macOS results.
