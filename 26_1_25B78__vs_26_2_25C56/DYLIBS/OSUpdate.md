## OSUpdate

> `/System/Library/PrivateFrameworks/OSUpdate.framework/Versions/A/OSUpdate`

```diff

-2219.40.41.0.1
-  __TEXT.__text: 0x9b8d0
+2219.61.2.0.0
+  __TEXT.__text: 0x9bd50
   __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x773c
+  __TEXT.__objc_methlist: 0x774c
   __TEXT.__const: 0x1b1
-  __TEXT.__cstring: 0x7dfa
-  __TEXT.__oslogstring: 0xd319
-  __TEXT.__gcc_except_tab: 0x20dc
+  __TEXT.__cstring: 0x7e0d
+  __TEXT.__oslogstring: 0xd39d
+  __TEXT.__gcc_except_tab: 0x20ec
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x1f98
+  __TEXT.__unwind_info: 0x1fa8
   __TEXT.__objc_classname: 0x8f8
-  __TEXT.__objc_methname: 0x169ef
+  __TEXT.__objc_methname: 0x16a5e
   __TEXT.__objc_methtype: 0x2243
-  __TEXT.__objc_stubs: 0xf0c0
+  __TEXT.__objc_stubs: 0xf120
   __DATA_CONST.__got: 0xa38
-  __DATA_CONST.__const: 0xd48
+  __DATA_CONST.__const: 0xd38
   __DATA_CONST.__objc_classlist: 0x258
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49b0
+  __DATA_CONST.__objc_selrefs: 0x49c8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x5f8
   __AUTH_CONST.__auth_got: 0x5e0
-  __AUTH_CONST.__auth_ptr: 0x8
+  __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x2c20
-  __AUTH_CONST.__cfstring: 0x5c80
+  __AUTH_CONST.__cfstring: 0x5c40
   __AUTH_CONST.__objc_const: 0x9998
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x198

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 06E8E24A-3BAD-34E9-845D-BBFB1C15BC84
-  Functions: 3211
-  Symbols:   7569
+  UUID: 059AF247-85CD-3D76-9184-2690DDD8F0B0
+  Functions: 3213
+  Symbols:   7573
   CStrings:  0
 
Symbols:
+ -[SUOSUServiceDaemon _notifyClientsOfBackgroundScanCompletion]
+ -[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:].cold.1
+ GCC_except_table218
+ GCC_except_table221
+ GCC_except_table300
+ GCC_except_table406
+ GCC_except_table414
+ GCC_except_table437
+ GCC_except_table440
+ GCC_except_table444
+ GCC_except_table63
+ GCC_except_table77
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.341
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.351.cold.1
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.355
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.360
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.539
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.542
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.542.cold.1
+ __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.339
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.403
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.407
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.398
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.398.cold.1
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.406
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.2
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.407
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.407.cold.1
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.462
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.465
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.466
+ __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.331
+ __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.386
+ __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.462
+ __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.537
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.315
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.315.cold.1
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.376
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.377
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.378
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.445
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451.cold.1
+ __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.610
+ __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.530
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.333
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.343
+ __43-[SUOSUUpdateController _serviceConnection]_block_invoke.308
+ __43-[SUOSUUpdateController _serviceConnection]_block_invoke.308.cold.1
+ __47-[SUOSUCatalogManager allTrainsWithCompletion:]_block_invoke.294
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.592
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.593
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.596
+ __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.441
+ __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.599
+ __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.313
+ __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.313.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.379
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.379.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.380
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.381
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.386
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.386.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576.cold.2
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.577
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.578
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.581
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357.cold.1
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.346
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349.cold.1
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349.cold.2
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.363
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.366
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.366.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.616
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.618
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.618.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.619
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.619.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.617
+ __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.456
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.403
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.404
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.353
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.354
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.354.cold.1
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.600
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.600.cold.1
+ __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.487
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.546
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.546.cold.1
+ __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.538
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.516
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.516.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.517
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.521
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.521.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.524
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.524.cold.1
+ __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.582
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.510
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.519
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.521
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.522
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.522.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.524
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.524.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.529
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.462
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.1
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.2
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.3
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.4
+ __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.458
+ __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.377
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.372
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.372.cold.1
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.373
+ __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.585
+ __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.489
+ __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.378
+ __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.378.cold.1
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.415
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.459
+ __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.461
+ __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.454
+ __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.545
+ __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.588
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563.cold.2
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.564
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.565
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.565.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.566
+ __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.479
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.564
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.568
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.571
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.328
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.334
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.335
+ __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.464
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.401
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.401.cold.1
+ __block_literal_global.344
+ __block_literal_global.345
+ __block_literal_global.348
+ __block_literal_global.380
+ __block_literal_global.383
+ __block_literal_global.397
+ __block_literal_global.405
+ __block_literal_global.418
+ __block_literal_global.422
+ __block_literal_global.424
+ __block_literal_global.437
+ __block_literal_global.438
+ __block_literal_global.464
+ __block_literal_global.503
+ __block_literal_global.505
+ __block_literal_global.507
+ __block_literal_global.512
+ __block_literal_global.531
+ __block_literal_global.541
+ __block_literal_global.587
+ __block_literal_global.590
+ __block_literal_global.595
+ _objc_msgSend$_notifyClientsOfBackgroundScanCompletion
+ _objc_msgSend$enableCanarySplatForManagedInstall
+ _objc_msgSend$splatUpdatesHiddenByManagedSetting
- GCC_except_table219
- GCC_except_table299
- GCC_except_table405
- GCC_except_table412
- GCC_except_table436
- GCC_except_table438
- GCC_except_table443
- GCC_except_table73
- _SUOSUNotificationRequestIdentifierKey
- _SUOSUQuitSafariAction
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.332
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.333
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.337
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.342.cold.1
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.530
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.533
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.533.cold.1
- __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.330
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.385
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.398
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.389
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.389.cold.1
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.397
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.461
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.461.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465.cold.2
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.398
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.398.cold.1
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.453
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.456
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.457
- __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.322
- __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.377
- __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.453
- __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.524
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.306
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.306.cold.1
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.367
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.368
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.369
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.436
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.442
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.442.cold.1
- __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.601
- __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.521
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.324
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.334
- __43-[SUOSUUpdateController _serviceConnection]_block_invoke.299
- __43-[SUOSUUpdateController _serviceConnection]_block_invoke.299.cold.1
- __47-[SUOSUCatalogManager allTrainsWithCompletion:]_block_invoke.285
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.583
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.584
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.587
- __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.432
- __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.590
- __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.304
- __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.304.cold.1
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.370
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.370.cold.1
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.371
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.372
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.377
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.377.cold.1
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567.cold.1
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567.cold.2
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.568
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.569
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.572
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.348
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.348.cold.1
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.337
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340.cold.1
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340.cold.2
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.354
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.357
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.357.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.607
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.609
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.609.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.610
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.610.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.608
- __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.447
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.394
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.395
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.344
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.345
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.345.cold.1
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.591
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.591.cold.1
- __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.478
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.533
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.533.cold.1
- __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.529
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.507
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.507.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.508
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.512
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.512.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.515
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.515.cold.1
- __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.573
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.496
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.497
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.506
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.508
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.509.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.511
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.511.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.516
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.453
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.1
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.2
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.3
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.4
- __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.449
- __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.368
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.363
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.363.cold.1
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.364
- __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.576
- __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.480
- __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.369
- __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.369.cold.1
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.406
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.450
- __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.452
- __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.445
- __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.536
- __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.579
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554.cold.2
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.555
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.556
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.556.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.557
- __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.470
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.552
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.556
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.559
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.319
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.325
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.326
- __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.455
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.392
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.392.cold.1
- __block_literal_global.327
- __block_literal_global.335
- __block_literal_global.339
- __block_literal_global.371
- __block_literal_global.374
- __block_literal_global.388
- __block_literal_global.396
- __block_literal_global.409
- __block_literal_global.413
- __block_literal_global.415
- __block_literal_global.428
- __block_literal_global.429
- __block_literal_global.455
- __block_literal_global.494
- __block_literal_global.496
- __block_literal_global.498
- __block_literal_global.499
- __block_literal_global.518
- __block_literal_global.532
- __block_literal_global.578
- __block_literal_global.581
- __block_literal_global.586

```
