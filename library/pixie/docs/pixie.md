# Pixie — local AI assistant

**Role:** Local AI familiar with tools (files, shell, house spells), fully offline. `pixie` / `pixie "…"`; llama-server on `127.0.0.1:8080` via `menagerie`.

**Status:** Rust engine (v0.3.24). Python `bin/pixie` retired. Menagerie / ask / imp stay Python in this pass.

## Current

- **Slash commands** (v0.3.22): typing `/` in the prompt opens a floating command menu above the prompt box — live-filtered as you type, Up/Down to select, Tab completes (arg commands leave a trailing space), Enter executes exact commands or completes. `/help`, `/model [name]` (Menagerie mouth-hop), `/rune <chat|deep|build|plan>`, `/sudo`, `/voice [on|off]`, `/compact`, `/sparkle`, `/verbose`, `/new`. Unknown commands stay local (never sent to the model). `/model`, `/rune`, `/new` refused in contact sessions.
- **v0.3.23 additions:** `/undo` reverts the last file write/edit (journal of local file tools; bash writes are not undoable). `/wish` paints an image through the chat `generate_image` path — everything after the command is the prompt. `/model <filter>` opens a popup of matching chat models — filter as you type, Up/Down, Tab completes, Enter selects and hops the mouth; bare `/model` still cycles.
- **v0.3.24 additions:** title bar shows `~{used}/{ceiling} tok` beside the context meter. `/plan [view|drop|build]` views, drops, or approves the session plan (Build works the plan step by step). `/image [name]` picks the image generator for `/wish`/`generate_image` from menagerie's `kind: image` models. `/auto [model]` selects the shared model used by the TUI and WhatsApp Auto; no-arg forms cycle the picker.
- **Qwen-Image 2.1 Turbo** (v0.3.26) paints via `--diffusion-model` + Qwen3-VL text encoder (`--llm`) + separate VAE, 8 steps at CFG 1 with the checkpoint's sigma schedule and `--diffusion-fa`. Companion weights live on the model's menagerie entry as `llm`/`vae` keys. Verified ~158 s per 1024² on the house GPU through the normal hop. Text encoders and `mmproj` files stay out of the `/model` and `/image` lists.

## Current

