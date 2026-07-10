# Creature physics — analysis

Developer documentation for how FSMP applies SMP to **creatures and animals**, not just humanoids.
This is engine internals; mod authors want [Creatures and animals](https://github.com/DaymareOn/FSMP-Validator/wiki/22-%E2%80%90-Creatures-and-animals)
on the FSMP-Validator wiki instead.

## What it does

Three cooperating changes let an actor of any race carry SMP physics from config alone:

1. **A skeleton-root resolver** that no longer assumes the humanoid `NPC` node layout, so creature
   skeletons are accepted instead of silently rejected.
2. **A load-time scan** that discovers SMP geometry *baked* into a creature's body/skeleton NIF —
   geometry tagged with `HDT Skinned Mesh Physics Object` that is not an equippable armor addon and
   therefore never triggers the `ArmorAttachEvent` path.
3. **A skeleton default** declared in `defaultBBPs.xml` (`<skeleton model="…" file="…"/>`), keyed
   on the race's skeleton model path, applied when the actor has no baked (embedded-tag) outfit.
   Equipped SMP items do not suppress it.

The whole feature is gated behind `ActorManager::m_enableCreaturePhysics` (config
`enableCreaturePhysics`, **off by default**). The scan runs for every race — creatures, animals,
and playable races alike, so a modded race with a native tail gets its default too. Regular
equipped physics is independent of this path.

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

- `ActorManager` sinks `RE::TESObjectLoadedEvent` (registered in `Events::Register`). On a load, an
  actor (any race) is queued in `m_pendingBakedScan` with a retry budget — the 3D is usually not
  built yet at load time. A throttled sweep also queues actors already loaded when the option turns
  on (e.g. the player's mount); each 3D is scanned once (`bakedScanDone`).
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

### Skeleton defaults

`DefaultBBP` parses `<skeleton model="…" file="…"/>` entries into a case-insensitive map keyed on
the (lowercased) model path. After the baked walk, if the actor has **no baked outfit** (no `Armor`
entry flagged `baked`), `scanActorForBakedPhysics` looks up `race->skeletonModels[]` via
`getSkeletonDefaultFile()` and, on a hit, applies the file at the actor root through the same
`addBakedArmor`. Only baked entries stand the default down — an embedded tag is authoritative over
it. Equipped SMP items never suppress it (SMP hair on a playable race, or barding on a horse, must
not rob the race of its default), and neither do the physics-less body `Armor` entries every actor
gets through the armor-attach path.

### The `defaultBBPs/` drop-in folder

`<skeleton>` defaults only pay off if many mods can each register their races, but only one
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
the way. Removing both — plus a skeleton default so authors can physics-enable a whole race without
editing meshes — lets creature outfits (tails, ears, wings, manes, fur) be authored with the exact
same XML workflow as humanoid armor.

## What its limits are

- **Content is still required.** The engine makes creature physics possible; a vanilla creature has
  no jiggle bones on its own. Value depends on custom skeletons/meshes, or on driving existing
  animation bones with physics (as the tail example does).
- **The single `defaultBBPs.xml` is one-winner** in the virtual file system, so skeleton defaults put
  there share the long-standing conflict of that registry. The `defaultBBPs/` folder (above) sidesteps
  it — a mod drops its own file with no clash; the baked-tag method is conflict-free too.
- **A physics-less body `Armor`** is created per creature by the pre-existing armor-attach path
  (any `NPC`-rooted skeleton did this already). It is harmless bookkeeping, not new here, but it is
  why the default only stands down for baked entries, never for equipped or physics-less ones.
- **Discovery is still event-plus-sweep.** The load event covers fresh loads; the throttled sweep
  covers actors already loaded when the option turns on, and 3D rebuilds. A cleaner state-based
  reconciliation is tracked in issue #429.

## Where the code lives

Code links point at the `feat-creature-smp` branch until it merges.

- [`src/ActorManager.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/ActorManager.cpp) —
  `getActorRootNode`, `ProcessEvent(TESObjectLoadedEvent)`, `drainPendingBakedScans`,
  `scanActorForBakedPhysics`, `Skeleton::addBakedArmor`, `Skeleton::hasArmorForNode`.
- [`src/ActorManager.h`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/ActorManager.h) —
  the `TESObjectLoadedEvent` sink, `m_enableCreaturePhysics`, `m_pendingBakedScan`.
- [`src/hdtDefaultBBP.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/hdtDefaultBBP.cpp) /
  [`.h`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/hdtDefaultBBP.h) —
  `scanEmbeddedBBP`, `getSkeletonDefaultFile`, `<skeleton>` parsing.
- [`src/Events.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/Events.cpp) —
  the `ScriptEventSourceHolder` sink registration.
- [`src/GlobalConfig.*`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/GlobalConfig.h),
  [`src/config.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/config.cpp),
  [`src/UI/FSMPMenu.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/feat-creature-smp/src/UI/FSMPMenu.cpp) —
  the `enableCreaturePhysics` config field and the menu toggle.
