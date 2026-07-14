# Running Blue Archive JP (PC client) on niri via Proton

Notes from getting the Yostar PC client of Blue Archive JP running under
[niri](https://github.com/YaLTeR/niri) (a scrollable-tiling Wayland
compositor) with Steam-as-Proton-provider on a dual-boot machine, where the
game's install lives on the Windows NTFS partition.

None of this is niri- or Blue-Archive-specific in the deep sense — most of
it applies to any "install a non-Steam Windows game with Proton, files
living on another drive, under a tiling Wayland compositor" situation. The
Steamworks-handshake issue is specific to games that bundle an optional
Steamworks SDK without actually being sold on Steam.

## Setup

- Steam installed via **Flatpak** (`com.valvesoftware.Steam`)
- Game installed on a separate NTFS drive (Windows dual-boot), not inside
  Steam's own library
- Proton 9.0, via `SteamLinuxRuntime_sniper`

## Problem 1 — drive isn't mounted

niri has no automount daemon by default (unlike GNOME's GVfs). If the NTFS
drive isn't mounted before Steam tries to read the game's install path,
nothing works, silently.

```bash
udisksctl mount -b /dev/sdX1
```

For it to persist across reboots, run [`udiskie`](https://github.com/coldfix/udiskie)
as a niri `spawn-at-startup`:

```kdl
spawn-at-startup "/usr/bin/udiskie" "-a" "-T" "-N"
```

Note: udiskie only auto-mounts drives on **hotplug**, not drives already
attached at boot/login. First boot after enabling it, you may still need to
mount manually once.

## Problem 2 — a trailing dot in the drive label breaks every path lookup

Windows silently strips trailing dots (and spaces) from *each component* of
a path when resolving it via the Win32 API — a decades-old DOS-compatibility
quirk. If your NTFS volume label ends in a dot (ours was literally named
`A.R.O.N.A.`), Linux mounts it at `/media/<user>/A.R.O.N.A.` verbatim, but
Wine's `CreateProcess` normalizes the path *before* even asking the
filesystem for it — so `Z:\media\ginhikari\A.R.O.N.A.\...` silently becomes
`Z:\media\ginhikari\A.R.O.N.A\...` (dot dropped), which doesn't exist, and
you get `ERROR_FILE_NOT_FOUND` with no useful error message anywhere.

**Fix**: symlink the drive (or the specific folder you need) to a path with
no dots in any component:

```bash
ln -s "/media/ginhikari/A.R.O.N.A./YostarGames" ~/Games/YostarGames
```

Point Steam at the game through the symlink, not the raw mount path.

**Gotcha**: if the game's launcher/loader expects to find the actual game
as a *sibling* directory next to itself (ours did — the Electron-based
updater looks for `../BlueArchive_JP/` relative to its own exe), you have
to symlink the **parent** directory, not just the specific exe's folder,
or you'll break that sibling relationship and the launcher will report
"can't find game files" even though the game itself runs fine standalone.

## Problem 3 — Flatpak Steam's sandbox can't see your home directory

Flatpak Steam's default filesystem permissions only cover `/media`, `/mnt`,
`/run/media`, and a handful of specific `xdg-*` paths — **not** arbitrary
locations under `$HOME`. If your symlink lives at `~/Games/...`, Steam's
sandboxed process literally cannot see it, and the shortcut fails to
launch with no useful error (it just silently fails to find the exe).

```bash
flatpak override --user com.valvesoftware.Steam --filesystem=/home/you/Games
```

## Problem 4 — non-Steam shortcut `LaunchOptions` doesn't support `%command%`

`%command%` substitution (the thing that lets you write
`PROTON_LOG=1 %command%` for a real, Steam-owned game) is **not** honored
for manually-added non-Steam shortcuts. If you include the literal string
`%command%` in a shortcut's LaunchOptions, Steam doesn't substitute it —
it mangles the ordering, effectively trying to execute your *extra
arguments* as the program and your real command as arguments to it. The
game will "launch" for under a second and silently exit.

For shortcuts, just write the extra arguments plainly — they get appended
after the exe automatically:

```
"BlueArchive.exe" -screen-fullscreen 0
```

not

```
%command% "BlueArchive.exe" -screen-fullscreen 0    ← breaks shortcuts specifically
```

## Problem 5 — bundled Steamworks SDK blocks the launch entirely

Many games that were never actually sold on Steam still link the
Steamworks SDK for optional features (overlay, rich presence). On native
Windows, if Steam isn't running, `SteamAPI_Init()` just fails fast and the
game continues without those features — normal, expected, silent.

Under Proton, if a *real* Steam client **is** running (because that's how
you launched the game), `SteamAPI_Init()` attempts a real handshake using
whatever appid the game's `steam_appid.txt` specifies. If your account
doesn't hold a license for that appid (it won't — the game was never
purchased through Steam), the handshake fails with
`SteamAPI_Init() failed; connect to global user failed` — but instead of
silently continuing (like it would with Steam absent), some games show a
small blocking native dialog and refuse to proceed further.

Diagnosing this took inspecting the actual X11 window properties
(`xprop`), since the dialog's content didn't render — its title was
literally `"Steam"` and it carried Steam's own `STEAM_GAME` property,
confirming it as a real steamclient-created window, not part of the
game/launcher's own UI.

Things that did **not** fix it:
- Removing `steam_appid.txt` (the appid check is compiled in, not read
  from the loose file at runtime for this game)
- `WINEDLLOVERRIDES="steamclient=d"` (Proton's own Steamworks shim isn't
  named `steamclient.dll` — it's a builtin the Proton wine build
  implements directly)

What worked: **skip the bundled launcher/updater entirely** and point the
Steam shortcut directly at the actual game executable (via its own native
loader, if it has one — ours used a separate anti-tamper loader exe that
takes the game exe as an argument). The bare game binary didn't hit the
same blocking Steamworks path the Electron-based launcher did.

```
Exe:            xldr_loader.exe
LaunchOptions:  "BlueArchive.exe" [game args...]
```

(Kept a second shortcut pointed at the original launcher, only for
running its updater on patch days.)

## Problem 6 — window fights itself when switching fullscreen ↔ windowed

This one wasn't specific to any earlier step — even once the game launched
cleanly, switching display mode from its own in-game settings caused a
visible flicker: the window kept resizing back and forth between two
close-but-different sizes (`1248x1057` and `1249x732` in our trace),
forever.

Confirmed via `WINEDEBUG=+winpos,+win,+x11drv` that this was a genuine
back-and-forth `NtUserSetWindowPos` loop — the game and Wine's window
layer never converged on an agreed size under niri's compositor model.
Making the window floating (`open-floating true` in a niri
`window-rule`) didn't fix it — it doesn't stop the *client* from fighting
itself.

**Fix**: run the whole game inside a **Wine virtual desktop** — a single,
Wine-internally-managed fixed-size surface, so the game's internal window
never talks to the host compositor directly at all:

```
Exe:            <compatdata>/pfx/drive_c/windows/system32/explorer.exe
LaunchOptions:  /desktop=BlueArchive,1600x900 "Z:\path\to\xldr_loader.exe" "BlueArchive.exe" -screen-fullscreen 0
```

`explorer.exe` in a Wine prefix is a real file (usually a symlink into the
Proton distribution's own wine build) — point the Steam shortcut's `Exe`
field directly at it inside the specific compatdata prefix, and let
`LaunchOptions` carry the `/desktop=` flag plus the real target chain.

Everything the game does internally (fullscreen toggles, resize attempts)
now happens *inside* that one stable Wine-managed window, which niri just
sees as a single ordinary toplevel — completely sidesteps the negotiation
loop.

## Manually editing `shortcuts.vdf` and `config.vdf`

If you're scripting any of this rather than using Steam's "Add a
Non-Steam Game" dialog: **Steam must be fully closed** while you write
these files, or it silently overwrites your changes with its own
in-memory state when it next exits.

- `shortcuts.vdf` — binary VDF (not the plain-text VDF format used
  elsewhere in Steam's config). One entry per shortcut, keyed by index
  string (`"0"`, `"1"`, ...). Each shortcut's `appid` is a 32-bit
  CRC32 of `exe_path + app_name`, with the high bit set:

  ```python
  legacy_id = (binascii.crc32((exe + appname).encode()) & 0xffffffff) | 0x80000000
  ```

- `config.vdf`'s `CompatToolMapping` section needs an entry keyed by the
  **64-bit** form of that same id, to pin a specific Proton version:

  ```python
  compat_key = (legacy_id << 32) | 0x02000000
  ```

  ```
  "CompatToolMapping"
  {
      "<compat_key>"
      {
          "name"      "proton_9"
          "config"    ""
          "priority"  "250"
      }
  }
  ```

Changing the `Exe` path changes the legacy id (since it's derived from the
exe path + name) — remember to update both files together, and clean up
the old, now-orphaned `compatdata/<old_id>/` prefix directory.

## Summary of the final working config

- NTFS drive mounted via `udiskie`
- Dot-free symlink at `~/Games/YostarGames` → the real mount, preserving
  the launcher/game sibling-folder relationship
- Flatpak override granting Steam sandbox access to `~/Games`
- Shortcut's `Exe` = Wine's `explorer.exe` inside the game's own
  compatdata prefix
- `LaunchOptions` = `/desktop=BlueArchive,1600x900 "<loader>" "<game.exe>" -screen-fullscreen 0`
- Separate second shortcut pointed at the original updater/launcher, used
  only on patch days
