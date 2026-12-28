# Gator – Task list

## Status: v1.6.2

Core app, Flatpak, and CI are in place. **v1.6.2** bundles croc 11.5.4 and parses its new send/progress/status output.

---

## Done

### Core (P0–P3)
- Modular GTK4/libadwaita app (`app`, `window`, pages, `transfer`, `settings`, `preferences`)
- `Gio.Subprocess` transfers with `\r`/`\n` progress parsing
- GSettings + JSON fallback; empty croc defaults + legacy relay migration
- Flatpak bundles croc **v11.7.5**; GitHub Pages repo (x86_64 + aarch64)
- Meson, desktop, metainfo, CI (black/ruff/mypy/pytest)
- Unit tests: settings, transfer, qr, theme

### UX (v1.5)
- Send: full-width progress, sent checkmarks, completion feedback
- Receive: same completion pattern (status icon, folder row success state)
- Transfer phase labels (Hashing / Sending / Receiving)
- `GATOR_LOG=1` for debug logging

### Polish (v1.5.1 — in repo)
- [x] Receive `--yes` preference existed (v1.6 always passes `--yes` in the GUI; there is no TTY prompt)
- [x] `meson.build` version synced
- [x] Flatpak: `xdg-documents` for drag-and-drop from Documents
- [x] Removed placeholder translate URL from metainfo

### v1.6.0 — reliability and review follow-ups
- [x] Honest transfer outcomes (`get_exit_status` / `get_successful`; fail vs success vs cancel)
- [x] Classify croc errors (invalid code, peer drop, relay, refused, permission) into banners
- [x] Custom send codes via `CROC_SECRET` (not `--code`) so they work on UNIX
- [x] Bundled croc 11.0.1 → **11.3.2** (auto DERP / public relay pool; mixed-version fallback)
- [x] Redact `--pass` / `--text` from the shell log; `--` before file operands
- [x] Isolate croc temp files in a per-send temp cwd; gitignore `croc-stdin-*`
- [x] Confirm quit/close while a transfer is running; inhibit logout/suspend
- [x] Freeze add/remove/drop during send; freeze folder change during receive
- [x] GUI always passes `--yes` (no hung TTY prompts); `--rename` preference
- [x] Empty send state, waiting-for-receiver phase, hide empty QR card
- [x] Receive boxed-list form, paste/scan suffixes, Enter to start, code error state
- [x] Keyboard shortcuts, desktop notifications when unfocused, a11y `update_property`
- [x] Preferences: editable rows, reset confirmation, hash `highway`/`xxhash`
- [x] Version strings synced to 1.6.0

### Unreleased — croc 11.7.5
- [x] Bundled croc 11.6.9 → **11.7.5** (11.7.0: experimental post-quantum handshake, default pake auto prefers PQ and stays compatible with SPAKE2 peers; bracketed IPv6 relay addresses; remembered ask/confirm/quiet restored on send. 11.7.1: public-relay sends no longer print --relay in the receive command. 11.7.2: donation banner no longer breaks croc --version. 11.7.3–11.7.5: stored-download resume, remember fixes, banner improvements, keepalive, folder counts with --exclude, relay validation). Send/receive flags used by Gator are unchanged. --curve still exists and now selects SPAKE2.

### Unreleased — croc 11.6.9
- [x] Bundled croc 11.6.7 → **11.6.9** (11.6.8: symlink handling incl. `--zip`, relay admission check before forwarding peer data, remembered send/receive options restored, `--zip` naming for `.`/`..`; 11.6.9: remembered zip/upload-limit options, public relay pool, deps; Go 1.27.4). Send/receive flags and progress output are unchanged. New opt-in `--confirm` (SAS verification words): Gator does not pass it, but a peer that uses `--confirm` makes croc prompt on stdin, which Gator cannot answer yet.

### Unreleased — croc 11.6.7
- [x] Bundled croc 11.6.6 → **11.6.7** (hard-link fallback to single transfers, sender TotalSent lock, OutDir library option, NoMultiplexing receiver fix, relay config, dependency updates; Go 1.27.4; no send/receive flag or output breaking changes)

