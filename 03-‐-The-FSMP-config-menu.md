# The FSMP config menu

FSMP has an **in-game configuration menu** that lets you change its settings without editing files by hand. It is drawn directly by FSMP through the **[SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)**, a free, separate requirement. This replaces the old SkyUI "FSMP MCM" (and its SkyUI / JContainers / PapyrusUtil / ConsoleUtil requirements are no longer needed).

## Opening the menu

1. Install the **SKSE Menu Framework** — see its mod page for requirements.
2. In game, open the framework's **Mod Control Panel** (default hotkey is set by the framework).
3. Choose the **FSMP** section. Each page below is one entry there.

If the framework is not installed, FSMP still runs normally — you just won't see the menu. You can then configure FSMP by editing [`configs.json`](03-‐-Configuration) or with the [`smp` console commands](04-‐-Console-commands).

## How it applies and saves

When you change a value, FSMP writes it to `Data\SKSE\Plugins\hdtSkinnedMeshConfigs\userConfigs.json` and reloads + resets the physics world (the same thing `smp reset` does), so changes apply immediately without a restart. Sliders apply when you release them; toggles and buttons apply on click.

`configs.json` holds the **shipped defaults** and may be replaced when you update FSMP; your changes go to **`userConfigs.json`**, which FSMP never ships, so **your settings survive updates**. At load, `userConfigs.json` is layered on top of `configs.json`, so anything you never changed keeps the current default.

> If [PrivateProfileRedirector SE](https://www.nexusmods.com/skyrimspecialedition/mods/18860) is installed it does not affect `configs.json` (it only caches `.ini` files), so no restart is needed.

## Pages

### Simplification

Keep visuals where they matter and drop physics where it won't be noticed:

- **Disable SMP hair when there's a wig** — skips hair physics when an armor occupies the hair/longhair slot.
- **Hide SMP hair when invisible** — hides physics hair while an invisibility effect (spell or potion) is active, so it doesn't linger on an invisible actor. Off by default.
- **No SMP for your character in 1st person view** — skips your character's physics while in first person.
- **Always-on distance** — never cull skeletons closer than this many units (useful for an NPC just behind the camera).
- **Min screen size %** — skip non-player skeletons smaller than this share of screen height; `0` disables the check.
- **Skip dead actors** — skip physics for dead non-player actors (corpses). Your character is never affected.
- **Maximum SMP NPCs** / **Auto-adjust the max number of SMP NPCs** — cap how many skeletons get physics at once; with auto-adjust on, FSMP lowers the active count to stay within the frame-time budget.
- **Frame-time budget (ms)** / **Adjustment speed (sample size)** — only used when auto-adjust is on: how many ms/frame FSMP may spend before dropping skeletons, and how many samples it averages before reacting.

### Performance

- **Solver iterations** — Bullet solver accuracy; higher = better, more CPU.
- **ERP** — error-reduction force that pulls constraints back into place each step.
- **Use real time** — drive physics from the real-world clock instead of the in-game clock (more stable under slow-time / very high fps).
- **Simulation frequency (min-fps)** — physics steps per second; never below 60 or Bullet misbehaves. See [Configuration](03-‐-Configuration) for the full explanation.
- **Max sub-steps** — max physics steps per frame; slowdowns occur below `min-fps / maxSubSteps` fps.
- **Limit rotation speed** + **Rotation speed limit** — rotate the player slowly through large turns instead of instantly, to prevent physics explosions.
- **Reset SMP on big unlimited turns** + **Reset angle** — when rotation isn't limited, reset physics on a large turn instead of simulating the whole sweep.

### Wind

- **Enable FSMP-native wind**, then **Wind strength** (gravity is 9.8 for reference), **Distance for no wind** and **Distance for max wind** (wind scales linearly between the two relative to obstructions).

### Validation

- **Mods folder** — your mod manager's mods folder (MO2 `mods/` or Vortex staging). When set, [`smp report`](11-‐-Validating-your-mods-with-smp-report) scans it natively instead of through the virtual file system, which is much faster on big load orders. Leave empty to scan `Data\` through the VFS.

### Logs

- **Log level** — `0 = Fatal, 1 = Error, 2 = Warning, 3 = Message, 4 = Verbose, 5 = Debug`. Higher levels write more to `hdtSMP64.log`.

### Commands

The master **SMP enabled** switch plus buttons for the [console commands](04-‐-Console-commands): basic info, `smp reset`, `smp list`, `smp detail`, `smp dumptree` (player), `smp QueryOverride`, and the validator (`smp report` / `smp report gear`). Their output goes to the console and `hdtSMP64.log`.

### Presets

Load a ready-made configuration — **Default**, **Performance**, **Reasonable**, **Quality**, **Debug**. The currently-matching preset (if any) is marked **(loaded)**. Loading a preset overwrites the physics settings but keeps your **Mods folder**; you can fine-tune individual options afterwards. Presets are JSON files in `Data\SKSE\Plugins\hdtSkinnedMeshConfigs\configsPresets\` — you can add your own.

## Languages

The menu is localized. It picks the locale automatically from Skyrim's own language setting (`sLanguage`);
if there is no matching file it falls back to English, so the menu always works. FSMP ships translations for
every language Skyrim SE offers (English, French, German, Italian, Spanish, Polish, Russian, Japanese,
Chinese). You can force a locale by adding a top-level `"locale"` key to `configs.json` (or `userConfigs.json`), e.g.:

```json
{
  "locale": "fr_fr",
  "smp": { ... }
}
```

The available locales are whatever files are present — nothing is hardcoded. Selection falls back sensibly:
a regional code like `fr_ca` uses `fr_ca.json` if present, else the base `fr.json`, else English.

### Translating FSMP into another locale

Translations live in `Data\SKSE\Plugins\hdtSkinnedMeshConfigs\localization\`, one JSON file per locale,
named by its code — a language (`de.json`) or a region-specific one (`fr_fr.json`, `pt_br.json`). Each file
maps the **English** menu string to its translation:

```json
{
    "Disabling some SMP": "Désactiver du SMP",
    "Disable SMP hair when there's a wig": "Désactiver les cheveux SMP sous une perruque",
    "(loaded)": "(chargé)"
}
```

To add a locale:

1. Copy the shipped **`localization/en.json`** (it lists every string in the menu) to `localization/<code>.json`.
2. Translate only the **values** (the right-hand side); leave the keys (the English) exactly as they are —
   they are how FSMP looks each string up.
3. Keep any placeholders intact: `%d` in `"(%d found)"`, and the `\n` line breaks in the longer tooltips.
4. Any string you leave untranslated (or omit) simply shows in English.
5. Set the game to that language (or add the `"locale"` key above) and reopen the menu.

Translations are welcome — share your `<code>.json` on the mod page or as a pull request.

## See also

- [Configuration](03-‐-Configuration) — the `configs.json` file and deeper explanations of each setting.
- [Console commands](04-‐-Console-commands) — everything the Commands page triggers, from the console.
