---
name: nproc-minus-one
description: >-
  Always use before running GNU Make (make, gmake, mingw32-make, make.exe) or
  any Makefile target (all, build, test, check, install) on Linux, macOS, or
  Windows. Sets parallelism to logical processor count minus one
  (max(1, nproc - 1), e.g. make -j7 on an 8-core host) to avoid starving or
  crashing the host.
---

# GNU Make with `nproc - 1`

Always run GNU Make (`make`, `gmake`, `mingw32-make`, `make.exe`) with at most
`J = max(1, N - 1)` parallel jobs, where `N` is the host's logical CPU count.
Never pass `-j0` (clamp to `1` on single-core hosts).

Does not apply to non-GNU Make tools such as Microsoft `nmake`.

## `-j` / `--jobs` Rules

| Original command | Required behavior |
| :--- | :--- |
| Bare `make` / `make <targets>` (no `-j`) | Add `-j<J>` (e.g. `make -j7 all`) |
| Unlimited `make -j` or `make --jobs` (no number) | Replace with `-j<J>` |
| `make -jK` / `make --jobs=K` where `K >= N` (or `-j$(nproc)`) | Cap to `-j<J>` |
| `make -jK` where `1 <= K <= N - 1` (e.g. `make -j1` for debugging) | Keep as-is |
| `make -j0` (invalid in GNU Make) | Replace with `-j1` (or `-j<J>` for parallel builds) |

- Prefer the attached form `-j<J>` (not `-j <J>`) to avoid GNU Make argument parsing ambiguities with targets.
- If a parallel `make -j<J>` fails due to missing dependencies in a non-parallel-safe Makefile, retrying with `make -j1` is allowed.

## Usage Pattern

Query `N` once per host/session, compute `J = max(1, N - 1)`, and pass `-j<J>` directly on every GNU Make invocation (e.g. `make -j7 all`). Alternatively, use the OS-specific inline command below.

Replace `make` with `gmake` or `mingw32-make` when invoking those binaries.

### Linux (`sh` / `bash` / `zsh`, GNU coreutils & BusyBox)

- **Detect `N`:** `nproc` (fallback: `getconf _NPROCESSORS_ONLN`)
- **Inline:**
  ```sh
  n=$(nproc); make -j$((n > 1 ? n - 1 : 1)) <targets>
  ```

### macOS (`zsh` / `bash` / `sh`)

- **Detect `N`:** `sysctl -n hw.ncpu`
- **Inline:**
  ```sh
  n=$(sysctl -n hw.ncpu); make -j$((n > 1 ? n - 1 : 1)) <targets>
  ```

### Windows — PowerShell (`pwsh` / Windows PowerShell 5.1)

- **Detect `N`:** `[Environment]::ProcessorCount`
- **Inline:**
  ```powershell
  $j = [Math]::Max(1, [Environment]::ProcessorCount - 1); make "-j$j" <targets>
  ```

### Windows — CMD (`cmd.exe`)

- **Detect `N` (preferred):** `echo %NUMBER_OF_PROCESSORS%`, compute `J = max(1, N - 1)`, then run `make -j<J> <targets>`.
- **Inline:**
  ```cmd
  cmd /v:on /c "set /a J=%NUMBER_OF_PROCESSORS%-1 >nul & (if !J! LSS 1 set J=1) & make -j!J! <targets>"
  ```

### Windows — Git Bash / MSYS2 / Cygwin / WSL

- **Detect `N`:** `nproc` (fallback: `echo "${NUMBER_OF_PROCESSORS:-2}"`)
- **Inline:**
  ```sh
  n=$(nproc 2>/dev/null || echo "${NUMBER_OF_PROCESSORS:-2}"); make -j$((n > 1 ? n - 1 : 1)) <targets>
  ```
