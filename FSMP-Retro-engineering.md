This below is restricted to what is necessary to make FSMP work, the focus is at the moment on the evolutions from 1.5.97 to 1.6.640.

# BSFaceGenNiNode::SkinAllGeometry_1403d87b0 on 1.5.97

This method calls SkinSingleGeometry for all TriShape children of the BSFaceGenNiNode.

`void BSFaceGenNiNode::SkinAllGeometry(BSFaceGenNiNode *this, BSGeometry *a_BSGeometry, char unk)`  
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
`                BSFaceGenNiNode::SkinSingleGeometry(this,a_BSGeometry,child_as_trishape);`  
`            }`  
`            childIndexPlus1 = (int)childIndex + 1;`  
`            childIndex = (ulonglong)childIndexPlus1;`  
`        } while (childIndexPlus1 < (this->children)._freeIdx);`  
`    }`  
`    return;`  
`}`  

# BSFaceGenNiNode::SkinSingleGeometry_1403d8840 on 1.5.97

Summary: find in the given BSGeometry the existing bones mentioned in the given BSTriShape, set them into the BSTrishape, and declare the BSFaceGenNiNode as their parent.  

This function is called by SkinAllGeometry for each TriShape child of the BSFaceGenNiNode. It is called by another function too, documented below.  

In this function:  

if we have a skinData for the skinInstance of the TriShape child, we get the NiAVObject bones of the skinInstance, the number of bones declared in the skinData, and the BSFaceGenModelExtraData of the TriShape.  
Then, for each bone,
* we get the bone name in the BSFaceGenModelExtraData, and we look into the given BSGeometry for the NiAVObject bone that has that name.  
* We set this bone in the skin instance bones, and the related World transform too.  

`void BSFaceGenNiNode::SkinSingleGeometry(BSFaceGenNiNode *this, BSGeometry *a_geometry, BSTriShape *thischild_as_trishape)`  
`{`  
`  BSFaceGenModelExtraData *childExtraData;`  
`  BSFixedString *boneName;`  
`  char *boneHasValue;`  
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
The DAT contains the looked name.  
Why is this operation in the loop rather than outside?!  
`          childExtraData = (BSFaceGenModelExtraData *) GetExtraData_140c60ad0(thischild_as_trishape,(longlong *)&DAT_142f07cb0);`  
`          if ((childExtraData == (BSFaceGenModelExtraData *)0x0) || (MaxNumber < boneIndex)) {`  
When no extra data or too many bone names  
`            boneName = (BSFixedString *)FUN_140132d60();`  
`          }`  
`          else {`  
`            boneName = childExtraData->bones + boneIndex;`  
`          }`  
`          boneHasValue = BSFixedString::HasValue_140C28FE0(boneName)`  
`          if ((int)boneHasValue== 0) {`  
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

# Other SkinSingleGeometry caller on 1.5.97

param2 should be a NiNode *.

`void FUN_1403dc1c0(TESObjectREFR *object,longlong param_2) {`  
`  char cVar1;`  
`  BSGeometry *a_geometry;`  
`  BSFaceGenNiNode *a_BSFaceGenNiNode;`  
`  TESForm *objectBaseForm;`  
`  longlong *plVar2;`  
`  BSTriShape *a_trishape;`  
`  undefined local_res8 [8];`  
`  undefined4 local_res18;`  
`  undefined4 local_res1c;`  
`  `  
`  if (object != (TESObjectREFR *)0x0) {`  
`    a_geometry = (BSGeometry *)(*(code *)object->vtable->unk75)(object,0);`  
`    a_BSFaceGenNiNode = (BSFaceGenNiNode *)(*(code *)object->vtable->GetFaceGenNiNode)(object);`
Actor::GetNPC_1405F82D0  
`    objectBaseForm = GetBaseForm_1405f82d0(object);`  
`    if (objectBaseForm != (TESForm *)0x0) {`  
`      FUN_1403d2600(DAT_141ebeb40,a_BSFaceGenNiNode,param_2,objectBaseForm,0);`  
`      FUN_140360a30(objectBaseForm,param_2,a_BSFaceGenNiNode);`  
`      plVar2 = (longlong *)`  
`               (**(code **)(*(longlong *)a_BSFaceGenNiNode + 0x150)) (a_BSFaceGenNiNode,param_2 + 0x118);`  
`      if ((plVar2 != (longlong *)0x0) && (a_trishape = (BSTriShape *)(**(code **)(*plVar2 + 0x48))(plVar2), a_trishape != (BSTriShape *)0x0)) {`  
`        FUN_1403607e0(objectBaseForm,a_trishape);`  
`        if ((DAT_141dea0c0 != '\0') || (DAT_141dea0d8 != '\0')) {`  
`          local_res8[0] = 1;`  
NiAVObject::UpdateDownwardPassTempParent?  
`          FUN_1403dc660(a_BSFaceGenNiNode,local_res8);`  
`        }`  
`        FUN_1403d2a60(DAT_141ebeb40,a_BSFaceGenNiNode,param_2,objectBaseForm);`  
`        BSFaceGenNiNode::SkinSingleGeometry(a_BSFaceGenNiNode,a_geometry,a_trishape);`  
plvar2 a NiAVObject *?  
`        NiNode::FUN_141291cc0(plVar2,a_geometry);`  
`        local_res1c = 0;`  
`        local_res18 = 0;`  
`        NiAVObject::UpdateObjectUpwards_140C56B50(a_BSFaceGenNiNode,&local_res18);`  
`        ShadowSceneNode::sub_1412b99f0(DAT_141e0ded0,plVar2);`  
`      }`  
`      cVar1 = TESNPC::FUN_1403dcc90(objectBaseForm,param_2);`  
`      if (cVar1 == '\0') {`  
`        TESNPC::FUN_14035fe20(objectBaseForm,param_2,1,0);`  
`      }`  
`    }`  
`  }`  
`  return;`  
`}`  

# Function where code is injected to manage more than 8 bones

`undefined8 FUN_14036b470(undefined8 param_1,NiAVObject *a_NiAVObject) {`  
`  BSTriShape *a_TriShape;`  
`  BSFaceGenModelExtraData *extraData;`  
`  uint boneIndex;`  
`  UINT32 boneLimit;`  
`  NiAVObject **bones;`  
`  NiSkinInstance *skin;`  
`  NiSkinData *skinData;`  
`  `  
`  a_TriShape = (BSTriShape *)(*(code *)a_NiAVObject->vtable->AsTriShape)(a_NiAVObject);`  
`  if (a_TriShape == (BSTriShape *)0x0) {`  
`    return 0;`  
`  }`  
`  extraData = (BSFaceGenModelExtraData *) NiObjectNET::GetExtraData_140c60ad0(a_TriShape,(longlong *)&DAT_142f07cb0);`  
`  if ((extraData != (BSFaceGenModelExtraData *)0x0) && (skin = (a_TriShape->skinInstance)._ptr, skin != (NiSkinInstance *)0x0)) {`  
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
`        BSFaceGenModelExtraData::FUN_1403d4b70(extraData,(ulonglong)boneIndex,(BSFixedString)&(*bones)->name);`  
`        boneIndex = boneIndex + 1;`  
`        bones = bones + 1;`  
`      } while (boneIndex < boneLimit);`  
`    }`  
`    return 0;`  
`  }`  
`  return 0;`  
`}`  