- Engine: Rust ELF `~/.local/lib/faeos/pixie`, thin launcher `~/bin/pixie`. Build: `./build.sh install --house`.
- Recommended model routing (current house profile): Chat, Deep, and Build use CogniCore Qwen3.5-4B at 16K/32K/65K context; Plan uses Qwen3-4B at 16K. Smoke tests passed for Chat, Deep fetch, Build file-read, Plan `write_plan`, and OpenCode file-write plus `cargo test`. CogniCore was faster on short Chat/OpenCode replies; the official Unsloth Qwen3.5-4B GGUF also passed coding tests and remains available as an alternative. The Unsloth 9B GGUF is registered for evaluation, not a default: its OpenCode coding smoke test exceeded 300 seconds with CPU KV. OpenCode's default local provider shares Pixie's `127.0.0.1:8080` endpoint and is configured for the current Chat model's 16K context and 4K output.
- Menagerie keeps one GPU tenant on Vulkan (`-ngl 99`). Models up to 4 GB normally use GPU-resident KV cache; the measured Huihui Qwen3 8B Q4 model (5,027,780,576 bytes) is a narrowly scoped exception tested with q8 KV at 16K context. Larger or unmeasurable models—including the 30B—keep KV in system RAM with `--no-kv-offload` to protect VRAM. Keep per-rune context bounded so long histories do not make ordinary turns slow.
- Bare `pixie` holds the house-star splash until `menagerie ensure pixie` succeeds, then the persistent harness: left-side chat history/New/Options/Inbox, center conversation and prompt, and bottom Inbox/Mail/chat/resource/throughput baseboard. **F2** opens Chats, **F3** Inbox, **F4** Options, **C-n** starts a New Chat, and **C-s** still opens the session list. File navigation is **C-p** / **C-S-n** (previous/next). Switching chats or starting a new one cancels the active turn, invalidates its generation, and drops late UI events unless both their session and generation match. Options checks WhatsApp link status when opened and shows only a short-lived result for an action there, rather than reusing the global status line. Session titles are generated locally from the first user prompt, with sensitive-looking requests labeled generically; private requests receive a generic dashboard preview too. No model is called to name a session. `r` rename, `d` delete. Esc on an empty prompt returns home; **C-q** quits. `pixie --new` / `-n` and `--resume [id]` skip the home screen after wake. The title-bar meter and automatic compaction threshold (70%) follow the active rune's context; Build now compacts at about 46K estimated history tokens in its 64K window. Compaction uses a recap capped at 2,048 tokens and retains recent turns. New assistant bubbles show end-to-end turn duration. The baseboard shows prompt/input and decode token rates when server usage is available; `~` marks client-timed estimates when the server supplies token counts but not phase timings. Without token usage, rates are reported unavailable rather than guessing token counts. Older saved messages have no recorded duration or throughput.
- Rune model hops use the named chat/deep/code/llm slots on one GPU tenant. **Sudo** is a sitting: RAM secret or a live ticket, never written to disk. Confirm still gates `execute_bash`, mail/WhatsApp writes, and `generate_image`. Path gate stays for file tools.
- Chat `check_mail` / `check_whatsapp` rows carry `date` and `age`. Quiet bubbles are human titles (`mail`, `whatsapp`, `forge`) with green/red borders. Host card carries `now:`. Chat `check_whatsapp` never `wacli sync --follow`. Options **Auto** plus local priority rows start user unit `pixie-auto.service` (`pixie --auto`); quitting the TUI leaves it running. DMs only. Auto shares Pixie's single Menagerie model server and active model with the TUI; `/auto [model]` changes that shared model. There is no separate `pixie-auto` inference server. With the current llama-server `--parallel 1` setting, TUI and WhatsApp requests share the endpoint but are served one inference slot at a time (queued/serialized, not decoded simultaneously). On explicit PT/EN current/research triggers Auto performs a bounded public web search; the model may also request only read-only web/wiki/Crossref research. Follow-up research is capped at four tool calls per turn. Message-derived public queries are capped and redact email-like and phone-like tokens; use Auto only if you accept that non-sensitive query text goes to public providers. Priority-chat, away-chat, and Message-yourself Pixie use this research flow. Auto has one enabled VIP: Carreira', configured in `~/.config/pixie/auto-contacts.toml` with a dedicated session and optional persona overlay. Rodas/shop routing and the three-choice WhatsApp menus have been retired; Rodas is only answered when general Auto is enabled. Hallucinated non-research tool JSON is blocked. Inbound files: Pixie says she cannot view them yet, then continues. Voice-note transcripts run on CPU when a whisper model is already on disk. FromMe that matches a recent echo is dropped so Message yourself cannot loop.
- WhatsApp Inbox: owner-directed PT/EN messages are captured by the harness before model reply, stored privately at `~/.local/share/pixie/inbox.json`, shown as unread in the TUI, and optionally announced by a fixed Goblin email notice plus a generic Jana popup. The popup can open Inbox on click. Inbox read state changes only on explicit open/mark-read; archive/delete retain or remove the record locally. Chat tool `check_inbox` combines unread Pixie WhatsApp items with Goblin's local unread mail cache without syncing mail.
- Auto **Message yourself**: `FromMe` in the linked account's own chat is kept while the unit runs, even if general Auto is off. It now goes directly to Pixie, whose private self-chat prompt identifies Gil (Evenweaker) as her creator/admin without requiring her to announce or flatter him. `FromMe` to anyone else is skipped. Auto records send ids and recent echoes so its own replies cannot loop. Prove the filter with `pixie --self-test` (no WhatsApp).
- `generate_image` hops the GPU and calls sd-cli the way Imp does: GGUF + prompt + size + steps + cfg + seed. SDXL 1024 / 20 / cfg 7. No extra CLIP/VAE/rng/offload flags. Confirm names the braid, the hop, and the folder. The chat paints the PNG with kitty graphics (half-blocks on a plain TTY).
- **C-u** clips a file via Spellbook `--pick`. Paste a home path to clip. Images auto-`look` (GPU hop to the VL 7B + mmproj, then Chat 8B). UTF-8 text is excerpted. PDF and other kinds stay honest stubs.
- File tools canonicalize the home directory and the nearest existing path ancestor before authorizing a target, so a new file under an external symlink is refused. The gate fails closed if `HOME` is missing or relative.
- Build file tools have distinct contracts: `create_file` creates a missing text file and fails if it exists; `edit_file` replaces one exact, unique `old_string` in an existing text file; `replace_file` replaces the full contents of an existing text file and always requires explicit approval. None append. Existing-file edits and replacements show a diff and can be undone with `/undo`. Directory targets, binary content, ambiguous edits, and stale file snapshots fail explicitly without overwriting the target. Legacy `write_local_file` and `edit_local_file` calls remain accepted for saved sessions, but are not exposed to Build models.
- Approval policy: public web research runs without a prompt; its query/URL is still shown in verbose tool output, and message-derived queries may be sent to public providers. New file creation is automatic; replacing an existing file or applying a targeted edit still requires approval. In `off`, Pixie also asks before durable memory/plan changes, image generation, and inbox/mail/WhatsApp state changes. `/approve all` auto-approves those non-destructive actions, but never arbitrary shell, existing-file overwrite/edit or delete, outbound WhatsApp/email, mail trash, inbox deletion, remote image upload, or systemd restart. `/approve bash` and `/approve dark` retain their existing shell-specific behavior; dark still requires the sudo password. Raw `wacli` and `goblin` house spells are disabled in favor of the dedicated integration tools.
- `pixie --yes` is an explicit one-shot override that approves every tool action without a per-action prompt; use the interactive TUI when reviewing each operation matters.
- In the TUI, `/approve all` skips non-destructive prompts while preserving hard confirmation gates; `/approve bash` auto-approves non-sudo shell calls and `/approve dark` auto-approves shell calls (sudo still requires privilege authorization). `/approve off` reviews soft-gated actions and shell commands. Shell modes do not bypass file overwrite/delete, external send, remote-image, or service-restart gates.
- Tool activity cards show a concise action while running and include elapsed time when complete. With **Verbose** enabled, tool cards include the bounded result payload (up to 8,000 characters) as well as the routing summary. File cards preserve bounded read previews and edit diffs across session resume; `/undo` only covers the latest local file-tool write/edit from the current run (shell writes are not journaled).
- Shell commands run in their own process group. Timeout and cancellation stop the group; the group is also closed after its leader exits so orphaned descendants cannot hold session output open.
- Preferences and session metadata are replaced atomically. Invalid preference JSON prevents startup with a clear error, and memory/session persistence failures are reported. Memory and plan-cache writes refuse symlinked path components and plan IDs that could escape the cache directory. LLM checks and requests reject malformed `PIXIE_LLM_HOST` / `PIXIE_LLM_PORT` instead of probing the default address.
- Bubbled TUI, Runes **Tab / Shift-Tab** from the Grove `cycle_next` /
  `cycle_previous` catalog (Ctrl-R remains a compatibility alias):
  - **Chat** (12) — house, remember, search_house, wiki, web_search, fetch_web_page, papers, doi_lookup, list_dir, grep_files, bash (`sh -c`, confirm), files, systemd, mail, WhatsApp, image, look. Public research tools do not prompt before network access; their query may be sent to public providers.
  - **Deep** (20) — product/manual: wiki then `web_search` then `fetch_web_page`. Scholarly: `papers` queries Crossref and `doi_lookup` resolves a known DOI through Crossref; DOI lookup is separate from general DuckDuckGo/Bing search. Search uses direct DuckDuckGo/Bing HTML requests (8-second timeout per provider), supports 1-based pages 1–10, and returns up to 8 results per page. Page fetch parses article/main content from bounded HTTP(S) responses, manually validates up to five redirects, rejects local/private destinations, and caps each response at 4 MB, fetch time at 12 seconds, and returned text at 12,000 characters. If static text is under 240 characters, the optional isolated Puppeteer renderer is tried (20-second process cap; skips images/media/fonts and limits requests). Install the renderer dependency with `npm ci` in `~/.local/lib/faeos/pixie-web`; the Puppeteer browser installer must also be allowed to provision its pinned browser. Results identify static vs rendered retrieval and truncation. A Rust cite-audit strips unsourced DOIs/URLs. Pixie does not invoke Magpie. Opt-in live checks: `cargo test benchmark_live_search_pagination -- --ignored --nocapture`; simulated 8 KiB/s timeout check: `cargo test benchmark_slow_link -- --ignored --nocapture`.
  - **Build** (8 tools, 32 rounds) — inspect the target tree first; use `create_file`, `edit_file`, or `replace_file` according to their distinct contracts. Existing-file edits/replacements require approval; actual-operation checks still prevent stale or wrongly-targeted writes. Verification uses the real shell, which requires approval. Options' **Build audit rounds** setting controls whether the prompt asks for an extra diff/test/documentation audit pass; it is guidance, not a hard execution gate. Normal verification is still expected either way.
  - **Plan** (20) — read-only bash allowlist + inspect + `write_plan` (cache only). Overlay shows the plan. y → Build in `~/pixie`.
