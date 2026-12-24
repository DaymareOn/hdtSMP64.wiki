# Which file do I download?

The **Files** tab of the [FSMP Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/57339?tab=files) lists several FSMP files. Install **one** of them, never two at the same time.

| File on Nexus | Take it when |
|---|---|
| **FSMP** followed by a version number, such as *FSMP 4.1.1* | You want the stable version. This is the right file for most players. |
| **FSMP Beta** | You want the next version now. It is the **release candidate**: the build that becomes the next stable version once it has been tried. What it changes is in the [Changelog](10-‐-Changelog). If it gives you trouble, go back to the stable file and report it (see [Solving problems](05-‐-Solving-problems)). When several **FSMP Beta** files are listed, the one with the highest version is the current release candidate; the others are earlier release candidates, kept so you can go back to one of them. |
| **FSMP 3.5.0** | You want the old SkyUI **MCM** instead of the in-game settings menu. It is the last version with the MCM, and it needs SkyUI, PapyrusUtil, JContainers and ConsoleUtilSSE NG. |
| Older files in the *Miscellaneous* section | Your Skyrim is an old game version. Each file's description names the game version it is for. |

## Which version do I have?

* **Mod manager:** the version column shows a stable version as `4.1.1` and a release candidate as `4.2.0beta2`.
* **Log:** the first line of `hdtSMP64.log` (in `Documents\My Games\Skyrim Special Edition\SKSE`) names the version: `hdtsmp64 v4-1-1-0 (avx2)` for a stable version, `hdtsmp64 v4-2-0-0-beta.2 (avx2)` for a release candidate.
* The **Home** page of the in-game settings menu shows the version number only: it does not say whether the build is a release candidate.

# Requirements

* [XP32 Maximum Skeleton Special Extended – XPMSSE](https://www.nexusmods.com/skyrimspecialedition/mods/1988)
* [Crash Logger SSE AE VR \- PDB support](https://www.nexusmods.com/skyrimspecialedition/mods/59818) Absolutely install the pdb related to your Skyrim version too.
- [Address Library for SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/32444) is needed for SSE/AE
- [VR Address Library for SKSEVR](https://www.nexusmods.com/skyrimspecialedition/mods/58101) is needed for VR. The 4.2.0 release candidate needs version **0.207.0 or later**: with an older one, FSMP does not load and shows a message naming the version to install.

> The in-game settings menu is drawn by the free [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352). It's optional — FSMP runs perfectly without it, you just won't see the menu (configure it by editing `configs.json` or with `smp` console commands instead).

# Recommended mods

## [Clean up the physics outfit \- Collision reset](https://www.nexusmods.com/skyrimspecialedition/mods/86845)
Physics outfits are essential elements that add life to Skyrim. However, one inconvenience is that physics can break after dynamic movement. So this mod was born to solve it immersively.<br>
Thanks to skypia :)

## [CC Bone Colossus Skeleton Fix](https://www.nexusmods.com/skyrimspecialedition/mods/63167)
To solve the infamous colossus bone bug<br>
Thanks to Yanjding :)

## [HDT-SMP Force Fields](https://www.nexusmods.com/skyrimspecialedition/mods/79899)
Allows spells and effects to interact with HDT-SMP. Fireballs will not only send cheese wedges flying, but also mess up your hair. Immersion\!<br>
Thanks to jg1 :)

## [SMP Wind](https://github.com/Backporter/smp-wind)
Another implementation of wind.<br>
Thanks to jg1 and Kernel Panic:)

## [Free FPS](https://www.nexusmods.com/skyrimspecialedition/mods/51229)
Before complaining about SMP performance, improve your setup with this guide by yours truly :)

# FAQ \- Frequently Asked Questions

## ChatGPT says  that ...<snip>
It does not know more about modding than Reddit does, which is what LLMs use to give bad answers.

## The version is greyed out in the installer, i can't choose anything.
Look closer, especially if you have dark mode on - the version is chosen automatically, there's a dot to the left of your game version

## The installer says "game version unsupported".
Disable Fomod+ (MO2 menu: Tools - Settings - at the bottom of the Plugins tab), restart MO2, install FSMP

