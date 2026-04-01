# Requirements

* [SKSE](https://skse.silverlock.org/) Install the latest SKSE for this Skyrim version.
* [SMP-NPC crash fix](https://www.nexusmods.com/skyrimspecialedition/mods/91616) Mandatory for Skyrim 1.6+
* [XP32 Maximum Skeleton Special Extended – XPMSSE](https://www.nexusmods.com/skyrimspecialedition/mods/1988)
* [Crash Logger SSE AE VR \- PDB support](https://www.nexusmods.com/skyrimspecialedition/mods/59818) Absolutely install the pdb related to your Skyrim version too.
- [Address Library for SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/32444) is needed for SSE/AE
- [VR Address Library for SKSEVR](https://www.nexusmods.com/skyrimspecialedition/mods/58101) is needed for VR

# Recommended mods

## [Clean up the physics outfit \- Collision reset](https://www.nexusmods.com/skyrimspecialedition/mods/86845)
Physics outfits are essential elements that add life to Skyrim. However, one inconvenience is that physics can break after dynamic movement. So this mod was born to solve it immersively.<br>
Thanks to skypia :)

## [Dynamic HDT \- Papyrus Script Extension for Faster HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/63017)
To be able to change the physics configuration at runtime, through papyrus<br>
Thanks to SesamePaste :)

## [CC Bone Colossus Skeleton Fix](https://www.nexusmods.com/skyrimspecialedition/mods/63167)
To solve the infamous colossus bone bug<br>
Thanks to Yanjding :)

## [HDT-SMP Force Fields](https://www.nexusmods.com/skyrimspecialedition/mods/79899)
Allows spells and effects to interact with HDT-SMP. Fireballs will not only send cheese wedges flying, but also mess up your hair. Immersion\!<br>
Thanks to jg1 :)

## [SMP Wind](https://www.nexusmods.com/skyrimspecialedition/mods/76776)
Another implementation of wind.<br>
Thanks to jg1 :)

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
You're missing a required mod, check that you have:
* [ConsoleutilSSE NG](https://www.nexusmods.com/skyrimspecialedition/mods/76649)﻿
* [PapyrusUtil](https://www.nexusmods.com/skyrimspecialedition/mods/13048)
* [JContainers SE](https://www.nexusmods.com/skyrimspecialedition/mods/16495)
installed, then reinstall FSMP.<br>
﻿Note: if you have:
* [Campfire - Complete Camping System](https://www.nexusmods.com/skyrimspecialedition/mods/667)
* and/or [Simply Knock SE](https://www.nexusmods.com/skyrimspecialedition/mods/14098)
* and/or [Wearable Lanterns](https://www.nexusmods.com/skyrim/mods/17416)
﻿all of those need to be loaded before (Vortex) or above (MO2) PapyrusUtil SE.

## My follower's SMP gets disabled randomly.
Short answer: in the FSMP MCM, Simplification tab, uncheck "Auto adjust max number of SMP NPCs".<br>

Long answer: read the [full section on Max Skeletons Number](https://raw.githubusercontent.com/DaymareOn/hdtSMP64/refs/heads/master/configs/configs.xml)

## What about the original [HDT-SMP](https://www.nexusmods.com/skyrimspecialedition/mods/30872)﻿ mod?﻿
FSMP is a complete replacement and enhancement of that mod. HDT-SMP only works on game version 1.5.97 and is a lot slower than FSMP. Do not install it together with FSMP.

## Physics don't work!
Please [join our discord](https://discord.gg/tvWRzcKPV3)﻿, we'll try to get you there.

## I need more information about FSMP!
You're reading this in the wiki.

## Where do i file a bug report?
You can submit them [on github](https://github.com/DaymareOn/hdtSMP64/issues).

## What is [AVX](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions)?

Advanced\_Vector\_Extensions are extensions to the instruction sets for microprocessors from AMD and Intel. All Intel CPUs starting with Sandy Bridge in 2011 and AMD processors on their "Bulldozer" architecture and beyond offer this set of instructions.
Three versions exist: AVX, AVX2 and AVX512.

## How do I know if my CPU supports AVX, and if so, which AVX?

[https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions](https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions)

## What is [CUDA](https://en.wikipedia.org/wiki/CUDA)?

CUDA is a NVidia API enabling general purpose processing on the GPU. Useful when the GPU is powerful, the calculus are adapted for GPU, and the transfers between the CPU and GPU minimal.

## How do I know if my GPU supports CUDA?

AMD GPU don't support CUDA, see [here](https://en.wikipedia.org/wiki/CUDA#GPUs_supported) which NVidia GPU support CUDA.

## Should I use the CUDA versions?
Usually not.

CUDA support is enabled by default, but will only work on the CUDA versions. CUDA versions with CUDA disabled in the configs.xml is absolutely not supported.

CUDA version do not check the capabilities of your GPU, so it may crash if your card is too old. Do not ask how old, just test, it will be way quicker.

The absolute minimum required compute capability is CUDA 3.5, to support dynamic parallelism. 

The following parts of the collision algortihm are currently GPU accelerated:

* Vertex position calculations for skinned mesh bodies
* Collider bounding box calculations for per-vertex and per-triangle shapes
* Aggregate bounding box calculation for internal nodes of collider trees
* Building collider lists for the final collision check
* Sphere-sphere and sphere-triangle collision checks
* Merging collision results (note that this may reduce performance for objects with lots of bones, as the merge buffer can get quite big \- still working on this\!)

The following parts are still CPU-based:

* Converting collision results to manifolds for the Bullet library to work with
* And, of course, the solver itself, which is part of the Bullet library, not the HDT-SMP plugin

This is still experimental, and may not give good performance. The old CPU collision algorithm was heavily optimized, so matching its framerate is not easy. You will need a high end GPU and a low end CPU to see any real performance benefits.

## Is there another CPU instruction set that I should be aware of?

Yes, your CPU must support the [SSE 4.1 cpu instruction set](https://en.wikipedia.org/wiki/SSE4#SSE4.1).

## What is [Bullet](https://github.com/bulletphysics/bullet3)? Do I need to install anything Bullet?

Bullet is a physics library enabling to do physics collision calculus, among other physics calculus. You don't need to install the Bullet library.

## Does this need the previous version of HDT-SMP?

This is a replacer for HDT-SMP. This totally replaces the previous version of HDT-SMP. You don't need HDT-SMP.

## How can I have better performance?

Those below are suggestions, be smart about them, and report your own tips :)

* configure this mod with the [FSMP MCM](https://www.nexusmods.com/skyrimspecialedition/mods/104462),
* [Free FPS](https://www.nexusmods.com/skyrimspecialedition/mods/51229) (shameless promotion, since I'm the author too).
* write your own hdt smp xml files: here is treota's [Guide to HDT-SMP Users/Modders](https://forums.nexusmods.com/index.php?/topic/3800385-a-guide-to-hdt-smp-usersmodders/#entry34554535), and here is [the FSMP-Validator hdtSMP64.xsd file](https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/refs/heads/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd) in which you can find exactly all I know about the smp xml.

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
* Take the latest version on the Nexus. The previous versions aren’t supported.  
* Install it through a mod manager. The manual install isn’t supported.  
* For a first install, choose AVX, No-CUDA, Release, Extreme performance configuration.  
* If you have a problem, reinstall with the No-AVX version. Solve your problem.   
* Optional: once you have a stable setup with FSMP working great, improve your performance by testing:  
  * If, for you, upgrading AVX gives you more fps; it depends on your own very specific setup, so don’t ask, and test by yourself;  
  * If, for you, upgrading to CUDA gives you more fps; it depends on your own very specific setup, so don’t ask, and test by yourself.  
  * Once you have a setup working great, improve your quality & performance by testing it with the FSMP MCM. Make sure it  
    * improves visibly the simulation quality (it depends on your own very specific setup, so don’t ask, and test by yourself; it’s no use to improve the quality configuration if you can’t perceive it);  
    * doesn’t lower the performance under what you’re willing to accept. Test in a small room (no NPC, high fps) and in a crowded city (it depends on your own very specific setup, so don’t ask, and test by yourself; it’s no use to improve the quality configuration if you don’t like the fps loss).