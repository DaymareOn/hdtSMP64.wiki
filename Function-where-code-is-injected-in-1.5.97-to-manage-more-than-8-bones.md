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
