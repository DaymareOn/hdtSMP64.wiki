# Creature physics — analysis

Developer documentation for how FSMP applies SMP to **creatures and animals**, not just humanoids.
This is engine internals; mod authors want [Creatures and animals](https://github.com/DaymareOn/FSMP-Validator/wiki/22-%E2%80%90-Creatures-and-animals)
on the FSMP-Validator wiki instead.

## What it does

Three cooperating changes let a non-humanoid actor carry SMP physics:

1. **A skeleton-root resolver** that no longer assumes the humanoid `NPC` node layout, so creature
   skeletons are accepted instead of silently rejected.
2. **A load-time scan** that discovers SMP geometry *baked* into a creature's body/skeleton NIF —
   geometry tagged with `HDT Skinned Mesh Physics Object` that is not an equippable armor addon and
   therefore never triggers the `ArmorAttachEvent` path.
3. **A per-race default** declared in `defaultBBPs.xml` (`<creature skeleton="…" file="…"/>`), keyed
   on the race's skeleton NIF path, applied when a creature has no embedded-tag outfit and nothing
   equipped.

The whole feature is gated behind `ActorManager::m_enableCreaturePhysics` (config
`enableCreaturePhysics`, **off by default**). Humanoids are never touched by the new path.

## How it is architected

### Generalised root resolver

The physics pipeline was already skeleton-agnostic — it builds bones/shapes/constraints from
whatever the NIF and XML reference. The *only* humanoid assumption was where the animated bone tree
is mounted: the old code hardcoded the node name `NPC`, with a single string-matched exception for
the Benthic Lurker skeleton.

`getActorRootNode()` replaces that with a **structural** rule: a correctly built skeleton nests the
bone tree as `NPC` → `NPC Root [Root]` → bones, so a genuine mount `NPC` must contain
`NPC Root [Root]` beneath it. When it does not (a misbuilt creature skeleton, or one lacking `NPC`),
the resolver falls back to `NPC Root [Root]` found from the skeleton root. This reproduces the old
per-skeleton Lurker workaround for *every* misbuilt skeleton, present and future, with no hardcoded
paths, and it is what widens the armor-attach gate to accept creature skeletons.

### Discovery of baked geometry

Creatures that never equip an armor addon never reach the `ArmorAttachEvent` path, so a new
discovery channel was needed. It is built entirely on CommonLibSSE events — **no new binary hooks**,
so it is version-independent across SE/AE/VR:

- `ActorManager` sinks `RE::TESObjectLoadedEvent` (registered in `Events::Register`). On a load, a
  non-humanoid actor (`!TESObjectREFR::IsHumanoid()`) is queued in `m_pendingBakedScan` with a retry
  budget — the 3D is usually not built yet at load time.
- The existing `FrameEvent` handler calls `drainPendingBakedScans()`, which retries each queued
  actor until its 3D exists (then scans) or the budget runs out.
- `scanActorForBakedPhysics()` walks the actor's node tree depth-first. A node carrying the embedded
  tag (`DefaultBBP::scanEmbeddedBBP`, embedded-only — no defaultBBP fallback, so it never auto-tags
  an ordinary body mesh) becomes a baked outfit; equipped-armor subtrees and already-registered
  outfits are skipped so the scan is safe to re-run.

### Reuse of the armor machinery

`Skeleton::addBakedArmor()` registers discovered physics as an ordinary `Armor` entry with an
**empty rename map** — the bones already live in the skeleton, so there is no bone merge, and the
outfit node is used directly as the physics model. Because it is a normal `Armor`, the existing
activation, culling, reset, wind and reload machinery drives it with no special-casing.

### Per-race defaults

`DefaultBBP` parses `<creature skeleton="…" file="…"/>` entries into a case-insensitive map keyed on
the (lowercased) skeleton path. After the baked walk, if the creature has **no armor with actual
physics** (`hasPhysics()`), `scanActorForBakedPhysics` looks up `race->skeletonModels[]` via
`getCreatureDefaultFile()` and, on a hit, applies the file at the actor root through the same
`addBakedArmor`. The gate is "no *physics*", not "no *armor*": a creature body registers as a
physics-less `Armor` through the armor-attach path (its NIF carries no SMP XML), and that must not
suppress the default.

### The `defaultBBPs/` drop-in folder

`<creature>` defaults only pay off if many creature mods can each register their race, but only one
`defaultBBPs.xml` survives the mod manager's virtual file system, so mods shipping that file overwrite
each other. `loadDefaultBBPs()` therefore also scans a sibling `defaultBBPs/` folder: every `*.xml`
there is fed through the same `parseDefaultBBPsDocument` as the single file, in ascending filename
order. The parse is factored out precisely so both sources share one code path. Precedence is decided
purely by feed order plus the pre-existing first-wins `insert`: the single `defaultBBPs.xml` is read
first (stays authoritative), then folder files A→Z, so the folder is purely additive and an empty
folder changes nothing. The runtime uses raw `std::filesystem` to list the directory (the VFS makes
each mod's loose files visible); the `smp report` validator (`discoverDefaultBBPXMLs`) walks the same
file set, so a broken folder entry is reported like a broken `defaultBBPs.xml` entry.

## Why it is useful

It turns a large latent capability into a real, opt-in feature. The simulation core never cared
about species; only the mount-node assumption and the lack of a non-armor discovery path stood in
the way. Removing both — plus a per-race default so authors can physics-enable a whole race without
editing meshes — lets creature outfits (tails, ears, wings, manes, fur) be authored with the exact
same XML workflow as humanoid armor.

## What its limits are

- **Content is still required.** The engine makes creature physics possible; a vanilla creature has
  no jiggle bones on its own. Value depends on custom skeletons/meshes, or on driving existing
  animation bones with physics (as the tail example does).
- **The single `defaultBBPs.xml` is one-winner** in the virtual file system, so per-race defaults put
  there share the long-standing conflict of that registry. The `defaultBBPs/` folder (above) sidesteps
  it — a mod drops its own file with no clash; the baked-tag method is conflict-free too.
- **A physics-less body `Armor`** is created per creature by the pre-existing armor-attach path
  (any `NPC`-rooted skeleton did this already). It is harmless bookkeeping, not new here, but it is
  why the per-race gate checks for physics rather than armor presence.
- **Timing.** Discovery is load-event driven; toggling the feature on mid-game affects creatures
  that load afterwards, not those already streamed in.

## Where the code lives

Code links point at the `feat-creature-smp` branch until it merges.

- [`src/ActorManager.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/ActorManager.cpp) —
  `getActorRootNode`, `ProcessEvent(TESObjectLoadedEvent)`, `drainPendingBakedScans`,
  `scanActorForBakedPhysics`, `Skeleton::addBakedArmor`, `Skeleton::hasArmorForNode`.
- [`src/ActorManager.h`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/ActorManager.h) —
  the `TESObjectLoadedEvent` sink, `m_enableCreaturePhysics`, `m_pendingBakedScan`.
- [`src/hdtDefaultBBP.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/hdtDefaultBBP.cpp) /
  [`.h`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/hdtDefaultBBP.h) —
  `scanEmbeddedBBP`, `getCreatureDefaultFile`, `<creature>` parsing.
- [`src/Events.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/Events.cpp) —
  the `ScriptEventSourceHolder` sink registration.
- [`src/GlobalConfig.*`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/GlobalConfig.h),
  [`src/config.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/config.cpp),
  [`src/UI/FSMPMenu.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/UI/FSMPMenu.cpp) —
  the `enableCreaturePhysics` config field and the menu toggle.
