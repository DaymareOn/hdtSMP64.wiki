# In preparation — not in any release yet
---
These changes are written but not merged yet: no FSMP build, release candidate included, contains them.

### ✨ Features
- **Physics from config files, for any race.** An actor of any race — creatures, animals, and modded playable races with native physics parts (tails, wings) — can now get physics from a config file alone: no plugin, no mesh edit. Either bake the "HDT Skinned Mesh Physics Object" tag into its model, or declare a skeleton default (`<skeleton model="…" file="…"/>` in `defaultBBPs.xml`, keyed on the race's skeleton model path). Equipped SMP items do not suppress the default. FSMP also now handles skeletons without an "NPC" node (dragons, atronachs…) and wrongly built ones (Benthic Lurker, and the CC Bone Colossus that reuses its shape) without needing a fixed skeleton file. Turn it on with **Enable creature & animal physics** on the menu's new **Experimental** page — off by default, and it only does something once physics content is authored for the race. See [Creatures and animals](https://github.com/DaymareOn/FSMP-Validator/wiki/22-%E2%80%90-Creatures-and-animals) on the FSMP-Validator wiki, with ready-made wolf-tail and horse-tail examples. PR#426
- **`defaultBBPs/` drop-in folder.** Alongside the single `defaultBBPs.xml`, FSMP now also reads every `*.xml` in a sibling `SKSE/Plugins/hdtSkinnedMeshConfigs/defaultBBPs/` folder, treating each as more `<default-bbps>` content. Because only one `defaultBBPs.xml` survives the mod manager's virtual file system, mods that each ship one used to overwrite each other; now they can each drop their own file in the folder with no conflict — handy when several mods each add a creature race. Files are read in filename order; the single `defaultBBPs.xml` stays authoritative and the folder only adds mappings it does not already define. The empty folder changes nothing, so existing setups are unaffected. PR#426
---
# Version 4.2.0 — release candidate
---
Available as the **FSMP Beta** file on Nexus (version `4.2.0beta2`). See [Which file do I download?](02-‐-Installation#which-file-do-i-download)

### 🐛 Bug Fixes
- **The FSMP menu always appears.** When SKSE loaded FSMP before the SKSE Menu Framework, FSMP's pages never showed in the framework's menu. FSMP now looks for the framework again once every plugin is loaded, and writes a line in `hdtSMP64.log` when the framework is not installed. PR#498 **<ins>Major thanks to Alandtse for this fix, and to orgi for reporting the bug!</ins>**
- **DynamicHDT keeps the right physics overrides with each save.** Mods that change an actor's physics file through DynamicHDT, and ask for the change to last, store it in a small file next to the save. Overrides from one save no longer carry over to another save or to a new game; reusing a quicksave or autosave name no longer brings old overrides back; a failed write keeps the previous file; save names in double-byte alphabets work. PR#491
- **DynamicHDT works when its script is read-only.** A mod manager that installs `DynamicHDT.pex` read-only no longer makes DynamicHDT believe its script is missing, which stopped it from saving and loading its overrides. PR#492
- **DynamicHDT console messages show their result** instead of a literal `{}`. PR#493
- **Hand-edited settings stay within the menu's ranges.** A minimum FPS or a wind strength typed into `userConfigs.json` is now clamped to the range the menu offers: 60 to 300 for the minimum FPS, 0 to 100 for the wind strength. PR#440

### ⚠️ VR
- **VR Address Library 0.207.0 or later is required.** FSMP now finds all its game addresses on VR through the VR Address Library. With an older version, FSMP does not load and shows a message naming the version to install. PR#385, PR#383

### 🧩 For mod authors and plugin developers
These change nothing in game until a mod uses them.
- **Plugins can simulate meshes themselves.** Another SKSE plugin can take over the simulation of chosen armor or head-part meshes. PR#479 **<ins>Major thanks to Alandtse for this improvement!</ins>**
- **Frame and shutdown events.** A plugin can run its own simulation in step with FSMP's frames and stop it when the game quits. PR#480 **<ins>Major thanks to Alandtse for this improvement!</ins>**
- **First-person bodies.** A first-person body mod can tell FSMP that the camera drives the player's body: the player's hair, cloth and body then stop being thrown around when the camera turns, while gravity and animations still move them. PR#430 **<ins>Major thanks to TwistedModding for this improvement!</ins>**
- **Physics trace export.** A developer tool that records chosen bodies, their contacts and the collision meshes to a file, to compare FSMP with another physics solver. It is off by default and has no menu control. PR#483, PR#494 **<ins>Major thanks to Alandtse for this improvement!</ins>**
- **Tracy profiling.** An optional build for profiling FSMP with Tracy. The builds on Nexus do not include it. PR#481, PR#482 **<ins>Major thanks to Alandtse for this improvement!</ins>**
---
# Version 4.1.1
---
### ✨ Skyrim versions support
- **1.7.99 version support** **<ins>Major thanks to Alandtse!</ins>**
### ✨ Config Menu Features
- **Monospace output.** The config menu's **Output** box and the **Logs** viewer now render in a fixed-width font, so node-tree dumps, validation reports, profiler tables and log lines line up in neat columns instead of ragged proportional text. FSMP ships the font (Roboto Mono); it needs a reasonably recent SKSE Menu Framework and falls back to the normal font on older ones. PR#424
- **Smaller menu text.** The A-/A+ buttons in the Output and log panels can now shrink the text much further — down to about a tenth of the base size — for scanning a lot of output at a glance. PR#424
- **"Hide SMP hair when invisible" now starts off.** It was on by default in 4.0.0. Tick it on the menu's **Simplification** page if you want it. If you already turned it on, your setting is kept. PR#424
- **Simplification page.** Changed the order of buttons. Better descriptions (the "Always-on distance" and "Maximum physics NPCs" tooltips now spell out that the always-on distance wins). PR#432
- **Overlay.** The frame-time cost and active/max physics NPCs now have hover tooltips. PR#432
- **Licenses.** Bundle the SKSE Menu Framework (LGPL-2.1) and Dear ImGui (MIT) licenses
- **MCM splash screen.** The fomod installer now looks for the old `FSMPM - The FSMP MCM.esp` in your load order, and only when it is there offers — preselected — to keep it: it installs a stub of the retired MCM whose menu is a single splash page titled "Use the SKSE Menu Framework menu". Fresh installs never see the step. PR#425, FSMP-MCM PR#19
---
# Version 4.0.1
---
### 🐛 Bug Fixes
- CTD fix
---
# Version 4.0.0
---
### ✨ An in-game settings menu, no more MCM

FSMP now has its **own settings menu right inside the game**. Before, you needed a separate SkyUI "MCM" mod (plus SkyUI, JContainers, PapyrusUtil and ConsoleUtil) just to change FSMP's options. Not anymore! FSMP draws its own menu using the free **[SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)**: open that framework's panel in-game and pick the **FSMP** section. PR#410

If you don't install the framework, FSMP still works perfectly — you just won't see the menu, and you can still change settings by editing [`configs.json`](03-‐-Configuration); the [`smp` console commands](04-‐-Console-commands) also remain for runtime control (on/off, reset…).

Everything you change is saved to your own `userConfigs.json`, which **survives FSMP updates**, so you never lose your tweaks. Changes take effect **right away** — no restart.

Here is everything the new menu can do:

**The pages**:

- **Home** — the version number and links to the documentation, the Nexus page, and the GitHub bug tracker. It has a **one-click bug-report button**: press it and FSMP zips up your `hdtSMP64.log` and config files for you (and, if you tick the boxes, a fresh validation report and your most recent crash log too), drops the zip in your log folder, and can open that folder with the zip already selected — ready to attach when you ask for help.
- **Presets** — ready-made setting bundles: **Default, Performance, Reasonable, Quality, Debug**. The one you're currently on is marked **(loaded)**; loading a preset keeps your Mods-folder path.
- **Simplification** — turn physics off where you won't notice, to save frames: skip hair physics under a wig, skip your own body in first-person, always keep physics on things right next to the camera, skip tiny far-away NPCs, skip dead bodies, and cap how many NPCs get physics at once (with an optional **auto-adjust** that lowers the count to keep your framerate inside a time budget). These are optional because of niche other mods.
- **Performance**: how hard the physics solver works, whether it follows real time, etc.
- **Wind** — switch on FSMP's own wind, set its strength, and set the near/far distances that ramp the wind around obstructions (blocked up close, full strength farther out).
- **Commands** — one-click buttons for the handy console commands (reset, list, detail, dump the player's node tree, query overrides) so you don't have to type them.
- **Measures** — watch **live** how much time physics costs each frame, a detailed profiler you can toggle, and a small **on-screen overlay** you can pop up while you play to see the numbers in real time.
- **Logs** — choose how chatty the log file is, and read the end of the log **right in the menu** without alt-tabbing.
- **Validation** — point FSMP at your mod manager's mods folder and run the **mod checker** ([`smp report`](11-‐-Validating-your-mods-with-smp-report)) to find broken physics mods; pointing it at the real folder is much faster on big load orders.

**Ease-of-life functions:**

- A **search box** to filter the settings by name.
- A **reset arrow** next to each setting to put just that one back to its default.
- **Hover tooltips** that explain what each setting does.
- **Bigger / smaller text** buttons (A- / A+) for the output areas, the log viewer and the overlay.
- A **status strip at the top**, reachable from any page, showing whether physics is ON or OFF, with a **language picker** and the overlay controls.
- A shared **Output box** inside the menu: when a command produces a report, a node dump or a profiler table, the whole thing appears right there (not just in the console).

**Speaks your language:** the menu comes with **12 built-in translations** — English, French, German (plus Austrian German), Italian, Spanish, Polish, Russian, Japanese, Chinese, and Portuguese (both Portugal and Brazil). It follows your Skyrim language automatically, or you can pick one in the menu; anything not translated simply shows in English, and you can add your own translation with a single JSON file.

---
### ✨ Patterns — reusable constraint macros

Making a cape, a skirt, or any springy cloth used to mean hand-writing the same cluster of bones and constraints over and over. Now you describe that cluster **once** as a `<pattern-default>` and stamp it into any physics file with a single `<pattern>` tag — with parameters, `${...}` substitution, and `<repeat>` loops for chains and grids. Patterns are expanded *before* validation, so the result behaves exactly as if you'd typed it all out by hand.

You can also **publish** a pattern (drop it in `SKSE\Plugins\hdtSkinnedMeshConfigs\patterns\`) so any mod can reuse it — namespaced by `author=` and versioned so an update doesn't break mods that relied on the old one. Needs the schema (`hdtSMP64.xsd`) 2.2.0 or later. Full guide: [Patterns — reusable constraint macros](https://github.com/DaymareOn/FSMP-Validator/wiki/40-%E2%80%90-Patterns-reusable-constraint-macros).

---
### ✨ Features
- feat: "Hide SMP hair while invisible" — physics hair is now hidden while its actor is under an Invisibility effect (spell or potion), so it no longer floats visibly on an otherwise-invisible actor. FSMP re-skins hair onto its own physics bones, which the game's invisibility shader never reaches — that's why it used to stay visible. The hair is hidden the instant an active invisibility effect is detected and shown again as soon as it ends or breaks (attacking, activating). On by default; toggle it in the [config menu](03-‐-The-FSMP-MCM). PR#416

---
### 🐛 Bug Fixes
- `smp dumptree` no longer crashes the game. It used to work out each texture's name in an unsafe way that could read bad memory; now it asks every material for its own textures safely. PR#410

---
### ⚠️ If you're upgrading
The old SkyUI **FSMP MCM is retired** — the menu is built into FSMP now, and FSMP uses the free **SKSE Menu Framework** for it instead. On a fresh install FSMP no longer needs the MCM or its dependencies (SkyUI / JContainers / PapyrusUtil / ConsoleUtil) for its configuration. Your old MCM settings don't carry over, so just re-pick your options once in the new menu.

> ⚠️ **On a save that already used the FSMP MCM, keep its plugin installed.** Removing a plugin that's baked into an existing save corrupts the save — you can't safely delete the MCM `.esp` mid-playthrough. The MCM does nothing now, but leave it in place for those saves; only a brand-new game can drop it. *(Since 4.1.0 the installer detects the esp and offers to keep a small stub of it for you.)*

---
# Version 3.5.0
---
### ✨ Features finetuning
- feat(validator): `smp report` now only reports **errors**. Use `smp report warnings` for the full report (errors + warnings + info) (previously `smp report` included warnings and `smp report error` gave errors-only; the standalone `error` argument has been removed). PR#403
---
### 🐛 Bug Fixes
- fix(runtime): a duplicate `<bone>` declaration in a physics XML no longer breaks the file (the parser previously did not consume the duplicate element, so everything after it was silently dropped and a duplicate carrying a `<shape>` child could abort the item's whole physics system). PR#407
- fix(runtime): bones referenced by `can-collide-with-bone`/`no-collide-with-bone` are now created under the **renamed** bone name; under renamed skeletons (skeleton merge, DynamicHDT), such references were silently dropped or created a bone under the wrong identity. PR#407
- fix(validator): the warning "`<bone>` only restates the default bone settings, it can be removed" is replaced by a new warning that only flags **provably** removable declarations (a `<bone>` which name is already claimed by an earlier element in the same file). PR#407
- fix(validator): the `smp report gear` missing-node check no longer reports false positives: names are now resolved exactly as the engine resolves them (case-insensitive, whole-tree search), and the bones that the item's own mesh is skinned to don't count as missing. PR#407
- fix(validator): the FOMOD now installs `hdtSMP64.xsd` into the `hdtSkinnedMeshConfigs` subfolder where the runtime loads it; previously it landed one folder up in `SKSE/Plugins`, so the schema was never found and physics XML validation was silently skipped. PR#409
---
# Version 3.4.0
---
### ✨ Features
- feat: "Skip physics for dead actors" — SMP is skipped for dead non-player actors (corpses) to save performance; the player is never affected. Off by default, on in the Performance preset, and toggleable in the MCM. PR#377, FSMP-MCM PR#15. See [The FSMP MCM](03-‐-The-FSMP-MCM).
- feat: "Screen-size culling" — SMP is skipped for non-player NPCs whose on-screen size is below `minScreenSizePercent` of the screen height (FOV-aware). The player is never affected. Off by default; Performance preset 2.5%, Reasonable 1.5%. Adjustable via the MCM. PR#382, FSMP-MCM PR#16. See [The FSMP MCM](03-‐-The-FSMP-MCM).
---
### ⚡ Performance Improvements
- perf: dropped a `setlocale` call from XML/config parsing that permanently put MSVC's CRT on a slow locale-aware path for the rest of the session — slowing string functions like `_stricmp_l` even after the locale was restored. Number parsing now uses locale-independent `std::from_chars`. On a loading-screen benchmark, time spent in `_stricmp_l` fell from ~4950ms to ~30ms. Parsing is also hardened (tolerates surrounding whitespace and a leading `+`, and rejects malformed numbers instead of silently reading 0). PR#380 (continues PR#334) **<ins>Major thanks to SimplisticMind for this improvement!</ins>**
---
# Version 3.3.0
---
### ⚡ Performance Improvements
- perf: inline sphere collision, mutiplication instead of division (optimization ranging up to 0.5-1ms saved in very heavy ~12ms HDTSMP_processCollision workloads) PR#361 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
---
### ✨ Features
- feat(validator): "falling clothes": 'smp report gear' now flags physics-XML nodes that are absent from the equipped skeleton. Reported as an error in the NIF-scan violations section (this runs only in 'gear' mode: we can't tell until it's being equipped). PR#365
- feat(validator): 'smp report' now warns on redundant `<bone>` declarations. PR#365
---
### 🐛 Bug Fixes
- CTD guards: 3 extra safety guards against nullpointers provided by the Skyrim engine (a null armor model when attaching an armor, a null skeleton's user data when 'all' skinning, a null skeleton when 'single' skinning). PR#371 **<ins>Major thanks to TonyCubed2 for reporting these crashes and suggesting fixes!</ins>**
---
# Version 3.2.1
---
### 🐛 Bug Fixes
- fix(validator): in the 'smp report', warning on an orphaned physics marker instead of a (wrongly) missing XML file (a NIF can carry the "HDT Skinned Mesh Physics Object" marker string in its header string table with no NiStringExtraData block referencing it. It indicated wrong paths. Now, we emit a WARNING that the marker is leftover and no physics is applied, instead of a false "missing XML" error.) **Major credit to CodeJunkie from the FSMP discord for reporting the bug and testing the solution!**
---
# Version 3.2.0
---
### ✨ Features
- The 'smp report' console command scans all your modlist, and give you warnings and errors on your physics mods. Use 'smp help' to have details on this command. [Validating your mods with smp report](11-%E2%80%90-Validating-your-mods-with-smp-report) and [Dev ‐ Validator Analysis](Dev-‐-Validator-Analysis) for details **I use @ousnius's [nifly](https://github.com/ousnius/nifly) to read the nif files, sincere thanks to him!** **Major credit to @predatorrj  for testing and pinpointing this new function!**
---
# Version 3.1.1
---
### 🐛 Bug Fixes
- fix: data corruption VR bug (refined bone iteration and data access methods across skinning pipeline, backup/restore operations, mesh generation, and diagnostic logging components, fixed in CommonLibVR). Had bad performance symptoms too. PR#349 **<ins>Major credit to Skorm from the FSMP discord for testing, and helping figure out the VR bug!</ins>** and **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
---
# Version 3.1.0
---
### ✨ Features
- feature: improves the wind system with a continuous gust model PR#327 **<ins>Major thanks to Asdt123123 for this improvement!</ins>** (uses layered periodic gusts direction/speed, crosswind flutter, and a small off-center pressure offset so wind can induce rotation instead of only pushing bodies linearly. It keeps the existing FSMP wind controls: global wind strength, perbone wind factors, and actor obstruction scaling. The goal is to make hair, cloth, etc respond with more natural push/release and flutter, closer in spirit to the SMP Wind mod while staying integrated (and stable) with FSMP internals.)
---
### 🐛 Bug Fixes
- fix: increased the maximum collision capacity from 4,024 to 6,024 pairs to support more complex interaction scenarios. PR#340 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
---
### ⚡ Performance Improvements
- perf: very minor perf improvement PR#336 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
---
# Version 3.0.7 (published on Nexus within 3.1.0)
---
### ✨ MCM
- fix: completed previous fix concerning obsolete tag groupEnableMLCP and related message from MCM and config **<ins>Major thanks to Kanin-Hop for this fix!</ins>**
---
# Version 3.0.6
---
### 🐛 Bug Fixes
- fix: Install the frame hooks later to avoid other mods breaking them PR#330 **<ins>Major thanks to Asdt123123 for this improvement!</ins>** (This fixes a recently reported issue where the physics simulation just outright doesn't work, as somehow the frame events are never called. Some plugin must either be hooking the same position as us and not forwarding the game call downstream, or it's doing some other magic. Divided the hook installs into two separate functions: one intended for High priority installs - where we'll more likely get called before other mod's hooks, and one that is intended for low priority hooks - where we want to give other plugins the opportunity to get the call before us since some of these hooks do not call the original function.)
---
# Version 3.0.5
---
### ⚡ Performance Improvements
- perf: replaced 'ppl' threading system by Intel 'tbb'. PR#303 **<ins>Major thanks to Kanin-Hop and Asdt123123 for this improvement!</ins>**
- perf: Improved physics profiling in the logs when at log level 5, introduced the 'smp profile' command. PR#308, PR#314 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
- perf: PR#313 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
  - prevents complex collisions (like two actors being stuck inside each other) from exploding, or just consuming tons of CPU.
  - stops simulating if the calculated movement is too small. It's not going to make a massive change for the average user, however if you're running at 128 iterations, it's light and day.

### 🐛 Bug Fixes
- CTD fix: PR#326 null-check dynamicData before using it as vertex source (BSDynamicTriShape::dynamicData can be null if the mesh hasn't been
rendered yet and the GPU buffer hasn't been populated. The previous check only tested that the shape itself was non-null, causing a null
pointer dereference when iterating vertex positions in generateMeshBody.) **<ins>Major thanks to Alandtse for this CTD fix!</ins>**
- fix: fixes smp reset PR#306 **<ins>Major thanks to Asdt123123 for this improvement!</ins>**
  - sometimes SMP clothing got permanently stuck, and doing "smp reset" did not fix it;
  - issues when dynamically scaled nodes were reset (animation scales a bone after we captured the original, smp reset then resets it back to 1.0);
  - the actor T pose on smp reset - now only physics items will be reset;
  - lots of pointless overhead)
- fix: "IsAmong" had a flaw where it would detect MOV anywhere within a string, this is invalid for finding a prefix so we've swapped to std::string::rfind, we've also removed the usage of a singleton class since it wasn't truly required. **<ins>Major thanks to Backporter for this fix!</ins>**
### ✨ MCM
- feat, user-friendliness: removed obsolete tag groupEnableMLCP and related message from MCM and config
### ✨ Validator
- feat, user-friendliness: improved validator with lots of new validations
----
# Version 3.0.4
---
### ✨ MCM
- feat, user-friendliness: Replace blocking Debug.MessageBox in tagDefaultValue with a non-blocking Debug.Notification (On startup with only configs.xml present (no preset XMLs, or presets from an older FSMP version missing newer tags), the MCM fired a blocking popup per missing tag — e.g. "This tag isn't set in the loading file: logLevel"). PR#10 **<ins>Sincere thanks to Kanin-Hop for this evolution!</ins>**
---
# Version 3.0.3
---
### 🐛 Bug Fixes
- fix: fixed face geometry handling in VR mode by properly managing cached node data through cloning instead of direct mutation. Enhanced bone resolution accuracy during VR interactions. Improved diagnostic logging for face geometry operations. (This fixes the black face bug reported by an user when the face geometry is force-reloaded by the game. I assume it's caused by the fact we're mutating the npcFaceGeomNode in the skeleton merge section of processGeometry.)
- fix: instead of overwriting the vfunc, we just use the old detour hook like in 2.5.1. Avoids breaking mods that also hook that function, while still allowing the detour chain to run (this fixes the compatibility issue with Mu Joint Fix introduced in 3.0.0).
- fix: install hooks at init (Same behavior as FSMP 2.5.1: reduces incompatibilities with other mods)
- **<ins>Major thanks to Asdt123123 for these fixes!</ins>**
- CTD fix: fixes a CTD when the player uses the FSMP data dumping function, and there is some Node which isn't a NiNode. By DaydreamingDay
---
# Version 3.0.2
---
### ⚡ Performance Improvements
- CTD fix + perf: face geometry crashes, invisible NPCs, some performance stutters - Replaced NPC face geometry loading mechanism with improved model-database workflow. Enhanced bone-name resolution validation with stricter memory bounds checking and printable string verification. Improved error logging for failed geometry loading and unresolved bone references (replaces the previous NiStream system with an implementation that mirrors Bethesdas. We now use their BSModelDB, which handles all the broken nifs and what not for us, and has a built-in cache layer and what not. This also implements Bottle's corrupted bone name check as a final fallback - although that should likely never be hit.) **<ins>Major thanks to Asdt123123 for this fix!</ins>**
- fix + perf: keep nearby NPCs active when auto-adjust shrinks the skeleton budget (close NPCs are now never deactivated by the budget cap, so cap oscillation can no longer strip physics from NPCs standing next to the player. Behavior is unchanged when auto-adjust is off, and unchanged for NPCs outside minCullingDistance. In the (rare) pathological case where more than maxActiveSkeletons NPCs are all inside minCullingDistance, the cap becomes a soft floor rather than a hard ceiling — preferable to a stiff NPC in the player's face. Side benefit: previously, in crowd scenes where the cap saturates, m_minCullingDistance was effectively inert: the top-N skeletons by sort score were almost always in-frustum and unoccluded, so the frustum/LOS overrides it guards rarely fire. This change gives the setting meaningful reach in the regime where it matters most).  **<ins>Major thanks to Kanin-Hop for this fix!</ins>**
---
### 🐛 Bug Fixes
- CTD fix: improved face geometry loading mechanisms and bone reference handling for enhanced stability and reliability. Optimized VR face geometry processing and bone name resolution (the code was only searching for the original name. If a bone had already been renamed then boom!). Existed on 2.5.1. **<ins>Major thanks to Asdt123123 for this fix!</ins>**
- fix: avoid continuous enabling/disabling of NPC physics (the previous auto-scaling logic used fixed step sizes (+2/-2) regardless of context: scale-down was too aggressive at low skeleton counts — dropping by 2 at 5 active skeletons is a 40% reduction from a single slow frame, causing unnecessary pop-in and oscillation. Scale-up used a fixed 90% budget threshold with a fixed +2 step, ignoring how many skeletons would actually fit in the remaining headroom. The minimum floor of 1 meant physics could be reduced to a near-useless state. Nota: we now never drop below 3 max enabled NPCs). **<ins>Major thanks to Kanin-Hop for this fix!</ins>**
- fix: the MCM includes checks for dependencies now, so it should be obvious if JContainers or papyrus util is missing; this will prevent the MCM from corrupting config files. **<ins>Major thanks to Kanin-Hop for this fix!</ins>**
---
### ✨ MCM
- beauty: add background image in MCM **<ins>Sincere thanks to Kanin-Hop for this evolution!</ins>**
---
# Version 3.0.1
---
### ⚡ Performance Improvements
- Significantly improving performance: enhanced physics simulation performance with optimized collision detection and motion prediction for skinned meshes (optimize broadphase, and batch parallel better). 
---
### 🐛 Bug Fixes
- CTD fix: improved stability when loading actor skeleton and geometry data by preventing crashes from invalid memory references in character models (correctly handle broken head meshes to avoid crashes/corruption). The root cause appears to be bad LE ports which the engine internally handles properly, but we don't.
- CTD fix: guard against invalid nodes to avoid CTDs (OpenAnimationReplacer creates dummy characters in the main menu which will lead to FSMP reading invalid data and crashing.)
- Validator fix: correctly made wind-factor a positive float rather than a [0, 1] value to reflect the real fsmp code. Removed the obsolete wind-effect tag.
---

# Version 3.0.0
---
### ⚡ Performance Improvements
- **Loading hair/outfit physics in RaceMenu is now 2–4× faster** — `SystemCreator` was heavily optimized: bone lookups are now O(1) via hash maps, triangle-building no longer spams heap allocations, collision shapes are built in parallel, and F16C hardware instructions are used to convert bone weights on supported CPUs (AVX2+).
- **Smoother physics simulation** — Multiple internal optimizations to how simulation "islands" (groups of interacting objects) are managed reduce overhead each frame.
- **Better CPU cache usage in transform processing** — The per-bone parallelism was replaced with per-system parallelism, which is faster due to reduced cache misses and thread overhead.
- **Optimized collision dispatcher** — The low-level collision broadphase and dispatch code was cleaned up and significantly optimized.
- **Optimized mesh collision** — Skinned mesh (soft body) collision now avoids unnecessary heap allocations and redundant work each frame.
- **Compiler and SIMD improvements** — Several hot paths now use SSE4 and AVX2 intrinsics for faster math (quaternion/transform operations).
- **<ins>Major thanks to Asdt123123 for this astounding work!</ins>**
---
### 🐛 Bug Fixes
- **Fixed the "slot 32" physics bug** — A long-standing bug where certain outfits' physics would completely break has been resolved.
- **Fixed first-person ↔ third-person reset** — Switching between first and third person no longer causes a physics explosion on the player character.
- **Facial morphs no longer break** — Fixed a Skyrim bug where hard-part items (like SMP hair) could cause face morphs (expressions, RaceMenu morphs) to stop working. Affects characters with physics-enabled hair or head accessories.
- **Fixed head corruption leading to CTD** — Corrected an issue where face geometry (FaceGen) processing could corrupt data over time and eventually crash the game.
- **Dynamic HDT (DHDT) no longer corrupts game saves** — Saving while a DHDT override was active could make the save impossible to load. This is now fixed with a safer save/load system.
- **Improved DHDT transfer stability** — Switching physics presets via DHDT no longer causes visual explosions or constraint glitches. World transforms are now properly computed before transferring velocities between rigs. Thread safety is ensured.
- **Bone name matching is now case-insensitive** — Short or mixed-case bone names no longer cause SMP glitches or physics failures.
- **Fixed race condition in transform writes** — Transform data is now safely written on the main thread, preventing rare physics corruption.
- **Fixed a memory leak in skeleton nodes** — Previously, skeleton nodes were not always properly cleaned up, which could cause memory growth over long sessions.
- **Raised the collision contact limit** — The old artificial limit was causing FPS drops when two physics shapes got stuck inside each other. The limit has been doubled, giving Bullet Physics more information to resolve overlaps without a framerate tank.
- **Physics shapes are now built from the neutral havok pose** — Prevents shapes from being built in incorrect positions at load time.
- **VR: Fixed crashes from bone limit and bad bone references** — Two separate crash-to-desktop bugs affecting VR users have been fixed.
- **Fixed minor memory leaks** — Several small memory management issues in collision and mesh code have been resolved.
- **Fixed preset loading** — loading a preset now correctly reflects success or failure, and the "currently loaded" label is properly tracked even across save/load cycles.
- **Fixed potential logic inconsistency in config parsing.**
- **Fixed a bug where existing saves could display incorrect or missing page labels in the MCM.**
- **Ignore constraints declared by modders between two non-physics-enabled bones.**
- **MCM: ensure that the 'Max Active Skeletons' slider can be adjusted even when 'Auto Adjust the max number of NPCs' is disabled.**
- **<ins>Major thanks to Asdt123123, BackPorter, Alandtse and /bin/cat for this astounding work!</ins>**
---
### ✨ New Features
- **BudgetMS: Time-based physics budget** — The physics timing system has been redesigned. Instead of a frame percentage, you now set a `budgetMs` value: the maximum number of milliseconds FSMP can use per frame. This makes behavior more predictable across different hardware and frame rates. The metrics display has also been improved to show clearer frame-time impact numbers.
- **Improved wind simulation** — The wind implementation has been overhauled for more realistic and stable cloth/hair movement in wind zones. A new xml setting allows to configure the intensity of wind per-bone.
- **AVX build is now the default** — The installer now defaults to the AVX variant (better performance on modern CPUs) instead of the no-AVX fallback.
- **AVX variant is logged at startup** — The log file now reports which AVX level the DLL was compiled for, making it easier to verify your installation.
- **Config and SMP reset events are now logged** — When the physics config is loaded or SMP resets, the active settings are written to the log. Useful for diagnosing configuration issues.
- **Dynamic HDT provides 2 new functions:** enabling/disabling physics on a bone; reset physics, with or without snapping back to reference pose.
- **XSD schema for `configs.xml`** — An XSD validation file is now included, allowing mod authors to validate their `configs.xml` files in editors like VS Code or Notepad++ before shipping.
- **Better dev build identification** — Dev builds now log their exact version string (e.g. `hdtsmp64 v3.0.0-dev-abc1234`) at startup.
- **MCM — Frame Time Budget control**: A new slider "Allowed frame time budget for SMP (ms)" is now available in the MCM under the auto-adjust section. This replaces the old "Percentage of frame time" approach and lets you set a direct millisecond budget (0.1–16 ms) for SMP physics per frame.
- **MCM — Active preset indicator**: The Presets page now highlights the currently loaded preset with a "Loaded!" label so you always know which preset is active.
- **MCM — Add Default Preset**
- **<ins>Major thanks to Asdt123123 and Kanin-Hop for this astounding work!</ins>**
---
### 🗑️ Removals / Cleanup
- **CUDA support has been removed** — CUDA-accelerated physics was unmaintained and caused build complexity with no practical benefit. All users were already running the CPU path. The FOMOD installer and the MCM have been cleaned up accordingly.
- **Unused config fields removed** — Several leftover configuration fields that had no effect have been removed from the sample config files and from the MCM to reduce confusion.
---
### ⚙️ Default Configuration Changes (configs.xml and MCM)
- **Frame time budget replaces percentageOfFrameTime**: default is now **3 ms** (was 18% of frame time).
- **numIterations (Simulation quality)**: default raised from **8 → 16**.
- **maxSubSteps**: default raised from **1 → 4** (more sub-steps per frame for more stable simulation - it was the real applied value in previous versions).
- **enableCuda and groupIterations** entries removed from all config files.
- **<ins>Major thanks to Kanin-Hop for his very helpful work in the MCM and wiki!</ins>**
---
### 📋 Preset Changes
| Preset | What changed |
| :--- | :--- |
| **Performance** | Frame time budget changed from percentage (18%) to **2.8 ms** |
| **Reasonable** | Frame time budget: 30% → **4 ms**; `numIterations`: 10 → **16**; `maxSubSteps`: 2 → **4**; culling distance: 300 → **500** |
| **Quality** | Frame time budget: 60% → **5 ms**; `numIterations`: 50 → **32**; culling distance: 300 → **500**; 1st-person physics now **enabled** (was disabled) |
| **Debug** | Frame time budget changed from percentage (30%) to **5 ms** |
- **<ins>Major thanks to Kanin-Hop for this very useful work in the MCM!</ins>**
---
### Documentation change
- The FSMP user guide has been [integrated into the wiki](https://github.com/DaymareOn/hdtSMP64/wiki).
- A FSMP modder guide has been [begun around the Validator](https://github.com/DaymareOn/FSMP-Validator/wiki). Come contribute!
---
### Library change
- FSMP now uses CommonLibSSE instead of SKSE.
Major thanks to BackPorter for this enormous work! 
- For the users, it means that FSMP is now version-independent.
- For the modders, it means the codebase is a lot more readable and easily modifiable / buildable, come contribute :) !
---
### 📦 Version
- **Official version is now 3.0.0**
---
### 📦 License
- **The licence is now GPL V3, and not MIT anymore** - Among other things, it guarantees users access to the code of FSMP and of any of its derivatives.

---

## Version 2.5.1
* **Status:** Released in beta version
* **Fix:** Moved the FSMP User Guide pdf to the Skyrim data folder.

---

## Version 2.5.0
* **Status:** Released in beta version
* **Feat:** Catch and log better the fatal FSMP AE skse loading errors to better investigate them.
* **Feat:** Provide FSMP, its MCM, User Guide and Validator in one install fomod.
* **FSMP-Validator 2.1.0:**
    * **Docs:** Add FSMP architecture diagram.
    * **Fix:** Added `springDampingLimited` to `generic-constraint` and `generic-constraint-default` in the xsd.
    * **Docs:** Better tag descriptions of: `angularStiffness`, `angularStiffnessLimited`, `springDampingLimited`, `can-collide-with-bone`, `can-collide-with-tag`, `frameInB`, `gravity-factor`, `inertia`, `linearBounce`, `linearDamping`, `linearLowerLimit`, `linearStiffness`, `linearStiffnessLimited`, `linearUpperLimit`, `no-collide-with-bone`, `no-collide-with-tag`, `stopERP`.

---

## Version 2.4.0
* **Status:** Released in beta version
* **Feat:** Reintroduce skinning logs allowing mod authors to debug SMP skinning.

---

## Version 2.3.1
* **Status:** Released in beta version
* **Fix:** Fix a skse version bug for GOG Skyrim 1.6.1179.

---

## Version 2.3.0
* **Status:** Released in beta version
* **Feat:** Add FSMP for Skyrim GOG 1.6.1179.
* **Note:** From now on, FSMP for Skyrim GOG 1.6.659 isn't provided anymore. FSMP 2.2.1 is the most recent FSMP for Skyrim GOG 1.6.659.

---

## Version 2.2.1
* **Status:** Released in beta version
* **Fix:** Fixed a fomod bug for Vortex users.

---

## Version 2.2.0
* **Status:** Released in beta version
* **Feat:** Add FSMP for Skyrim 1.6.1170.
* **Note:** From now on, 1.6.1130 isn't provided anymore. FSMP 2.1.3 is the most recent FSMP for 1.6.1130.

---

## Version 2.1.3
* **Status:** Released in beta version
* **Fix:** Fixed a fomod bug for Vortex users, for Skyrim 1.5.97 and maybe VR too.

---

## Version 2.1.2
* **Status:** Released in beta version
* **Fix:** Fix locale-dependent bug while reading floats in `configs.xml`.
    > It happened at least for RU/UKR skyrims. The player was told by skse that the FSMP dll wasn't up-to-date (which was wrong). Credits and thanks to **ousnius** for this fix. Bug was already in original HDT-SMP.
* **Note:** From now on, 1.6.353 and debug builds aren't provided anymore. FSMP 2.1.0 is the most recent FSMP for 1.6.353. If you really need a debug build, contact me.

---

## Version 2.1.1
* **Status:** Released in 2.1.2
* **Fix:** Fix random function arguments in wind code (introduced in 1.49.0).

---

## Version 2.1.0
* **Status:** Released in beta version
* **Feat:** Add FSMP for Skyrim 1.6.1130.
* **Feat:** Adapted the FSMP fomod so that next time a new version happens, it says that FSMP isn't yet ready for that version.
* **Credits:** Thanks to **Snotty** for his support to all players on the discord #help channel.

---

## Version 2.0.7
* **Status:** Released in beta version
* **Fix:** Fix slowness introduced by 2.0.5. Thanks to **Snotty** for finding it and reporting it.

---

## Version 2.0.6
* **Status:** Released in 2.0.7
* **Fix:** Calculate SMP for very near skeletons even if their origin point is hidden.
    > We now always enable the skeletons that are just around the camera. It's useful if for example the skeleton origin is very near, behind the camera, but some parts or the skeleton are in front of the camera and need to be animated.
    > This is implemented with a `minCullingDistance` parameter: any skeleton nearer than this distance is always calculated. Default value is 500. Can be disabled by setting the distance to zero.

---

## Version 2.0.5
* **Status:** Released in beta version
* **Fix:** 3rd person view fix. Skeletons that were *hidden from the PC* by something had their physics not calculated. Now it's *hidden from the camera*. Bug was introduced in 1.37.

---

## Version 2.0.4
* **Status:** Released in beta version
* **Fix:** Collisions between per-vertex-shapes were faulty.
    > Bug was already in original HDT-SMP. With this comes the opportunity for smp mod authors to use these collisions which might be faster to compute.

---

## Version 2.0.3
* **Anniversary:** FSMP is two years old!! Let's celebrate this!
* **Status:** Released in beta version
* **Fomod:** The fomod detects automatically the skyrim version. No more "Help me, FSMP doesn't work" due to manual version errors.
* **Fix:** Manage smp at x0.15 - x200 scales.
    > Do not scale spring linear & angular damping when scaling, scale the linear upper/lower limits of the spring movements when scaling. Done and tested specifically for the Giantess mod. Bug was already in original HDT-SMP.

---

## Version 2.0.2
* **Status:** Released in beta version
* **Fix:** Reenable `smp off` and `smp on` console commands.

---

## Version 2.0.1
* **Status:** Released in beta version
* **Fix:** Set the default `motorERP` and `stopERP` values at the Bullet default values to avoid regressions.

---

## Version 2.0.0
* **Status:** Released in beta version
* **For Modders:** Add non-hookean physics for more realistic moves! Thanks to **Webspam**.
* **Features:** Allows to configure more finely generic constraints (defaults as per Bullet library).
    * `enableLinearSprings` (can bypass spring algorithm entirely for performance)
    * `enableAngularSprings`
    * `linearStiffnessLimited` / `angularStiffnessLimited`
    * `springDampingLimited`
    * `linearMotors` / `angularMotors`
    * `linearServoMotors` / `angularServoMotors`
    * `linearNonHookeanDamping` / `angularNonHookeanDamping`
    * `linearNonHookeanStiffness` / `angularNonHookeanStiffness`
    * `linearTargetVelocity` / `angularTargetVelocity`
    * `linearMaxMotorForce` / `angularMaxMotorForce`
    * `motorERP` / `motorCFM`
    * `stopERP` / `stopCFM`
* **Docs:** Documented in the last version of FSMP-Validator.

---

## Version 1.50.9
* **Status:** Released in release candidate
* **Fix:** Fix random CTD introduced in 1.50.8-rc1.

---

## Version 1.50.8
* **Status:** Released in RC / Test version
* **MAJOR PERFORMANCE improvement:** SMP physics now runs in a separate thread from the main Skyrim thread.
    > If your physics calculus take less time that the unrelated part of the skyrim main loop, it doesn't slow that loop anymore.
    > **Caveats:** CPU will work on other cores (heat/electricity). Added a new hook to Skyrim exe, report conflicts with other dlls.
* **Performance Config:** Provide performance config inspired by **full_inu**.

---

## Version 1.50.7
* **Status:** Released in release candidate
* **Fix:** Add a configuration option to solve the slow time bug.
    > When enabled, use the `RealTime` clock instead of the `WorldTime` clock. Improves stability of physics simulation when game time is slowed or fps are high (100+). Bug existed since original HDT-SMP.

---

## Version 1.50.6
* **Status:** Released in release candidate
* **Fix:** Take into account the unexpected armors names changes done by the Skyrim executable.
    > Solves bug where NiAVObject names are changed on the fly by Skyrim, preventing armor re-application during SMP resets. Affects armors but not headparts. Bug existed since original HDT-SMP.

---

## Version 1.50.5
* **Feat:** Added a configurable option to disable headparts physics when a wig is present.

---

## Version 1.50.4
* **Fix:** Fix remaining invisibility bugs on AE.

---

## Version 1.50.3
* **Feat:** GOG version. Thanks to **igloomod**!

---

## Version 1.50.2
* **Fix:** When you have at the same time smp hair and smp wig, now, only the wig is physically calculated.

---

## Version 1.50.1
* **Fix:** Remove the 8 bones limit on AE. Thanks to **jg1**!

---

## Version 1.50.0
* **Feat:** PC max rotation speed is now configurable. Thanks to **webspam**!
* **Fix:** Fix invisible characters bug introduced in 1.49.1 for VR users. Thanks to **alandtse**!

---

## Version 1.49.3
* **Fix:** Fix the invisible/floating head part bug on AE introduced since AE integration. Thanks to **Acro**!

---

## Version 1.49.2
* **Fix:** Fix CTD with hdt-smp hairs on NPCs on AE. Thanks to **antpillager**!

---

## Version 1.49.1
* **Fix:** Prevent crash on shutdown introduced in 1.49.0. Thanks to **jg1**!

---

## Version 1.49.0
* **Anniversary:** FSMP is one-year-old!!
* **Performance:** MAJOR PERFORMANCE increase: calls to the bullet physics engine are now multithread. Thanks to **Alandtse**.
* **Feat:** Preliminary introduction of **WIND**. Thanks to **Alandtse**.
    > Matches Skyrim wind direction. Occlusion logic included (objects protecting the PC).
* **Cuda:** Updated cuda compilation from 11.6 to 11.8. Added Ada Lovelace (RTX 4090/4080) and Hopper support. Removed Kepler 35/37.
* **Bullet:** Upgrade from Bullet 2.89 to Bullet 3.24.
* **Modders:** Interface added for other mods to apply forces (magnetism, earthquakes, etc). Thanks to **jg1**.
* **Technical:** FSMP version printed in logs. Updated to VS 2022 (v143).

---

## Version 1.48.0
* **Feat:** Integrated 1.6.353 versions in the main installer.
* **Technical:** Streamlined build process for VR/SE/AE/GOG/Epic versions.

---

## Version 1.47
* **Fix:** CTD fix by **Alandtse** (happened when armor was added without a node).
* **Technical:** Provided 1.6.353 dlls. Updated building instructions for VR.

---

## Version 1.46
* **Fix:** Missing head parts on AE (vampire bug). Solves some invisibility bugs.

---

## Version 1.45
* **Update:** AE version updated to 1.6.640.

---

## Version 1.44
* **Fix:** Fix the "invisible bug" and the "displaced head parts bug" on AE.

---

## Version 1.43
* **Logging:** Users can now track all bones creations in the logs.
* **Technical:** Bones creation code factorized. New warnings for undeclared bones or double declarations.

---

## Version 1.42
* **Fix:** Disable `autoAdjustMaxSkeletons` by default (prevents physics loss on lower-end PCs).
* **Technical:** `configs.xml` settings now have better comments.

---

## Version 1.41
* **Fix:** Solved the assertion crash when using a debug version (introduced in 1.37).

---

## Version 1.40
* **Feat:** Made configurable the number of physics calculus substeps (`maxSubSteps`).
    > Players can now choose between simulation quality and higher FPS.

---

## Version 1.39
* **Fix:** Scaling bug introduced in 1.25 about generic scale constraints (visible at scale 10).
* **Feat:** Source configured to allow debugger attachment.

---

## Version 1.38
* **Fix:** Stop the corruption of saves for AE introduced in 1.37.
* **Fix:** Avoid CTDs rarely happening during `smp reset` or closing RaceSex menu.
* **Performance:** Allow configuration to disable PC physics in 1st person view.

---

## Version 1.37
* **Contributors:** Enormous thanks to **alandtse** and **SesamePaste**.
* **MAJOR - VR:** Integration of VR branch.
* **MAJOR - Performance:** Automatically adjusts number of physics-enabled NPCs based on time budget (`configs.xml`).
* **MAJOR - Feature:** Added support for weapon nodes.
* **Technical:** Compilation based on CUDA 11.6. Fixed NPC feet visibility bug.

---

## Version 1.36
* **Technical:** Papyrus scripts of Dynamic HDT moved to a dedicated mod.

---

## Version 1.35
* **Revert:** Reverted 1.31 (it introduced jitter under 60 fps).

---

## Version 1.31
* **Performance:** Physics run exactly at `min-fps` frequency when under that threshold to avoid resonance artifacts and resonance errors.

---

## Version 1.30
* **Fix:** Fixed collision bug introduced in 1.18 (jiggle).

---

## Version 1.29
* **Fix:** Fixed collision bug introduced in 1.25 (wild hairs).

---

## Version 1.25
* **MAJOR Performance:** Uses less CPU at high fps, and a lot less CPU/GPU at low fps.
* **Fix:** Cull skeletons in the cone behind the camera correctly.

---

## Version 1.24
* **Feat:** `smp reset` now reloads the `configs.xml` file.

---

## Version 1.18 - 1.23
* **1.23:** Fatal error when loading SKSE 2.1.5 solved.
* **1.22:** Reworked culling math for performance (removed trig/divisions).
* **1.20:** Culling depends on camera orientation rather than player orientation.
* **1.18:** Added AE CUDA versions. Integrated CUDA/NOCUDA and AVX/AVX2/512 into one solution.

---

## Version 1.11 - 1.17
* **1.17:** Bugfix for hair on AE.
* **1.15:** Fix CTD caused by NULL m_name of BSTriShape (Fix by **romanicles**).
* **1.12:** CTD when changing sex in RaceMenu solved in VR CUDA.
* **1.11:** All SSE versions now generated on DaydreamingDay branch. Standardized `configs.xml` values.

---

## Version 1.0 - 1.10
* **1.10:** Added SSE - Not CUDA - AVX512 version.
* **1.5:** Replaced download files by a fomod installer.
* **1.3:** Added version by **geniusty** removing auto-jiggling.
* **1.2 VR:** Logic improvements for performance in VR.
* **1.0:** Initial version.