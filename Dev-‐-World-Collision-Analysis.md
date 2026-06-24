# World Collision — Analysis (`<worldCollision>`)

Developer documentation for world collision: the feature that lets dynamic SMP bodies (hair,
cloth, skirts) collide with the nearby **static game world** — floors, walls, furniture — instead
of passing through it. If you are a player, the switch is the `<worldCollision>` setting in the
`<smp>` section of your config; this page is for people reading or changing the code.

## 1. The one-sentence idea

For each active actor, cast short rays to find nearby static world objects, clone each one under a
single fixed scene node, and turn that (unskinned) geometry into a **kinematic per-triangle SMP
collider** by treating it as rigidly bound to one bone — so the actor's hair and cloth bounce off
the real world.

## 2. What it does

While enabled, once per physics frame for each active skeleton:

- Casts **6 axis-aligned line-of-sight rays** (`Actor_CalculateLOS`) out from the actor and keeps
  each object hit within roughly 158 units.
- **Clones** the hit object's node subtree under one shared `"obstruction"` `NiNode` that is parented
  high in the scene graph. That node never moves with any actor, so each cloned collider stays at a
  **fixed world position** — no drift and no per-frame transform maths.
- Builds **one SMP system** over the obstruction node: a single `<per-triangle-shape name="WorldMesh">`
  (in `obstruction.xml`) is mapped to *every* trishape currently under the node, so all live
  obstructions are one collider set.
- Ages each obstruction by a **timeout** and detaches it when it expires, so geometry the actor has
  walked away from is released.

It is gated by `<worldCollision>` in the `<smp>` config section.

## 3. How it is architected

Two halves: turning unskinned world geometry into a collidable body, and managing those bodies'
lifetime.

### 3a. The collider — treating unskinned geometry as statically skinned

The enabling facts (all about how SMP collision actually works):

- SMP only collides **`SkinnedMeshBody`** objects — per-vertex and per-triangle shapes. They are
  added to Bullet with filter group 1 / mask 1.
- **Bones never collide.** They are added with filter group 0 / mask 0 and are skipped by the
  broadphase; they exist only as the kinematic frame the cloth hangs off. So a bone-with-a-box is
  *not* a collider.
- Collision between two bodies is **body-vs-body and tag-gated** (`needsCollision` = `!both-kinematic
  && canCollideWith`); it is **not** scoped by skeleton, system, or scene-graph parent. An empty
  `can-collide-with-tag` list means "collide with everything", so a world collider hits all hair by
  default.
- Per-triangle / per-vertex shapes are normally built from **skinned** meshes (the builder reads the
  mesh's skin partition). Static world meshes are **unskinned**.

So instead of fabricating Skyrim skin structures at runtime, the builder gains an **unskinned path**:
when a mesh has no `NiSkinInstance`, it is treated as rigidly bound (weight `1.0`) to a **single
bone = its parent node**, with the mesh's local transform as the bind. Vertex positions and triangle
indices are read **directly from the live geometry buffers** (`rendererData->rawVertexData` /
`rawIndexData`), decoding full- or half-precision positions with the same `VertexDesc` the engine
uses (F16C for halves). Nothing is written back into the NIF — the geometry is only read. Because the
default bone template has **mass 0**, that bone is kinematic and the resulting body is a static
collider.

### 3b. The lifecycle — `ActorManager::World`

| Piece | Role |
| --- | --- |
| `Skeleton::manageWorldCollisions` | Per active actor: the 6-ray probe and distance gate; hands hits to the `World`, then prunes. |
| `ActorManager::World` | Owns the single `"obstruction"` root node, the list of live obstructions (each a cloned subtree + timeout), and the shared physics system. |
| `World::attachObstruction` | Clones the hit object under the root, gathers every trishape name under the root into the `WorldMesh` set, and (re)builds the system with model and skeleton both = the root. |
| `World::pruneObstructions` | Counts each obstruction's timeout down and detaches the expired clones. |

The system is keyed to the obstruction root rather than to any actor, which is why the colliders sit
at fixed world positions; collision with each actor's hair still happens because the gate is
tag-based, not skeleton-based (see §3a).

## 4. Why it is useful

This puts the **real static world into the SMP simulation** — the long-standing request behind
floating skirts and hair clipping through floors and walls
([#127](https://github.com/DaymareOn/hdtSMP64/issues/127)). It reuses the existing per-triangle
collision pipeline rather than adding a parallel one, needs no extra collision assets shipped per
object (the world's own geometry is the collider), and the fixed-position design keeps the colliders
stable without per-frame recomputation.

## Code map

Code links point at the
[`feat-world-collision` branch](https://github.com/DaymareOn/hdtSMP64/tree/feat-world-collision)
(see [PR #395](https://github.com/DaymareOn/hdtSMP64/pull/395) / issue
[#394](https://github.com/DaymareOn/hdtSMP64/issues/394)).

- Detection + lifecycle: `Skeleton::manageWorldCollisions`, `ActorManager::World` — [ActorManager.cpp](https://github.com/DaymareOn/hdtSMP64/blob/feat-world-collision/src/ActorManager.cpp) / [.h](https://github.com/DaymareOn/hdtSMP64/blob/feat-world-collision/src/ActorManager.h).
- Unskinned collider path: `generateMeshBody`, `readPerTriangleShape` — [hdtSkyrimSystem.cpp](https://github.com/DaymareOn/hdtSMP64/blob/feat-world-collision/src/hdtSkyrimSystem.cpp).
- Config flag `<worldCollision>` (in the `<smp>` section): [config.cpp](https://github.com/DaymareOn/hdtSMP64/blob/feat-world-collision/src/config.cpp).
- Physics config: `obstruction.xml` — ships in the runtime `SKSE/Plugins/hdtSkinnedMeshConfigs/` folder (configs live outside source control).
