# Changelog

What changed for players, release by release. The release workflow publishes
the section for a tag as that release's notes (`tools/release-notes.sh`), so a
section is written before the tag is pushed and headed with the version, as
`## 0.3` is for `v0.3`. Anything after the version on that line is the release's
name: `## 0.3 - Head Start` publishes as "E-Rect 0.3 - Head Start". Releases
before 0.3 are on the repository's Releases page.

## 0.3.3 - Bouncers

From wave 21 a new enemy shoulders its way into the crowd. The bouncer is fast
and tough, and whatever it runs into goes flying - so the back half of a late
wave no longer arrives as a wall, but partly over your head and out of reach of
a swing.

Saves, settings and controls from 0.3 onwards carry over unchanged.

### Downloads

| File                       | For                                                   |
| -------------------------- | ----------------------------------------------------- |
| `erect-windows.zip`        | Windows, x86-64                                       |
| `erect-macos.zip`          | macOS 11 or newer, Apple Silicon                      |
| `erect-linux-x86_64.zip`   | Linux, x86-64, glibc 2.39 or newer                    |
| `erect-linux-aarch64.zip`  | Linux, ARM64, glibc 2.39 or newer                     |
| `erect.apk`                | Android, with the on-screen pad                       |
| `erect-web.zip`            | The browser build, to serve from any web server       |
| `erect-psp.zip`            | PSP with custom firmware; unpack to the Memory Stick  |

The Windows, macOS, Linux and PSP archives each carry a README with how to
start the game, the controls and where settings are saved.

### New

- **BOUNCER**, a new enemy from wave 21: brown, ordinary-sized, faster than
  the rest and twice as tough, worth twice the score. Every enemy on the ground
  it runs into is thrown up into the air, carrying on at the speed it was
  walking, so a crowd with one in it comes in partly overhead.

## 0.3.2 - Step Away

Getting ready for itch.io, where most people will play in a fullscreen browser
tab. Escape there belongs to the browser - it leaves fullscreen and the game may
never see it - so P now pauses too, and the browser build pauses on its own
whenever you step away from it. The browser build also carries its licences,
and every release from here on can go to itch.io as well as GitHub.

Saves, settings and controls from 0.3 and 0.3.1 carry over unchanged.

### Downloads

| File                       | For                                                   |
| -------------------------- | ----------------------------------------------------- |
| `erect-windows.zip`        | Windows, x86-64                                       |
| `erect-macos.zip`          | macOS 11 or newer, Apple Silicon                      |
| `erect-linux-x86_64.zip`   | Linux, x86-64, glibc 2.39 or newer                    |
| `erect-linux-aarch64.zip`  | Linux, ARM64, glibc 2.39 or newer                     |
| `erect.apk`                | Android, with the on-screen pad                       |
| `erect-web.zip`            | The browser build, to serve from any web server       |
| `erect-psp.zip`            | PSP with custom firmware; unpack to the Memory Stick  |

The Windows, macOS, Linux and PSP archives each carry a README with how to
start the game, the controls and where settings are saved.

### Changed

- **P pauses as well as Escape** on a keyboard, unless a player's layout has P
  bound to an action. In a fullscreen browser Escape leaves fullscreen instead
  of reaching the game, so P is the pause that keeps the screen.
- **The browser build pauses by itself** when the player steps away: the tab
  is hidden, the page loses focus, or it leaves fullscreen. On Android that
  covers switching apps. A paused game is never resumed by any of these.
- The browser build carries `LICENSE` and `LICENSE-Tiny5.txt` like every other
  archive.
- Releases can be published to itch.io as well as GitHub: with a page named in
  the repository, every tag pushes all seven builds there through butler.

## 0.3.1 - Last Stand

A balance update for two things 0.3 left flat. SINGLE becomes the weapon for
fighting hurt: it hits harder the less health you have and takes some back with
every kill. HORDE waves stop coming in clumps and gaps and march in on a steady
beat instead, without ever crowding the field past its limit.

Saves, settings and controls from 0.3 carry over unchanged.

### Downloads

| File                       | For                                                   |
| -------------------------- | ----------------------------------------------------- |
| `erect-windows.zip`        | Windows, x86-64                                       |
| `erect-macos.zip`          | macOS 11 or newer, Apple Silicon                      |
| `erect-linux-x86_64.zip`   | Linux, x86-64, glibc 2.39 or newer                    |
| `erect-linux-aarch64.zip`  | Linux, ARM64, glibc 2.39 or newer                     |
| `erect.apk`                | Android, with the on-screen pad                       |
| `erect-web.zip`            | The browser build, to serve from any web server       |
| `erect-psp.zip`            | PSP with custom firmware; unpack to the Memory Stick  |

The Windows, macOS, Linux and PSP archives each carry a README with how to
start the game, the controls and where settings are saved.

### Changed

- **SINGLE hits harder the more hurt you are**: the bonus grows in a straight
  line from nothing at full health to one and a half times the damage on the
  brink at level 1, twice at level 2 and two and a half times at level 3.
