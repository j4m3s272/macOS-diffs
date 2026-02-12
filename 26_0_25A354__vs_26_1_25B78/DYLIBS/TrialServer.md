## TrialServer

> `/System/Library/PrivateFrameworks/TrialServer.framework/Versions/A/TrialServer`

```diff

-474.0.0.0.0
-  __TEXT.__text: 0x175abc
+474.3.0.0.0
+  __TEXT.__text: 0x1762b8
   __TEXT.__auth_stubs: 0xdc0
   __TEXT.__delay_helper: 0x798
-  __TEXT.__objc_methlist: 0xbdec
+  __TEXT.__objc_methlist: 0xbe0c
   __TEXT.__const: 0xe70
-  __TEXT.__cstring: 0x15d1a
-  __TEXT.__oslogstring: 0x1d12c
-  __TEXT.__gcc_except_tab: 0x9ab8
-  __TEXT.__unwind_info: 0x44e8
+  __TEXT.__cstring: 0x15d1c
+  __TEXT.__oslogstring: 0x1d389
+  __TEXT.__gcc_except_tab: 0x9ac8
+  __TEXT.__unwind_info: 0x44e0
   __TEXT.__objc_classname: 0x2866
-  __TEXT.__objc_methname: 0x1e5da
+  __TEXT.__objc_methname: 0x1e658
   __TEXT.__objc_methtype: 0x56a4
-  __TEXT.__objc_stubs: 0x15520
+  __TEXT.__objc_stubs: 0x155c0
   __DATA_CONST.__got: 0x1380
   __DATA_CONST.__const: 0xf08
   __DATA_CONST.__objc_classlist: 0x918
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x230
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6108
+  __DATA_CONST.__objc_selrefs: 0x6130
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x5e8
   __DATA_CONST.__objc_arraydata: 0x330

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: D0B4E073-2614-33E1-ACA7-7FD0BF61C76D
-  Functions: 4983
-  Symbols:   12804
+  UUID: 5BAFFB6F-A53E-37F1-84CD-3A1EE900751F
+  Functions: 4984
+  Symbols:   12809
   CStrings:  0
 
Symbols:
+ -[TRICKNativeArtifactProvider _applyBoostIfNeededToOperation:fromOptions:]
+ -[TRIXPCNamespaceManagementRequestHandler shouldBoostPriorityWithOptions:]
+ GCC_except_table109
+ GCC_except_table122
+ GCC_except_table70
+ GCC_except_table78
+ GCC_except_table88
+ __101-[TRIXPCNamespaceManagementRequestHandler getSandboxExtensionTokensForIdentifierQueryWithCompletion:]_block_invoke.273
+ __103-[TRIXPCNamespaceManagementRequestHandler setPurgeabilityLevelsForFactors:forNamespaceName:completion:]_block_invoke.233
+ __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.250
+ __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.254
+ __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke_2.255
+ __108-[TRIXPCNamespaceManagementRequestHandler statusOfDownloadForFactors:withNamespace:factorsState:completion:]_block_invoke.262
+ __108-[TRIXPCNamespaceManagementRequestHandler statusOfDownloadForFactors:withNamespace:factorsState:completion:]_block_invoke.267
+ __109-[TRIXPCNamespaceManagementRequestHandler promoteFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.259
+ __109-[TRIXPCNamespaceManagementRequestHandler promoteFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke_2.260
+ __118+[TRIXPCNamespaceManagementRequestHandler usingServerContext:deregisterNamespaceWithName:teamId:taskQueue:completion:]_block_invoke.347
+ __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke.227
+ __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke.231
+ __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke_2.232
+ __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.443
+ __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.448
+ __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.455
+ __179+[TRIXPCNamespaceManagementRequestHandler _immediateDownloadForNamespaceNames:usingEntitlementWitness:serverContext:taskQueue:allowExpensiveNetworking:taskAttribution:completion:]_block_invoke.414
+ __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.387
+ __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.391
+ __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.395
+ __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke.237
+ __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke.241
+ __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke_2.242
+ __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke.244
+ __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke.248
+ __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke_2.249
+ ___block_descriptor_73_e8_32s40s48s56s64bs_e47_v24?0"TRIServerContext"8"<TRITaskQueuing>"16l
+ ___block_descriptor_81_e8_32s40s48s56bs64r_e8_v12?0i8l
+ __block_literal_global.305
+ __block_literal_global.314
+ __block_literal_global.420
+ __block_literal_global.559
+ __block_literal_global.561
+ _objc_msgSend$_applyBoostIfNeededToOperation:fromOptions:
+ _objc_msgSend$boostPriority
+ _objc_msgSend$setBoostPriority:
+ _objc_msgSend$setQueuePriority:
+ _objc_msgSend$shouldBoostPriorityWithOptions:
- GCC_except_table121
- GCC_except_table96
- __101-[TRIXPCNamespaceManagementRequestHandler getSandboxExtensionTokensForIdentifierQueryWithCompletion:]_block_invoke.272
- __103-[TRIXPCNamespaceManagementRequestHandler setPurgeabilityLevelsForFactors:forNamespaceName:completion:]_block_invoke.232
- __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.249
- __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.253
- __108-[TRIXPCNamespaceManagementRequestHandler rejectFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke_2.254
- __108-[TRIXPCNamespaceManagementRequestHandler statusOfDownloadForFactors:withNamespace:factorsState:completion:]_block_invoke.260
- __108-[TRIXPCNamespaceManagementRequestHandler statusOfDownloadForFactors:withNamespace:factorsState:completion:]_block_invoke.266
- __109-[TRIXPCNamespaceManagementRequestHandler promoteFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke.257
- __109-[TRIXPCNamespaceManagementRequestHandler promoteFactorPackId:forNamespaceName:rolloutDeployment:completion:]_block_invoke_2.259
- __118+[TRIXPCNamespaceManagementRequestHandler usingServerContext:deregisterNamespaceWithName:teamId:taskQueue:completion:]_block_invoke.345
- __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke.226
- __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke.230
- __122-[TRIXPCNamespaceManagementRequestHandler removeLevelsForFactors:withNamespace:factorsState:removeImmediately:completion:]_block_invoke_2.231
- __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.441
- __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.446
- __163+[TRIXPCNamespaceManagementRequestHandler _removeAssetFactors:usingEntitlementWitness:serverContext:taskQueue:namespace:factorsState:removeImmediately:completion:]_block_invoke.453
- __179+[TRIXPCNamespaceManagementRequestHandler _immediateDownloadForNamespaceNames:usingEntitlementWitness:serverContext:taskQueue:allowExpensiveNetworking:taskAttribution:completion:]_block_invoke.412
- __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.385
- __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.389
- __257+[TRIXPCNamespaceManagementRequestHandler _startDownloadAssetIndexesByTreatment:usingEntitlementWitness:serverContext:taskQueue:experimentIds:assetIdsByFactorPack:rolloutFactorNames:rolloutDeployments:namespace:taskAttribution:factorsState:notificationKey:]_block_invoke.393
- __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke.236
- __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke.240
- __92-[TRIXPCNamespaceManagementRequestHandler loadNamespaceMetadataForNamespaceName:completion:]_block_invoke_2.241
- __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke.243
- __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke.247
- __98-[TRIXPCNamespaceManagementRequestHandler setProvisionalFactorPackId:forNamespaceName:completion:]_block_invoke_2.248
- ___114-[TRIXPCNamespaceManagementRequestHandler immediateDownloadForNamespaceNames:allowExpensiveNetworking:completion:]_block_invoke_2
- ___block_descriptor_64_e8_32s40s48bs56r_e8_v12?0i8l
- ___block_descriptor_81_e8_32s40s48s56s64bs72bs_e47_v24?0"TRIServerContext"8"<TRITaskQueuing>"16l
- __block_literal_global.303
- __block_literal_global.312
- __block_literal_global.418
- __block_literal_global.553
- __block_literal_global.555

```
