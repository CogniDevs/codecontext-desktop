---
name: desktop-sync
description: Checklist for codecontext-desktop changes covering dist_ui sync, 127.0.0.1 loopback security, and Windows/Linux webview parity.
---

# Desktop Parity & Asset Sync

1. **Loopback isolation**: Verify the embedded `axum` server in `src/main.rs` binds strictly to `127.0.0.1` on an ephemeral port (`:0`).
2. **Cross-platform webview**: Keep both Windows (`winres`, WebView2) and Linux (`default_vbox` / `build_gtk`, WebKit2GTK) paths intact in `src/main.rs`.
3. **UI asset sync**: Never hand-edit `dist_ui/`; rebuild `codecontext-web` (`npm run build`) and copy its production output cleanly.
4. **Verification**: Run `cargo check` and `cargo test` after any Rust or `resources/` change.
