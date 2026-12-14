# nproc-minus-one

An Agent Skill that instructs AI coding agents to run GNU Make (`make`, `gmake`, `mingw32-make`, `make.exe`) and MSVC (`cl`, `cl.exe`) with `max(1, nproc - 1)` parallel jobs/processes—e.g. `make -j7` or `cl /MP7` on an 8-core machine—to keep builds fast without starving or crashing the host.

> This project is sponsored by [OrcaRouter](https://www.orcarouter.ai/ref/ref_bfc2d5c08f45b7a5d455) —— one API, 200+ models, zero additional setting. It routes your prompts to the best-priced model. This project earns a 5% commission when you use our referral link, with no any extra cost to you.

## What It Enforces

- **Bare `make` / multi-file `cl`** → adds `-j<J>` / `/MP<J>` (or `-MP<J>` in POSIX shells on Windows) where `J = max(1, N - 1)`.
- **Unlimited `-j` / `--jobs`, bare `/MP`, or over-provisioned `-jK` / `/MP<K>` (`K >= N`)** → caps to `J`.
- **Explicit lower `-jK` / `/MP<K>` (`1 <= K <= N - 1`)** (e.g. `make -j1`, `cl /MP1`) → preserved as-is.
- **Single-core hosts (`N = 1`)** → clamps to `-j1` / `/MP1` (never invalid `-j0` / `/MP0`).
- **Untouched cases** → single-file `cl` (without `/MP`), incompatible `cl` options/features (`/Gm`, `/Yc`, `/showIncludes`, `/E`, `/EP`, `#import`), nested per-file `cl` under parallel build drivers, and non-GNU Make (e.g. Microsoft `nmake`).

## Supported Platforms

Zero helper scripts or external runtimes—uses OS-native commands directly. The skill uses progressive disclosure: `SKILL.md` keeps shared rules minimal and routes agents to read only the single matching `references/<os>.md` (`linux.md`, `macos.md`, or `windows.md`) for the active platform.

### GNU Make

| Platform / Shell | Command |
| :--- | :--- |
| **Linux** (`sh` / `bash` / `zsh`, GNU & BusyBox) | `n=$(nproc); make -j$((n > 1 ? n - 1 : 1)) <targets>` |
| **macOS** (`zsh` / `bash` / `sh`) | `n=$(sysctl -n hw.ncpu); make -j$((n > 1 ? n - 1 : 1)) <targets>` |
| **Windows — PowerShell** (`pwsh` / WinPS 5.1) | `$j = [Math]::Max(1, [Environment]::ProcessorCount - 1); make "-j$j" <targets>` |
| **Windows — CMD** (`cmd.exe`) | `cmd /v:on /c "set /a J=%NUMBER_OF_PROCESSORS%-1 >nul & (if !J! LSS 1 set J=1) & make -j!J! <targets>"` |
| **Windows — Git Bash / MSYS2 / Cygwin / WSL** | `n=$(nproc 2>/dev/null || echo "${NUMBER_OF_PROCESSORS:-2}"); make -j$((n > 1 ? n - 1 : 1)) <targets>` |

### MSVC `cl.exe` (Windows)

| Shell | Command |
| :--- | :--- |
| **PowerShell** (`pwsh` / WinPS 5.1) | `$j = [Math]::Max(1, [Environment]::ProcessorCount - 1); cl "/MP$j" <args>` |
| **CMD** (`cmd.exe`) | `cmd /v:on /c "set /a J=%NUMBER_OF_PROCESSORS%-1 >nul & (if !J! LSS 1 set J=1) & cl /MP!J! <args>"` |
| **Git Bash / MSYS2 / Cygwin / WSL** | `n=$(nproc 2>/dev/null || echo "${NUMBER_OF_PROCESSORS:-2}"); cl -MP$((n > 1 ? n - 1 : 1)) <args>` |

## Installation

Install with [`npx skills`](https://skills.sh/):

```sh
npx skills add Cuda-Chen/nproc-minus-one
```

Or copy/symlink `skills/nproc-minus-one` into your agent's skills directory:

- **Project-local (cross-agent):** `.agents/skills/nproc-minus-one`
- **Antigravity (global — App, CLI, & IDE):** `~/.gemini/config/skills/nproc-minus-one` (Antigravity CLI also reads `~/.gemini/skills/nproc-minus-one`)
- **Claude Code (global):** `~/.claude/skills/nproc-minus-one`

Or register the `skills/` directory in Antigravity without copying or symlinking via `skills.json`:

- **Project-local (`.agents/skills.json`):**
  ```json
  {
    "entries": [
      { "path": "skills" }
    ]
  }
  ```
- **Global (`~/.gemini/config/skills.json`):**
  ```json
  {
    "entries": [
      { "path": "/path/to/nproc-minus-one/skills" }
    ]
  }
  ```

In an active Antigravity CLI session, run `/skills reload` (or start a new session) to register `/nproc-minus-one`. Once loaded, you can invoke `/nproc-minus-one` explicitly (or `$nproc-minus-one` in Codex) or let the agent apply it automatically when running GNU Make or MSVC `cl.exe`.

## CI Verification

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) validates `SKILL.md` frontmatter, `references/*.md` links and platform scoping, and executes the documented job-count, 1-CPU clamp, GNU Make, and MSVC `cl.exe` commands on `ubuntu-latest`, `macos-latest`, and `windows-latest` (PowerShell, CMD, and Git Bash). Use **Run workflow** (`workflow_dispatch`) to target `all`, `linux`, `macos`, or `windows`.
