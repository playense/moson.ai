# Moson Helper

The app that connects your own Claude and your own computer's rendering to your Moson account. Version in `desktop/VERSION`;
each version below becomes the GitHub release notes (scripts/publish_helper.sh).

## 0.7.3 · 2027-01-02

- **"Limit reached" only when it is.** Moson Helper paused your Claude for 15 minutes when Claude only mentioned a usage limit in its notes. Now only Claude Code's own limit message counts, including the newer "5-hour limit" and "weekly limit" wording it used to miss.
- **Longer work isn't cut off.** When your Claude splits a film's work between helpers of its own, it now waits for all of them to finish.
- **Plainer words.** The menu says "rendering engine" for the program that draws your film on this computer.

## 0.7.2 · 2026-12-27

- **Your computer stays awake while your film is being made.** It no longer goes to sleep between steps or while your Claude is thinking, in Fast mode too. When the film is done, or waits for you, it sleeps as usual. On a laptop, keep the lid open: closing it still puts it to sleep.

## 0.7.1 · 2026-12-24

- **Several films at once.** Your Claude now works on every film that's waiting, each in its own session, at the same time: a message on one film no longer waits for another film's step to finish. With more than one computer, the films are shared between them. A computer that's short of memory takes no new film until it has room. When your Claude plan reaches its usage limit, they all wait for it to reset, as before.

## 0.7.0 · 2026-12-23

- **Your Claude directs faster.** It works on one film at a time and picks up where it left off on that film, so it no longer re-reads the whole project before every task (only what changed since). Moson tells it which model to use for light work such as recording voices.
- It changes files in place instead of rewriting them, reads several files at once, and searches a film's files, so each task takes fewer and smaller steps.

## 0.6.5 · 2026-12-14

- **Sign in to Claude works again.** It opens Terminal with Anthropic's sign-in straight away (it did nothing on some Macs). Install Claude Code opens the same way. If Terminal can't open, the helper says what to run.

## 0.6.4 · 2026-12-12

- **Update alerts.** When a newer Moson Helper is out, the helper tells you once and shows **Update Moson Helper…** in its menu, which opens the download.
- Rendering always runs Moson's latest render code: if this computer is still on older code, Moson restarts it between renders, never in the middle of one.

## 0.6.3 · 2026-12-11

- **The right rendering engine, always.** Install Rendering Engine asks Moson which version it renders with (5.2 LTS now) even before you connect, instead of installing the newest one. If your computer has another version, the helper gets Moson's copy by itself; yours stays as it is.
- After a rendering engine update, rendering carries on with the new one straight away (no restart needed).

## 0.6.2 · 2026-12-11

- **Disconnect works properly.** Disconnecting a person in the helper now removes this computer from their account on Moson too. If it was their only computer, Moson's director and cloud take over (uses credits). If Moson can't be reached, the person stays until you try again.
- **Add a Moson user** knows when that person is already connected, and stops waiting when they press Not now or close the page. There's a Cancel item while it waits.
- Simpler menu: rendering and Claude are chosen on the site, so the switches are gone from the helper.
- The menu-bar M no longer keeps animating after the rendering engine finishes installing.

## 0.6.1 · 2026-12-11

- **Add a Moson user…** connects a person on moson.ai straight away (no choice of server).
- Everything in 0.6.0: several computers per account, the people connected to this computer with Claude and rendering badges, and films that take turns.

## 0.6.0 · 2026-12-11

- **Several computers, several people.** Connect more than one computer to your Moson account: shots are shared between every computer that's ready, so a film renders faster. Pause one computer any time from the menu or on the site.
- **People connected to this computer.** One Mac or PC can work for several Moson users. The menu lists them with their photo, what the computer is doing for each, and badges for Claude and rendering. Hover a person for their films, the Render here and Direct with Claude switches, Open, and Disconnect. With more than 3 people, **More…** opens a window with everyone (Mac).
- **Films take turns.** When someone has several films rendering, their computers take one shot from each film in turn, so a short film doesn't wait behind a long one.

## 0.5.0 · 2026-12-11

- **Rendering engine 5.2 LTS.** Moson now renders every shot with one rendering engine series, set by Moson (5.2 LTS now), so shots from different computers and the cloud look the same. The helper uses the copy of that series on your computer (its own first). If your computer has another version, the menu shows an **Update to 5.2.5…** item (or press Update in Moson's Rendering window) and the helper installs Moson's own copy. The one you already have stays as it is.
- Renders wait while an update is needed, then carry on by themselves.

## 0.4.5 · 2026-12-10

- The menu-bar / tray M animates while something is working (your Claude on a task, a render on your computer, the rendering engine installing): the M lights up stroke by stroke and the dot glows at the end. Still when idle.

## 0.4.4 · 2026-12-10

- Mac: Start Moson Helper at login is on by default (set once on first launch from Applications; turning it off stays off). Windows already did this.

## 0.4.3 · 2026-12-10
- **A simpler menu.** It shows just what matters: which Moson account you're signed in as, whether Claude is
  directing a film right now, and whether your computer is rendering (and which shot). Logs and version details moved out
  of the way (Mac: hold Option when you open the menu; Windows: Details).
- **Renders on your own computer work with moson.ai on Mac.** The rendering engine's built-in Python had no trusted certificates,
  so the render connection to moson.ai failed; it now uses the system's.

## 0.4.2 · 2026-12-10
- **Only one Moson Helper runs at a time.** Opening a second copy (for example straight from Downloads) no longer
  puts a second M in the menu bar: it says Moson Helper is already running. The copy in Applications always wins.

## 0.4.1 · 2026-12-10
- **Mac download is now a disk image.** Open `Moson-Helper-mac.dmg` and drag Moson Helper onto Applications. The disk
  image and the app are both signed and notarized by Apple.

## 0.4.0 · 2026-12-10
- **Installs the rendering engine for you.** If your computer has none and you choose to render on your own computer,
  Moson Helper downloads it, checks it against its maker's checksum and installs it in its own folder (no admin
  needed). Moson's website shows the progress as it goes. One you already have is always used first; Install Rendering
  Engine in the menu does the same by hand.

## 0.3.0 · 2026-12-10
- **Windows:** Moson Helper for Windows 10 and 11. One file: run it and it installs itself (no admin needed),
  starts at login and sits in the notification area by the clock. Uninstall from Settings > Apps.
- **Mac:** signed and notarized by Apple, so it opens without a security warning.
- One-click connect on both: when the helper is running, the Moson website links it to your account by itself.
- Rendering on your own computer no longer makes macOS ask about "modifying apps".
