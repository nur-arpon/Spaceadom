# Spaceadom

[![Get it from Microsoft](https://get.microsoft.com/images/en-us%20dark.svg)](https://apps.microsoft.com/detail/9PNB2QDZK902)

**Free.** No account, no ads. Windows 10/11, x64 and ARM64.

Made by student developers. If it saves you time, [☕ buy me a coffee](https://ko-fi.com/nurifran). It keeps the updates coming.

**Website: [nur-arpon.github.io/Spaceadom](https://nur-arpon.github.io/Spaceadom/)**: try it right in your browser.

**Hold Space, tap an app's initial — it opens. Tap it again — it's gone.
Tap Space on its own and it types a space, always.**

Spaceadom turns the spacebar into a modifier key for launching, focusing and
minimising applications, without taking anything away from typing. It is a
native Windows application: a Rust core with a system-wide keyboard hook, a
Tauri v2 shell for the dashboard, and an on-demand transparent overlay for the
radial guide and toasts.

Windows 10/11, x64 and Windows on ARM64. Every ARM64 release is installed and started on a real ARM64 Windows machine before it ships (the keyboard hook, the overlay and the settings load; nobody presses keys there, so treat ARM64 as a beta). No account, no analytics, no ads.

---

## Trailer

![Hold the middle mouse button. Drift. Let go — Boom !](docs/screenshots/trailer.gif)

[Watch it with sound (mp4)](docs/trailer-mouse-ring.mp4) · every sound in it is the app's own kit.

## Screenshots

![Hold the middle mouse button, drift towards an app — Boom ! It opens !](docs/screenshots/slide-01.jpg)

![Hold Space, tap a letter — Boom ! Your app opens !](docs/screenshots/slide-02.jpg)

![Your touchpad's edges: brightness, volume, video.](docs/screenshots/slide-03.jpg)

![Apps anywhere. Any moment. Any instant.](docs/screenshots/slide-04.jpg)

![Any app. Any website. Any folder.](docs/screenshots/slide-05.jpg)

![Fun mode on: a living night sky.](docs/screenshots/slide-06.jpg)

![Every shortcut on screen while you hold. No memorising, ever.](docs/screenshots/slide-07.jpg)

![At an edge, the ring folds into an arc.](docs/screenshots/slide-08.jpg)

![Settings a kid could read.](docs/screenshots/slide-09.jpg)

![For advanced users: a beautiful way to reach infinite power.](docs/screenshots/slide-10.jpg)

---

## Install

**On a Mac?** A [Mac beta](https://github.com/nur-arpon/Spaceadom/releases/tag/v1.0.154-macos-beta) for Apple Silicon (M1 and newer) is out: Space shortcuts, the mouse ring, the guide and the settings app. A [Linux beta](https://github.com/nur-arpon/Spaceadom/releases/tag/v1.0.155-linux-beta) for GNOME and KDE on Wayland (Ubuntu, Fedora; .deb, .rpm, AppImage) is out too, also with the mouse ring.

**Easiest: the [Microsoft Store](https://apps.microsoft.com/detail/9PNB2QDZK902)** (free). The Store copy updates through the Store.

Or from a terminal:

```
winget install spaceadom
```

Or download the latest **`Spaceadom_*_x64-setup.exe`** from
[Releases](../../releases) and run it. This is the **recommended** installer:
it installs into your own user folder, never asks for an admin password, and
is the one that keeps itself updated (see "Updates" below).

Windows will warn that the publisher is unknown — the build isn't code-signed.
Choose **More info → Run anyway**.

A **`.msi`** is also published on every release, for anyone whose workplace
requires that installer format. It installs for the whole PC and asks for
admin once. **Don't run the `.msi` if you already installed with `setup.exe`**
— it installs itself into wherever Spaceadom already lives, and Windows then
believes those files belong to the `.msi`; uninstalling that entry later
deletes them. Full detail, including a correction to an earlier version of
this warning, is in the notes of each [release](../../releases). Install one,
never both.

That's it. Spaceadom starts with Windows and lives in your tray.

---

## Portable

Don't want an installer touching your machine at all? Download
**`Spaceadom_*_x64-portable.zip`** instead, unzip it anywhere, and run
`spaceadom.exe` directly. Nothing is written to Program Files, the registry,
or Task Scheduler — a `data` folder appears next to the exe on first run and
that is the ONLY place Spaceadom ever writes: your config, the log, your
rolling backups, the app-picker cache. Move the folder and your settings move
with it; delete the folder and Spaceadom, and every trace of it, is gone.

Two trade-offs, both a direct consequence of having no installer: a portable
copy does **not** start with Windows on its own (add a shortcut to
`spaceadom.exe` in your own Startup folder — `Win+R` → `shell:startup` — if
you want that), and it does **not** update itself (grab a newer zip from
[Releases](../../releases) when one comes out). It also needs the WebView2
runtime already on the machine, same as every other build here, but with no
installer step to fetch it if it's missing — see the zip's own
`README-portable.txt` for the one-time fix if the window never appears.

Don't run a portable copy alongside an installed one (`setup.exe` or `.msi`)
on the same machine — both hook the spacebar, and the dashboard's "second
copy found" banner applies here exactly as it does to two installed copies.

---

## How it works

- **Hold Space, tap a letter** — the app bound to that letter launches, comes
  to the front if it's already open, or minimises if it's already in front.
- **Hold Space for a moment** and a radial guide appears over the keyboard
  showing every shortcut you've set, so you never have to memorise them.
- **Hold the middle mouse button** and a ring of your apps' own icons blooms
  around the cursor — release on one to launch it. Near a screen edge or
  corner the ring becomes an arc that stays on screen, centred on the cursor.
  Choose which apps ("Favourites", up to 13) or show all of them, as rings
  or as a golden-angle spiral.
- **Tap Space on its own and it always types a space** — exactly as it always
  has. That rule is the whole design: a modifier you already have, that costs
  you nothing.

**The first time you open it, Spaceadom walks you through one binding** — pick
a letter, give it something to open, then hold Space and tap it. It shows up
once; Settings has **"Show me the walkthrough"** as the way back in.

Bindings are edited from the dashboard — click any key on the on-screen
keyboard and pick an app, or paste a URL. Drag a shortcut onto a key and that
works too.

### Every shortcut

| Gesture | What happens |
| --- | --- |
| `Space` + letter | Launch the app, focus it if it's already open, minimise it if it's already focused |
| `Space` + `Right Alt` | Cycle profiles — Founders → Gamers → Professionals |
| `Space` + `Esc` | Boss key: hide everything and mute the PC |
| `Space` + `` ` `` | Picture-in-picture cycle |
| `Space` + `Tab` | Picture-in-picture that preserves fullscreen apps |
| `Space` + scroll | Fade the window under the cursor |
| `Space` + `.` | Pause Spaceadom |
| `Space` + `,` | Smart Search — put the cursor where you type on this app or page |
| `Space` + `;` | Voice typing — Windows dictation, typed wherever the cursor is |
| `Space` + `/` | Screenshot — Windows' region snip (drag a rectangle, or pick window / full screen from its bar) |
| `Space` + `'` | On-screen keyboard — Windows' own; press again to hide it |
| `Space` + `\` | Next speaker — switches every app's sound to the next connected speaker or headphones and names it |
| `Space` + `-` | App volume down — turns the app in front down by 10% on its own Volume-Mixer slider; the rest of your sound stays put |
| `Space` + `=` | App volume up — the same slider, up by 10% |
| Middle mouse button, held | The icon ring at the cursor; release on an app to launch it |
| Back or Forward mouse button | Your choice: open the ring instead of the wheel (hold, or one click), or bind each one like a key (Mouse page) |
| `Space` + `⌫` | Force close the app in front, even when it is frozen |
| `Space` + `↑↑` | Jump to the top of what you are reading |
| `Space` + `↓↓` | Jump to the bottom |
| `Space` alone | A space. Always. |
| One finger, from a touchpad edge inward | Change something along that edge — left edge brightness, right edge volume, top edge video seek. Brightness changes the screen your cursor is on, external monitors included |

Every one of these is also explained inside the app: the row along the bottom
of the dashboard is pressable, and so is each of those keys on the on-screen
keyboard.

**Touchpad edges.** On a laptop with a Precision Touchpad, Spaceadom can turn
the edges of the pad into sliders: start one finger *inside* a strip along an
edge and slide, and it changes brightness (left), volume (right) or seeks a
video (top). The top edge is the seek bar itself, anchored where your finger
lands: the video's position follows your finger in proportion — the whole
band is the whole video at the middle speed — and sliding back puts it back;
a small pill shows the clock ("12:34 / 45:00") as you go. It works with any
player that shows up in Windows' own media overlay (Chrome, Edge, Brave, VLC,
Media Player, Spotify…); when nothing seekable is open, that slide scrubs
with arrow-key hops instead, and "Video scrub" is still there in the list if
you prefer 5-second hops everywhere. A finger that starts anywhere in the
middle just moves the pointer as it always did, and while an edge slide is
happening the pointer holds still so nothing jumps. Everything is off until
you switch it on from the touchpad page — the small touchpad drawn under the
keyboard on the home screen, or Settings. Lift your finger to stop; slide back
to undo. Every edge can also send a ready-made pair — Tabs, Zoom, Undo / Redo,
Copy / Paste, Track — or any shortcut you record, one for each direction, a
step at a time as you slide (Copy / Paste and Track fire once per slide).

---

## Questions people ask first

**How much does it use when idle?** Next to nothing for CPU (0.01 % measured on a laptop with the app sitting in the tray). Memory: about 110 MB in Task Manager with the settings window closed, most of it the web view that draws the ring so it can appear instantly. The settings window is torn down 10 seconds after you close it and rebuilt when you open it again.

**How is it different from PowerToys Run, Raycast or Flow Launcher?** Those are search launchers: you type part of a name and pick from a list. Spaceadom is a chord you learn once: Space+B is your browser, every time, with no typing and no list to read. They work fine side by side.

**Does it get in the way of typing?** No. A tapped Space types a space. Only a held Space followed by a letter is a shortcut, and fast typing, where the next key lands within a fraction of a second, is always treated as text. You can tune that under Settings → Typing speed.

**Is the source available?** No. Releases are signed for the updater, there is no account, and [PRIVACY.md](PRIVACY.md) lists every file it writes and every request it makes.

---

## Features


- **Smart Cascade** — Space + a letter launches, focuses, or minimises an app
  in a reliable, repeatable loop, using native window-handle caching and OS
  focus forcing, not a guess.
- **Typing protection** — tapping Space always inserts a space; holding it
  never leaks a repeat; fast typing that clips the edge of a hold still comes
  through as ordinary text, never a misfired shortcut.
- **Three profiles** (Founders, Gamers, Professionals, or your own), switched
  with Space + Right Alt, so the same 26 keys mean different things at work
  and at play.
- **Boss Key** (Space + Esc) — minimises every window and mutes the system in
  one press natively; the same combination again restores and unmutes.
- **A visual guide, not a cheat sheet you have to remember** — hold Space and
  a glassmorphism HUD shows the current profile's bindings; every action also
  gets a toast confirming what just happened.
- **Four themes** — Earthy daylight, Warcry, a Starry night that is a real
  animated night sky (moon phases, 20 constellations, a storm, a rigged
  galleon), and Auto, which follows Windows' own light/dark setting — or
  turn Fun mode off for something plain and quiet.
- **Self-diagnosing.** The keyboard hook is watched by a witness hook and a
  raw-input clock; if Windows ever evicts it, the app notices and repairs it
  within seconds, and the log says exactly why.
- **Set up by clicking a keyboard**, not by editing a config file — the
  dashboard *is* the on-screen keyboard; click a key, pick an app or paste a
  URL, done.

---

## Privacy

Spaceadom's local files — your bindings and a debug log — stay on your own
computer. It sends a crash report when something breaks and an anonymous count
once a day that the copy is in use (one switch turns both off) and, outside the
Microsoft Store build, checks daily for a newer version. None of these contains
your name, what you type or what you've bound.

The full policy — exactly what each file and each network request contains,
and how to delete everything — is
**[PRIVACY.md](https://github.com/nur-arpon/Spaceadom/blob/main/PRIVACY.md)**.

---

## Updates

**Spaceadom updates itself.** Every `setup.exe`/`.msi` install checks once a
day for a newer release, downloads it, verifies its signature, and installs it
silently in the background — no prompt, no admin password. You'll see
"Updated to …" for a few seconds next time you open the dashboard. To pin a
version instead, set `"auto_update": false` in
`%APPDATA%\Spaceadom\config.json`.

**If you install from the Microsoft Store**, the Store handles updates the
normal Store way, and Spaceadom's own updater doesn't run at all.

See [PRIVACY.md](https://github.com/nur-arpon/Spaceadom/blob/main/PRIVACY.md#checking-for-updates)
for exactly what the update check does and does not send.

---

## Typing speed matters

Spaceadom has to tell "I'm typing" from "I'm giving a command", and the only
thing separating them is **how long Space is held before the next key**.

Set your speed under **Settings → Typing speed**. If shortcuts ever fire in the
middle of a sentence, choose a *slower* setting — that widens the window and
pushes ordinary typing further from the threshold. If shortcuts feel
unresponsive, choose a *faster* one.

The default suits most people. It is deliberately conservative: a false launch
mid-sentence is far more annoying than holding Space a fraction longer.

---

## If the guide or the toasts stop appearing

Some graphics drivers can't composite the transparent overlay this app uses.
Everything still works — apps launch, sounds play — but nothing is drawn.

Spaceadom detects this and switches to software rendering by itself. If it
doesn't, turn on **Settings → Software overlay** and restart.

---


## Licence

**Proprietary** — see [LICENSE](LICENSE). The source is not published; this
repository carries the releases, the privacy policy and the project's
history. No redistribution of binaries, no selling, no derivative products. This
is not an OSI open-source licence. Third-party components keep their own
licences — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Official
binaries only come from this repository's
[Releases](../../releases) and, once published, the Microsoft Store.

---

## Support

- **Bugs:** [open an issue](../../issues/new/choose) — the template asks for
  exactly what gets a Spaceadom bug fixed fast (version, installer, Windows
  build, `debug.log`).
- **Questions and ideas:** [Discussions](../../discussions).
- **Security issues:** see [SECURITY.md](SECURITY.md) — please don't file
  those as a public issue.

---

## Project history

Spaceadom did not start as a launcher with a ring. It started in May 2026 as
**[SpaceToggle OS](https://github.com/nur-arpon/SpaceToggle-OS)** — an
AutoHotkey script whose whole idea was *hold Space, tap the first letter of an
app, and it opens; do it again and it closes*. That repository still holds
every script version from v3.6 to v11 with their dates. Spaceadom is the
native Rust rewrite of that idea, with an interface a person can edit, and the
icon rings came later as a second way in.

The dated timeline is in [HISTORY.md](HISTORY.md); what changed in each
release is in that release's notes under [Releases](../../releases).
