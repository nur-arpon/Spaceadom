# Privacy Policy — Spaceadom

**Last updated: 30 December 2026 (version 1.0.156).**

Spaceadom is a keyboard utility for Windows. To do its job it has to watch your
keyboard, so it is reasonable to want a straight answer about what happens to
what you type.

**Three things run in the background: a report when Spaceadom crashes or hits
an error, an anonymous count once a day that says "this copy is in use", and a
once-a-day check for a newer version.** None of them sends your name, what you
type, what you have bound, or which apps you open. There are no accounts.
Everything else in
this document concerns files kept on your own computer, which only you can
read.

> **What changed, and why this document no longer says what it used to.**
> Until version 1.0.81 this page said Spaceadom had no network code at all and
> could not send anything anywhere. That was true then and it is not true now,
> so the sentence is gone rather than softened. Version 1.0.82 added crash
> reporting, version 1.0.100 added the self-updater, and version 1.0.156 added
> the daily count, both described below. This page used to say "no analytics";
> the daily count is a small form of it, so that sentence is gone too. The
> sections that follow say exactly what each one sends and, where there is a
> switch, how to turn it off.

---

## Crash and error reports

**What it is.** When Spaceadom crashes, or hits an error it can recover from
but should not have hit, it sends a report to **Sentry** — a third-party
crash-reporting service used by a large number of desktop and mobile
applications. Their privacy policy is at <https://sentry.io/privacy/>.

**Why.** Spaceadom runs on other people's machines, and a crash there used to
be invisible unless that person found `%APPDATA%\Spaceadom\debug.log` and
emailed it. Almost nobody does. This is the difference between a bug that gets
fixed and a bug that stays.

**What a report contains:**

- The error message, and the file and line number in Spaceadom's own source
  where it happened.
- The call stack — which of Spaceadom's functions were running at that moment.
- Which version of Spaceadom, which version of Windows, and basic machine
  facts (processor architecture, amount of memory).
- A rough location (country, region and city) that Sentry works out from the
  internet connection the report came through. *(Added to this list on 30
  December 2026; it was missing before.)*

**What "an error" means precisely.** Three things, and nothing else:

1. A crash — the program hitting a fault it cannot continue past.
2. A log line written at **ERROR** level — a failure Spaceadom survived but
   should not have had, for example "could not read the config file". This now
   includes a failure in Spaceadom's own on-screen interface: a JavaScript
   error in the dashboard or in the little pop-up overlay. Those used to stay
   on your machine, which meant "the window looks broken" was the one problem
   that could never be reported.
3. **A short, fixed list of "still running, but half of it has stopped
   working" conditions** — the states where Spaceadom keeps going and you
   cannot necessarily tell that something is wrong. The list is exactly five,
   it is written out in the source (`Degraded` in `src-tauri/src/telemetry.rs`)
   and nothing joins it without being added there by hand:
   - Spaceadom's keyboard hook has gone deaf — keys are reaching Windows and
     Spaceadom is no longer seeing them, so every shortcut is silently dead.
   - The pop-up overlay was on screen and drew nothing.
   - Windows' graphics compositing was measured as dead on this machine.
   - The overlay was switched off, so the pop-up and its sounds are suppressed.
   - The overlay could not be rebuilt after a display change.

   Each of these is sent **at most three times per run of the app, and at most
   once every fifteen minutes**, so a machine that is broken says so once
   rather than hundreds of times.

Spaceadom's log also records ordinary activity, other warnings, and diagnostic
detail. **None of that is sent.** Not which shortcuts you pressed, not which
apps you opened, not your screen layout, not the names of other programs
running on your machine — all of which the local log file *does* contain, and
all of which stay on your machine. In particular the routine warnings about
other keyboard software being installed alongside Spaceadom, which are the most
common lines in the log, are **not** sent.

**What is never sent:** what you type; your keystrokes; your profiles or
bindings; the paths of the apps you have bound; your Windows username; your
name or email address. Spaceadom explicitly turns off the option in Sentry's
software that would attach a username or machine name to a report.

*(Corrected 30 December 2026. Up to version 1.0.155, reports did include the PC's
name, because Sentry's software added it separately from that option. From
1.0.156 the name is replaced before anything is sent.)*

Because an error can quote text that Spaceadom was working with when it failed,
**every report is scrubbed before it is sent**: any Windows file path
(`C:\Users\…`, `\\server\share`) becomes `<path>`, and any web address that is
not Spaceadom's own internal one becomes `<url>`. Reports that come from the
interface get a second pass first, in which anything the interface had quoted —
a profile name, for instance — becomes `<redacted>` before the report is even
handed over. What survives is the fault itself and the location inside
Spaceadom's own bundled code.

