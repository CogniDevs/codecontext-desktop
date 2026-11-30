# ROADMAP — codecontext-desktop

## Near-Term
- **Token-Savings Ledger & Dashboard API**: Persist per-session and cumulative token-savings metrics in local SQLite (`dirs::data_local_dir()`) and expose `/api/savings` for the desktop UI.
- **Compact Output Format Support**: Expose the `codecontext-core` compact wire format option in server endpoints and clipboard export.
- **Blast-Radius & Dependency Graph Endpoint**: Surface `petgraph` dependency/impact data from `codecontext_core` to the frontend for interactive inspection.

## Mid-Term
- **Background Watch Mode (`notify`)**: Incrementally re-index active workspaces on filesystem changes to eliminate full rescans when switching files.
- **Local MCP Bridge**: Allow the running desktop instance to act as a local MCP endpoint (HTTP/SSE or stdio shim) sharing the same indexed workspace state.
- **Git Worktree Overlay Support**: Detect linked worktrees in `src/git.rs` and present unified diff/context views without duplicating full repository scans.
