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
| [Scenegraph Audit Analysis](Dev-‐-Scenegraph-Audit-Analysis) | `src/NodeHookAudit.*`, `src/NodeAuditCore.h` | The `auditScenegraph` diagnostic: how the `NiNode` detach-family vtable hooks name the DLL detaching FSMP-managed nodes, the testable pure core, caller attribution, limits (SE/AE only), code map. |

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
