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