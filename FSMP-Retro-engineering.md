This below is restricted to what is necessary to make FSMP work, the focus is at the moment on the evolutions from 1.5.97 to 1.6.640.

# SkinAllGeometry_1403d87b0 on 1.5.97

`void SkinAllGeometry(BSFaceGenNiNode *this,BSGeometry *a_BSGeometry,char unk)`  
`{`  
`    BSTriShape *child_as_trishape;`  
`    uint childIndexPlus1;`  
`    ulonglong childIndex;`  
`    NiAVObject *child;`  
  
`    if ((a_BSGeometry != (BSGeometry *)0x0) && (childIndex = 0, (this->children)._freeIdx != 0)) {`  
`        do {`  
`            child = (this->children)._data[childIndex]._ptr;`  
`            if ((child != (NiAVObject *)0x0) &&`  
`              (child_as_trishape = (BSTriShape *)(*(code *)child->vtable->AsTriShape)(),`  
`              child_as_trishape != (BSTriShape *)0x0)) {`  
`                SkinSingleGeometry(this,a_BSGeometry,child_as_trishape);`  
`            }`  
`            childIndexPlus1 = (int)childIndex + 1;`  
`            childIndex = (ulonglong)childIndexPlus1;`  
`        } while (childIndexPlus1 < (this->children)._freeIdx);`  
`    }`  
`    return;`  
`}`  

# SkinSingleGeometry_1403d8840 on 1.5.97

`void SkinSingleGeometry(BSFaceGenNiNode *this,BSGeometry *a_geometry, BSTriShape *thischild_as_trishape)`  
`{`  
`  BSFaceGenModelExtraData *childExtraData;`  
`  BSFixedString *boneName;`  
`  char *pcVar1;`  
`  NiAVObject *boneFoundInGeometry;`  
`  uint boneIndex;`  
`  longlong boneOffset;`  
`  uint bonesNb;`  
`  NiSkinInstance *childSkin;`  
`  NiAVObject **childSkinBones;`  
`  NiSkinData *childSkinData;`  
  
`  if (((thischild_as_trishape != (BSTriShape *)0x0) && (childSkin = (thischild_as_trishape->skinInstance)._ptr, childSkin != (NiSkinInstance *)0x0)) && (childSkinData = (childSkin->skinData)._ptr, childSkinData != (NiSkinData *)0x0)) {`  
`    childSkinBones = childSkin->bones;`  
`    bonesNb = childSkinData->bones;`  
`    if ((childSkinBones != (NiAVObject **)0x0) && (bonesNb != 0)) {`  
`      boneIndex = 0;`  
`      if (bonesNb != 0) {`  
`        boneOffset = 0;`  
`        do {`  
`          childExtraData = (BSFaceGenModelExtraData *) GetExtraData_140c60ad0(thischild_as_trishape,(longlong *)&DAT_142f07cb0);`  
`          if ((childExtraData == (BSFaceGenModelExtraData *)0x0) || (MaxNumber < boneIndex)) {`  
`            boneName = (BSFixedString *)FUN_140132d60();`  
`          }`  
`          else {`  
`            boneName = childExtraData->bones + boneIndex;`  
`          }`  
`          pcVar1 = FUN_140c28fe0(boneName);`  
`          if ((int)pcVar1 == 0) {`  
`            boneFoundInGeometry = (NiAVObject *) (*(code *)a_geometry->vtable->getObjectByName) (a_geometry,*(longlong *)(boneOffset + (longlong)childSkinBones) + 0x10);`  
`          }`  
`          else {`  
`            boneFoundInGeometry = (NiAVObject *)(*(code *)a_geometry->vtable->getObjectByName)(a_geometry,boneName);`  
`          }`  
`          if (boneFoundInGeometry != (NiAVObject *)0x0) {`  
`            *(NiAVObject **)(boneOffset + (longlong)childSkin->bones) = boneFoundInGeometry;`  
`            *(NiTransform **)(boneOffset + (longlong)childSkin->boneWorldTransforms) = &boneFoundInGeometry->world;`  
`          }`  
`          boneIndex = boneIndex + 1;`  
`          boneOffset = boneOffset + 8;`  
`        } while (boneIndex < bonesNb);`  
`      }`  
`      childSkin->rootParent = (NiAVObject *)this;`  
`    }`  
`  }`  
`  return;`  
`}`  
