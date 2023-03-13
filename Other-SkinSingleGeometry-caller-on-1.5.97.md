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
