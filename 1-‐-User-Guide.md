# **FSMPU – The FSMP User Guide**

“hi i have new issue with FSMP \- Faster HDT-SMP with capes and cloaks duzint work at all and they and other HTP-SMP can u fix that probelm it not wind issue and capes stay like this \[redacted\] and shud work like this \[redacted\]  and any ideas how FSMP \- Faster HDT-SMP”

\--  A real user this week requesting help by nexus private message –

# **Preliminaries**

## Foreword

*At the time I update these lines, FSMP has 2,066,051 unique downloads since the 21st October 2021, which should mean as many unique users in 4 years.*
*Thank you* 😊*\!*
*However, this has brought some very specific challenges, for example how to maintain a useful and up-to-date knowledge base in a thriving and diverse community.*
*This User guide aims to try and solve some of these challenges.*
*I hope to update it each time I see a way to save my time and your time.*

## The Hall of Fame

Oh my\! How many people to credit and thank\!

* **The SKSE team**
* **hydrogensaysHDT**
* **aers**
* **ousnius**
* **karonar1**
* **alandtse**
* **geniusty**
* **hsanmartin**
* **skullgirls**
* **daydreamingday**
* **idaan300**
* **romanicles**
* **igloomod**
* **sesamepaste**
* **jg1**
* **antpillager**
* **acro**
* **webspam**
* **Kernel Panic**
* **asdt123123**

Those are people who have contributed to code and build, please regard them as nice people to thank and not bother ^^

*Some people have earned a special place in my heart during this adventure:*

* *Alandtse, for his invaluable support and advices*  
* *Snotty and smartco, for their charming friendship*  
* *Sermit, Wodo and WhoNoze, for their selfless help*  
* *Jg1, Webspam, Acro, Kernel Panic and asdt123123 for their amazing contributions*  
* *Aisling, for his confidence in me and his unconditional support since the beginning*

I may have forgotten people. If you find so, please kindly inform me, I’ll fix it.

## What does FSMP do?

FSMP allows to apply advanced physics on actors via xml settings files.
In computer terms, it is a dll using a physics library, Bullet, to calculate moves to apply on Skyrim meshes belonging to actors, depending on xml settings files.
FSMP is highly configurable, specifically concerning its performance.

### **What it doesn’t do:**

It doesn’t provide any xml physics configuration file.
It doesn’t know the difference between a cape and a breast.
It’s only an engine, the specific physics settings are set in each mod, depending on the provided meshes, and provided in xml files.
Basically, if you have a problem that happens only on one armor, or one hair, etc, it’s very probably related to that mod and not to FSMP.

## Let’s build confidence

You can install, reinstall, uninstall FSMP whenever you wish, however you wish, there is no risk for your save file or your load order.
The worse that can happen is your (N)PC have grotesque deformations until you install the correct version.
Exception: never ever install the 1.37 version, it’s cursed and will destroy your save. I have hidden it and we are currently at the 2.+ version, so you shouldn’t even have the opportunity to do so.

# **Advanced**

## Console commands

### **smp**

Prints some basic information about the number of tracked and active objects.

### **smp on, smp off**

Starts/pauses the physics calculus.

### **smp reset**

Reloads the configs.xml file, attempts to reload all meshes and reset the whole HDT-SMP system. However, it is a little buggy and may fail to reload some meshes or constraints properly.

### **smp dumptree**

Dumps the entire node tree of the current targeted NPC to the log file.

### **smp detail**

Shows extended details of all tracked actors, including active and inactive armors and head parts.

The state of each actor is given, it is among these values:

* Not in scene: the default state
* Is player character: self-explaining, isn’t it? The physics is calculated.
* Unseen by player: requires the actor to have physics, the actor is obstructed from the view of the PC: the physics isn’t calculated.
* Is near player: requires the actor to have physics, the physics is calculated.
* Deactivated for performance: requires the actor to have physics. The actors are ordered depending on their distance from the camera and their angle with the camera axis; a number, depending on the performance configuration, of the first actors in this list are calculated, the others are deactivated for performance.

### **smp list**

