# The FSMP MCM

The **FSMP MCM** is an in-game Mod Configuration Menu (SkyUI) that lets you change FSMP's settings without editing files by hand. It is a separate, optional download — install it alongside FSMP and open it from the in-game **Mod Configuration** menu.

## How it works

The MCM writes your choices into `Data\SKSE\Plugins\hdtSkinnedMeshConfigs\configs.xml` and then runs `smp reset` for you, so most changes apply immediately, without a restart. (If [PrivateProfileRedirector SE](https://www.nexusmods.com/skyrimspecialedition/mods/18860) is installed, a restart may be needed — see [Configuration](03-‐-Configuration).)

Anything you can set in the MCM you can also set by hand in `configs.xml`; the MCM is just a friendlier front-end. For the deeper meaning of each setting, see [Configuration](03-‐-Configuration) and the [commented configs.xml](https://raw.githubusercontent.com/DaymareOn/hdtSMP64/refs/heads/master/configs/configs.xml).

## Presets

The **Presets** page lets you load a ready-made configuration (Performance, Reasonable, Quality, …). Loading a preset overwrites the matching settings; you can then fine-tune individual options afterwards.

## Pages

- **Commands** — the master SMP on/off switch and buttons for the console commands (`smp reset`, `smp list`, `smp detail`, …; see [Console commands](04-‐-Console-commands)).
- **Simplification** — turn physics off where it isn't worth computing, to save performance (see below).
- **Performance** — simulation quality, frequency and frame-time budget.
- **Wind** — FSMP-native wind.
- **Presets** — load a ready-made configuration.

## Simplification

These options keep visuals where they matter and drop physics where it won't be noticed:

- **Disable SMP hair when there's a wig** — skips hair physics under a wig.
- **No SMP for your PC when in 1st person view** — skips your character's physics while in first person.
- **Skip physics for dead actors** — see below.
- **SMP is always on below this distance** — never cull skeletons closer than this.
- **Skip SMP for NPCs smaller on screen than** — drop physics for NPCs too small on screen; see below.
- **Maximum SMP NPC number** / **Auto adjust the max number of SMP NPCs** — cap how many NPCs get physics at once.

### Skip physics for dead actors

When enabled, FSMP stops calculating physics for **dead, non-player actors** (corpses). Battlefields and dungeons can leave many bodies lying around; their hair and clothing physics keep costing CPU time even though nobody is looking at a settling corpse. Skipping them recovers that time.

- **Your character is never affected** — only non-player actors that are dead.
- **Default: off.** It is enabled in the **Performance** preset and off in the others.
- **Trade-off:** with it on, a corpse's hair/cloth freezes instead of settling. If you like physics on bodies, leave it off.
- **Verifying:** dead actors show as deactivated in `smp detail` (see [Console commands](04-‐-Console-commands)).

### Skip SMP for small on-screen NPCs

`minScreenSizeFraction` skips SMP for **non-player** NPCs whose projected size on screen is below a fraction of the screen height — i.e. NPCs far enough that they appear tiny, where physics isn't noticeable. It uses the scene field of view, so it stays consistent as your FOV changes.

- **Your character is never affected.**
- **Default: off (0).** The slider enables it; higher values cull more aggressively (more distant/small NPCs lose physics). The **Performance** preset uses `0.025`, **Reasonable** uses `0.015`.
- **Trade-off:** set too high and physics will visibly "pop in" as NPCs approach. Small values (≈0.01–0.03) cull only clearly-tiny NPCs.
- **Verifying:** culled NPCs show as deactivated in `smp detail` (see [Console commands](04-‐-Console-commands)).
