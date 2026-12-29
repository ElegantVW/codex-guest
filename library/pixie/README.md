![Pixie hero](assets/hero/pixie.svg)

# Pixie — the helper ✨

A Rust familiar on your computer: pink bubbles, Tab runes, no cloud.
She can cover WhatsApp when you step away. Source-only —
`./build.sh install --house`.

```
git clone git@github.com:ElegantVW/pixie.git ~/pixie
cd ~/pixie && ./build.sh install --house
# models → ~/.local/share/pixie/models/*.gguf
```

Run build and development commands from the checkout root (the directory with
`Cargo.toml` and `src/`). If `~/pixie` already exists, inspect and preserve it;
do not clone into `~/pixie/pixie` to work around an existing directory.

Then: `menagerie status all` and `pixie "hello"`. Bare `pixie` opens the dashboard (threads, New, Options). Tab / Shift-Tab cycle Runes. **C-l** look hops to a local vision mouth. Use `pixie --contact <name>` for an isolated, contact-scoped WhatsApp session with private memory and confirmation-gated sends. Options **Auto** plus the Carreira' VIP row watch WhatsApp while the TUI is gone (`pixie --auto`); Auto shares Pixie's single Menagerie model server with the TUI. Self-chat goes directly to Pixie with owner-aware context. Pixie routes Chat, Deep, Build, and Plan through dedicated model slots; see the living plan for the model/context profile: [`docs/pixie.md`](docs/pixie.md).

## Look

![Pixie answering live](assets/screenshots/pixie-hello.png)
![Menagerie den](assets/screenshots/menagerie-tui.png)

## Apps + ports

| App | Port | Model profile |
|-----|------|----------------|
| pixie | 8080 | Per-rune slots; recommended profile in `docs/pixie.md` |
| magpie (external) | 8091 | qwen3-4b |
| imp | 8082 | qwen-coder first |
| kur (external) | 8081 | smollm2-360m |

## Layout

| Path | Role |
|------|------|
| `src/` | Rust pixie (TUI, tools, host card) |
| `scripts/pixie` | thin launcher |
| `bin/menagerie*` | control plane (Python/bash) |
| `bin/imp` `bin/ask` | art / one-shot helper |
| `config/pixie/` | spells + context pack |
| `docs/pixie.md` | living plan |

## Voice

Cute after competence. Errors: `pixie: <one sentence>` + `next: <one thing>`.

## What never goes in git

`*.gguf`, `*.so*`, `llama-server` binaries, session jsonl, `memory.md`, `menagerie.json`, credentials, client PII.

## License

MIT — see [LICENSE](LICENSE).
