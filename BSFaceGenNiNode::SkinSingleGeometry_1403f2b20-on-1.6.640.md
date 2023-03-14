Exact same algorithm as the 1.5.97 version.

`void SkinSingleGeometry(BSFaceGenNiNode *this,BSGeometry *a_geometry,BSTriShape *a_trishape)`  
`{`  
`  int boneHasValue;`  
`  BSFaceGenModelExtraData *extraData;`  
`  BSFixedString *boneName;`  
`  NiAVObject *boneFoundInGeometry;`  
`  uint boneIndex;`  
`  longlong boneOffset;`  
`  uint bonesNb;`  
`  NiAVObject **triShapeSkinBones;`  
`  NiSkinInstance *trishapeSkin;`  
`  NiSkinData *trishapeSkinData;`  
`  `  
`  if ((((a_trishape != (BSTriShape *)0x0) &&`  
`       (trishapeSkin = (a_trishape->skinInstance)._ptr, trishapeSkin != (NiSkinInstance *)0x0)) &&`  
`      (trishapeSkinData = (trishapeSkin->skinData)._ptr, trishapeSkinData != (NiSkinData *)0x0)) &&`  
`     ((triShapeSkinBones = trishapeSkin->bones, triShapeSkinBones != (NiAVObject **)0x0 &&`  
`      (bonesNb = trishapeSkinData->bones, bonesNb != 0)))) {`  
`    boneIndex = 0;`  
`    if (bonesNb != 0) {`  
`      boneOffset = 0;`  
`      do {`  
`        extraData = (BSFaceGenModelExtraData *)`  
`                    NiAVObject::GetExtraDataByName_140C9AEA0(a_trishape,&DAT_142fa18d0);`  
`        if ((extraData == (BSFaceGenModelExtraData *)0x0) || (MaxNumber < boneIndex)) {`  
`          boneName = (BSFixedString *)sub_14013B000();`  
`        }`  
`        else {`  
`          boneName = extraData->bones + boneIndex;`  
`        }`  
`        boneHasValue = BSFixedString::HasValue_140C61750(boneName);`  
`        if (boneHasValue == 0) {`  
`          boneFoundInGeometry =`  
`               (NiAVObject *)`  
`               (*(code *)a_geometry->vtable->getObjectByName)`  
`                         (a_geometry,*(longlong *)(boneOffset + (longlong)triShapeSkinBones) + 0x10)`  
`          ;`  
`        }`  
`        else {`  
`          boneFoundInGeometry =`  
`               (NiAVObject *)(*(code *)a_geometry->vtable->getObjectByName)(a_geometry,boneName);`  
`        }`  
`        if (boneFoundInGeometry != (NiAVObject *)0x0) {`  
`          *(NiAVObject **)(boneOffset + (longlong)trishapeSkin->bones) = boneFoundInGeometry;`  
`          *(NiTransform **)(boneOffset + (longlong)trishapeSkin->boneWorldTransforms) =`  
`               &boneFoundInGeometry->world;`  
`        }`  
`        boneIndex = boneIndex + 1;`  
`        boneOffset = boneOffset + 8;`  
`      } while (boneIndex < bonesNb);`  
`    }`  
`    trishapeSkin->rootParent = (NiAVObject *)this;`  
`  }`  
`  return;`  
`}`  
