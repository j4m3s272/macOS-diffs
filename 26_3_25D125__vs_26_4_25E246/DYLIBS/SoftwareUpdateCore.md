## SoftwareUpdateCore

> `/System/Library/PrivateFrameworks/SoftwareUpdateCore.framework/Versions/A/SoftwareUpdateCore`

```diff

-2422.80.9.0.2
-  __TEXT.__text: 0xb5c2c
-  __TEXT.__auth_stubs: 0xa70
-  __TEXT.__objc_methlist: 0x774c
-  __TEXT.__const: 0x182
-  __TEXT.__cstring: 0x14b7a
-  __TEXT.__oslogstring: 0xb6f3
-  __TEXT.__gcc_except_tab: 0x744
+2422.101.1.0.0
+  __TEXT.__text: 0xba5d0
+  __TEXT.__auth_stubs: 0xa50
+  __TEXT.__objc_methlist: 0x7784
+  __TEXT.__const: 0x1c2
+  __TEXT.__cstring: 0x14c3d
+  __TEXT.__oslogstring: 0xb703
+  __TEXT.__gcc_except_tab: 0x73c
   __TEXT.__constg_swiftt: 0x50
   __TEXT.__swift5_typeref: 0x43
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x16e8
-  __TEXT.__objc_classname: 0x74e
-  __TEXT.__objc_methname: 0x1502a
+  __TEXT.__unwind_info: 0x1ef0
+  __TEXT.__objc_classname: 0x7aa
+  __TEXT.__objc_methname: 0x15108
   __TEXT.__objc_methtype: 0xf5e
-  __TEXT.__objc_stubs: 0xdf80
+  __TEXT.__objc_stubs: 0xe040
   __DATA_CONST.__got: 0xa00
-  __DATA_CONST.__const: 0x14c8
+  __DATA_CONST.__const: 0x14d0
   __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x41f8
+  __DATA_CONST.__objc_selrefs: 0x4220
   __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0xe8
-  __AUTH_CONST.__auth_got: 0x548
+  __AUTH_CONST.__auth_got: 0x538
   __AUTH_CONST.__auth_ptr: 0x48
   __AUTH_CONST.__const: 0x12e8
-  __AUTH_CONST.__cfstring: 0x12660
-  __AUTH_CONST.__objc_const: 0xa720
+  __AUTH_CONST.__cfstring: 0x12740
+  __AUTH_CONST.__objc_const: 0xa790
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH.__objc_data: 0x660
   __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x988
+  __DATA.__objc_ivar: 0x990
   __DATA.__data: 0x398
   __DATA.__bss: 0x70
   __DATA_DIRTY.__objc_data: 0xd20

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 289D3CF0-5BD6-3E75-B0BE-6AB78F492485
-  Functions: 3000
-  Symbols:   7195
+  UUID: 407A7773-AFE1-3279-808C-7DED9790A384
+  Functions: 3016
+  Symbols:   7225
   CStrings:  0
 
Symbols:
+ -[SUCoreDescriptor humanReadableUpdateLabel]
+ -[SUCoreDescriptor rosettaDeprecated]
+ -[SUCoreDocumentationDataManager setSupportCanarySplat:]
+ -[SUCoreDocumentationDataManager stashVersionForSplatBuild:productVersionExtra:]
+ -[SUCoreDocumentationDataManager supportCanarySplat]
+ GCC_except_table15
+ GCC_except_table19
+ GCC_except_table9
+ OBJC_IVAR_$_SUCoreDescriptor._rosettaDeprecated
+ OBJC_IVAR_$_SUCoreDocumentationDataManager._supportCanarySplat
+ _$s18SoftwareUpdateCore11AIRReporter33_109DF3E415A26EAA056866113706C948LLC15_createReporter26AppleIntelligenceReporting05EventK0CSgyFZTf4d_n
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __115+[MAAutoAsset(SUCoreBorderMAAutoAsset) SUCoreBorder_stageDetermineGroupsAvailableForUpdate:timeoutSecs:completion:]_block_invoke.602
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.690
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.693
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.694
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke_2.697
+ __129+[SUCoreSpace checkAvailableSpace:allowPurgeWithUrgency:purgingFromBase:minimalRequiredFreeSpace:withCompletionQueue:completion:]_block_invoke.410
+ __141-[SUCorePolicyMacUpdateBrain selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.428
+ __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.439
+ __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.441
+ __33-[SUCoreMSU _operationLoadBrain:]_block_invoke.1029
+ __35-[SUCoreMSU _operationApplyUpdate:]_block_invoke.1120
+ __36-[SUCoreMSU _operationSuspendUpdate]_block_invoke.1105
+ __36-[SUCoreScan _clearCurrentOperation]_block_invoke.900
+ __37-[SUCoreMSU _operationPrepareUpdate:]_block_invoke.1103
+ __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1271
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1160
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1164
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1164.cold.1
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1152
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1153
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1153.cold.1
+ __45-[SUCoreMSU _operationRollbackUpdatePrepare:]_block_invoke.1131
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1144
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1145
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1145.cold.1
+ __47-[SUCorePolicyDDMConfiguration allDeclarations]_block_invoke.377
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.624
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.625
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1148
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1152
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1159
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1209
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1210
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.585
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.585.cold.1
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.589
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.589.cold.1
+ __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.532
+ __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.587
+ __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.543
+ __67+[SUCorePurge checkForAssetsOfType:withCompletionQueue:completion:]_block_invoke.385
+ __69-[SUCoreConfigServer _stateSafeInformDelegatesOfConfiguration:error:]_block_invoke.595
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.392
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.397
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.399
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.377
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.384
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.385
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.394
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.663
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.664
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.667
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke_2.670
+ __83-[SUCorePolicyDDMConfiguration invalidateAllInvalidDeclarationsReturningAllInvalid]_block_invoke.383
+ __96+[SUCoreSpace checkAvailableFreeSpace:checkingFromBase:withIdentifier:userInitiated:completion:]_block_invoke.429
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.515
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.521
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.527
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.533
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.539
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.545
+ __block_literal_global.380
+ __block_literal_global.387
+ __block_literal_global.388
+ __block_literal_global.393
+ __block_literal_global.440
+ __block_literal_global.449
+ __block_literal_global.452
+ __block_literal_global.511
+ __block_literal_global.517
+ __block_literal_global.523
+ __block_literal_global.529
+ __block_literal_global.535
+ __block_literal_global.541
+ __block_literal_global.547
+ __block_literal_global.584
+ __block_literal_global.603
+ __block_literal_global.669
+ __block_literal_global.692
+ __block_literal_global.696
+ _kSUAssetRosettaDeprecatedKey
+ _objc_msgSend$errors
+ _objc_msgSend$humanReadableUpdateLabel
+ _objc_msgSend$psusOpType
+ _objc_msgSend$rosettaDeprecated
+ _objc_msgSend$stashVersionForSplatBuild:productVersionExtra:
+ _objc_msgSend$supportCanarySplat
- GCC_except_table14
- GCC_except_table18
- GCC_except_table8
- __115+[MAAutoAsset(SUCoreBorderMAAutoAsset) SUCoreBorder_stageDetermineGroupsAvailableForUpdate:timeoutSecs:completion:]_block_invoke.563
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.651
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.654
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.655
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke_2.658
- __129+[SUCoreSpace checkAvailableSpace:allowPurgeWithUrgency:purgingFromBase:minimalRequiredFreeSpace:withCompletionQueue:completion:]_block_invoke.371
- __141-[SUCorePolicyMacUpdateBrain selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.389
- __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.400
- __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.402
- __33-[SUCoreMSU _operationLoadBrain:]_block_invoke.990
- __35-[SUCoreMSU _operationApplyUpdate:]_block_invoke.1081
- __36-[SUCoreMSU _operationSuspendUpdate]_block_invoke.1066
- __36-[SUCoreScan _clearCurrentOperation]_block_invoke.861
- __37-[SUCoreMSU _operationPrepareUpdate:]_block_invoke.1064
- __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1229
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1121
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1125
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1125.cold.1
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1113
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1114
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1114.cold.1
- __45-[SUCoreMSU _operationRollbackUpdatePrepare:]_block_invoke.1092
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1105
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1106
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1106.cold.1
- __47-[SUCorePolicyDDMConfiguration allDeclarations]_block_invoke.338
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.585
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.586
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1106
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1110
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1117
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1167
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1168
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.546
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.546.cold.1
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.550
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.550.cold.1
- __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.493
- __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.548
- __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.504
- __67+[SUCorePurge checkForAssetsOfType:withCompletionQueue:completion:]_block_invoke.346
- __69-[SUCoreConfigServer _stateSafeInformDelegatesOfConfiguration:error:]_block_invoke.556
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.353
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.358
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.360
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.338
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.345
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.346
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.355
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.624
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.625
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.628
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke_2.631
- __83-[SUCorePolicyDDMConfiguration invalidateAllInvalidDeclarationsReturningAllInvalid]_block_invoke.344
- __96+[SUCoreSpace checkAvailableFreeSpace:checkingFromBase:withIdentifier:userInitiated:completion:]_block_invoke.390
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.476
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.482
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.488
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.494
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.500
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.506
- __block_literal_global.341
- __block_literal_global.348
- __block_literal_global.349
- __block_literal_global.354
- __block_literal_global.401
- __block_literal_global.410
- __block_literal_global.413
- __block_literal_global.472
- __block_literal_global.478
- __block_literal_global.484
- __block_literal_global.490
- __block_literal_global.496
- __block_literal_global.502
- __block_literal_global.508
- __block_literal_global.545
- __block_literal_global.564
- __block_literal_global.630
- __block_literal_global.653
- __block_literal_global.657
- _objc_retainAutoreleaseReturnValue

```
