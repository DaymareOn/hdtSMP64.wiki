# Physics Suspension Analysis — for FSMP developers and contributors

> **Subsystem:** the suspend / resume lifecycle in `src/hdtSkyrimPhysicsWorld.*`, its pause and
> menu triggers in `src/Events.cpp`, and how that lifecycle already covers the game's **save** and
> **load** transitions.

This page answers a question that comes up whenever someone worries about save-time stability:
**does SMP keep simulating while the game writes a save, and does anything external need to stop
it?** The short answer is that FSMP suspends its own simulation whenever the engine pauses, and a
menu-driven save pauses the engine — so by the time serialization runs, SMP is already quiescent.
The rest of this page shows exactly how, and names the one save path that is *not* auto-paused.

## 1. What it does

SMP has three independent "don't simulate right now" states, and it is important not to conflate
them:

| State | Type | Set by | Meaning |
| --- | --- | --- | --- |
| `m_suspended` | `std::atomic_bool` | `suspend()` / `resume()` | **Transient pause** — the game is paused, loading, or in RaceSex menu. Simulation resumes automatically. |
| `disabled` | `bool` | config / master switch | **Feature off** — SMP is turned off; `doUpdate` short-circuits before doing anything. |
| `m_lock` | `std::mutex` | `lockSimulation()`, the frame handlers | **Mutation critical section** — held only for the brief moment the world is read, stepped, or mutated. Not a pause. |

The suspend state is the one that matters for saves. It is queried with `isSuspended()` and toggled
with:

```cpp
void suspend(bool loading = false) { m_suspended = true;  m_loading = loading; }
void resume()                      { m_suspended = false; if (m_loading) { resetSystems(); m_loading = false; } }
```

`resume()` does the extra work of resetting the systems when it was a *load* suspension (see §5), so
cloth starts from the freshly-loaded pose instead of springing from stale transforms.

## 2. What triggers a suspend

Two sources set `m_suspended`, both driven by engine events SMP already sinks:

| Trigger | Where | Call |
| --- | --- | --- |
| **Game paused** — any pausing menu (System / Journal / Console, and the save confirmation) | `ProcessEvent(FrameEvent)` in `hdtSkyrimPhysicsWorld.cpp` | `suspend()` when `e->gamePaused \|\| RE::UI::GameIsPaused()`; `resume()` when it clears |
| **Loading Menu** opens | `FreezeEventHandler::ProcessEvent(MenuOpenCloseEvent)` in `Events.cpp` | `suspend(true)` — the *loading* variant |
| **RaceSex Menu** opens | same handler | `suspend(true)` |

The pause branch is reconciled **every frame** at the top of the `FrameEvent` handler, so SMP never
lags the engine's pause state by more than one frame.

## 3. How a suspend actually stops the physics

The frame pipeline is a **producer / consumer** pair (the same pairing the
[Frame-Hook Integrity Analysis](Dev-‐-Frame-Hook-Integrity-Analysis) watchdog relies on):

- **Produce** — `ProcessEvent(FrameEvent)` runs, under `m_lock`:

  ```cpp
  if (interval > FLT_EPSILON && !m_suspended && !m_systems.empty()) {
      doUpdate(interval);            // read transforms, schedule the async step
  } else if (m_suspended && !m_loading) {
      writeTransform();             // hold the last-computed pose; no simulation
  }
  ```

- `doUpdate()` only schedules the async second step (`m_tasks.run(...)`) when `!disabled` **and**
  there are active skeletons.
- **Consume** — the async `doUpdate2ndStep()` is the only place `stepSimulation` runs, and its very
  first line is `if (m_suspended) return;`, checked **before** it takes `m_lock`.

So while `m_suspended` is set, the pipeline is doubly gated:

1. the produce side (`FrameEvent`) never calls `doUpdate`, so it never reads transforms and never
   launches a task; and
2. any step that was already queued no-ops at the top of `doUpdate2ndStep`.

The only work SMP performs while suspended is `writeTransform()` — writing the **already-computed**
transforms back so cloth and hair keep their pose. That is a controlled write, under `m_lock`, not a
simulation, and it does not run at all during a *load* suspension (`m_loading` is true).

**Net effect:** a suspended SMP launches no async physics, reads nothing new, and steps nothing.

## 4. The save lifecycle

Put §2 and §3 together for a save taken from the menus (System → Save, or the save-confirmation
dialog): opening that menu pauses the game → `GameIsPaused()` is true → the next `FrameEvent`
suspends SMP → the async pipeline is dormant. By the time the engine serializes, SMP is already
still. **No external coordination is required to make that happen** — the engine's own pause state
does it, and FSMP already listens for it.

