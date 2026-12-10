# Moson Helper

The app that connects your own Claude and your own Blender to your Moson account. Version in `desktop/VERSION`;
each version below becomes the GitHub release notes (scripts/publish_helper.sh).

## 0.5.0 · 2026-12-11

- **Blender 5.2 LTS.** Moson now renders every shot with one Blender series, set by Moson (5.2 LTS now), so shots from different computers and the cloud look the same. The helper uses the copy of that series on your computer (its own first). If your Blender is another version, the menu shows **Update Blender to 5.2.5…** (or press Update in Moson's Blender window) and the helper installs Moson's own copy from blender.org. Your own Blender stays as it is.
- Renders wait while an update is needed, then carry on by themselves.

## 0.4.5 · 2026-12-10

- The menu-bar / tray M animates while something is working (your Claude on a task, a render on your Blender, Blender installing): the M lights up stroke by stroke and the dot glows at the end. Still when idle.

## 0.4.4 · 2026-12-10

- Mac: Start Moson Helper at login is on by default (set once on first launch from Applications; turning it off stays off). Windows already did this.

## 0.4.3 · 2026-12-10
- **A simpler menu.** It shows just what matters: which Moson account you're signed in as, whether Claude is
  directing a film right now, and whether Blender is rendering (and which shot). Logs and version details moved out
  of the way (Mac: hold Option when you open the menu; Windows: Details).
- **Renders on your own Blender work with moson.ai on Mac.** Blender's built-in Python had no trusted certificates,
  so the render connection to moson.ai failed; it now uses the system's.

## 0.4.2 · 2026-12-10
- **Only one Moson Helper runs at a time.** Opening a second copy (for example straight from Downloads) no longer
  puts a second M in the menu bar: it says Moson Helper is already running. The copy in Applications always wins.

## 0.4.1 · 2026-12-10
- **Mac download is now a disk image.** Open `Moson-Helper-mac.dmg` and drag Moson Helper onto Applications. The disk
  image and the app are both signed and notarized by Apple.

## 0.4.0 · 2026-12-10
- **Installs Blender for you.** If your computer has no Blender and you choose to render on your own Blender, Moson
  Helper downloads Blender 4.4.3 from blender.org, checks it against blender.org's checksum and installs it in its
  own folder (no admin needed). Moson's website shows the progress as it goes. A Blender you already have is always
  used first; Install Blender in the menu does the same by hand.

## 0.3.0 · 2026-12-10
- **Windows:** Moson Helper for Windows 10 and 11. One file: run it and it installs itself (no admin needed),
  starts at login and sits in the notification area by the clock. Uninstall from Settings > Apps.
- **Mac:** signed and notarized by Apple, so it opens without a security warning.
- One-click connect on both: when the helper is running, the Moson website links it to your account by itself.
- Rendering with your own Blender no longer makes macOS ask about "modifying apps".
