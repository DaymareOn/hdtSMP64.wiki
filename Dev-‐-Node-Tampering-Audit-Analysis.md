# Node-Tampering Audit — Analysis (`auditNodeTampering`)

Developer documentation for the node-tampering audit: an opt-in diagnostic that names the
DLL detaching FSMP-managed nodes from the engine node tree. If you are a player chasing a
broken-physics bug, you want the how-to instead:
[Another mod is breaking FSMP’s skeletons](05-‐-Solving-problems#another-mod-is-breaking-fsmps-skeletons-node-tampering-audit).

## 1. The one-sentence idea

When FSMP adopts an armor or head it renames the node with an `hdtSSEPhysics_AutoRename_` prefix;
the audit watches every `NiNode` child-removal call and, whenever one of those prefixed nodes is
detached, logs **who did it** — so a third-party mod corrupting FSMP's skeletons can be identified
from a log line instead of by bisecting a 2000-plugin load order.

## 2. What it does

While enabled, it emits one log line per detach of an FSMP-managed node:

```
[FSMP-Audit] DetachChild2: node="hdtSSEPhysics_AutoRename_Armor_0000ABCD" ptr=0x… parent=0x… caller=SomeMod.dll+0x1A2B3
```

- **operation** — which of the four removal virtuals fired (see §3).
- **node / ptr / parent** — the managed node, its address, and the parent it was detached from.
- **caller** — the module that made the call, as `Module.dll+0xOFFSET`, resolved from the return
  address. A caller of `hdtSkinnedMeshPhysics.dll` is FSMP itself (expected); anything else is the
  suspect.

It is **off by default** (`<auditNodeTampering>false</auditNodeTampering>`). When off, the hooks are
never installed, so there is zero runtime cost — the switch is checked once at startup, not per
frame.

## 3. How it is architected

Two halves, split so the decision/formatting logic is testable without the game:

- **Pure core — `src/NodeAudit/NodeAuditCore.h`** (header-only, no CommonLibSSE / Win32 / fmt). The managed-name
  match (`isManagedNodeName`, a prefix test on the shared `hdtSSEPhysics_AutoRename_` stem), the
  module-path basename reduction, a `0x`-hex helper, and the exact log-line formatter. This is what
  the unit tests pin (see §6).
- **DLL hook — `src/NodeAudit/NodeHookAudit.{h,cpp}`**. Overwrites four slots in the shared `NiNode` vtable
  (`NiNode::VTABLE[0]`) with thunks that audit, then chain to the original — the engine's behaviour
  is unchanged, only observed. The four slots are the whole **detach family**, because FSMP itself
  removes managed nodes through three of them, so foreign code can use any:

  | Virtual | SE/AE index (VR: +1) | Why hooked |
  | --- | --- | --- |
  | `DetachChild1(NiAVObject*, NiPointer&)` | `0x37` | name-based removal with out-param |
  | `DetachChild2(NiAVObject*)` | `0x38` | name-based removal, FSMP uses it (`ActorManager`) |
  | `DetachChildAt1(uint32, NiPointer&)` | `0x39` | index-based removal with out-param |
  | `DetachChildAt2(uint32)` | `0x3A` | index-based removal, FSMP uses it (`ActorManager`) |

  The index-based pair is handed an index, not a pointer, so the thunk resolves the child from the
  parent's (16-bit-indexed) child array before matching the name. Caller attribution uses
  `_ReturnAddress()` (the thunks are `__declspec(noinline)` so the return address is the real caller,
  not us) fed to `GetModuleHandleExA` + `GetModuleFileNameA`. A thread-local re-entry guard keeps the
  audit body safe and cheap.

  The indices come from CommonLibVR's own `NiNode.cpp`, which dispatches these same methods via
  `REL::RelocateVirtual(seAeIndex, vrIndex)` — e.g. `DetachChild1 → (0x37, 0x38)`. VR inserts one
  extra virtual before `AttachChild`, so the hook adds **+1** to each index on VR (`Module::IsVR()`),
  while `VTABLE_NiNode[0]` itself resolves to the right vtable per runtime. Slots are written with
  `REL::Relocation::write_vfunc` (which handles page protection and returns the original) — **not** a
  hand-counted offset.

Installation is a single `NodeAuditHooks::Install()` call from `Hooks::InstallLowPriority`, gated on
the config flag; the flag is parsed in `config.cpp` and the option is declared in `configs.xml` and
`configs.xsd`.

## 4. Why it is useful

- Turns "some mod breaks SMP on this NPC" — historically a manual load-order bisection — into a
  single grep for `[FSMP-Audit]`.
- Complements `smp report` (which validates the *physics files on disk*): this catches *runtime*
  corruption by another plugin, which no file check can see.
- Zero-cost when off, so it can ship enabled-on-demand rather than as a debug build.

## 5. What it does NOT do

- **Detach only.** It watches removal (`DetachChild*`), not `AttachChild` / `SetAt` / direct
  `m_children` writes. Removal is the corruption vector that actually breaks FSMP's bookkeeping;
  re-parenting via attach is not yet covered.
- **Names the module, not the script.** The caller is a DLL + offset; mapping that offset back to a
  function needs the mod's PDB. For Papyrus-driven mutations the caller is the engine/SKSE, not the
  script.
- **Not a fix.** It identifies the conflict; resolving it is on the two mods.

## 6. Tests

The pure core is unit-tested in the standalone unit-test suite (`tests/unit/`, the `fsmp_tests`
target — links no game code): `tests/unit/nodeAudit.cpp` pins the managed-name match (including empty
/ too-short / not-at-start boundaries), the path-basename reduction, the hex helper, and the exact
audit-line wording. The live vtable hook and the Win32 caller lookup need the running game and are
verified in-game via the audit log itself. Build with `-DFSMP_UNIT_TESTS=ON` (default) and run via
`ctest -R fsmp_tests` or the `fsmp_tests` executable directly.

## 7. Where the code lives

Links point at the [`dev` branch](https://github.com/DaymareOn/hdtSMP64/tree/dev).

| File | Role |
| --- | --- |
| [`src/NodeAudit/NodeAuditCore.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/NodeAudit/NodeAuditCore.h) | Pure logic: name match, basename, hex, line formatter (shared by DLL + tests). |
| [`src/NodeAudit/NodeHookAudit.h`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/NodeAudit/NodeHookAudit.h) / [`.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/NodeAudit/NodeHookAudit.cpp) | The four vtable thunks, caller attribution, and `Install()`. |
| [`src/Hooks.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Hooks.cpp) | Calls `NodeAuditHooks::Install()` from `InstallLowPriority`. |
| [`src/config.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/config.cpp) | Parses `<auditNodeTampering>` into `hdt::g_auditNodeTampering`. |
| [`configs/configs.xml`](https://github.com/DaymareOn/hdtSMP64/blob/dev/configs/configs.xml) / [`configs.xsd`](https://github.com/DaymareOn/hdtSMP64/blob/dev/configs/configs.xsd) | The option, documented, and its schema entry. |
| [`tests/unit/nodeAudit.cpp`](https://github.com/DaymareOn/hdtSMP64/blob/dev/tests/unit/nodeAudit.cpp) | Unit tests for the pure core (`fsmp_tests` target). |
