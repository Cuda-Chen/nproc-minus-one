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
- **MSVC** (`cl`, `cl.exe`): pass `/MP<J>` (or `-MP<J>` in POSIX shells on Windows).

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

## MSVC `cl.exe` (`/MP` / `-MP`)

| Original command | Required behavior |
| :--- | :--- |
| Multi-file `cl <opts> a.c b.c` / `cl *.cpp` (no `/MP`) | Add `/MP<J>` before `/link` (e.g. `cl /MP7 /c a.c b.c`) |
| Unbounded `cl /MP ...` or `cl -MP ...` (no number) | Replace with `/MP<J>` (or `-MP<J>`) |
| `cl /MP<K>` / `cl -MP<K>` where `K >= N` | Cap to `/MP<J>` (or `-MP<J>`) |
| `cl /MP<K>` where `1 <= K <= N - 1` (e.g. `cl /MP1`) | Keep as-is |
| `cl /MP0` / `cl -MP0` (invalid; valid range `1..65536`) | Replace with `/MP1` (or `/MP<J>` for parallel builds) |
| Single-file `cl foo.c` (no `/MP`) or non-compile (`cl /?`) | Keep as-is |

- **Syntax & placement:** Case-sensitive uppercase `MP`, attached with no space (`/MP7`, never `/MP 7`), and placed **before `/link`** (arguments after `/link` go to `link.exe`).
- **Incompatible flags/features:** Do not add `/MP<J>` alongside `/Gm`, `/Yc`, `/showIncludes`, `/E`, or `/EP` (emits warning `D9030` and ignores `/MP`) or `#import` (error `C2813`). If `/MP` fails due to `#import` or shared output conflicts, retrying without `/MP` (or with `/MP1`) is allowed.
- **POSIX shells on Windows:** Use `-MP<J>` in Git Bash / MSYS2 / Cygwin / WSL so MSYS path conversion does not rewrite `/MP<J>` into a Windows path.
- **Avoid nested oversubscription:** Do not add `/MP<J>` to per-file `cl.exe` calls already parallelized by an outer build driver (`make -j<J>`, `ninja`, `msbuild /m`). If setting the `CL` environment variable with `/MP`, cap it to `/MP<J>`.

## Usage Pattern

Query `N` once per host/session, compute `J = max(1, N - 1)`, and pass `-j<J>` on every GNU Make invocation (e.g. `make -j7 all`) or `/MP<J>` on every multi-file `cl.exe` invocation (e.g. `cl /MP7 /c a.c b.c`). Alternatively, use the OS-specific inline command below.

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
  $j = [Math]::Max(1, [Environment]::ProcessorCount - 1); cl "/MP$j" <args>
  ```

### Windows — CMD (`cmd.exe`)

- **Detect `N` (preferred):** `echo %NUMBER_OF_PROCESSORS%`, compute `J = max(1, N - 1)`, then run `make -j<J> <targets>` or `cl /MP<J> <args>`.
- **Inline:**
  ```cmd
  cmd /v:on /c "set /a J=%NUMBER_OF_PROCESSORS%-1 >nul & (if !J! LSS 1 set J=1) & make -j!J! <targets>"
  cmd /v:on /c "set /a J=%NUMBER_OF_PROCESSORS%-1 >nul & (if !J! LSS 1 set J=1) & cl /MP!J! <args>"
  ```

### Windows — Git Bash / MSYS2 / Cygwin / WSL

- **Detect `N`:** `nproc` (fallback: `echo "${NUMBER_OF_PROCESSORS:-2}"`)
- **Inline:**
  ```sh
  n=$(nproc 2>/dev/null || echo "${NUMBER_OF_PROCESSORS:-2}"); make -j$((n > 1 ? n - 1 : 1)) <targets>
  n=$(nproc 2>/dev/null || echo "${NUMBER_OF_PROCESSORS:-2}"); cl -MP$((n > 1 ? n - 1 : 1)) <args>
  ```
  *(When invoking Windows MSVC from WSL, use `cl.exe`.)*
