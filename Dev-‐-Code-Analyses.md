# Code analyses — for FSMP developers and contributors

The pages in this `Dev ‐` section are **developer documentation**: in-depth analyses of FSMP
subsystems — how they are built, why they are built that way, what they are good for, and where
they stop. They are written for people reading or changing the code, not for players or mod
authors.

If you are a **player**, you want the numbered pages (Installation, Configuration, Solving
problems…). If you are a **mod author**, you want
[The SMP Modder Guide](07-‐-The-SMP-Modder-Guide) and
[Validating your mods with smp report](11-‐-Validating-your-mods-with-smp-report).

## Available analyses

| Page | Subsystem | What it covers |
| --- | --- | --- |
| [Validator Analysis](Dev-‐-Validator-Analysis) | `src/Validator/` | The `smp report` physics-asset validator: checks performed, pipeline architecture, design properties, usefulness, limitations, code map. |
| [Benchmark Analysis](Dev-‐-Benchmark-Analysis) | `tests/benchmark/`, `src/Replay/` | The `smp_replay` physics benchmark: what it measures, the record/replay design, the two timing passes, the in-game build-cost readout, limitations, comparing recordings, code map. |
| [Node-Tampering Audit Analysis](Dev-‐-Node-Tampering-Audit-Analysis) | `src/NodeAudit/` | The `auditNodeTampering` diagnostic: how the `NiNode` detach-family vtable hooks name the DLL detaching FSMP-managed nodes, the testable pure core, caller attribution, code map. |
| [Frame-Hook Integrity Analysis](Dev-‐-Frame-Hook-Integrity-Analysis) | `src/Hooks.*`, `src/hdtSkyrimPhysicsWorld.*` | Detecting when another SKSE plugin overwrites SMP's per-frame hooks (the silent "physics does nothing" conflict): the load-time byte-integrity check, the runtime FrameSync liveness watchdog and why it can't false-positive, the warn-don't-repair stance, code map. |
| [Physics Suspension Analysis](Dev-‐-Physics-Suspension-Analysis) | `src/hdtSkyrimPhysicsWorld.*`, `src/Events.cpp` | The suspend/resume lifecycle: the three "don't simulate" states, what triggers a suspend (pause, loading, RaceSex), how the produce/consume frame pipeline is gated so a suspended SMP launches no async work, why menu saves already run against a still simulation, the one unpaused quicksave/autosave window, and why external plugins should use the plugin interface instead of the internals. |
| [Creature Physics Analysis](Dev-‐-Creature-Physics-Analysis) | `src/ActorManager.*`, `src/hdtDefaultBBP.*` | Extending SMP to creatures/animals: the structural skeleton-root resolver that retires the hardcoded `NPC`/Lurker assumption, the `TESObjectLoadedEvent`-driven scan that discovers baked (non-armor) physics geometry, the per-race `<creature>` default in `defaultBBPs.xml`, reuse of the `Armor` machinery, the `enableCreaturePhysics` gate, and the limits. |

## Conventions for this section

- One page per subsystem, named `Dev ‐ <Subsystem> Analysis`.
- Each analysis answers, in order: **what it checks/does**, **how it is architected**,
  **why it is useful**, **what its limits are**, and **where the code lives** (a code map with
  links into the repository).
- Code links point at the [`dev` branch](https://github.com/DaymareOn/hdtSMP64/tree/dev), the
  integration branch. Line-number links are avoided because they rot; file links are stable.
- Planning documents that *gate* code changes (`PLAN.md`, parity-harness specs) stay **in the
  repository**, next to the code they gate — only finished analyses live on the wiki.

## How-tos vs analyses

A **how-to** explains how to *use* a feature (console syntax, reading output, troubleshooting):
it goes in the numbered, user-facing part of the wiki. An **analysis** explains how a feature
*works inside*: it goes here. When one feature has both — like the validator — the two pages
link to each other.
