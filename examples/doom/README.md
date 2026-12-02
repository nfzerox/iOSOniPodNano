# Doom for iPhone OS 3 on iPod nano

<img src="docs/screenshot.png" width="240" align="right" alt="Freedoom running in NanoEmu">

[doomgeneric](https://github.com/ozkl/doomgeneric) running as an iPhone OS 3 app, with the
free [Freedoom](https://freedoom.github.io) game data and touch controls under the game view.

It is built the same way as [`examples/nanochat`](../nanochat): plain C on top of the
Objective-C runtime, compiled with the Command Line Tools' clang and the port's ld64,
**without Xcode or an iOS SDK**. Because it targets iPhone OS 3.1.3, it is also a template
for apps on the release the main README recommends for speed.

> **Status:** tested in NanoEmu (iPhone OS 3.1.3) at `523f334`: title screen, menu, new game,
> moving, turning, firing, changing weapon, saving and loading a game, and quitting through
> Doom's Y/N prompt. **Not tested on real hardware.**
> Sound is not implemented.

## Running it in NanoEmu

Prerequisites from the repo root: `./start deps`, `./start build`, `./start build-emu`,
`./start rootfs 3`.

```sh
./examples/doom/build.sh        # fetches doomgeneric + Freedoom (pinned), builds build/doom/Doom.app
./examples/doom/install_emu.sh  # adds it to build/ios3.img (backs up the image first)
./examples/doom/run_emu.sh      # ./start emu 3
```

Doom takes the place of the Nike + iPod icon on the first home screen page.
`install_emu.sh` only edits an image file on the Mac's own disk (`build/ios3.img` unless you
set `DOOM_IMG`) and refuses any image on another volume, so it cannot write to an iPod; this
also means it refuses a checkout kept on an external drive. The first run keeps a copy of the image as it
was (about 900 MB); to undo the install, `mv build/ios3.img.before-doom build/ios3.img`.
`DOOM_IMG=/path/to/image.img` installs into another image; `run_emu.sh` always boots
`build/ios3.img`.

## Controls

| Area | Action |
|---|---|
| D-pad (left) | FWD / BACK move, `<` `>` turn; diagonals combine |
| FIRE, USE | fire, open doors / switches |
| MENU | Escape: open and close the menu |
| ENTER | Enter, and "yes" in Doom's Y/N prompts (quit, end game); a new save game is named `SAVE1`, `SAVE2`, ... |
| WPN | next weapon you have |
| MAP | automap |

On iPhone OS 3 the touch driver currently reports one finger at a time (in NanoEmu and on
hardware), so moving and firing at once is not possible yet.

## How it's built

- `app/doom_ios.c`: the platform layer doomgeneric asks for (`DG_Init`, `DG_DrawFrame`,
  `DG_GetKey`, ...). Frames go to a `CALayer` through `CGBitmapContextCreateImage`; a 35 Hz
  `NSTimer` drives `doomgeneric_Tick`. Doom's config file and saves go to
  `/var/mobile/Library/Doom`.
- `build.sh`: clones doomgeneric at a pinned commit, applies
  `patches/doomgeneric-no-zenity.patch` (drops the Linux `zenity` error box, which calls
  `system()`), downloads Freedoom 0.13.0 and checks its SHA-256, compiles for
  `armv6-apple-ios3.1` against the Command Line Tools' libc headers, and links with
  `tools/link_ios3.sh`.
- `tools/link_ios3.sh`: generates link stubs for exactly the symbols the objects import
  (libSystem, libgcc_s, libobjc, CoreGraphics, UIKit; `n31/sdk` only has iOS 4 stubs), then
  links with entry point `__start` (no `crt1.o`).
- `install_emu.sh`: mounts the raw HFS+ image, runs `tools/check_imports.py` against **that
  image's** `dyld_shared_cache_armv6`, copies the app, edits the home screen layout, adds it
  to `com.apple.mobile.installation.plist`, resets the LaunchServices and icon caches like
  nanochat does, then runs `hfs_fix_owners.py` and `fsck_hfs` like `build_ios3_rootfs.py`.

## Things we learned (iPhone OS 3)

- **Compiler helpers live in `libgcc_s.1.dylib`, not libSystem.** On 3.1.3, `___divsi3`,
  `___udivsi3`, `___modsi3`, `___fixdfdi` and friends (and `___clear_cache`) are only exported
  by libgcc_s. Bound to a libSystem stub they link fine and then fail at launch;
  `tools/check_imports.py` catches this before the app reaches an image.
- **No `__*_chk` functions or stack guard.** iPhone OS 3's libSystem predates them, so the
  build uses `-D_FORTIFY_SOURCE=0 -fno-stack-protector`.
- **Load big files after launch.** To stay clear of SpringBoard's launch watchdog, the app
  shows its window first and loads the WAD from `performSelector:withObject:afterDelay:`
  instead of inside `applicationDidFinishLaunching:`.
- **`com.n31.*` bundle IDs** get the native 240×432 layout, as nanochat's README notes.

## Licenses

Apart from the icon and `patches/` (both below), the files in this folder are MIT, like the
rest of the repository. `build.sh` downloads the two third-party parts at build time, so
neither is committed here: [doomgeneric](https://github.com/ozkl/doomgeneric) is
GPL-2.0-or-later and [Freedoom](https://freedoom.github.io) is BSD-3-Clause. Their license
files, Freedoom's credits and a `SOURCE.txt` pointing to the exact sources are copied into
`Doom.app`, which as a whole is a GPL program because it links doomgeneric.

- `patches/doomgeneric-no-zenity.patch` changes doomgeneric and is GPL-2.0-or-later like it.
- `app/Icon.png` is cropped from Freedoom's title screen; its license is in
  `app/ICON-LICENSE.txt`.

DOOM is a trademark of id Software. This example is not affiliated with id Software and uses
only Freedoom's free game data; nothing from id Software's commercial WADs is used.
