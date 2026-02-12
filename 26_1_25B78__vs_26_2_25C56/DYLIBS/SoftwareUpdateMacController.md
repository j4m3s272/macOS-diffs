## SoftwareUpdateMacController

> `/System/Library/PrivateFrameworks/SoftwareUpdateMacController.framework/Versions/A/SoftwareUpdateMacController`

```diff

 238.40.2.0.0
-  __TEXT.__text: 0xab2a0
+  __TEXT.__text: 0xab2c8
   __TEXT.__auth_stubs: 0x350
   __TEXT.__objc_methlist: 0x5534
   __TEXT.__const: 0x188

   __DATA_CONST.__objc_superrefs: 0xb0
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x1b8
+  __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x11e0
   __AUTH_CONST.__cfstring: 0xe520
   __AUTH_CONST.__objc_const: 0x8d88

   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 8A426BB6-AB2A-35A5-975E-03AE4B5E8CFC
+  UUID: 53A8D571-6940-37BA-9ED4-944BBF6A1B3D
   Functions: 2058
-  Symbols:   5544
+  Symbols:   5545
   CStrings:  0
 
Symbols:
+ __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.339
+ __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.339.cold.1
+ __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.365
+ __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.365.cold.1
+ __141-[SUMacControllerClient scanForSFRUpdateWithTargetRestoreVersion:targetBuildVersion:targetProductVersion:overrides:progressBlock:completion:]_block_invoke.396
+ __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.569
+ __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.577
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.911
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.912
+ __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.912.cold.1
+ __52-[SUMacController performSemiSplatForClientRequest:]_block_invoke.1011
+ __53-[SUMacController actionDownloadRosettaUpdate:error:]_block_invoke.829
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.616
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.618
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.628
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.628.cold.1
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.629
+ __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.629.cold.1
+ __55-[SUMacController actionReadyToBeginFromStartup:error:]_block_invoke.644
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.500
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.500.cold.1
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.501
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.501.cold.1
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.504
+ __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.504.cold.1
+ __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.361
+ __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.364
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.979
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.979.cold.1
+ __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.983
+ __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.400
+ __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.403
+ __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.439
+ __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.440
+ __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.505
+ __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.505.cold.1
+ __70-[SUMacControllerScanManager actionCancelDocumentationDownload:error:]_block_invoke.485
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.525
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.525.cold.1
+ __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.526
+ __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.379
+ __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.379.cold.1
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.410
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.410.cold.1
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.411
+ __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.411.cold.1
+ __74-[SUMacControllerSplatRollbackManager actionSplatRollbackLoadBrain:error:]_block_invoke.384
+ __75-[SUMacControllerServer _handleCommandReloadFromMessage:proxyObject:reply:]_block_invoke.373
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.436
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.436.cold.1
+ __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.437
+ __77-[SUMacControllerClient scanForUpdateWithOverrides:progressBlock:completion:]_block_invoke.388
+ __79-[SUMacControllerClient initWithClientID:delegate:serviceName:completionQueue:]_block_invoke.308
+ __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.355
+ __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.357
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.457
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.457.cold.1
+ __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.458
+ __82-[SUMacControllerClient _documentationRestrictingToType:withOverrides:completion:]_block_invoke.360
+ __82-[SUMacControllerClient scanForSplatUpdateWithOverrides:progressBlock:completion:]_block_invoke.392
+ __85-[SUMacControllerServer _handleCommandAdoptSimulationsFromMessage:proxyObject:reply:]_block_invoke.382
+ __87-[SUMacSUCorePolicySFR selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.317
+ __96-[SUMacControllerClient downloadSFRFromUpdateDescriptor:overrides:progressBlock:pathCompletion:]_block_invoke.448
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517.cold.1
+ __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.517.cold.2
+ ___chkstk_darwin
- __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.330
- __102-[SUMacControllerRosettaManager downloadRosettaUpdateForDescriptor:withOverrides:progress:completion:]_block_invoke.330.cold.1
- __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.356
- __107-[SUMacControllerBridgeOSManager downloadBridgeOSProductForSUDescriptor:withOverrides:progress:completion:]_block_invoke.356.cold.1
- __141-[SUMacControllerClient scanForSFRUpdateWithTargetRestoreVersion:targetBuildVersion:targetProductVersion:overrides:progressBlock:completion:]_block_invoke.387
- __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.560
- __50-[SUMacController actionCancelCurrentState:error:]_block_invoke.568
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.902
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.903
- __52-[SUMacController actionPrepareRosettaUpdate:error:]_block_invoke.903.cold.1
- __52-[SUMacController performSemiSplatForClientRequest:]_block_invoke.1002
- __53-[SUMacController actionDownloadRosettaUpdate:error:]_block_invoke.820
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.607
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.609
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.619
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.619.cold.1
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.620
- __55-[SUMacController actionPurgeAllAssetsAtStartup:error:]_block_invoke.620.cold.1
- __55-[SUMacController actionReadyToBeginFromStartup:error:]_block_invoke.635
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.491
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.491.cold.1
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.492
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.492.cold.1
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.495
- __56-[SUMacControllerScanManager actionScanCompleted:error:]_block_invoke.495.cold.1
- __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.352
- __57-[SUMacControllerScanManager actionScanForRosetta:error:]_block_invoke.355
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.970
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.970.cold.1
- __59-[SUMacController queryCurrentStateWithOptions:completion:]_block_invoke.974
- __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.391
- __60-[SUMacControllerScanManager actionScanForRecoveryOS:error:]_block_invoke.394
- __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.430
- __61-[SUMacControllerScanManager actionScanForUpdateBrain:error:]_block_invoke.431
- __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.496
- __66-[SUMacControllerScanManager _stateSafeSFRScanCompletedWithEvent:]_block_invoke.496.cold.1
- __70-[SUMacControllerScanManager actionCancelDocumentationDownload:error:]_block_invoke.476
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.516
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.516.cold.1
- __70-[SUMacControllerScanManager queryCurrentStateWithOptions:completion:]_block_invoke.517
- __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.370
- __71-[SUMacControllerRecoveryOSManager actionRecoveryDownloadUpdate:error:]_block_invoke.370.cold.1
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.401
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.401.cold.1
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.402
- __72-[SUMacControllerPersistedStateManager actionPersistReloadAssets:error:]_block_invoke.402.cold.1
- __74-[SUMacControllerSplatRollbackManager actionSplatRollbackLoadBrain:error:]_block_invoke.375
- __75-[SUMacControllerServer _handleCommandReloadFromMessage:proxyObject:reply:]_block_invoke.364
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.427
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.427.cold.1
- __76-[SUMacControllerRecoveryOSManager queryCurrentStateWithOptions:completion:]_block_invoke.428
- __77-[SUMacControllerClient scanForUpdateWithOverrides:progressBlock:completion:]_block_invoke.379
- __79-[SUMacControllerClient initWithClientID:delegate:serviceName:completionQueue:]_block_invoke.299
- __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.346
- __79-[SUMacControllerServer _handleCommandQueryStateFromMessage:proxyObject:reply:]_block_invoke.348
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.448
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.448.cold.1
- __79-[SUMacControllerSplatRollbackManager queryCurrentStateWithOptions:completion:]_block_invoke.449
- __82-[SUMacControllerClient _documentationRestrictingToType:withOverrides:completion:]_block_invoke.351
- __82-[SUMacControllerClient scanForSplatUpdateWithOverrides:progressBlock:completion:]_block_invoke.383
- __85-[SUMacControllerServer _handleCommandAdoptSimulationsFromMessage:proxyObject:reply:]_block_invoke.373
- __87-[SUMacSUCorePolicySFR selectSoftwareUpdatePrimaryAsset:secondaryAsset:fromAssetQuery:]_block_invoke.308
- __96-[SUMacControllerClient downloadSFRFromUpdateDescriptor:overrides:progressBlock:pathCompletion:]_block_invoke.439
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.508
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.508.cold.1
- __96-[SUMacControllerScanManager _stateSafeReportCurrentRequestScanFailedWithMajorError:minorError:]_block_invoke.508.cold.2

```
