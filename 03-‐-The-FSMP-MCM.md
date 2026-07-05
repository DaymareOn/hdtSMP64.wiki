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
- **Logs** — your log level, and the node-tampering audit (see [Diagnostics](#diagnostics-find-the-mod-breaking-smp) below).
- **Presets** — load a ready-made configuration.

## Simplification

These options keep visuals where they matter and drop physics where it won't be noticed:

- **Disable SMP hair when there's a wig** — skips hair physics under a wig.
- **No SMP for your PC when in 1st person view** — skips your character's physics while in first person.
- **Disable physics while using furniture** — see below.
- **Skip physics for dead actors** — see below.
- **SMP is always on below this distance** — never cull skeletons closer than this.
- **Skip SMP for NPCs smaller on screen than** — drop physics for NPCs too small on screen; see below.
- **Maximum SMP NPC number** / **Auto adjust the max number of SMP NPCs** — cap how many NPCs get physics at once.

### Disable physics while using furniture

When enabled, FSMP stops calculating physics for **any actor bound to a furniture reference** — sitting on a chair or throne, sleeping in a bed, working a crafting station, or standing on a furniture idle marker (leaning, sweeping, praying). While an actor is anchored to furniture the body barely moves, so its cloak/skirt/hair physics is mostly wasted work. A tavern full of seated patrons or a busy throne room is where this pays off.

- **Applies to everyone**, the player included — sit down and your own physics pauses too.
- **Mounts are unaffected.** A horse is not a furniture reference, so a rider's cloak keeps flowing while mounted.
- **Default: off.** Toggle it in the MCM.
- **Trade-off:** a seated NPC's hair/cloth freezes in place instead of settling. If you like physics on seated actors, leave it off.
- **Automatic recovery:** physics resumes on the frame the actor stands up and leaves the furniture — nothing to reset.

### Skip physics for dead actors

When enabled, FSMP stops calculating physics for **dead, non-player actors** (corpses). Battlefields and dungeons can leave many bodies lying around; their hair and clothing physics keep costing CPU time even though nobody is looking at a settling corpse. Skipping them recovers that time.

- **Your character is never affected** — only non-player actors that are dead.
- **Default: off.** It is enabled in the **Performance** preset and off in the others.
- **Trade-off:** with it on, a corpse's hair/cloth freezes instead of settling. If you like physics on bodies, leave it off.
- **Verifying:** dead actors show as deactivated in `smp detail` (see [Console commands](04-‐-Console-commands)).

### Skip SMP for small on-screen NPCs

`minScreenSizePercent` skips SMP for **non-player** NPCs whose projected size on screen is below a percentage of the screen height — i.e. NPCs far enough that they appear tiny, where physics isn't noticeable. It uses the scene field of view, so it stays consistent as your FOV changes.

- **Your character is never affected.**
- **Default: off (0%).** The slider enables it; higher values cull more aggressively (more distant/small NPCs lose physics). The **Performance** preset uses `2.5%`, **Reasonable** uses `1.5%`.
- **Trade-off:** set too high and physics will visibly "pop in" as NPCs approach. Small values (≈1–3%) cull only clearly-tiny NPCs.
- **Verifying:** culled NPCs show as deactivated in `smp detail` (see [Console commands](04-‐-Console-commands)).

## Diagnostics: find the mod breaking SMP

On the **Logs** page, **Audit node tampering (find the mod breaking SMP)** turns on a diagnostic that names the mod corrupting FSMP's skeletons. When another mod detaches a node FSMP manages — to swap a mesh, hide a part, re-parent something — the physics on that actor breaks (hair/cloth stiffens, snaps, or stops). With the audit on, FSMP logs every such detach together with the DLL responsible.

- **Default: off**, and there is no cost while off.
- **Takes effect after a game restart** — unlike the other MCM options, this one does *not* apply immediately. The audit is set up once, when FSMP loads, so ticking the box saves the setting but only starts watching at the next launch.
- **How to use it:** tick it, set a high log level, restart, reproduce the bug, then search `hdtSMP64.log` for `[FSMP-Audit]`. Any caller that isn't `hdtSkinnedMeshPhysics.dll` is your culprit. Turn it back off when you're done. Full walkthrough: [Another mod is breaking FSMP's skeletons](05-‐-Solving-problems#another-mod-is-breaking-fsmps-skeletons-node-tampering-audit).
- **Works on SE/AE and VR.**
