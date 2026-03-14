# **Installation**

## Requirements

* SKSE. Install the latest SKSE for this Skyrim version.
* [SMP-NPC crash fix](https://www.nexusmods.com/skyrimspecialedition/mods/91616). Mandatory for Skyrim 1.6+
* [XP32 Maximum Skeleton Special Extended – XPMSSE](https://www.nexusmods.com/skyrimspecialedition/mods/1988). 
* [Crash Logger SSE AE VR \- PDB support](https://www.nexusmods.com/skyrimspecialedition/mods/59818). Absolutely install the pdb related to your Skyrim version too.

## Recommended mods

### [Free FPS](https://www.nexusmods.com/skyrimspecialedition/mods/51229). Before complaining about SMP performance, improve your setup with this guide by yours truly :)

### **Clean up the physics outfit \- Collision reset**

[https://www.nexusmods.com/skyrimspecialedition/mods/86845](https://www.nexusmods.com/skyrimspecialedition/mods/86845)

Physics outfits are essential elements that add life to Skyrim. However, one inconvenience is that physics can break after dynamic movement. So this mod was born to solve it immersively.
Thanks to skypia :)

### **Dynamic HDT \- Papyrus Script Extension for Faster HDT-SMP**

[https://www.nexusmods.com/skyrimspecialedition/mods/63017](https://www.nexusmods.com/skyrimspecialedition/mods/63017)

To be able to change the physics configuration at runtime, through papyrus
Thanks to SesamePaste :)

### **CC Bone Colossus Skeleton Fix**

[https://www.nexusmods.com/skyrimspecialedition/mods/63167](https://www.nexusmods.com/skyrimspecialedition/mods/63167)

To solve the infamous colossus bone bug
Thanks to Yanjding :)

### **HDT-SMP Force Fields**

[https://www.nexusmods.com/skyrimspecialedition/mods/79899](https://www.nexusmods.com/skyrimspecialedition/mods/79899)

Allows spells and effects to interact with HDT-SMP. Fireballs will not only send cheese wedges flying, but also mess up your hair. Immersion\!
Thanks to jg1 :)

### **SMP Wind**

[https://www.nexusmods.com/skyrimspecialedition/mods/76776](https://www.nexusmods.com/skyrimspecialedition/mods/76776)

Another implementation of wind.
Thanks to jg1 :)

## FAQ \- Frequently Asked Questions

### **Q: What is [AVX](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions)?**

A: Advanced\_Vector\_Extensions are extensions to the instruction sets for microprocessors from AMD and Intel. All Intel CPUs starting with Sandy Bridge in 2011 and AMD processors on their "Bulldozer" architecture and beyond offer this set of instructions.
Three versions exist: AVX, AVX2 and AVX512.

### **Q: How do I know if my CPU supports AVX, and if so, which AVX?**

A: [https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions](https://www.quora.com/How-can-I-determine-if-my-CPU-supports-AVX-instructions)

### **Q: What is [CUDA](https://en.wikipedia.org/wiki/CUDA)?**

A: CUDA is a NVidia API enabling general purpose processing on the GPU. Useful when the GPU is powerful, the calculus are adapted for GPU, and the transfers between the CPU and GPU minimal.

### **Q: How do I know if my GPU supports CUDA?**

A: AMD GPU don't support CUDA, see [here](https://en.wikipedia.org/wiki/CUDA#GPUs_supported) which NVidia GPU support CUDA.

### **Q: is there another CPU instruction set that I should be aware of?**

A: Yes, your CPU must support the [SSE 4.1 cpu instruction set](https://en.wikipedia.org/wiki/SSE4#SSE4.1).

### **Q: What is [Bullet](https://github.com/bulletphysics/bullet3)? Do I need to install anything Bullet?**

A: Bullet is a physics library enabling to do physics collision calculus, among other physics calculus. You don't need to install the Bullet library.

### **Q: Does this need the previous version of HDT-SMP?**

A: This is a replacer for HDT-SMP. This totally replaces the previous version of HDT-SMP. You don't need HDT-SMP.

### **Q: How can I have better performance?**

A: Those below are suggestions, be smart about them, and report your own tips :)

a) configure this mod with the [FSMP MCM](https://www.nexusmods.com/skyrimspecialedition/mods/104462),
b) [Free FPS](https://www.nexusmods.com/skyrimspecialedition/mods/51229) (shameless promotion, since I'm the author too).
c) write your own hdt smp xml files: here is treota's [Guide to HDT-SMP Users/Modders](https://forums.nexusmods.com/index.php?/topic/3800385-a-guide-to-hdt-smp-usersmodders/#entry34554535), and here is [FSMP-Validator](https://www.nexusmods.com/skyrimspecialedition/mods/68803) in which there is the hdtSMP64.xsd file where you can find exactly all I know about the smp xml.

### **Q: What is the difference between the configs.xml file and the other HDT-SMP xml files?**

A: The configs.xml file configure the functions provided by the physics engine (of the dll provided by this mod, exactly), the other xml files declare which bones, which collisions, the precise values of bouncing, collisions, etc.

### **Q: HDT-SMP or CBPC?**

A: I used both, and endorsed gratefully CBPC. [CBPC description page](https://www.nexusmods.com/skyrimspecialedition/mods/21224) is enlightening.

### **Q: Can we include wind?**

A: It's included from 1.49.0 version, and jg1 provided another implementation in SMP Wind.

[Easy Wind](https://www.nexusmods.com/skyrimspecialedition/mods/57270) and this mod won't be mergeable as long as nexusid1234's source code for wind isn't available, or he merges them himself, or somebody reimplements it from the articles he wrote. Easy wind and this mod are totally incompatible, the last one loaded wins.

### **Q: This mod generates bugs or CTDs, what can I do?**

A: Report the bugs. You may even solve them :)

### **Q: I'd like to see the code, compile myself, add functionalities, etc.**

A: You can. See the part on compilation.

## Installing FSMP

* Install the requirements.  
* Take the latest version on the Nexus. The previous versions aren’t supported.  
* Install it through a mod manager. The manual install isn’t supported.  
* For a first install, choose AVX, No-CUDA, Release, Extreme performance configuration.  
* If you have a problem, reinstall with the No-AVX version. Solve your problem.   
* Optional: once you have a stable setup with FSMP working great, improve your performance by testing:  
  * If, for you, upgrading AVX gives you more fps; it depends on your own very specific setup, so don’t ask, and test by yourself;  
  * If, for you, upgrading to CUDA gives you more fps; it depends on your own very specific setup, so don’t ask, and test by yourself.  
  * Once you have a setup working great, improve your quality & performance by testing it with the [FSMP MCM](https://www.nexusmods.com/skyrimspecialedition/mods/104462). Make sure it  
    * improves visibly the simulation quality (it depends on your own very specific setup, so don’t ask, and test by yourself; it’s no use to improve the quality configuration if you can’t perceive it);  
    * doesn’t lower the performance under what you’re willing to accept. Test in a small room (no NPC, high fps) and in a crowded city (it depends on your own very specific setup, so don’t ask, and test by yourself; it’s no use to improve the quality configuration if you don’t like the fps loss).