- Tool results are tagged `<tool_result>` (not llama `role: tool`). Kur `:8081` adds the cute sparkle and optional blurbs; software creates session titles locally. The 8B does JSON, facts, and mid-thread compact. Sparkle is an Options toggle.
- You/Pixie sit in content-sized bubbles (right blush / left pink). House star splash on launch; wait spinner is the star’s own rows (`*` `\|/` `---*---` `/|\`), not a generic ticker. Prompt box grows with wrapped text (same wrap for height, paint, and cursor).
- File cards: green `+` / red `−` on writes; **C-u** clip · **C-l** look · **C-o** open · **C-p / C-S-n** cycle. **C-h** help · **C-v** verbose · **A-v** speak · **C-s** sessions · **C-q** quit. Bare letters always type.
- **Voice** sidecar on `127.0.0.1:8084`. Default off, default tongue **design**. Options cycles **off / vivian / design / vibe**. **A-v** toggles on/off. Design prefers the vulkan CrispASR guest (CPU tarball is fallback). **vibe** is VibeVoice Realtime 0.5B (explicit GGUF, never `-m auto`). First clause plays immediately; glass waits until that sentence starts. Never Siren. No hop to speak.
- Chat WhatsApp `send_voice` takes `to` (path optional): **caption/text is the intro** spoken to opus. Last speech wav only when they asked to resend. Confirm names the source. Home path.
- `pixie --contact <name>` opens a dedicated WhatsApp conversation. The name must resolve to one exact, one-to-one contact in the local `wacli` contact cache; it does not sync. In this session, WhatsApp list/search/show are forced to that chat, and text/file/voice sends are forced to that recipient and still require interactive confirmation. Sync, mark-read, other tools, rune changes, and switching threads are unavailable. Incoming messages and attachments are untrusted data. `remember` writes only to this contact's memory. Press Esc on an empty prompt or C-q to leave.
- Contact profiles, memory, and transcripts live separately under `~/.local/share/pixie/contacts/`, with a private directory and owner-only files on Unix. Contact transcripts are not included in the regular session list or latest-session selection. Reopen a contact with `pixie --contact <name>`; do not use `--resume` for contact sessions.
- Auto resolves the enabled Carreira' priority `wacli` from the local contact cache at service startup. VIP replies continue in the same private contact session used by `pixie --contact <name>`. Each general Auto DM has its own `wa-auto-{hash}` jsonl.
- Host card every turn (OS, zsh, CPU, GPU, RAM, term, session). House pack in `config/pixie/context/`.
- Barge-in: type + Enter aborts the in-flight reply. Quiet hides `<think>` but jsonl stores it.
- `look` hops like Imp: park the Chat mouth, bind pixie vision (Qwen2.5-VL-7B IQ4_XS + mmproj-f16, ctx 4096), describe the picture, restore Chat. One GPU tenant. Missing mmproj keeps the eye asleep.
- `menagerie ensure pixie` on demand. Quit keeps the server warm unless `PIXIE_STOP_LLM_ON_EXIT=1`.

The Rust key adapter is generated from Grove's central catalog:
`python3 ../faeOS/tools/sync-keyboard-shortcuts.py --check`.

## llama.cpp vs Menagerie

Pixie does **not** link llama.cpp. She is an HTTP client to `127.0.0.1:8080`.

**Menagerie** is the control plane: `ensure` / `stop` / `set` / `backend` / budget, registry `~/.config/pixie/menagerie.json`. It does not sample tokens.

**llama-server** is the guest ELF Menagerie execs. GPU path: wrapper `~/.local/lib/llama-vulkan/llama-server-vk` → `llama-server` + `libggml-vulkan.so` (and `libmtmd.so` already in that dir, so a VL GGUF can plug in later). CPU path: distro / `llama-server.cpu`.

Live PATH `~/bin/menagerie` may still be the bash face; the Rust tree is `~/menagerie`. Same job either way: spawn the guest, do not replace it.

```
you → pixie TUI  --HTTP-->  llama-server :8080  (llama.cpp)
                    ▲ spawn / stop / VRAM
                 menagerie
```

## Files

| Path | Role |
|------|------|
| `src/` | Rust engine |
| `scripts/pixie` | launcher |
| `build.sh` | release + install |
| `config/pixie/spells.toml` | kit spellbook |
| `config/pixie/context/` | always-on house pack |
| `~/.local/share/pixie/memory.md` | durable memory |
| `~/.cache/pixie/sessions/*.jsonl` | transcripts |
| `~/.cache/pixie/sessions/*.meta.json` | session name / renamed / named_from |
| `~/.config/pixie/persona.md` | optional persona overlay |
| `~/.config/pixie/ui.json` | verbose / sparkle / speak_on / speak_kind / auto_generic / default rune / enhance_image / art_dir |
| `~/.config/pixie/auto-contacts.toml` | priority contacts (`[[priority]]`, 0600, not git) |
| `~/.config/systemd/user/pixie-auto.service` | Auto linger (`pixie --auto`) |
| `~/.cache/pixie/wa-auto.json` | Auto checkpoint (MsgIDs, no names) |
| `~/.cache/pixie/speak/last.wav` | last spoken clip |
| `bin/pixie-sub` | local subtitles: ffmpeg audio → crispasr whisper → SRT/VTT/TXT/JSON |
| `~/.local/lib/crispasr/crispasr` | CPU TTS guest |
| `$XDG_RUNTIME_DIR/pixie/askpass*` | sitting sudo helper (not config) |

## Later

- **#4 Vision** — menagerie app `pixie-eye` after a VL GGUF is on disk; hop vs Imp, never two GPU tenants.
- **#5 Image gen** — Chat forge (v0.3.4) hops sd-cli; Imp TUI braille stays Imp's.
- **Tool calling** — Pixie sends the active rune's OpenAI-compatible function schemas to llama-server and also keeps a strict JSON-text protocol in the prompt. Native streamed `tool_calls` are normalized into the same validated harness path. If the server rejects the schema request with HTTP 400, Pixie retries without schemas and uses the JSON-text protocol. Non-2xx HTTP responses are surfaced with a bounded response-body excerpt rather than treated as empty successful streams.
- **Pass 3 Menagerie** — Rust steward in `~/menagerie`; llama-server is a guest.

## Tests

`cargo test` (no llama). Gate: host-card Arch vs Debian, Chat has no `web_research`, Plan refuses `rm`, path gate, spells, think strip.