- **SINGLE heals on a kill**: every enemy or flyer its blow kills gives back 8
  health, up to full. A blast, the wall or another player finishing the enemy
  does not count.
- **HORDE waves keep a beat**: one enemy every half second exactly, instead of
  at random gaps. With the field at its cap the next one waits and comes out
  the moment there is room; the wave's heavies wait for room too, so a horde
  never puts more on the field than the cap allows.

## 0.3 - Head Start

A weapon run that starts in the thick of it, second levels for three boons, an
auto-attack boon, rebindable controls on every platform with keys or buttons,
and a how-to-play screen in English and Russian. PIERCE now slows the game down
around it and LUNGE carries what it hits. And the PSP build runs on real
hardware.

### Downloads

| File                       | For                                                   |
| -------------------------- | ----------------------------------------------------- |
| `erect-windows.zip`        | Windows, x86-64                                       |
| `erect-macos.zip`          | macOS 11 or newer, Apple Silicon                      |
| `erect-linux-x86_64.zip`   | Linux, x86-64, glibc 2.39 or newer                    |
| `erect-linux-aarch64.zip`  | Linux, ARM64, glibc 2.39 or newer                     |
| `erect.apk`                | Android, with the on-screen pad                       |
| `erect-web.zip`            | The browser build, to serve from any web server       |
| `erect-psp.zip`            | PSP with custom firmware; unpack to the Memory Stick  |

The Windows, macOS, Linux and PSP archives each carry a README with how to
start the game, the controls and where settings are saved.

### New

- **HEAD START**, a third weapon run beside the tutorial and the campaign: a
  campaign that starts on wave 7 with 5000 points and the weapon already in
  hand. Each weapon's head start is locked until that weapon has been taken in
  its campaign; the weapon-runs screen greys START out and says so.
- **Second levels for three boons**, offered once the first level is held:
  - DOUBLE JUMP 2 - the air jump comes back when you are hit or caught in a
    blast.
  - FREE DASH 2 - the dash costs a fifth of the energy.
  - SHIELD 2 - a hit the shield takes goes off as a blast that hurts what is
    near.
- **AUTO ATTACK** boon: holding attack keeps swinging with any weapon, resting
  four frames between swings. Not offered while carrying SHOT, which already
  does this.
- **HOW TO PLAY** and **CREDITS** on the title screen: how the game plays,
  scrolling, in English or Russian; and who made it, with its licences and
  version.
- **SETTINGS > CONTROLS**: every game action - left, right, jump, attack, dash,
  slam - can be moved to other keys or buttons, on every platform with a
  keyboard or a pad (not the on-screen touch pad). Each action takes up to
  three, one key may serve several actions, and each scheme can be put back as
  it ships. Pause and the menus keep fixed keys, so a layout can always be
  fixed from the menu.
- **PIERCE slows the game down** while an enemy is within its reach - in a
  straight line from full speed at the tip of the reach to a quarter of the
  speed with the enemy right against you. The slow motion is smooth: frames
  between two steps of the game are drawn part of the way between them.

### Changed

- **LUNGE carries what it hits** instead of knocking it away: the enemy is held
  just inside the tip as the lunge reaches out, keeps taking the swing, and
  walks back in once the swing is over. Each tick of a lunge deals a quarter
  less than before, and an enemy caught next to you takes the whole swing: one
  and a half times what one lunge used to deal.
- When one swing reaches more than one box in the between-wave offer, it takes
  the nearest one in the direction you face. Facing left with a long swing used
  to take the farther one.
- A plain-attack campaign runs until every boon is held, second levels and
  AUTO ATTACK included.
- The developer menu sets each boon to off, level 1 or level 2, and has a row
  for AUTO ATTACK.

### PSP

- Runs on real hardware: tested on a PSP Go (N1000), firmware 6.60 with custom
  firmware, where 0.2 started to a black screen. Loading the soundtracks now
  shows a progress counter instead of a black screen, never asks for more
  memory than is free - running out used to hang the PSP - and plays with as
  many soundtracks as fit, or silently and saying why.
  Floating-point traps, the data cache and the audio thread's stack, all of
  which an emulator forgives, are set up the way real hardware needs.
- Music and settings are found beside the EBOOT, so the game also runs from a
  PSP Go's internal storage (`ef0:`) and from a renamed folder.
- L jumps and R dashes, as well as Cross and Triangle.
- The game is listed as "E-Rect" in the PSP's menu instead of "erect-psp".
- Which head starts are unlocked, and the controls, are saved. Settings files
  from 0.2 are read and carried over.

### Browser and Android

- The browser build starts full-window like a desktop and switches to the
  on-screen pad the first time the page is touched; a key press switches back.
  F2 toggles the pad by hand.
- The APK now carries its version (0.3.0), so Android recognises the next one
  as an update.

### Windows

- `erect.exe` built by the release workflow links the C runtime in, so it no
  longer needs the Visual C++ runtime installed.
