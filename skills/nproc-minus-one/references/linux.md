# Linux (`sh` / `bash` / `zsh`, GNU coreutils & BusyBox)

Query `N` once per host/session, compute `J = max(1, N - 1)`, and pass `-j<J>` on every GNU Make invocation (e.g. `make -j7 all`). Alternatively, use the inline command below. Replace `make` with `gmake` when invoking `gmake`.

- **Detect `N`:** `nproc` (fallback: `getconf _NPROCESSORS_ONLN`)
- **Inline:**
  ```sh
  n=$(nproc); make -j$((n > 1 ? n - 1 : 1)) <targets>
  ```
