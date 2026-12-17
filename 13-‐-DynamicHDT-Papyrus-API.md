# DynamicHDT — controlling SMP from Papyrus

DynamicHDT is a set of **native Papyrus functions** FSMP exposes so a script can change physics on a live actor: swap the XML an item uses, ask which XML it's using, freeze or unfreeze individual bones, pin a bone's position on chosen axes, or rebuild an actor's physics. This is the scripting hook behind effects like "stiffen the cloak while sneaking" or "freeze jiggle during a cutscene."

It is derived from SesamePaste's [DynamicHDT](https://www.nexusmods.com/skyrimspecialedition/mods/63017) (MIT); FSMP ships the script and provides the functions from the DLL.

## How to call it

The script is declared `Scriptname DynamicHDT hidden` and every function is `global`, so you call them on the script name, with no instance:

```papyrus
bool ok = DynamicHDT.ReloadPhysicsFile(akActor, akArma, "SKSE\Plugins\hdtSkinnedMeshConfigs\MyMod.xml", true)
```

**Physics-file paths** are relative and must look exactly like the path embedded in the NIF (see [Linking the NIF to the XML](https://github.com/DaymareOn/FSMP-Validator/wiki)), e.g. `SKSE\Plugins\hdtSkinnedMeshConfigs\MyMod.xml`.

**`persist`** (on the swap functions) decides how long a change lasts. With `persist = false` the swap holds until the next save reload or re-equip. With `persist = true` FSMP records it in the **SKSE co-save** (per save game) and re-applies it automatically when the actor's armor is re-attached or the save is reloaded. (Persisted overrides are keyed by actor + the original file path, because the ArmorAddon's form ID isn't available at re-attach time.)

**`verbose_log`** prints `[DynamicHDT]` diagnostics to the console; leave it `false` in shipped scripts.

## Functions

### ReloadPhysicsFile

```papyrus
bool Function ReloadPhysicsFile(Actor on_actor, ArmorAddon on_ARMA_item, String new_physics_file_path, Bool persist, Bool verbose_log = false) native global
```

Retargets one **worn ArmorAddon** on `on_actor` to a new physics XML and rebuilds it in place. Current bone poses are carried across, so the cloth/hair does **not** snap or lose its motion. If the item already uses that path it's a no-op (still returns `true`). Returns `true` on success, `false` if the actor or item couldn't be found.

### SwapPhysicsFile

```papyrus
bool Function SwapPhysicsFile(Actor on_actor, String old_physics_file_path, String new_physics_file_path, Bool persist, Bool verbose_log = false) native global
```

Same as `ReloadPhysicsFile`, but it finds the item by its **current physics-file path** (`old_physics_file_path`) instead of by ArmorAddon object. Use this when you know the original XML path but don't have an `ArmorAddon` reference to pass. Returns `true` on success.

### QueryCurrentPhysicsFile

```papyrus
String Function QueryCurrentPhysicsFile(Actor on_actor, ArmorAddon on_ARMA_item, Bool verbose_log = false) native global
```

Returns the physics-XML path that ArmorAddon is currently using on that actor, or an empty string if it isn't found. Useful to read the original path before swapping, so you can swap back later.

### TogglePhysics

```papyrus
Bool[] Function TogglePhysics(Actor actor, String[] boneNames, Bool on) native global
```

Turns physics **on** (dynamic) or **off** (frozen/kinematic) for the named bones on that actor. Velocities and forces are wiped as part of the toggle, so a bone never jumps or explodes when it switches.

- `boneNames` — physics-bone names, e.g. `"NPC L Breast"`, `"HDT Belly"`.
- Returns a `Bool[]` the same length as `boneNames`; each entry is that bone's **previous** state (`true` = was dynamic, `false` = was kinematic or not found).
- A zero-mass bone can't be made dynamic, so requesting `on = true` on one is silently ignored for that bone.

### LockTranslation

> **Not in any FSMP release yet.** This function is written but not merged (PR#415): no FSMP build, release candidate included, contains it.

```papyrus
Bool[] Function LockTranslation(Actor actor, String[] boneNames, Bool lockX, Bool lockY, Bool lockZ) native global
```

Pins the named bones' **position** on the chosen world axes while leaving them free to rotate: the bone still jiggles in place under physics but can't drift along a locked axis. This is different from `TogglePhysics`, which freezes a bone completely (kinematic) — a `LockTranslation`-ed bone stays a live, rotating physics body. Any velocity on a newly locked axis is dropped so the bone doesn't coast.

- `boneNames` — physics-bone names, e.g. `"NPC L Breast"`, `"HDT Belly"`.
- `lockX` / `lockY` / `lockZ` — which **world** axes to freeze. `true` locks that axis, `false` frees it. Because the axes are world-space, a bone locked on all three is held at a fixed point *in the world* — best while the actor is stationary or for tightly-scripted moments; on a walking actor a fully-locked bone would lag behind the body.
- Returns a `Bool[]` the same length as `boneNames`; each entry is `true` if that bone was found on the actor and locked, `false` if it wasn't found.
- The lock is **session-only** (not written to the co-save) and fully reversible: call again with the axis set to `false` to restore normal movement — no mass or motion is lost. To unlock everything, pass all three as `false`.

### ResetPhysics

```papyrus
Function ResetPhysics(Actor actor, Bool full) native global
```

Rebuilds the actor's SMP physics systems. Runs on the next frame.

- `full = true` — **full reset**: bones snap to the reference pose and all velocity is lost.
- `full = false` — **soft reset**: systems are rebuilt but the current poses and velocities are kept.

## Example

```papyrus
; Stiffen the player's cloak while sneaking, remember it across saves,
; then put it back when standing.
String cloak    = "SKSE\Plugins\hdtSkinnedMeshConfigs\cloak.xml"
String cloakOn  = "SKSE\Plugins\hdtSkinnedMeshConfigs\cloak_stiff.xml"

Event OnSneakStateChanged(Bool abSneaking)
    If abSneaking
        DynamicHDT.SwapPhysicsFile(PlayerRef, cloak, cloakOn, true)
    Else
        DynamicHDT.SwapPhysicsFile(PlayerRef, cloakOn, cloak, true)
    EndIf
EndEvent
```

## Notes

- The functions are provided by the FSMP DLL and the `DynamicHDT.psc` script ships with FSMP — both are always installed, so the API is available whenever FSMP is.
- These are runtime overrides. They never modify your NIF or XML files on disk.