Shows a more concise list of tracked actors.

### **smp gpu**

(For the cuda version only) Toggles the CUDA collision algorithm, if there is at least one CUDA device available. If there is no device available, it does nothing.

### **smp timing**

(For the cuda version only) Starts a timing sequence for the collision detection algorithm. The next 200 frames will switch between CPU and GPU collision. Once complete, mean and standard deviation of timings for the two collision algorithms are displayed on the console.

### **smp QueryOverride**

Prints DynamicHDT existing override data: for each actor, the original file and the overriding file.

## About CUDA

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

## How to compile your own FSMP

If you wish to compile yourself, here is a compilation guide for SSE/AE/VR.

### **Why?**

Excepted if you’d wish to develop your own evolutions, why would you want to do this?

Because you want to build a version specific to your GPU generation, it might save you some FPS. I already build 5 (skyrim versions) x 4 (AVX versions) x 2 (cuda or not) x 2 (release and debug) \= 80 versions, I’m not able to multiply this by a dozen of GPU generations. Personally I build my own version for 2080 TI :P

I know of no other reason. If you find one, please tell me.

### **How?**

You will need to download and install:

* Visual Studio 2019 or 2022 (I use now 2022\) (any edition, the free community edition is ok)
* Git
* CMake
* .NET Framework 4.8 Developer Pack too
* 8.1 SDK, not provided with VS2019: https://go.microsoft.com/fwlink/p/?LinkId=323507
* Visual build tools 2015 update 3: https://my.visualstudio.com/Downloads?q=visual%20studio%202015\&wt.mc\_id=o\~msft\~vscom\~older-downloads, take the dvd version and install it

Open a VS2019/VS2022 command prompt (just push the windows key, and begin to type "x64 Native Tools Command Prompt for VS2019" (or 2022)).

Download and build Detours:

The directory we will work in is called C:\\Games\\Faster HDT-SMP, you can call it as you wish. Do not put it in Program Files.

You can choose another one, but you will have more config steps.

The included bullet code was the same version as aers used when compiling, 2.89, and not the latest 3.00+, where how physics is handled may have been changed.

This has changed since 1.49.0, we now use bullet 3.24. This allowed for multi-threaded calls to bullet.

cd C:\\
mkdir Games
cd Games
mkdir "Faster HDT-SMP"
cd "Faster HDT-SMP"
git clone https://github.com/microsoft/Detours.git
cd Detours
nmake

