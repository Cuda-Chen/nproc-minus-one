---
name: nproc-minus-one
description: >-
  Always use before running GNU Make (make, gmake, mingw32-make, make.exe),
  any Makefile target (all, build, test, check, install), or MSVC cl
  (cl, cl.exe) on Linux, macOS, or Windows. Sets parallelism to logical
  processor count minus one (max(1, nproc - 1), e.g. make -j7 or cl /MP7 on an
  8-core host) to avoid starving or crashing the host.
---

# GNU Make & MSVC `cl.exe` with `nproc - 1`

Always cap parallel build jobs/processes to `J = max(1, N - 1)`, where `N` is
the host's logical CPU count:

- **GNU Make** (`make`, `gmake`, `mingw32-make`, `make.exe`): pass `-j<J>`.
- **MSVC** (`cl`, `cl.exe` on Windows): pass `/MP<J>` (or `-MP<J>` in POSIX shells).

Never pass `-j0` or `/MP0` (clamp to `1` on single-core hosts). Does not apply
to tools without matching parallel flags such as Microsoft `nmake`.

## GNU Make (`-j` / `--jobs`)

| Original command | Required behavior |
| :--- | :--- |
| Bare `make` / `make <targets>` (no `-j`) | Add `-j<J>` (e.g. `make -j7 all`) |
| Unlimited `make -j` or `make --jobs` (no number) | Replace with `-j<J>` |
| `make -jK` / `make --jobs=K` where `K >= N` (or `-j$(nproc)`) | Cap to `-j<J>` |
| `make -jK` where `1 <= K <= N - 1` (e.g. `make -j1` for debugging) | Keep as-is |
| `make -j0` (invalid in GNU Make) | Replace with `-j1` (or `-j<J>` for parallel builds) |

- Prefer the attached form `-j<J>` (not `-j <J>`) to avoid GNU Make argument parsing ambiguities with targets.
- If a parallel `make -j<J>` fails due to missing dependencies in a non-parallel-safe Makefile, retrying with `make -j1` is allowed.

## Platform Instructions

Read **only** the single reference file matching the current platform (one file read; do not read the other platform files):

| Platform | Reference |
| :--- | :--- |
| **Linux** (`sh` / `bash` / `zsh`, GNU coreutils & BusyBox; or WSL running Linux `make`) | [references/linux.md](references/linux.md) |
| **macOS** (`zsh` / `bash` / `sh`) | [references/macos.md](references/macos.md) |
| **Windows** (PowerShell, CMD, Git Bash / MSYS2 / Cygwin; or WSL invoking Windows `cl.exe`) | [references/windows.md](references/windows.md) |
