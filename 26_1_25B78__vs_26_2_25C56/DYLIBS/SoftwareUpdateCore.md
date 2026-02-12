## SoftwareUpdateCore

> `/System/Library/PrivateFrameworks/SoftwareUpdateCore.framework/Versions/A/SoftwareUpdateCore`

```diff

-2422.41.2.0.0
-  __TEXT.__text: 0xb0f38
+2422.60.14.0.2
+  __TEXT.__text: 0xb0f4c
   __TEXT.__auth_stubs: 0x690
   __TEXT.__objc_methlist: 0x765c
   __TEXT.__const: 0x150

   __DATA_CONST.__objc_superrefs: 0x1c0
   __DATA_CONST.__objc_arraydata: 0xe8
   __AUTH_CONST.__auth_got: 0x358
+  __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x12c0
   __AUTH_CONST.__cfstring: 0x12660
   __AUTH_CONST.__objc_const: 0xa458

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4A44C54E-BD5E-3F20-A598-2C5CF2359466
+  UUID: 0483CA5F-9F64-3594-AF89-C342D52E6EF9
   Functions: 2952
-  Symbols:   6948
+  Symbols:   6949
   CStrings:  0
 
Symbols:
+ __115+[MAAutoAsset(SUCoreBorderMAAutoAsset) SUCoreBorder_stageDetermineGroupsAvailableForUpdate:timeoutSecs:completion:]_block_invoke.563
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.651
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.654
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.655
+ __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke_2.658
+ __129+[SUCoreSpace checkAvailableSpace:allowPurgeWithUrgency:purgingFromBase:minimalRequiredFreeSpace:withCompletionQueue:completion:]_block_invoke.371
+ __141-[SUCorePolicyMacUpdateBrain selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.389
+ __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.400
+ __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.402
+ __33-[SUCoreMSU _operationLoadBrain:]_block_invoke.990
+ __35-[SUCoreMSU _operationApplyUpdate:]_block_invoke.1081
+ __36-[SUCoreMSU _operationSuspendUpdate]_block_invoke.1066
+ __36-[SUCoreScan _clearCurrentOperation]_block_invoke.858
+ __37-[SUCoreMSU _operationPrepareUpdate:]_block_invoke.1064
+ __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1226
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1121
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1125
+ __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1125.cold.1
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1113
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1114
+ __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1114.cold.1
+ __45-[SUCoreMSU _operationRollbackUpdatePrepare:]_block_invoke.1092
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1105
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1106
+ __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1106.cold.1
+ __47-[SUCorePolicyDDMConfiguration allDeclarations]_block_invoke.338
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.581
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.582
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1103
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1107
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1114
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1164
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1165
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.546
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.546.cold.1
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.550
+ __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.550.cold.1
+ __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.489
+ __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.544
+ __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.505
+ __67+[SUCorePurge checkForAssetsOfType:withCompletionQueue:completion:]_block_invoke.346
+ __69-[SUCoreConfigServer _stateSafeInformDelegatesOfConfiguration:error:]_block_invoke.556
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.353
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.358
+ __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.360
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.338
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.345
+ __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.355
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.624
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.625
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.628
+ __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke_2.631
+ __83-[SUCorePolicyDDMConfiguration invalidateAllInvalidDeclarationsReturningAllInvalid]_block_invoke.344
+ __96+[SUCoreSpace checkAvailableFreeSpace:checkingFromBase:withIdentifier:userInitiated:completion:]_block_invoke.390
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.476
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.482
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.488
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.494
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.500
+ __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.506
+ ___chkstk_darwin
+ __block_literal_global.341
+ __block_literal_global.348
+ __block_literal_global.349
+ __block_literal_global.354
+ __block_literal_global.410
+ __block_literal_global.413
+ __block_literal_global.472
+ __block_literal_global.478
+ __block_literal_global.484
+ __block_literal_global.490
+ __block_literal_global.496
+ __block_literal_global.502
+ __block_literal_global.508
+ __block_literal_global.545
+ __block_literal_global.564
+ __block_literal_global.630
+ __block_literal_global.653
+ __block_literal_global.657
- __115+[MAAutoAsset(SUCoreBorderMAAutoAsset) SUCoreBorder_stageDetermineGroupsAvailableForUpdate:timeoutSecs:completion:]_block_invoke.554
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.642
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.645
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.646
- __127-[SUCorePolicy selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke_2.649
- __129+[SUCoreSpace checkAvailableSpace:allowPurgeWithUrgency:purgingFromBase:minimalRequiredFreeSpace:withCompletionQueue:completion:]_block_invoke.362
- __141-[SUCorePolicyMacUpdateBrain selectSoftwareUpdateMajorPrimaryAsset:majorSecondaryAsset:minorPrimaryAsset:minorSecondaryAsset:fromAssetQuery:]_block_invoke.380
- __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.391
- __150-[MSUUpdateBrainAssetLoader(SUCoreBorderMSUUpdateBrainAssetLoader) SUCoreBorder_loadUpdateBrainWithMAOptions:clientOptionsFromPolicy:progressHandler:]_block_invoke.393
- __33-[SUCoreMSU _operationLoadBrain:]_block_invoke.981
- __35-[SUCoreMSU _operationApplyUpdate:]_block_invoke.1072
- __36-[SUCoreMSU _operationSuspendUpdate]_block_invoke.1057
- __36-[SUCoreScan _clearCurrentOperation]_block_invoke.849
- __37-[SUCoreMSU _operationPrepareUpdate:]_block_invoke.1055
- __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1217
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1112
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1116
- __43-[SUCoreMSU _operationRollbackUpdateApply:]_block_invoke.1116.cold.1
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1104
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1105
- __44-[SUCoreMSU _operationRollbackUpdateResume:]_block_invoke.1105.cold.1
- __45-[SUCoreMSU _operationRollbackUpdatePrepare:]_block_invoke.1083
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1096
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1097
- __45-[SUCoreMSU _operationRollbackUpdateSuspend:]_block_invoke.1097.cold.1
- __47-[SUCorePolicyDDMConfiguration allDeclarations]_block_invoke.329
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.572
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.573
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1094
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1098
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1105
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1155
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1156
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.537
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.537.cold.1
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.541
- __55-[SUCoreConfigServer actionConfigAdjustSettings:error:]_block_invoke.541.cold.1
- __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.480
- __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.535
- __63+[SUCoreSpace mobileAssetResumeWithCompletionQueue:completion:]_block_invoke.496
- __67+[SUCorePurge checkForAssetsOfType:withCompletionQueue:completion:]_block_invoke.337
- __69-[SUCoreConfigServer _stateSafeInformDelegatesOfConfiguration:error:]_block_invoke.547
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.344
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.349
- __75+[SUCorePurge removeAllUpdateContentWithPolicy:completionQueue:completion:]_block_invoke.351
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.329
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.336
- __78-[SUCorePolicyExtensionCompanionCompatibility filterSoftwareUpdateAssetArray:]_block_invoke.337
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.615
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.616
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.619
- __79-[SUCorePolicy selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke_2.622
- __83-[SUCorePolicyDDMConfiguration invalidateAllInvalidDeclarationsReturningAllInvalid]_block_invoke.335
- __96+[SUCoreSpace checkAvailableFreeSpace:checkingFromBase:withIdentifier:userInitiated:completion:]_block_invoke.381
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.467
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.473
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.479
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.485
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.491
- __96-[SUCoreConfigServer _stateSafeSelectBestAssetFromMultipleAssetArray:bestAsset:selectionReason:]_block_invoke.497
- __block_literal_global.332
- __block_literal_global.339
- __block_literal_global.340
- __block_literal_global.345
- __block_literal_global.392
- __block_literal_global.404
- __block_literal_global.463
- __block_literal_global.469
- __block_literal_global.475
- __block_literal_global.481
- __block_literal_global.487
- __block_literal_global.493
- __block_literal_global.499
- __block_literal_global.536
- __block_literal_global.555
- __block_literal_global.621
- __block_literal_global.644
- __block_literal_global.648

```
