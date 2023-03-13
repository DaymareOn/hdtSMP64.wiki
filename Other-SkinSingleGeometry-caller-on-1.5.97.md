Get the actor geometry, BSFaceGenNiNode and NPC.  
Do something 1.  
Do something 2.  
An error ? Maybe an inheritance override?  
Do something on the found trishape 3 and the NPC.  
Do something on the BSFaceGenNiNode.  
Prepare headParts for shaders.  
SkinSingleGeometry.  
Attach the actor geometry to the error'ed NiAVObject.  
UpdateObjectUpwards.  
ShadowSceneNode::DoSomething  
Do something on the given NPC and the NiNode.  
Do another thing on the given NPC and the NiNode.  
  
`void FUN_1403dc1c0(Actor *this,NiNode *a_NiNode)`  
`{`  
`  char extraout_AL;`  
`  BSGeometry *this_geometry;`  
`  BSFaceGenNiNode *this_BSFaceGenNiNode;`  
`  TESForm *this_NPC;`  
`  NiAVObject *that_NiAVObject;`  
`  BSTriShape *that_trishape;`  
`  undefined local_res8 [8];`  
`  undefined4 local_res18;`  
`  undefined4 local_res1c;`  
`  `  
`  if (this != (Actor *)0x0) {`  
`                    /* Something like GetRelatedGeometry? */`  
`    this_geometry = (BSGeometry *)(*(code *)this->vtable->unk75)(this,0);`  
`    this_BSFaceGenNiNode = (BSFaceGenNiNode *)(*(code *)this->vtable->GetFaceGenNiNode)(this);`  
`    this_NPC = (TESForm *)Actor::GetNPC_1405f82d0(this);`  
`    if (this_NPC != (TESForm *)0x0) {`  
`      FUN_1403d2600(DAT_141ebeb40,this_BSFaceGenNiNode,a_NiNode,this_NPC,'\0');`  
`      FUN_140360a30(this_NPC,a_NiNode,this_BSFaceGenNiNode);`  
`      that_NiAVObject =`  
`           (NiAVObject *)`  
`           (*this_BSFaceGenNiNode->vtable->GetObjectByName_150)`  
`                     ((BSFadeNode *)this_BSFaceGenNiNode,`  
`                      (BSFixedString *)&(a_NiNode->m_children)._data);`  
`      if ((that_NiAVObject != (NiAVObject *)0x0) &&`  
`         (that_trishape = (BSTriShape *)(*that_NiAVObject->vtable->AsTriShape_48)(that_NiAVObject),`  
`         that_trishape != (BSTriShape *)0x0)) {`  
`        FUN_1403607e0(this_NPC,that_trishape);`  
`        if ((DAT_141dea0c0 != '\0') || (DAT_141dea0d8 != '\0')) {`  
`          local_res8[0] = 1;`  
`          NiAVObject::sub_1403DC660(this_BSFaceGenNiNode,local_res8);`  
`        }`  
`        BSFaceGenManager::PrepareHeadPartForShaders`  
`                  (DAT_141ebeb40,this_BSFaceGenNiNode,a_NiNode,this_NPC);`  
`        BSFaceGenNiNode::SkinSingleGeometry(this_BSFaceGenNiNode,this_geometry,that_trishape);`  
`        NiNode::AttachBSFadeNode_141291CC0(that_NiAVObject,this_geometry);`  
`        local_res1c = 0;`  
`        local_res18 = 0;`  
`        NiAVObject::UpdateObjectUpwards_140C56B50(this_BSFaceGenNiNode,&local_res18);`  
`        ShadowSceneNode::sub_1412B99F0(DAT_141e0ded0,that_NiAVObject);`  
`      }`  
`      TESNPC::sub_1403DCC90(this_NPC,a_NiNode);`  
`      if (extraout_AL == '\0') {`  
`        TESNPC::sub_14035FE20(this_NPC,a_NiNode,1,0);`  
`      }`  
`    }`  
`  }`  
`  return;`  
`}`  