### Unreleased — croc 11.6.6
- [x] Bundled croc 11.6.5 → **11.6.6** (CROC_WEB_URL; shell-quote relay/password/code in the printed receive command only when they contain shell metacharacters; throttleUpload validation; digit 9 in random pins; git-ignore relative paths; preserve empty file permissions; bundle byte counting; Prompt option; skip NTFS junctions; dependency updates; no send/receive flag or default output breaking changes)
- [x] About dialog shows `croc v…` from `croc --version`, falling back to the bundled pin
- [x] Quoted custom codes in the 11.6.6 receive command still extract (strip POSIX single quotes from the code token)

### Unreleased — croc 11.6.5
- [x] Bundled croc 11.6.2 → **11.6.5** (11.6.3/11.6.5 dependency updates; 11.6.4 hardens transfers/limiters, adds `--no-update-check`, fixes `1024.0 kB` size rounding; no send/receive flag or output breaking changes)

### croc 11.6.2
- [x] Bundled croc 11.5.5 → **11.6.2** (small-file bundles for multi-file sends, git repos allowed in folder transfers, bounded relay handshake allocations, standalone `croc-update` helper; no send/receive flag changes)
- [x] CI Linux croc install pin 11.5.5 → **11.6.2**
- [x] No parser/argv adaptations: multi-file bundled sends show one aggregate `N/M name  45% |…|` bar, which the percent-based parser already handles
- [x] Earlier in this cycle: croc 11.5.4 → 11.5.5 (stored-upload/relay fixes, per-source handshake limits, deps)

### v1.6.2 — croc 11.5.4
- [x] Bundled croc 11.5.3 → **11.5.4** (stored-transfer SOCKS5/connect, int64 chunks, stdout/zip overwrite safety, deps)
- [x] CI Linux croc install pin 11.3.2 → **11.5.4**
- [x] No parser/argv adaptations (bugfix release)

### v1.6.1 — croc 11.5.3
- [x] Bundled croc 11.3.2 → **11.5.3** (normalized progress bars, stdin-unavailable fix #1328, SOCKS5 via proxy, interrupt shutdown, storecrypto bounds check)
- [x] Parse 11.5 send instructions (`croc phrase` / getcroc.com `?code=`) in addition to legacy `Code is:`
- [x] Parse 11.5 progress (`50% |████| 100/200 B`) and receive status redraws (looking for sender, authenticating, opening transfer channels)
- [x] Classify 11.5 errors (code too short, password mismatch, transfer disconnected, found no relay)
- [x] Receive file indicator matches `Receiving 'file' (size)` without treating `croc-stdin-*` as files
- [x] Custom codes still via `CROC_SECRET`; GUI still `--yes` and `--ignore-stdin`
- [x] Version strings synced to 1.6.1

---

## Your tasks

- [ ] **Screenshots** — add under `data/screenshots/`, update `metainfo.xml` URLs if needed

---

## Optional / later

- [ ] Transfer history log (deferred for v1.x)
- [ ] Flathub submission (GitHub Pages install works without it; vendor Go modules for offline builds)
- [ ] `.po` translation files (gettext scaffolding exists; English only today)
- [ ] Webcam / screenshot QR scan (file-image scan is implemented)
- [ ] In-app Accept/Reject if TTY-style prompts are ever required

---

## Distribution

| Channel | How users get updates |
|---------|----------------------|
| **Flatpak (Pages)** | Push to `master` → Publish Flatpak workflow |
| **GitHub Release** | Optional changelog only; not required for Flatpak |
| **pip / source** | Needs `croc` on PATH |

Install:
```bash
flatpak install --user --from \
  https://raw.githubusercontent.com/isyourbrainfoss/gator/master/org.gator.Gator.flatpakref
```

Debug: `GATOR_LOG=1 flatpak run org.gator.Gator`

### Definition of done (v1.6.2)

| Task | Done when |
|------|-----------|
| Honest outcomes | Invalid code / failed croc never shows success checkmarks or “Transfer finished” |
| Custom codes | Prefs custom code ≥ 6 chars starts a send; receiver uses the same phrase |
| croc 11.6.9 | `flatpak run --command=croc org.gator.Gator --version` reports 11.6.7 |
| 11.5 parser | Send instructions, progress bars, and receive status lines parse without a `Code is:` line |
| Secrets | Shell log never contains `--pass` or `--text` values |
| Temp files | `pytest tests/test_transfer.py` leaves no `croc-stdin-*` in the repo root |
| Close confirm | Close/Ctrl+Q during send shows a dialog; dismiss keeps the transfer |
| Tests | `pytest tests/ -q` and `ruff check .` and `black --check .` pass |