## My crash log says FSMP crashed my game.
Unlikely, see sticky post in the forum [here](https://www.nexusmods.com/skyrimspecialedition/mods/57339/?tab=forum&topic_id=10699018)﻿

## I get lots of popups when I start the game.
This is about the message boxes that say **"This tag isn't set in the loading file: ..."**, one after the other. They come from an **old SkyUI FSMP MCM**: the one of FSMP versions before 3.0.4, or the separate [FSMP MCM mod](https://www.nexusmods.com/skyrimspecialedition/mods/104462).

**With FSMP 4**, an old MCM is still installed. Install FSMP 4 again; if the installer offers **"Keep the legacy MCM (recommended)"**, choose it. Then uninstall the separate FSMP MCM mod if you have it. The small esp that FSMP 4 installs never shows these boxes, and needs only SkyUI.

**With FSMP 3.5.0**, uninstall the separate FSMP MCM mod: FSMP 3.5.0 has its own MCM, which does not show these boxes. When JContainers or PapyrusUtil is missing, it shows one short message in the corner of the screen instead: "FSMP MCM: missing ... Menu disabled."

**With an older FSMP that has the MCM**, such as 2.5.1, the boxes appear when the MCM cannot read its settings in `configs.xml`, for example because PapyrusUtil is missing. The MCM needs SkyUI and:
* [ConsoleutilSSE NG](https://www.nexusmods.com/skyrimspecialedition/mods/76649)﻿
* [PapyrusUtil](https://www.nexusmods.com/skyrimspecialedition/mods/13048)
* [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)

Install them, then reinstall FSMP.<br>
﻿Note: if you have:
* [Campfire - Complete Camping System](https://www.nexusmods.com/skyrimspecialedition/mods/667)
* and/or [Simply Knock SE](https://www.nexusmods.com/skyrimspecialedition/mods/14098)
* and/or [Wearable Lanterns](https://www.nexusmods.com/skyrim/mods/17416)
﻿all of those need to be loaded before (Vortex) or above (MO2) PapyrusUtil SE.

## My follower's SMP gets disabled randomly.
Short answer: in FSMP's in-game menu, **Simplification** page, uncheck **"Auto-adjust the max number of physics NPCs"** (or raise **"Maximum physics NPCs"**).<br>

Long answer: read the [full section on Max Skeletons Number](https://raw.githubusercontent.com/DaymareOn/hdtSMP64/refs/heads/master/configs/configs.xml)

## What about the original [HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/30872)﻿ mod?﻿
FSMP is a complete replacement and enhancement of that mod. HDT-SMP only works on game version 1.5.97 and is a lot slower than FSMP. Do not install it together with FSMP.

## Physics don't work!
Please [join our discord](https://discord.gg/tvWRzcKPV3)﻿, we'll try to get you there.

## I need more information about FSMP!
You're reading this in the wiki.

## Where do i file a bug report?
You can submit them [on github](https://github.com/DaymareOn/hdtSMP64/issues).

## What is [AVX](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions)?

Advanced\_Vector\_Extensions are extensions to the instruction sets for microprocessors from AMD and Intel. All Intel CPUs starting with Sandy Bridge in 2011 and AMD processors on their "Bulldozer" architecture and beyond offer this set of instructions.
Three versions exist: AVX, AVX2 and AVX512.

## How do I know if my CPU supports AVX, and if so, which AVX?

[https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions](https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions)

## Is there another CPU instruction set that I should be aware of?

Yes, your CPU must support the [SSE 4.1 cpu instruction set](https://en.wikipedia.org/wiki/SSE4#SSE4.1).

## What is [Bullet](https://github.com/bulletphysics/bullet3)? Do I need to install anything Bullet?

Bullet is a physics library enabling to do physics collision calculus, among other physics calculus. You don't need to install the Bullet library.

## Does this need the previous version of HDT-SMP?

This is a replacer for HDT-SMP. This totally replaces the previous version of HDT-SMP. You don't need HDT-SMP.

## How can I have better performance?

Those below are suggestions, be smart about them, and report your own tips :)

* tune this mod from FSMP's **in-game settings menu** (drawn by the free [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)) — pick a preset, then adjust the Performance and Simplification pages,
* [Free FPS](https://www.nexusmods.com/skyrimspecialedition/mods/51229) (shameless promotion, since I'm the author too).
* write your own hdt smp xml files: see the [SMP Modder Guide](https://github.com/DaymareOn/FSMP-Validator/wiki), built around [the FSMP-Validator hdtSMP64.xsd file](https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/refs/heads/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd) in which you can find exactly all I know about the smp xml.

## What is the difference between the configs.xml file and the other HDT-SMP xml files?

The configs.xml file configure the functions provided by the physics engine (of the dll provided by this mod, exactly), the other xml files declare which bones, which collisions, the precise values of bouncing, collisions, etc.

## HDT-SMP or CBPC?

I used both, and endorsed gratefully CBPC. [CBPC description page](https://www.nexusmods.com/skyrimspecialedition/mods/21224) is enlightening.

## Can we include wind?

It's included from 1.49.0 version, and jg1 provided another implementation in SMP Wind.

[Easy Wind](https://www.nexusmods.com/skyrimspecialedition/mods/57270) and this mod won't be mergeable as long as nexusid1234's source code for wind isn't available, or he merges them himself, or somebody reimplements it from the articles he wrote. Easy wind and this mod are totally incompatible, the last one loaded wins.

## This mod generates bugs or CTDs, what can I do?

Report the bugs. You may even solve them :)

## I'd like to see the code, compile myself, add functionalities, etc.

You can. See the part on compilation.

# Installing FSMP

* Install the requirements.
* Take the stable version, or the release candidate (see [Which file do I download?](#which-file-do-i-download)). Previous versions aren't supported.
* Install it through a mod manager — the manual install isn't supported.
* In the installer:
  * **AVX** — choose **AVX (recommended)**. If your CPU supports them you can try **AVX2** or **AVX512**; if you hit trouble, fall back to **No AVX**.
  * **Old FSMP MCM detected** — if you have a save that ever used the old SkyUI FSMP MCM, **keep its esp** (recommended). Removing a plugin from an existing save corrupts the save. On a brand-new game you can drop it.
* If AVX gives you trouble, reinstall with the **No AVX** version and solve your problem.
* Configure and tune FSMP from its **in-game settings menu** (drawn by the free [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352)): pick a **preset**, then adjust the **Performance** and **Simplification** pages for your setup. Test in a quiet room (few NPCs, high fps) and in a crowded city, and only bother raising quality settings whose effect you can actually see.
