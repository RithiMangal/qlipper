# qlipper-rs

![Linux](https://img.shields.io/badge/platform-Linux-blue?style=for-the-badge&logo=linux)
![Rust](https://img.shields.io/badge/built_with-Rust-orange?style=for-the-badge&logo=rust)
![License](https://img.shields.io/badge/license-GPL--3.0-green?style=for-the-badge)

**Qlipper, rebuilt in Rust for people who just want the desktop to stay out of the way.**

`qlipper-rs` is a clean-room reimplementation of the Qlipper clipboard history
applet. It keeps the useful part — a persistent, one-click history of text and
images — and removes the parts that made the original a daily irritation on
lightweight desktops.

It ships as a `.deb` that **completely purges `qlipper`** on install, starts at
login, and lives only in the system tray. No wizard. No welcome entry. No
settings hunt.

---

## Why this rewrite exists

> **Design intent — non-negotiable.**
> `qlipper-rs` exists for one reason: **a Lubuntu user should be able to use the
> operating system without a single small annoyance.**
>
> In the original Qlipper, a useless *"Welcome to the Qlipper clipboard history
> applet"* entry showed up in the history and ate space forever. The settings
> surface added friction while offering nothing worth the trip. Copy an image
> or take a screenshot and the history showed a raw binary/base64 blob instead
> of a picture — technically "stored", practically unreadable.
>
> Those are not feature requests. They are defects in the user experience.
> This project removes them at the source. **If a change adds even a tiny bit
> of friction, it does not ship.** That is the whole brief.

Concretely, the three original complaints and their fixes:

| Original Qlipper behaviour | qlipper-rs behaviour |
|---|---|
| Hard-coded "Welcome to the Qlipper clipboard history applet" placeholder in the history | No welcome entry anywhere — not in source, not in the binary, not in persisted history |
| Settings friction with no practical payoff | Every Qlipper option is present, enabled by default, and works without a setup ritual; only clear-history confirmation is deliberately OFF |
| Copied image / screenshot appears as binary gibberish | Inline image previews rendered from decoded RGBA via `gdk-pixbuf`; the menu row reads `Image 120×60`, not a byte dump |

---

## What it does

- **Full history on left-click.** The tray icon opens the *entire* stored
  history — text and images — with real inline previews. `Ctrl+Alt+V` opens the
  same menu.
- **Restore means restore.** A single long-lived `arboard::Clipboard` instance
  owns the selection for the process lifetime, so clicking an old entry leaves
  it genuinely pasteable with `Ctrl+V`. No transient clipboard object that
  dies on drop, no `xclip` subprocess to babysit.
- **Primary selection is a first-class citizen.** With `synchronize_pse`
  enabled, selecting text with the mouse (X11 PRIMARY) immediately mirrors it
  to CLIPBOARD and records it in history — the instant behaviour Qlipper users
  expect. The reverse also happens when you restore an entry: both selections
  are updated together.
- **Clear History actually stays clear.** Per-source last-seen tracking plus a
  `clear_generation` counter stop the monitor from re-adding the current
  clipboard/primary contents right after a clear. Verified: zero entries, still
  zero five seconds later.
- **No confirmation dialog** for Clear History (`confirm_clear = false`).
- **Network sync** over UDP broadcast on port 6666 when
  `synchronize_history`, `network_send` and `network_receive` are enabled.
- **Contact** in the tray menu opens
  <https://github.com/RithiMangal?tab=repositories> in the default browser.
- **Clean tray citizenship.** Uses the freedesktop Status Notifier Item
  protocol via `ksni`; works on LXQt, XFCE, KDE Plasma, and GNOME with an
  AppIndicator extension.

---

## Options and defaults

Config is written on first run to `~/.config/qlipper-rs/config.json`. Schema
version 2; older configs are migrated automatically.

| Qlipper option | qlipper-rs setting | Default |
|---|---|---|
| `clearItemsOnExit` | `clear_items_on_exit` | `true` |
| `confirmClear` | `confirm_clear` | `false` *(deliberately — no nagging dialog)* |
| `displaySize` | `display_size` | `30` |
| `historyCount` | `history_count` | `30` |
| `networkPort` | `network_port` | `6666` |
| `networkReceive` | `network_receive` | `true` |
| `networkSend` | `network_send` | `true` |
| `platformExtensions` | `platform_extensions` | `true` |
| `shortcut` | `shortcut` | `"Ctrl+Alt+V"` |
| `synchronizeHistory` | `synchronize_history` | `true` |
| `synchronizePSE` | `synchronize_pse` | `true` |
| `tray_icon_file` | `tray_icon_file` | `"edit-paste"` |
| `trim` | `trim` | `true` |

Every option is honoured. `history_count` controls how many entries are stored;
the left-click menu deliberately shows all of them rather than truncating to
`display_size`.

---

## Install / upgrade / remove

```sh
sudo dpkg -i qlipper-rs_0.3.4-1_amd64.deb
```

- The package declares `Conflicts`, `Breaks` and `Replaces` on `qlipper`, and
  the maintainer scripts purge the old package plus its autostart/config
  leftovers. Installing this deb means **`qlipper` is gone**, not merely
  shadowed.
- `/etc/xdg/autostart/qlipper-rs.desktop` starts the applet automatically at
  login.
- A user-level launcher is provided at
  `~/.local/share/applications/qlipper-rs.desktop` so it also appears in the
  applications menu as **"Clipboard History (Rust)"**. (The autostart entry is
  `NoDisplay=true` by design — that is why it never showed up in the menu.)

Remove cleanly with:

```sh
sudo dpkg --purge qlipper-rs
```

Purge removes the config and history under `~/.config/qlipper-rs/`.

### Running it by hand

It is a tray applet, not a windowed app. After login, look for the
`edit-paste` icon in the system tray:

- **Left-click** → full history with image previews
- **Right-click** → Clear History / Contact / Quit
- **Ctrl+Alt+V** → same full history menu

Or start it from a shell if it is not already running:

```sh
qlipper-rs
```

Runtime log: `/tmp/qlipper-rs.log`.

---

## Build and package

```sh
cargo generate-lockfile
cargo audit          # must be clean before a deb is cut
cargo deb
```

The release profile uses `strip`, `lto`, single codegen unit and `panic=abort`.
The resulting package lands in `target/debian/`.

`cargo audit` at v0.3.4 reports **0 vulnerabilities**. Five advisories are
explicitly allowed as upstream `unmaintained`/`unsound` notices in transitive
GTK/zbus dependencies (`proc-macro-error`, `zbus_names`, `zvariant`,
`zvariant_derive`, `glib`); none are exploitable from this applet's code paths.

### Stack

`arboard` (clipboard + X11 PRIMARY, in-process), `ksni` (SNI tray),
`gtk`/`glib`/`gdk-pixbuf` (popup menu + image previews), `global-hotkey`,
`serde`/`serde_json`, `base64`, `dirs`.

---

## Other Lubuntu / LXQt utilities worth the same treatment

This rewrite is a pattern, not a one-off. The same class of problem — a legacy
Qt/GTK utility that technically works but quietly makes the user clean up after
it — shows up elsewhere in the lightweight-desktop world:

- **`qlipper`** — the original this project replaces; welcome entry, binary image rows, settings friction.
- **`parcellite` / `clipit`** — older GTK clipboard managers with similar "stored but unreadable" history behaviour.
- **`screengrab`** — Lubuntu's screenshot tool; screenshot → clipboard is exactly the path that exposed Qlipper's binary-blob problem.
- **`qps`** — Qt process viewer; legacy UI conventions that age badly on modern HiDPI panels.
- **`lximage-qt`** — lightweight image viewer; useful, but another place where image handling should be a first-class citizen, not an afterthought.
- **`lxqt-panel` applets** — tray/SNI behaviour is fragile across toolkit changes; a Rust SNI implementation can be smaller and more predictable.
- **`trayshot-rs`** — already an example of this exact pattern: a small Rust tray tool replacing a legacy utility without dragging in a desktop-sized dependency tree.

**If you hit another Lubuntu/LXQt app or script that behaves like this, bring it
to the Discussions tab of this repository.** Post the app name, the exact
annoyance, and how you reproduced it. That queue is how the next rewrite gets
picked — no issue template theatre, just "this thing irritates me, here is why".
This is especially relevant to apps that are still alive but carrying legacy
rough edges: they are the best candidates because the user pain is proven.

---

## Contact

<https://github.com/RithiMangal?tab=repositories>

## License

MIT — see [LICENSE](LICENSE).
