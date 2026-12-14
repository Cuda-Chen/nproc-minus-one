# macOS (`zsh` / `bash` / `sh`)

Query `N` once per host/session, compute `J = max(1, N - 1)`, and pass `-j<J>` on every GNU Make invocation (e.g. `make -j7 all`). Alternatively, use the inline command below. Replace `make` with `gmake` when invoking Homebrew GNU Make.

- **Detect `N`:** `sysctl -n hw.ncpu`
- **Inline:**
  ```sh
  n=$(sysctl -n hw.ncpu); make -j$((n > 1 ? n - 1 : 1)) <targets>
  ```