* For the Special Edition, download skse64\_2\_00\_20.7z from https://skse.silverlock.org and unpack into C:\\Games\\Faster HDT-SMP\\ (source code is included in the official distribution).
* For the Steam Anniversary Edition, take the last preliminary AE build (currently 2\_02\_06). (NB: This guide hasn't been updated for the specific 2\_02\_03 version).
* For the GOG Anniversary Edition, take the GOG build (currently 2\_02\_06). (NB: This guide hasn't been updated for the specific 2\_02\_03 version).
* For the VR edition, take the last VR build (currently 2\_00\_12).

Get the HDT-SMP source:

cd C:\\Games\\"Faster HDT-SMP"\\skse64\_2\_00\_20\\src\\skse64
git init
git remote add origin https://github.com/DaymareOn/hdtSMP64/
git fetch﻿
git checkout master

For VR, "skse64" is replaced by "sksevr", this is true for following instructions too.

NB: in the 2\_02\_06\_gog version, there is no ‘skse64’ and ‘common’ folders\!

The arborescence must be like this:

skse64\_2\_00\_20\\
skse64\_2\_00\_20\\Data
skse64\_2\_00\_20\\src
skse64\_2\_00\_20\\src\\common (and not common\\common)
skse64\_2\_00\_20\\src\\skse64

So:

- Create the move the content of src in a newly created src\\skse64 folder  
- Copy the ‘common’ folder that is present in the steam 2\_02\_06 skse archive (\\skse64\_2\_02\_06\\src\\common\\common) in the \\skse64\_2\_02\_06\_gog\\ folder.

Change the folders so that src/common/common becomes src/common. No need to do this for VR.

Open C:\\Games\\Faster HDT-SMP\\skse64\_2\_00\_20\\src\\skse64\\hdtSMP64.sln in Visual Studio.

When asked to retarget projects, retarget to the latest, with update to 142 (or 143 if on VS2022).

Make the following changes to the SKSE code:

In NiObjects.h, at line 81 for SE/VR (79 for AE), delete:

virtual void\* Unk\_05(void);

and replace it with:

virtual BSFadeNode\* GetAsBSFadeNode(void);

At line 88 for SE/VR (86 for AE), delete:

virtual void\* Unk\_0C(void);

and replace it with:

virtual BSDynamicTriShape\* GetAsBSDynamicTriShape(void);

In the same file, at line 36 for SE/VR (34 for AE) (the end of the list of class declarations), add:

class BSDynamicTriShape;

class BSFadeNode;

And at line 174 for SE/VR (172 for AE) (inside the enum definition), add:

kNone \=0,

In GameEvents.h, at line 667 for SE/AE, 605 for VR, delete:

EventDispatcher\<void\>unk840;//  840 \- sink offset 0C8

and replace it with:

EventDispatcher\<TESMoveAttachDetachEvent\>unk840;//  840 \- sink offset 0C8

In GameMenus.h, before line 1105 for SE, 1056 for VR, 1098 for AE (just before the GetSingleton declaration), add:

bool IsGamePaused() { return numPauseGame \> 0; }

In GameData.h, comment out the block of static asserts line 167 (159, 726 and 881 in VR; 171, 172, 173 for AE; same \+ 720, 875 for 1.6.659).

In skse\_version.h line 63, at least for 1.6.1179, replace the line by:

\#define CURRENT\_RELEASE\_RUNTIME		RUNTIME\_VERSION\_1\_6\_1179\_GOG

For 2.2.4, 2.2.5, (2.2.6 ?) in NiRTTI.cpp, replace the content of the file with the content at this address:

https://raw.githubusercontent.com/ianpatt/skse64/master/skse64/NiRTTI.cpp

Close Visual Studio.

For SKSE64 2.1.5 (errors in the provided source code):

\- open skse64.sln with a text editor, look for "common\\common" and replace it by "common".

For SKSE64 2.2.2, 2.2.4, 2.2.5 and 2.2.6, do this for

* skse64/skse64.vcxproj,

* skse64\_common/skse64\_common.vcxproj,

* skse64\_loader\_common/skse64\_loader\_common.vcxproj,

* skse64\_steam\_loader/skse64\_steam\_loader.vcxproj too.

\- open sheets/Runtime.props: look for such a line, and replace the code by the one here:

 \<PreprocessorDefinitions\>RUNTIME\_VERSION=0x01061610;%(PreprocessorDefinitions)\</PreprocessorDefinitions\>

The number must be:

* 0x01050610 for 1.5.97

* 0x01061610 for 1.6.353

* 0x01062800 for 1.6.640

* 0x01062930 for 1.6.659

* 0x010646A0 for 1.6.1130

* 0x01064920 for 1.6.1170

* 0x010649B0 for 1.6.1179

Open C:\\Games\\Faster HDT-SMP\\skse64\_2\_00\_20\\src\\skse64\\skse64.sln in Visual Studio.

Do not retarget. (For VR, retarget to v142).

Select Release and x64.

Open the properties for the different projects (Alt+F7), and for those with an Post-build event (skse64, skse64\_loader, skse64\_steam\_loader), disable it by setting Yes to No.

Then generate the solution.

For AE, ignore the errors concerning the projects with "loader" in their name.

Close Visual Studio.

Reopen the hdtSMP64.sln file.

Open properties (Alt+F7 when the project is selected in the left panel) for the skse64 project.

Select all configurations.

Select General, and change Configuration Type from "Dynamic Library (.dll)" to "Static Library (.lib)".

Depending on your edition, CPU and GPU, select your configuration (ex: AE\_CUDA\_AVX), x64.

If you choose a CUDA version, and wish max performance, you can configure the CUDA build for your own GPU: in hdtSMP64 properties, CUDA C/C++ \-\> Device \-\> Code Generation: only keep the "compute\_XX,sm\_XX;" which corresponds to your GPU architecture ( https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html\#gpu-feature-list ).

Then 'F7'.

# **Postliminaries**

## Contact

DO NOT contact me for support by DM, whether on Nexus, Discord or Github.
DO NOT think I will read the forums (too many people, too much to read, too low signal/noise ratio).
For other reasons: you can contact me on the Nexus by DM, on Discord. It’s no problem at all to ping me on Discord.

Here is a FSMP Discord server invite: [https://discord.gg/tvWRzcKPV3](https://discord.gg/tvWRzcKPV3)

I have a Ko-fi and a patreon, the link is available on the FSMP Nexus description page.

## Congratulations

To have read until there 😊 \!

## Archive: the Changelog before the wiki

1.0.0: Initial version
1.1.0: Added
1. the console commands,  
2. the section on what FSMP does and doesn’t do,  
3. the “About CUDA” section,  
4. the Congratulations section.
1.2.0: Added
1. the mistakenly forgotten ousnius in the credits, kudos to him\!  
2. The “how to update config quickly” section  
3. The definition of the actor states in the “smp list” and “smp detail” console commands.  
4. Auto determination of the Skyrim version  
5. FSMPM – The FSMP MCM  
6. PrivateProfileRedirector SE \- Faster game start (INI file cacher)
1.3.0: Added
1. Fixing the jittering on BHUNP
1.4.0: Updated
1. Updated the compilation howto for 1.6.1130
1.5.0: Updated
1. Updated the compilation howto for 1.6.1170
1.6.0: Updated
1. Updated the compilation howto for Skyrim GOG 1.6.1179

## Archive: The previous ways to manage HDT-SMP

Now, there is only one, you can pass this section if it doesn’t interest you 😊

### **FSMP – Faster HDT-SMP**

It has been forked of Karonar1’s source code, and has reintegrated Alandtse source code for VR.

* Original upload: 22 October 2021

* For 1.5.97, VR, 1.6.353, 1.6.640, 1.6.659 (GOG)

* Nexus link: [https://www.nexusmods.com/skyrimspecialedition/mods/57339](https://www.nexusmods.com/skyrimspecialedition/mods/57339) 

* Github repository: [https://github.com/DaymareOn/hdtSMP64](https://github.com/DaymareOn/hdtSMP64) 

### **Alandtse source code for VR** {#alandtse-source-code-for-vr}

Alandtse’s code, forked of Karonar1’s code.

* Github repository: [https://github.com/alandtse/hdtSMP64](https://github.com/alandtse/hdtSMP64) 

### **Karonar1 source code**

Karonar1’s code, forked of aers’s.

* Last improvement: 1st June 2021

* Github repository: [https://github.com/Karonar1/hdtSMP64](https://github.com/Karonar1/hdtSMP64) 

### **HDT-SMP (Skinned Mesh Physics)**

Aers’s excellent mod, forked of hydrogensaysHDT source code.

* Original upload: 08 December 2019

* For 1.5.97, VR

* Nexus link: [https://www.nexusmods.com/skyrimspecialedition/mods/30872](https://www.nexusmods.com/skyrimspecialedition/mods/30872) 

* Github repository: [https://github.com/aers/hdtSMP64](https://github.com/aers/hdtSMP64) 

### **hydrogensaysHDT source code**

He is the original author.

* Github repository: [https://github.com/HydrogensaysHDT/hdt-skyrimse-mods](https://github.com/HydrogensaysHDT/hdt-skyrimse-mods) 

### **Easy wind**

It is a repackaging by yours truly of HDT SMP Wind which has been built from unavailable source code forked from aers code by nexusid1234.

* Nexus link: [https://www.nexusmods.com/skyrimspecialedition/mods/57270](https://www.nexusmods.com/skyrimspecialedition/mods/57270) 

* HDT SMP Wind Nexus link: [https://www.nexusmods.com/skyrimspecialedition/mods/31936](https://www.nexusmods.com/skyrimspecialedition/mods/31936) 