*(Corrected 2026-08-31. This paragraph used to say every report was scrubbed
"twice", with the `<redacted>` pass described as applying to all of them. The
second pass only ever ran on interface errors, and one route — a crash inside
Spaceadom's own Rust code — was reaching the reporting service with no scrub at
all. That route is scrubbed as of this correction; the promise now describes
what each route actually does.)*

**How to switch it off.** Settings → the last switch, at the very bottom:
**"Don't send logs."** Turn it on and no report and no daily count leaves your
machine, and nothing is queued for later. It takes effect immediately; you do
not need to restart Spaceadom. (The update check below is separate.)

It is off by default, which means reports are on by default. If you would
rather it did not, the switch is one click and Spaceadom works exactly the same
either way.

**Where to check this yourself:** `src-tauri/src/telemetry.rs`. The severity
floor is the constant `SENTRY_MINIMUM_LEVEL` (set to `Error`), and the switch
is the `SENDING_ENABLED` flag it checks before anything is sent.

---

## The daily count

**What it is.** Since version 1.0.156, each copy of Spaceadom sends one small
message a day while it is running.

**Why.** Spaceadom is made by one person. The Microsoft Store and GitHub show
how many times it was installed, not whether anyone still uses it.

**What it contains:**

- A random number made on your PC the first time. It is not built from your
  name, your hardware or any account. It lets the same copy be counted once
  instead of thirty times a month.
- The version of Spaceadom.
- The version of Windows and basic machine facts (processor type), the same
  ones a crash report carries.
- The country chosen in your Windows settings, such as "AU".
- How it was installed: Store, `setup.exe`, `.msi` or portable.

**What it never contains:** your name, your PC's name, your Windows username,
your email address, what you type, your shortcuts, or the apps you open.

**Where it goes.** To Sentry, the same service that receives crash reports, over
an encrypted connection. As with any internet request, Sentry's servers see the
IP address it came from. Sentry uses it to work out a rough location (country,
region and city) and keeps that with the message, so the developer can see it.
Spaceadom does not add the IP address or a location itself. Sentry
deletes these messages after its normal storage period. They are used only to
count how many copies are in use, and are not sold or given to anyone else.

**How to switch it off.** The same switch as crash reports: Settings → **"Don't
send logs."** That also deletes the random number from your PC. The first
message goes out five minutes after Spaceadom starts.

