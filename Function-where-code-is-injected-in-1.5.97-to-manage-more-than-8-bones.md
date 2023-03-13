`undefined8 FUN_14036b470(undefined8 param_1,NiAVObject *a_NiAVObject)`  
`{`  
`  BSTriShape *a_TriShape;`  
`  BSFaceGenModelExtraData *extraData;`  
`  uint boneIndex;`  
`  UINT32 boneLimit;`  
`  NiAVObject **bones;`  
`  NiSkinInstance *skin;`  
`  NiSkinData *skinData;`  
`  `  
`  a_TriShape = (BSTriShape *)(*a_NiAVObject->vtable->AsTriShape_48)(a_NiAVObject);`  
`  if (a_TriShape == (BSTriShape *)0x0) {`  
`    return 0;`  
`  }`  
`  extraData = (BSFaceGenModelExtraData *)`  
`              GetExtraData_140c60ad0(a_TriShape,(longlong *)&DAT_142f07cb0);`  
`  if ((extraData != (BSFaceGenModelExtraData *)0x0) &&`  
`     (skin = (a_TriShape->skinInstance)._ptr, skin != (NiSkinInstance *)0x0)) {`  
`    skinData = (skin->skinData)._ptr;`  
`    boneIndex = 0;`  
`    if (skinData == (NiSkinData *)0x0) {`  
`      boneLimit = 0;`  
`    }`  
`    else {`  
`      boneLimit = skinData->bones;` 

Let's study this part a little bit.  
`14036b4c8 8b 70 58        MOV        ESI,dword ptr [extraData + 0x58]`  
In assembly, ESI is boneLimit, extraData+0x58 is skinData->bones.  
To solve the 8 bones limit, some code is injected by FSMP for 1.5.97, exactly at the MOV address:  
This is this code:  

`RelocAddr<uintptr_t> BoneLimit(offset::BSFaceGenModelExtraData_BoneLimit);`  

This offset is the one above, 14036b4c8, where we inject the code.

`struct BSFaceGenExtraModelData_BoneCount_Code : Xbyak::CodeGenerator`  
`{`  
`	BSFaceGenExtraModelData_BoneCount_Code(void* buf) : CodeGenerator(4096, buf)`  
`	{`  
`		Xbyak::Label j_Out;`  
` `  
`		mov(esi, ptr[rax + 0x58]);`  

We do the same.  

`		cmp(esi, 9);`  

Do we need less than 9?  

`		jl(j_Out);`  

If yes, we exit.  

`		mov(esi, 8);`  

If not, we put back 8 in the limit (to avoid a crash?)  

`		L(j_Out);`  

We exit.  

`		jmp(ptr[rip]);`  
`		dq(BoneLimit.GetUIntPtr() + 0x7);`  
`	}`  
`};`  
` `  
`void* codeBuf = g_localTrampoline.StartAlloc();`  
`BSFaceGenExtraModelData_BoneCount_Code code(codeBuf);`  
`g_localTrampoline.EndAlloc(code.getCurr());`  
` `  
`g_branchTrampoline.Write5Branch(BoneLimit.GetUIntPtr(), uintptr_t(code.getCode()));`  

Back to our studied function.
 
`    }`  
`    if (boneLimit != 0) {`  
`      bones = skin->bones;`  
`      do {`  
`        BSFaceGenModelExtraData::FindBoneWithName_1403D4B70`  
`                  (extraData,(ulonglong)boneIndex,(BSFixedString)&(*bones)->name);`  
`        boneIndex = boneIndex + 1;`  
`        bones = bones + 1;`  
`      } while (boneIndex < boneLimit);`  
`    }`  
`    return 0;`  
`  }`  
`  return 0;`  
`}`  
