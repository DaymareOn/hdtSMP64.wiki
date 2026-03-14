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