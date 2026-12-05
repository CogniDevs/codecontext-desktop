# AGENTS.md — codecontext-desktop

## Overview
Cross-platform standalone desktop application for CodeContext built in Rust (`edition = "2021"`). Combines a native window (`tao` + `wry` webview), an embedded loopback `axum` HTTP server, embedded frontend assets (`dist_ui` via `rust-embed`), and `codecontext_core` (path dependency `../codecontext-core`).

## Repository Layout
- `src/main.rs` — window creation (`tao`), webview setup (`wry`), and ephemeral loopback port binding (`127.0.0.1:0`).
- `src/server.rs` — `axum` router, API endpoints wrapping `codecontext_core`, and static asset serving.
- `src/config.rs` — settings, rules, and prompts persistence (`resources/default_*.json`).
- `src/git.rs` — git repository inspection and diff/status helpers.
- `dist_ui/` — prebuilt frontend bundle from `codecontext-web`.
- `resources/` — default JSON configs (`comment_rules.json`, `default_prompts.json`, `default_rules.json`, `default_settings.json`).

## Commands
- Check build: `cargo check`
- Run tests: `cargo test`
- Release build: `cargo build --release`

## Engineering Rules
- **Cross-platform webview**: Maintain both Windows (`winres`, WebView2) and Linux (`default_vbox` / `build_gtk`, WebKit2GTK) code paths in `src/main.rs`.
- **Loopback security**: Keep the embedded `axum` server bound strictly to `127.0.0.1` on an ephemeral port.
- **Asset sync**: Treat `dist_ui/` as a build artifact synced from `codecontext-web` production builds; avoid manual edits inside `dist_ui/`.
- **Commit discipline**: English Conventional Commits (`feat(scope): ...`, `fix(scope): ...`, `docs(scope): ...`). Zero emojis in commits, code, and docs.

## Tooling & MCP
- **CLI-first**: Verify changes with `cargo check` and `cargo test`.
- **Proactive MCP offer**: For `tao`, `wry`, `axum`, or `rust-embed` APIs, use `Context7` if connected or proactively offer connecting it. For live webview/UI issues on the loopback server, proactively offer Playwright / Chrome DevTools MCP (or a built-in browser agent) instead of blind guessing.