**To see it or have it removed:** the number is in
`%APPDATA%\Spaceadom\daily-count.txt`. Send it through
[Contact](#contact) below and the messages carrying it will be shown to you or
deleted.

---

## Checking for updates

**What it is.** Since version 1.0.100, an installed copy of Spaceadom checks
once a day (and once shortly after each launch) whether a newer version has
been published, by fetching a small JSON file from this project's own GitHub
releases — `latest.json` for a `setup.exe` install, `latest-msi.json` for an
`.msi` install. If a newer version is found, Spaceadom downloads it, verifies
its cryptographic signature against the public key built into the app, and
installs it silently in the background; you see a brief "Updated to …" message
next time you open the dashboard.

**What that request contains.** A standard HTTPS request for a fixed,
public, unauthenticated file. It does not carry your settings, your bindings,
your username, or anything that identifies you individually beyond what any
HTTPS request to any server necessarily reveals (your IP address, handled the
same way any web request handles it — Spaceadom does not read or log it).
Nothing about how you use the app, what you have bound, or what you type is
in this request or ever could be — the file it fetches is the same for every
user, at every request.

**How to switch it off.** There is deliberately no toggle for this in
Settings — the owner's decision is that most people should always be on the
current, most-secure build. If you want to pin a version yourself, set
`"auto_update": false` in `%APPDATA%\Spaceadom\config.json`.

**If you installed from the Microsoft Store**, this check does not run at
all — the Store's own update mechanism handles new versions, the same way it
does for every other Store app, and Spaceadom never contacts GitHub in that
build.

**Where to check this yourself:** `src-tauri/src/updater.rs`. The two manifest
URLs are the constants `NSIS_MANIFEST` and `MSI_MANIFEST`, both pointed at
`github.com/nur-arpon/Spaceadom/releases/latest/download/…`.

---

## What Spaceadom does with your keystrokes

Spaceadom asks Windows to show it every key press before other applications see
them. This is a standard, documented Windows feature (`SetWindowsHookEx` with
`WH_KEYBOARD_LL`), and it is the only way an application can turn the spacebar
into a modifier.

For each key, Spaceadom decides one thing: **was that typing, or a shortcut?**
The decision is made in memory in a fraction of a millisecond, and then the key
is either passed on untouched or acted upon.

**Spaceadom does not record what you type.** Your keystrokes are not written to
disk, not kept in memory after the decision, and not transmitted. There is no
keystroke history anywhere in the program.

---

## What Spaceadom stores on your computer

These files, all on your machine only.

### `%APPDATA%\Spaceadom\config.json`

Your settings. This contains:

- Your profiles and which key is bound to which application.
- **The full path of each application you bind**, for example
  `C:\Users\<your name>\AppData\Local\Discord\app-1.0.9253\Discord.exe`. These
  paths usually contain your Windows username.
- Website addresses for any key you bind to a URL.
- Small pictures (icons) of the applications you have bound.
- Your preferences: theme, sound, typing speed, and so on.

### `%APPDATA%\Spaceadom\debug.log`

A record of what the program decided, so that a problem can be diagnosed. **It
is worth being specific about this, because it does contain information about
you:**

- Which shortcuts you pressed and when — for example
  `engine: combo Space+d received`.
- Which applications were launched, focused or minimised, **including their
  full paths**.
- Your screen resolution and how many monitors are attached.
- The names of other keyboard software running on your machine.

It does **not** contain what you typed. Only which of *your own* shortcuts
fired, and what the program did about it.

The log is capped at two files of 5 MB and older entries are discarded
automatically.

**The whole log file is never sent anywhere.** The crash reporting described
above takes only the ERROR-level lines and the crashes — a small fraction of
what is in this file — and only while "Don't send logs" is off. The four kinds
of information listed just above (your shortcuts, your app paths, your screen
layout, other programs) are written at INFO and WARN level, so none of them are
included. If you want the developer to have the full log, you still have to
send it yourself, deliberately.

### `%APPDATA%\Spaceadom\typing-history.json` (since 1.0.155)

Used only by *Calibrate* in Settings. For each of the last 14 days it holds
two lists of counts: how many milliseconds passed between pressing Space and
the next key, sorted into 10 ms steps, once for keys that were typed and once
for keys that ran a shortcut. **It never records which key, or anything you
typed.** Days older than 14 are dropped automatically, it never leaves your
computer, and deleting the file simply starts it again from empty.

### `%APPDATA%\Spaceadom\daily-count.txt` (since 1.0.156)

Two lines: the random number and the time of the last daily count, both
described above. Switching on "Don't send logs" deletes it.

### Backups

`%LOCALAPPDATA%\SpaceadomBackups` holds automatic copies of `config.json` so
that a corrupted settings file can be recovered. Same contents as above, older.

---

## Who can see any of this

Only you, and anyone who can already use your Windows account. These are
ordinary files in your user profile with no special permissions.

None of these files is uploaded. What does leave your machine is the crash and
error report and the daily count described at the top of this page. Of
everything stored here, only the random number in `daily-count.txt` is part of
them. Both stop completely when "Don't send logs" is switched on.

**If you send a log file to the developer to report a bug**, you are choosing
to share the contents described above. Please read it first if that matters to
you — it is a plain text file. Nothing is sent unless you send it yourself.

---

## How to delete everything

Uninstalling removes the program and its startup entry, but deliberately leaves
your settings behind, so that reinstalling does not cost you every binding you
have set.

To remove your data as well, delete these two folders after uninstalling:

```
%APPDATA%\Spaceadom
%LOCALAPPDATA%\SpaceadomBackups
```

Paste either path into the address bar of any File Explorer window to go
straight there.

---

## Children

Spaceadom is a general-purpose keyboard utility. It is not directed at
children. It collects nothing beyond the reports and the daily count described
above, from anyone of any age.

---

## The one thing Spaceadom can change outside its own folder

Added 2026-08-20, with version 1.0.63. It is the only capability in this app
that reaches beyond Spaceadom's own files, so it is spelled out in full.

**What it is.** Only one program on a PC can own the spacebar. If another
keyboard program — PowerToys, AutoHotkey, spacedesk and similar — is running,
Spaceadom lists it under Settings → Conflicts. Pressing that entry offers to
close it for you.

**What it can do, exactly:**

- **"Close it now"** ends that program. It asks the program to close properly
  first (the same request Windows sends when you click a window's ✕), and only
  forces it if that is refused. If the program runs with administrator rights,
  Windows shows you its own permission prompt — Spaceadom cannot get past that
  and does not try to.
- **"Close it and stop it from restarting"** does the above, and additionally
  removes that program's start-with-Windows entry from two places: your own
  `HKCU\…\CurrentVersion\Run` registry key, and your Startup folder. It tells
  you which entries it removed. Nothing else on your system is touched — in
  particular, Scheduled Tasks are deliberately left alone, and no program is
  uninstalled or modified.

**What it will not do:**

- It never acts on its own. Both actions need two presses and a confirmation
  that states what will happen.
- It will only ever act on a program from its own built-in list of known
  keyboard conflicts. A request naming any other program is refused, and the
  refusal is written to the log.
- It never elevates silently. If Windows requires permission, you see the
  standard Windows prompt and can decline it.

**Where to check this yourself:** `src-tauri/src/hook/conflict_close.rs`. The
list of programs it will act on is `KNOWN` in `src-tauri/src/hook/conflicts.rs`.

## Changes to this policy

If a future version of Spaceadom ever collects or transmits anything, this
document will be updated before that version is released, and the change will
be stated plainly in the release notes. The change history is public at
<https://github.com/nur-arpon/Spaceadom>.

---

## The Spaceadom website (not the app)

The marketing website at <https://nur-arpon.github.io/Spaceadom/> uses
**Google Analytics** to count visits: which pages are viewed, roughly where
visitors come from (country, referring site), and the kind of device and
browser. Google sets cookies to do this, under
[Google's privacy policy](https://policies.google.com/privacy). It is used
only to see whether people find the site and which parts they use. The
interactive demos on the page run entirely in your browser; nothing you type
into them is sent anywhere. You can block it with any content blocker, or
with Google's [opt-out add-on](https://tools.google.com/dlpage/gaoptout).

This applies to the website only. **The Spaceadom app does not use Google Analytics**;
everything it can send is described above.

---

## Contact

Questions about this policy, or about anything Spaceadom does with your data:

- Open an issue at <https://github.com/nur-arpon/Spaceadom/issues>

---

## One thing that is not data collection, but looks adjacent

Some keys are bound to websites — Space+G opens Gmail, for example. When you
press one, Spaceadom asks **your own browser** to open that address, exactly as
if you had clicked a bookmark. Spaceadom does not fetch the page, does not see
its contents, and is not involved after the browser takes over. Whatever
happens next is between you and that website, under their privacy policy and
your browser's.

---

## For the technically inclined

The claims above are checkable, which is the point of publishing the source:

- **There are exactly two things in Spaceadom that talk to a network**: the
  crash reporter (`sentry` crate, `src-tauri/src/telemetry.rs`), which also
  carries the daily count (`src-tauri/src/daily_count.rs`), and the update
  checker (`src-tauri/src/updater.rs`, the `tauri-plugin-updater` crate).
  Between them they are the reason `reqwest`, `hyper` and `rustls` appear in
  the dependency tree, which they did not before 1.0.82. Nothing else in the
  Rust code opens a socket, and the frontend still contains no `fetch`,
  `XMLHttpRequest` or `WebSocket` call at all.
- **What the crash reporter can send is bounded in the source, not by
  policy.** `telemetry::log_filter` is the single function every log record
  passes through on its way to Sentry, and it returns `Ignore` — a drop, not a
  queue — for anything below `SENTRY_MINIMUM_LEVEL`, which is
  `log::Level::Error`, and for everything whatsoever when `SENDING_ENABLED` is
  false. The switch flips that flag directly, so "off" is enforced at the last
  possible moment before a record could become a report, not by a setting
  checked somewhere earlier.
- **What the update checker can send is bounded by what it is: a GET request
  for a static file.** It carries no request body and no data about you — see
  "Checking for updates" above. It has no equivalent of the crash reporter's
  off switch, by owner decision, short of `"auto_update": false`.
- There is one other network event, at **install** time: Microsoft's own
  WebView2 bootstrapper may download the WebView2 runtime if your copy of
  Windows does not already include it. That is a Microsoft component,
  downloaded from Microsoft, and Spaceadom itself never uses it to send
  anything. The Microsoft Store build updates through the Store instead of
  through Spaceadom's own updater — see "Checking for updates" above.
- The keyboard hook lives in `src-tauri/src/hook/mod.rs`. It holds one
  timestamp and one key code at a time and keeps no history.
- Everything written to disk goes through `src-tauri/src/config/mod.rs` and
  `src-tauri/src/logger.rs`. There are no other writers.
