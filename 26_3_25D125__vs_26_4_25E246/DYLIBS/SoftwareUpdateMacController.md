## SoftwareUpdateMacController

> `/System/Library/PrivateFrameworks/SoftwareUpdateMacController.framework/Versions/A/SoftwareUpdateMacController`

```diff

-238.40.2.0.0
-  __TEXT.__text: 0xab2c8
-  __TEXT.__auth_stubs: 0x350
-  __TEXT.__objc_methlist: 0x5534
+238.100.4.0.0
+  __TEXT.__text: 0xad24c
+  __TEXT.__auth_stubs: 0x340
+  __TEXT.__objc_methlist: 0x555c
   __TEXT.__const: 0x188
-  __TEXT.__cstring: 0x13e76
-  __TEXT.__oslogstring: 0x1192b
-  __TEXT.__gcc_except_tab: 0x6c4
-  __TEXT.__unwind_info: 0xe40
-  __TEXT.__objc_classname: 0x56d
-  __TEXT.__objc_methname: 0x13098
+  __TEXT.__cstring: 0x13f8e
+  __TEXT.__oslogstring: 0x11c09
+  __TEXT.__gcc_except_tab: 0x728
+  __TEXT.__unwind_info: 0x1260
+  __TEXT.__objc_classname: 0x56b
+  __TEXT.__objc_methname: 0x131d1
   __TEXT.__objc_methtype: 0x1219
-  __TEXT.__objc_stubs: 0xc2e0
+  __TEXT.__objc_stubs: 0xc380
   __DATA_CONST.__got: 0x590
   __DATA_CONST.__const: 0x16d0
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3970
+  __DATA_CONST.__objc_selrefs: 0x3998
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xb0
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x1b8
+  __AUTH_CONST.__auth_got: 0x1b0
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x11e0
-  __AUTH_CONST.__cfstring: 0xe520
-  __AUTH_CONST.__objc_const: 0x8d88
+  __AUTH_CONST.__const: 0x1240
+  __AUTH_CONST.__cfstring: 0xe5e0
+  __AUTH_CONST.__objc_const: 0x8de8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x1e0
-  __DATA.__objc_ivar: 0x738
+  __DATA.__objc_ivar: 0x740
   __DATA.__data: 0x660
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0x820

   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 80EFD22D-0633-321D-8D95-581BB91D0EE0
-  Functions: 2058
-  Symbols:   5545
+  UUID: 2ED47BDC-7CDA-3D3F-A3BA-44D197C87BBB
+  Functions: 2081
+  Symbols:   5587
   CStrings:  0
 
Symbols:
+ -[SUMacControllerDescriptor rosettaDeprecated]
+ -[SUMacControllerScanManager downloadAndStashSplatDocumentation:scanUUID:completion:]
+ -[SUMacControllerScanManager setSplatDocumentationMobileAssetControl:]
+ -[SUMacControllerScanManager splatDocumentationMobileAssetControl]
+ GCC_except_table68
+ GCC_except_table69
+ GCC_except_table72
+ OBJC_IVAR_$_SUMacControllerDescriptor._rosettaDeprecated
+ OBJC_IVAR_$_SUMacControllerScanManager._splatDocumentationMobileAssetControl
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.378
+ __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.378.cold.1
+ __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.404
+ __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.404.cold.1
+ __141-[SUMacControllerClient scanForSFRUpdateWithTargetRestoreVersion:targetBuildVersion:targetProductVersion:overrides:progressBlock:completion:]_block_invoke.435
+ __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.608
+ __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.616
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.950
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.951
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.951.cold.1
+ __52-[SUMacController performSemiSplatForClientRequest:]_block_invoke.1050
+ __53-[SUMacController actionDownloadRosettaUpdate:error:]_block_invoke.868
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.655
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.657
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.667
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.667.cold.1
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.668
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.668.cold.1
+ __55-[SUMacController actionReadyToBeginFromStartup:error:]_block_invoke.683
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.555
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.555.cold.1
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.556
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.556.cold.1
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.559
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.559.cold.1
+ __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.400
+ __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.403
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.1018
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.1018.cold.1
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.1022
+ __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.439
+ __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.442
+ __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.478
+ __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.479
+ __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.560
+ __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.560.cold.1
+ __70-[SUMacControllerScanManager actionCancelDocumentationDownload:error:]_block_invoke.539
+ __70-[SUMacControllerScanManager actionCancelDocumentationDownload:error:]_block_invoke.540
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.581
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.581.cold.1
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.582
+ __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.418
+ __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.418.cold.1
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.449
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.449.cold.1
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.450
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.450.cold.1
+ __74-[SUMacControllerSplatRollbackManager actionSplatRollbackLoadBrain:error:]_block_invoke.423
+ __75-[SUMacControllerServer _handleCommandReloadFromMessage:proxyObject:reply:]_block_invoke.412
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.475
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.475.cold.1
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.476
+ __77-[SUMacControllerClient scanForUpdateWithOverrides:progressBlock:completion:]_block_invoke.427
+ __79-[SUMacControllerClient initWithClientID:delegate:serviceName:completionQueue:]_block_invoke.347
+ __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.394
+ __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.396
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.496
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.496.cold.1
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.497
+ __82-[SUMacControllerClient _documentationRestrictingToType:withOverrides:completion:]_block_invoke.399
+ __82-[SUMacControllerClient scanForSplatUpdateWithOverrides:progressBlock:completion:]_block_invoke.431
+ __85-[SUMacControllerScanManager downloadAndStashSplatDocumentation:scanUUID:completion:]_block_invoke.531
+ __85-[SUMacControllerServer _handleCommandAdoptSimulationsFromMessage:proxyObject:reply:]_block_invoke.421
+ __87-[SUMacSUCorePolicySFR selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.356
+ __96-[SUMacControllerClient downloadSFRFromUpdateDescriptor:overrides:progressBlock:pathCompletion:]_block_invoke.487
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.572
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.572.cold.1
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.572.cold.2
+ ___68-[SUMacControllerScanManager actionScanForMajorDocumentation:error:]_block_invoke_3
+ ___68-[SUMacControllerScanManager actionScanForMinorDocumentation:error:]_block_invoke_3
+ ___85-[SUMacControllerScanManager downloadAndStashSplatDocumentation:scanUUID:completion:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e55_v32?0"SUCorePolicy"8"SUCoreDescriptor"16"NSError"24l
+ _objc_msgSend$downloadAndStashSplatDocumentation:scanUUID:completion:
+ _objc_msgSend$rosettaDeprecated
+ _objc_msgSend$setSplatDocumentationMobileAssetControl:
+ _objc_msgSend$setSupportCanarySplat:
+ _objc_msgSend$splatDocumentationMobileAssetControl
+ _objc_msgSend$stashVersionForSplatBuild:productVersionExtra:
- GCC_except_table63
- __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.339
- __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.339.cold.1
- __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.365
- __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.365.cold.1
- __141-[SUMacControllerClient scanForSFRUpdateWithTargetRestoreVersion:targetBuildVersion:targetProductVersion:overrides:progressBlock:completion:]_block_invoke.396
- __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.569
- __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.577
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.911
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.912
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.912.cold.1
- __52-[SUMacController performSemiSplatForClientRequest:]_block_invoke.1011
- __53-[SUMacController actionDownloadRosettaUpdate:error:]_block_invoke.829
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.616
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.618
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.628
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.628.cold.1
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.629
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.629.cold.1
- __55-[SUMacController actionReadyToBeginFromStartup:error:]_block_invoke.644
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.500
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.500.cold.1
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.501
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.501.cold.1
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.504
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.504.cold.1
- __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.361
- __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.364
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.979
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.979.cold.1
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.983
- __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.400
- __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.403
- __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.439
- __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.440
- __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.505
- __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.505.cold.1
- __70-[SUMacControllerScanManager actionCancelDocumentationDownload:error:]_block_invoke.485
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.525
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.525.cold.1
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.526
- __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.379
- __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.379.cold.1
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.410
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.410.cold.1
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.411
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.411.cold.1
- __74-[SUMacControllerSplatRollbackManager actionSplatRollbackLoadBrain:error:]_block_invoke.384
- __75-[SUMacControllerServer _handleCommandReloadFromMessage:proxyObject:reply:]_block_invoke.373
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.436
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.436.cold.1
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.437
- __77-[SUMacControllerClient scanForUpdateWithOverrides:progressBlock:completion:]_block_invoke.388
- __79-[SUMacControllerClient initWithClientID:delegate:serviceName:completionQueue:]_block_invoke.308
- __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.355
- __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.357
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.457
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.457.cold.1
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.458
- __82-[SUMacControllerClient _documentationRestrictingToType:withOverrides:completion:]_block_invoke.360
- __82-[SUMacControllerClient scanForSplatUpdateWithOverrides:progressBlock:completion:]_block_invoke.392
- __85-[SUMacControllerServer _handleCommandAdoptSimulationsFromMessage:proxyObject:reply:]_block_invoke.382
- __87-[SUMacSUCorePolicySFR selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.317
- __96-[SUMacControllerClient downloadSFRFromUpdateDescriptor:overrides:progressBlock:pathCompletion:]_block_invoke.448
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517.cold.1
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517.cold.2
- _objc_msgSend$downloadDocumentationAssetWithPolicy:withUUID:completion:
- _objc_retainAutoreleaseReturnValue

```