FSMP's *own* save hook does not touch physics at all. On SKSE `kSaveGame`, `MessageHandler` in
`main.cpp` only serializes the **DynamicHDT override** data to a sidecar file
(`Data/SKSE/Plugins/hdtOverrideSaves/<name>.dhdt`). The Bullet world and the live NiNode transforms
are **transient runtime state** — they are never written into the co-save, so there is no SMP
physics data in the save file for a running simulation to race against.

## 5. The load lifecycle

Load is the mirror image and explains why `resume()` carries the `resetSystems()` call:

1. `kPreLoadGame` — `MessageHandler` reads the `.dhdt` sidecar back into the override manager.
2. The **Loading Menu** opens → `suspend(true)` (loading variant). While `m_loading` is true, even
   the pose-hold `writeTransform()` is skipped, because the meshes are being torn down and rebuilt.
3. When the loading menu closes and the game unpauses, the next `FrameEvent` calls `resume()`, which
   sees `m_loading` and runs `resetSystems()` — every system reads the new skeleton pose with
   `RESET_PHYSICS`, so cloth settles onto the loaded character instead of launching from wherever it
   was before the load.

## 6. The one save path that is *not* auto-paused

Menu saves are covered. **Quicksave (F5) and the periodic timed autosave are not.** They fire during
active, unpaused gameplay: `GameIsPaused()` is false, so SMP is still simulating at the instant the
engine serializes. This is the only save path where SMP's frame pipeline and the engine's serializer
overlap **in time**.

Overlap in time is not overlap in data, though. What SMP touches in that window — the Bullet world
and NiNode local transforms — is exactly the transient state described in §4 that the co-save does
**not** serialize. So the concurrency is real but the two are working on disjoint data. This
distinction is why menu-save coverage is "physics is fully stopped" while quicksave coverage is
"physics keeps running but writes nothing the save cares about."

## 7. Interop: how external plugins should relate to this

Other SKSE plugins do **not** need to, and should not, reach into these internals to keep SMP still
during a save — §4 shows the engine already does it for menu saves, and §6 shows the quicksave
window touches disjoint data.

If a plugin genuinely needs to observe the simulation, the supported surface is the **versioned
plugin interface** in [`src/PluginAPI.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/PluginAPI.h)
(`PluginInterface`, delivered via an SKSE `MSG_STARTUP` message, with pre-step / post-step
listeners). That interface is versioned precisely so it can stay stable across builds.

Everything in this page — `m_suspended`, `disabled`, `m_lock`, and `lockSimulation()` — is **internal
implementation detail, not a stable ABI**:

- `lockSimulation()` returns a `std::unique_lock<std::mutex>` **by value** (`m_tasks.wait()` then a
  lock on `m_lock`). It exists for FSMP's own short "mutate the world safely" critical sections, not
  as a pause API; its STL return type and the member layout it locks are compiler- and
  build-specific.
- The `disabled` / `m_suspended` members sit at offsets that shift whenever the struct changes.

External code that hard-codes those offsets or signature-scans those functions is coupled to one
exact `hdtSMP64.dll` build and will break silently on the next one. The plugin interface is the
contract; the internals are not.

## 8. Code map

Links point at the [`dev` branch](https://github.com/DaymareOn/hdtSMP64/tree/dev).

| File | Role |
| --- | --- |
| [`src/hdtSkyrimPhysicsWorld.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/hdtSkyrimPhysicsWorld.h) | `suspend()` / `resume()` / `isSuspended()`; the `m_suspended`, `m_loading`, `disabled` members; `lockSimulation()` declaration. |
| [`src/hdtSkyrimPhysicsWorld.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/hdtSkyrimPhysicsWorld.cpp) | `ProcessEvent(FrameEvent)` (pause reconcile + produce / pose-hold under `m_lock`); `doUpdate` (schedules the async step); `doUpdate2ndStep` (`if (m_suspended) return;` before `stepSimulation`); `resetSystems`; `lockSimulation` (`m_tasks.wait()` + lock). |
| [`src/Events.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Events.cpp) | `FreezeEventHandler` — `suspend(true)` on Loading Menu / RaceSex Menu open. |
| [`src/main.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/main.cpp) | `MessageHandler`: `kSaveGame` writes the `.dhdt` override sidecar; `kPreLoadGame` reads it back. Neither touches the physics world. |
| [`src/PluginAPI.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/PluginAPI.h) | The supported, versioned `PluginInterface` for other plugins. |

## 9. Related

- [Frame-Hook Integrity Analysis](Dev-‐-Frame-Hook-Integrity-Analysis) — the produce/consume frame
  pairing this page's suspend gating rides on, and how SMP detects when those hooks are clobbered.
- [DynamicHDT (Papyrus API)](13-‐-DynamicHDT-Papyrus-API) — the override data that the `kSaveGame`
  hook serializes to the `.dhdt` sidecar.
