# Frame-Hook Integrity Analysis — for FSMP developers and contributors

> **Subsystem:** the per-frame engine hooks in `src/Hooks.*` and their two breakage detectors
> (a load-time byte check and a runtime FrameSync watchdog in `src/hdtSkyrimPhysicsWorld.*`).

This page explains how FSMP notices when **another SKSE plugin overwrites the engine hooks SMP
relies on**, and tells the user instead of failing silently. If you are a player hitting this, see
[Solving problems](05-‐-Solving-problems); this page is the internals.

## 1. What it does

SMP drives its whole simulation from two engine **call sites** it patches every launch. If a second
SKSE plugin patches the *same* instruction and does **not** forward the original call, SMP's
callback stops running and physics silently does nothing — cloth and hair just hang there, with no
error anywhere. This was reported in the wild (pre-3.0.4: "some mod was basically NOP'ing our
FrameSync") and partially mitigated in 3.0.6 by installing the frame hooks late.

The integrity subsystem adds two **detectors** that turn that silent failure into a clear warning
(log line + one message box) naming the affected hook:

1. a **static byte check** at `kDataLoaded` — did anyone overwrite the bytes we wrote?
2. a **runtime FrameSync watchdog** — is our frame-sync callback actually still firing?

Neither ever repairs a hook; they only report. See §6 for why.

## 2. Background: the hooks being protected

`MainHooks::Hook()` patches two call sites with `SKSE::Trampoline::write_call<5>`:

| Site | Address ID (SE/AE/VR) | Our hook | Drives |
| --- | --- | --- | --- |
| `UpdateHook1` | 35551 / 36544 / `0x05B6D70` | `MainHooks::Update` | per-frame `FrameEvent` (the **produce** step) |
| `UpdateHook2` | 35565 / 36564 / `0x05BAB10` | `MainHooks::Unk_sub` | per-frame **`FrameSyncEvent`** (the **sync / join** step) |

`write_call<5>` writes a 5-byte **`E8 <rel32>`** `CALL` over the instruction; the `rel32` targets a
14-byte trampoline stub (`FF 25 00000000 <abs64>` = `jmp [rip]`) that jumps to our hook. So at each
site the live bytes are exactly `E8 <rel32-to-our-stub>`. The original call target is saved so our
hook can chain it.

**Why these get clobbered.** Both sites sit in the hot main-loop path that many SKSE mods also hook.
3.0.6 (PR#330) split installation into `InstallLowPriority()` (at `SKSEPlugin_Load`) and
`InstallHighPriority()` — the frame hooks — at SKSE `kPostPostLoad`, so SMP installs *after* most
mods and is less likely to be overwritten. That **reduces** collisions but cannot **guarantee**
ownership: a plugin ordered after us, or one that hooks during its own `kPostPostLoad` /
`kInputLoaded` / `kDataLoaded`, can still win. The detectors below cover what late-install can't.

## 3. Detector A — static byte check (`VerifyHighPriorityHooks`)

- **Record.** Immediately after each `write_call<5>`, `MainHooks::RecordSite()` snapshots the 5 bytes
  we just wrote into a small registry (`MainHooks::_sites`).
- **Re-check.** At SKSE **`kDataLoaded`** — the last startup message, after every plugin has had its
  hook-install chance — `MainHooks::VerifyHooks()` re-reads each site and classifies it:

  | State | Live bytes vs snapshot | Meaning | Action |
  | --- | --- | --- | --- |
  | **Intact** | identical | we still own the site | `info` log |
  | **Rehooked** | still `E8 …`, different target | another plugin re-hooked, **probably chaining us** | `warn` log only — **no pop-up** |
  | **Clobbered** | opcode is no longer our `E8` call (NOP slide / `JMP` / overwrite) | control flow can never reach our hook | `error` log **+ message box** |

The three-way split is what keeps this **false-positive-free for the pop-up**: legitimate mods that
hook `Main::Update` and chain correctly change our bytes (→ *Rehooked*, log only); only a genuine
overwrite that is no longer a 5-byte call (→ *Clobbered*) ever alarms the user. That `Clobbered`
signature is exactly the reported "NOP'd our FrameSync" failure.

`kDataLoaded` is chosen deliberately: our own install *is* `kPostPostLoad`, so checking there finds
nothing; `kDataLoaded` is the latest point before gameplay, after all ordering battles.

## 4. Detector B — runtime FrameSync watchdog

The byte check catches a direct overwrite of the *instruction*. It cannot catch a plugin that
redirects control flow **upstream** (returns before reaching our instruction) or a non-chaining
replacement that is *still* an `E8` call — in both, our bytes look fine but `Unk_sub` never runs.
Only a **liveness** check catches those, by measuring the actual effect.

The watchdog lives in `SkyrimPhysicsWorld` and is built on the **producer/consumer pairing** between
the two frame hooks:

- **Produce:** `SkyrimPhysicsWorld::doUpdate()` (reached from `FrameEvent`) launches an async physics
  step with `m_tasks.run(...)` — but **only while SMP is actively simulating** (active skeletons,
  in-game, not suspended, enough time accumulated).
- **Consume:** `ProcessEvent(FrameSyncEvent)` (the `Unk_sub` hook) joins it with `m_tasks.wait()`.

These are 1:1 in the working product. The watchdog is a single counter, `m_stepsSinceFrameSync`:

- at each `m_tasks.run(...)`: `++m_stepsSinceFrameSync`; if it reaches `FRAME_SYNC_STALL_THRESHOLD`
  (300), call `reportFrameSyncStall()`;
- at the top of `ProcessEvent(FrameSyncEvent)`: reset it to `0`.

### Why it cannot false-positive

This is the property that matters, so it is worth stating precisely:

- **It only advances when real async work is launched.** At the main menu, during loading screens,
  while paused, or with no active skeletons, `doUpdate()` never reaches `m_tasks.run`, so the counter
  is **dormant** — those states cannot trip it.
- **Any FrameSync resets it.** A single firing of the frame-sync hook sets it back to 0. Extra
  FrameSyncs (e.g. while paused, joining an empty task set) are harmless — they only ever *reset*.
- **The two are paired by design.** Whenever a step is launched, the same frame's `m_tasks.wait()`
  is what joins it; SMP only works at all because that pairing holds. With intact hooks the counter
  never exceeds 1.

So the counter can only climb to 300 (≈5 s of active simulation at 60 fps) if FrameSync has stopped
firing **entirely while SMP is actively simulating** — i.e. the hook is genuinely dead. There is no
legitimate state that produces "many launches, zero syncs." The 300 margin is generous on purpose:
the user would far rather wait a few seconds than get a false alarm.

All counter access is main-thread only (`doUpdate` and the FrameSync handler both run there), so no
synchronization is needed. The async second step (`doUpdate2ndStep`, on a worker thread) never
touches it.

## 5. Shared pop-up guard

A single NOP overwrite trips **both** detectors (byte check at load, watchdog in-game). To avoid two
message boxes for one problem, both route their pop-up through
`Hooks::ClaimFrameHookBreakageWarning()` — an atomic compare-exchange that returns `true` exactly
once. The **first** detector to see breakage shows the modal; the other still logs but stays quiet.
The watchdog additionally shows its box on a **detached thread**, so it never blocks the render loop.

## 6. Why it warns but never repairs

Re-installing our hook over the other plugin's patch is deliberately **not** done. It would either
start a hook war (we clobber them, they clobber us next frame), break the other plugin's chain, or
crash on a half-written instruction. The note that motivated this feature asked to *poke the user*,
not to fight. Surfacing a load-order conflict the user can fix is correct; silently mutating another
plugin's code at runtime is not.

## 7. Limits

- **No culprit name.** We can say *which of our hooks* died, not *which plugin* killed it. The byte
  check logs the offending bytes (a starting clue); identifying the plugin is left to the user's load
  order and log.
- **Byte check is startup-only.** It runs at `kDataLoaded`; a plugin that clobbers us *later* (first
  menu, a Papyrus-triggered install) is caught only by the runtime watchdog.
- **Watchdog latency.** ~5 s of active simulation, by design. It also requires the user to actually
  reach gameplay with an active skeleton — it cannot fire at the main menu (nothing is simulating).
- **Scope.** Only the two high-priority frame hooks are registered. The detour-based low-priority
  hooks (ActorEquipManager, BipedAnim, SkinAllGeometry, SetBoneName) and the BSFaceGenNiNode
  `write_call` are out of scope; the `_sites` registry is generic enough to extend if one is ever
  seen clobbered.

## 8. Code map

Links point at the [`dev` branch](https://github.com/DaymareOn/hdtSMP64/tree/dev).

| File | Role |
| --- | --- |
| [`src/Hooks.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Hooks.h) | `MainHooks` hook sites; `HookSite`/`HookState`/`HookStatus`, `_sites` registry; declarations of `RecordSite`, `VerifyHooks`, `VerifyHighPriorityHooks`, `ClaimFrameHookBreakageWarning`. |
| [`src/Hooks.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Hooks.cpp) | `RecordSite` (snapshot bytes), `VerifyHooks` (re-read + classify), `VerifyHighPriorityHooks` (log + gated message box), `ClaimFrameHookBreakageWarning` (atomic one-shot). |
| [`src/main.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/main.cpp) | `MessageHandler`: installs the frame hooks at `kPostPostLoad`; calls `VerifyHighPriorityHooks()` at `kDataLoaded`. |
| [`src/hdtSkyrimPhysicsWorld.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/hdtSkyrimPhysicsWorld.h) | Watchdog state: `FRAME_SYNC_STALL_THRESHOLD`, `m_stepsSinceFrameSync`, `m_frameSyncStallReported`; `reportFrameSyncStall`. |
| [`src/hdtSkyrimPhysicsWorld.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/hdtSkyrimPhysicsWorld.cpp) | Counter increment at the `m_tasks.run` launch; reset in `ProcessEvent(FrameSyncEvent)`; `reportFrameSyncStall` (log + console + detached-thread modal). |

## 9. Related

- [Node-Tampering Audit Analysis](Dev-‐-Node-Tampering-Audit-Analysis) — the complementary diagnostic
  for *node* tampering by other DLLs (this page is about *hook* tampering).
- Changelog entry: 3.0.6 (the original late-install mitigation, PR#330).
