## OSUpdate

> `/System/Library/PrivateFrameworks/OSUpdate.framework/Versions/A/OSUpdate`

```diff

-2219.80.49.0.0
-  __TEXT.__text: 0x9bd34
-  __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x775c
-  __TEXT.__const: 0x1b1
-  __TEXT.__cstring: 0x7e0d
-  __TEXT.__oslogstring: 0xd39c
-  __TEXT.__gcc_except_tab: 0x20cc
+2219.100.156.0.0
+  __TEXT.__text: 0x9c030
+  __TEXT.__auth_stubs: 0xb50
+  __TEXT.__objc_methlist: 0x7994
+  __TEXT.__const: 0x1e1
+  __TEXT.__cstring: 0x80b3
+  __TEXT.__oslogstring: 0xd339
+  __TEXT.__gcc_except_tab: 0x1e84
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x1fa8
-  __TEXT.__objc_classname: 0x8f8
-  __TEXT.__objc_methname: 0x16a84
-  __TEXT.__objc_methtype: 0x224e
-  __TEXT.__objc_stubs: 0xf140
-  __DATA_CONST.__got: 0xa38
-  __DATA_CONST.__const: 0xd38
-  __DATA_CONST.__objc_classlist: 0x258
+  __TEXT.__unwind_info: 0x20c0
+  __TEXT.__objc_classname: 0x93b
+  __TEXT.__objc_methname: 0x17014
+  __TEXT.__objc_methtype: 0x22ac
+  __TEXT.__objc_stubs: 0xf380
+  __DATA_CONST.__got: 0xa78
+  __DATA_CONST.__const: 0xd48
+  __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49d0
+  __DATA_CONST.__objc_selrefs: 0x4a80
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x1b8
-  __DATA_CONST.__objc_arraydata: 0x5f8
-  __AUTH_CONST.__auth_got: 0x5e0
+  __DATA_CONST.__objc_superrefs: 0x1d0
+  __DATA_CONST.__objc_arraydata: 0x698
+  __AUTH_CONST.__auth_got: 0x5b8
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2c20
-  __AUTH_CONST.__cfstring: 0x5c40
-  __AUTH_CONST.__objc_const: 0x9998
+  __AUTH_CONST.__const: 0x2cc0
+  __AUTH_CONST.__cfstring: 0x6000
+  __AUTH_CONST.__objc_const: 0x9d48
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0xbe0
-  __DATA.__objc_ivar: 0x734
+  __AUTH.__objc_data: 0xcd0
+  __DATA.__objc_ivar: 0x758
   __DATA.__data: 0x612
   __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_data: 0xb90

   - /System/Library/PrivateFrameworks/OSIntelligence.framework/Versions/A/OSIntelligence
   - /System/Library/PrivateFrameworks/PackageUIKit.framework/Versions/A/PackageUIKit
   - /System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery
+  - /System/Library/PrivateFrameworks/Seeding.framework/Versions/A/Seeding
   - /System/Library/PrivateFrameworks/SoftwareUpdate.framework/Versions/A/SoftwareUpdate
   - /System/Library/PrivateFrameworks/SoftwareUpdateCore.framework/Versions/A/SoftwareUpdateCore
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: AC420B2B-1A12-33D4-8548-C2DEDCB1438A
-  Functions: 3214
-  Symbols:   7575
+  UUID: 0D12A8AC-72C4-34D9-BF58-D11A252063F2
+  Functions: 3310
+  Symbols:   7801
   CStrings:  0
 
Symbols:
+ +[SUOSUBetaEnrollmentManager _shouldAutomaticallUnenrollFromBetaWithLastInstall:lastUnenroll:]
+ +[SUOSUBetaEnrollmentManager automaticallyUnenrollFromBeta]
+ +[SUOSUBetaEnrollmentManager automaticallyUnenrollFromBeta].cold.1
+ +[SUOSUDDMErrorReporter stringForErrorCode:]
+ +[SUOSUError error:hasUnderlyingErrorMatching:]
+ +[SUOSUError errorIsNotSnapshotBootedError:]
+ -[SUOSUBackgroundScanPolicy .cxx_destruct]
+ -[SUOSUBackgroundScanPolicy clientManager]
+ -[SUOSUBackgroundScanPolicy initWithSharedPrefs:clientManager:msuController:installTonightManager:]
+ -[SUOSUBackgroundScanPolicy installTonightManager]
+ -[SUOSUBackgroundScanPolicy isBackgroundScanAllowed:]
+ -[SUOSUBackgroundScanPolicy msuController]
+ -[SUOSUBackgroundScanPolicy recordSuccessfulBackgroundScan]
+ -[SUOSUBackgroundScanPolicy sharedPrefs]
+ -[SUOSUDDMErrorReporter .cxx_destruct]
+ -[SUOSUDDMErrorReporter _createDDMErrorWithErrorDescription:timestamp:incrementErrorCount:]
+ -[SUOSUDDMErrorReporter _shouldIncrementForError:timestamp:declaration:]
+ -[SUOSUDDMErrorReporter ddmConfiguration]
+ -[SUOSUDDMErrorReporter initWithSharedPrefs:ddmConfiguration:]
+ -[SUOSUDDMErrorReporter lastDDMDeclaration]
+ -[SUOSUDDMErrorReporter lastDDMErrorCode]
+ -[SUOSUDDMErrorReporter lastDDMErrorTime]
+ -[SUOSUDDMErrorReporter setDDMPersistedErrorWithErrorCode:causedByError:]
+ -[SUOSUDDMErrorReporter setDDMPersistedErrorWithErrorCode:timestamp:causedByError:]
+ -[SUOSUDDMErrorReporter setDdmConfiguration:]
+ -[SUOSUDDMErrorReporter setLastDDMDeclaration:]
+ -[SUOSUDDMErrorReporter setLastDDMErrorCode:]
+ -[SUOSUDDMErrorReporter setLastDDMErrorTime:]
+ -[SUOSUDDMErrorReporter setSharedPrefs:]
+ -[SUOSUDDMErrorReporter sharedPrefs]
+ -[SUOSUExternalUpdateProvider evaluateAndPostInstallTonightAppCloseNotification]
+ -[SUOSUExternalUpdateProvider evaluateAndPostInstallTonightHelperNotifications]
+ -[SUOSUInBoxUpdateController .cxx_destruct]
+ -[SUOSUInBoxUpdateController _configureTelemetry]
+ -[SUOSUInBoxUpdateController delegate]
+ -[SUOSUInBoxUpdateController initWithDelegate:]
+ -[SUOSUInBoxUpdateController rebootToFinishInstallingUpdate:]
+ -[SUOSUInBoxUpdateController rebootToFinishInstallingUpdate:].cold.1
+ -[SUOSUInBoxUpdateController scanForUpdatesWithCompletion:]
+ -[SUOSUInBoxUpdateController setDelegate:]
+ -[SUOSUInBoxUpdateController setUpdateController:]
+ -[SUOSUInBoxUpdateController startDownloadingUpdate:completion:]
+ -[SUOSUInBoxUpdateController startInstallingUpdate:completion:]
+ -[SUOSUInBoxUpdateController updateController]
+ -[SUOSUMSUScanOptions disablePSUS]
+ -[SUOSUMSUScanOptions setDisablePSUS:]
+ -[SUOSUManagedServiceDaemon ddmErrorReporter]
+ -[SUOSUManagedServiceDaemon initWithServiceQueue:clientQueue:mobileSoftwareUpdateController:ddmErrorReporter:]
+ -[SUOSUManagedServiceDaemon setDDMPersistedErrorWithErrorCode:causedByError:]
+ -[SUOSUManagedServiceDaemon setDdmErrorReporter:]
+ -[SUOSUMobileSoftwareUpdateController ddmErrorReporter]
+ -[SUOSUMobileSoftwareUpdateController initWithID:ddmErrorReporter:]
+ -[SUOSUMobileSoftwareUpdateController setDdmErrorReporter:]
+ -[SUOSUServiceDaemon _scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]
+ -[SUOSUServiceDaemon backgroundScanPolicy]
+ -[SUOSUServiceDaemon downloadAndPrepareInBoxUpdateWithDescriptor:completion:]
+ -[SUOSUServiceDaemon downloadAndPrepareInBoxUpdateWithDescriptor:completion:].cold.1
+ -[SUOSUServiceDaemon downloadAndPrepareInBoxUpdateWithDescriptor:completion:].cold.2
+ -[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]
+ -[SUOSUServiceDaemon rebootForInBoxUpdateWithDescriptor:completion:]
+ -[SUOSUServiceDaemon setBackgroundScanPolicy:]
+ -[SUOSUServiceDaemon setDDMPersistedErrorWithErrorCode:causedByError:]
+ -[SUOSUShimController _registerForBetaEnrollmentChangedNotificationWithOutToken:]
+ -[SUOSUShimController _registerForBetaEnrollmentChangedNotificationWithOutToken:].cold.1
+ -[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:].cold.2
+ -[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:].cold.3
+ -[SUOSUShimController betaEnrollmentChangedNotifyToken]
+ -[SUOSUShimController dealloc]
+ -[SUOSUShimController setBetaEnrollmentChangedNotifyToken:]
+ -[SUOSUSplatController ddmDeclarationPresent]
+ -[SUOSUSplatController ddmDeclarationValidForSplatProduct:]
+ -[SUOSUSplatController enforcedDDMDeclarationDate]
+ -[SUOSUSplatController enforcedDDMDeclarationPaddedPastDueDate]
+ -[SUOSUUpdateController _proxyWithErrorHandler:]
+ -[SUOSUUpdateController applyMobileSoftwareUpdate:completion:]
+ -[SUOSUUpdateController commitStashWithDescriptor:completion:]
+ -[SUOSUUpdateController downloadAndPrepareInBoxUpdateWithDescriptor:completion:]
+ -[SUOSUUpdateController emptyDownloadCompletionHandlers]
+ -[SUOSUUpdateController rebootForInBoxUpdateWithDescriptor:error:]
+ -[SUOSUUpdateController setDDMPersistedErrorWithErrorCode:causedByError:]
+ GCC_except_table100
+ GCC_except_table110
+ GCC_except_table112
+ GCC_except_table114
+ GCC_except_table124
+ GCC_except_table126
+ GCC_except_table133
+ GCC_except_table135
+ GCC_except_table145
+ GCC_except_table149
+ GCC_except_table150
+ GCC_except_table151
+ GCC_except_table154
+ GCC_except_table159
+ GCC_except_table16
+ GCC_except_table172
+ GCC_except_table174
+ GCC_except_table176
+ GCC_except_table181
+ GCC_except_table185
+ GCC_except_table193
+ GCC_except_table195
+ GCC_except_table198
+ GCC_except_table202
+ GCC_except_table209
+ GCC_except_table219
+ GCC_except_table225
+ GCC_except_table234
+ GCC_except_table239
+ GCC_except_table248
+ GCC_except_table250
+ GCC_except_table253
+ GCC_except_table255
+ GCC_except_table256
+ GCC_except_table279
+ GCC_except_table281
+ GCC_except_table282
+ GCC_except_table288
+ GCC_except_table290
+ GCC_except_table303
+ GCC_except_table308
+ GCC_except_table33
+ GCC_except_table330
+ GCC_except_table336
+ GCC_except_table345
+ GCC_except_table346
+ GCC_except_table39
+ GCC_except_table411
+ GCC_except_table418
+ GCC_except_table419
+ GCC_except_table441
+ GCC_except_table443
+ GCC_except_table452
+ GCC_except_table48
+ GCC_except_table5
+ GCC_except_table50
+ GCC_except_table53
+ GCC_except_table58
+ GCC_except_table70
+ GCC_except_table71
+ GCC_except_table75
+ GCC_except_table82
+ GCC_except_table85
+ GCC_except_table88
+ GCC_except_table89
+ OBJC_IVAR_$_SUOSUBackgroundScanPolicy._clientManager
+ OBJC_IVAR_$_SUOSUBackgroundScanPolicy._installTonightManager
+ OBJC_IVAR_$_SUOSUBackgroundScanPolicy._msuController
+ OBJC_IVAR_$_SUOSUBackgroundScanPolicy._sharedPrefs
+ OBJC_IVAR_$_SUOSUDDMErrorReporter._ddmConfiguration
+ OBJC_IVAR_$_SUOSUDDMErrorReporter._lastDDMDeclaration
+ OBJC_IVAR_$_SUOSUDDMErrorReporter._lastDDMErrorCode
+ OBJC_IVAR_$_SUOSUDDMErrorReporter._lastDDMErrorTime
+ OBJC_IVAR_$_SUOSUDDMErrorReporter._sharedPrefs
+ OBJC_IVAR_$_SUOSUInBoxUpdateController._delegate
+ OBJC_IVAR_$_SUOSUInBoxUpdateController._updateController
+ OBJC_IVAR_$_SUOSUMSUScanOptions._disablePSUS
+ OBJC_IVAR_$_SUOSUManagedServiceDaemon._ddmErrorReporter
+ OBJC_IVAR_$_SUOSUMobileSoftwareUpdateController._ddmErrorReporter
+ OBJC_IVAR_$_SUOSUServiceDaemon._backgroundScanPolicy
+ OBJC_IVAR_$_SUOSUShimController._betaEnrollmentChangedNotifyToken
+ _OBJC_CLASS_$_SDBetaManager
+ _OBJC_CLASS_$_SUCore
+ _OBJC_CLASS_$_SUOSUBackgroundScanPolicy
+ _OBJC_CLASS_$_SUOSUBetaEnrollmentManager
+ _OBJC_CLASS_$_SUOSUDDMErrorReporter
+ _OBJC_CLASS_$_SUOSUInBoxUpdateController
+ _OBJC_METACLASS_$_SUOSUBackgroundScanPolicy
+ _OBJC_METACLASS_$_SUOSUBetaEnrollmentManager
+ _OBJC_METACLASS_$_SUOSUDDMErrorReporter
+ _OBJC_METACLASS_$_SUOSUInBoxUpdateController
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_39
+ _SUOSUBetaEnrollmentChangedNotification
+ _TelemetryStringForReclamationType
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.380
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.381
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.385
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.390
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.390.cold.1
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.394
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.399
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.578
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.581
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.581.cold.1
+ __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.380
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.433
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.442
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.446
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.437
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.437.cold.1
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.445
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.515
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.515.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.519
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.519.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.519.cold.2
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.450
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.450.cold.1
+ __112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke.503
+ __112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke.506
+ __112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke_2.507
+ __112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke_2.cold.1
+ __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.369
+ __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.429
+ __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.507
+ __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.581
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.353
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.353.cold.1
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.415
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.416
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.417
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.490
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.496
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.496.cold.1
+ __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.656
+ __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.568
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.375
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.385
+ __43-[SUOSUUpdateController _serviceConnection]_block_invoke.347
+ __43-[SUOSUUpdateController _serviceConnection]_block_invoke.347.cold.1
+ __47-[SUOSUCatalogManager allTrainsWithCompletion:]_block_invoke.333
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.638
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.639
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.642
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.343
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.343.cold.1
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.343.cold.2
+ __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.488
+ __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.645
+ __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.352
+ __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.352.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.419
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.419.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.420
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.421
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.426
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.426.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.619
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.619.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.619.cold.2
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.620
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.621
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.624
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.398
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.398.cold.1
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.389
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.389.cold.1
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.389.cold.2
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.403
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.406
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.406.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.662
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.664
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.664.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.665
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.665.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.663
+ __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.501
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.444
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.445
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.392
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.393
+ __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.393.cold.1
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.646
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.646.cold.1
+ __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.528
+ __62-[SUOSUUpdateController applyMobileSoftwareUpdate:completion:]_block_invoke.399
+ __62-[SUOSUUpdateController applyMobileSoftwareUpdate:completion:]_block_invoke.cold.1
+ __62-[SUOSUUpdateController commitStashWithDescriptor:completion:]_block_invoke.410
+ __62-[SUOSUUpdateController commitStashWithDescriptor:completion:]_block_invoke.cold.1
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.590
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.590.cold.1
+ __64-[SUOSUInBoxUpdateController startDownloadingUpdate:completion:]_block_invoke.5
+ __64-[SUOSUInBoxUpdateController startDownloadingUpdate:completion:]_block_invoke.7
+ __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.576
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.554
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.554.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.555
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.559
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.559.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.562
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.562.cold.1
+ __66-[SUOSUUpdateController rebootForInBoxUpdateWithDescriptor:error:]_block_invoke.487
+ __66-[SUOSUUpdateController rebootForInBoxUpdateWithDescriptor:error:]_block_invoke.cold.1
+ __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.625
+ __68-[SUOSUServiceDaemon rebootForInBoxUpdateWithDescriptor:completion:]_block_invoke.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.553
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.554
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.563
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.565
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.566
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.566.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.568
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.568.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.573
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.507
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.510
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.510.cold.1
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.510.cold.2
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.510.cold.3
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.510.cold.4
+ __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.505
+ __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.417
+ __77-[SUOSUServiceDaemon downloadAndPrepareInBoxUpdateWithDescriptor:completion:]_block_invoke.cold.1
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.411
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.411.cold.1
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.412
+ __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.628
+ __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.530
+ __80-[SUOSUUpdateController downloadAndPrepareInBoxUpdateWithDescriptor:completion:]_block_invoke.cold.1
+ __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.417
+ __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.417.cold.1
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.456
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.500
+ __84-[SUOSUServiceDaemon _scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]_block_invoke_2.cold.1
+ __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.502
+ __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.501
+ __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.584
+ __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.631
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.605
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.605.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.605.cold.2
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.606
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.607
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.607.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.608
+ __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.524
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.608
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.612
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.615
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.369
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.375
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.376
+ __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.509
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.441
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.441.cold.1
+ __MergedGlobals
+ __OBJC_$_CLASS_METHODS_SUOSUBetaEnrollmentManager
+ __OBJC_$_CLASS_METHODS_SUOSUDDMErrorReporter
+ __OBJC_$_INSTANCE_METHODS_SUOSUBackgroundScanPolicy
+ __OBJC_$_INSTANCE_METHODS_SUOSUDDMErrorReporter
+ __OBJC_$_INSTANCE_METHODS_SUOSUInBoxUpdateController
+ __OBJC_$_INSTANCE_VARIABLES_SUOSUBackgroundScanPolicy
+ __OBJC_$_INSTANCE_VARIABLES_SUOSUDDMErrorReporter
+ __OBJC_$_INSTANCE_VARIABLES_SUOSUInBoxUpdateController
+ __OBJC_$_PROP_LIST_SUOSUBackgroundScanPolicy
+ __OBJC_$_PROP_LIST_SUOSUDDMErrorReporter
+ __OBJC_$_PROP_LIST_SUOSUInBoxUpdateController
+ __OBJC_CLASS_RO_$_SUOSUBackgroundScanPolicy
+ __OBJC_CLASS_RO_$_SUOSUBetaEnrollmentManager
+ __OBJC_CLASS_RO_$_SUOSUDDMErrorReporter
+ __OBJC_CLASS_RO_$_SUOSUInBoxUpdateController
+ __OBJC_METACLASS_RO_$_SUOSUBackgroundScanPolicy
+ __OBJC_METACLASS_RO_$_SUOSUBetaEnrollmentManager
+ __OBJC_METACLASS_RO_$_SUOSUDDMErrorReporter
+ __OBJC_METACLASS_RO_$_SUOSUInBoxUpdateController
+ ___112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke
+ ___112-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:]_block_invoke_2
+ ___40+[SUOSUError errorIsUserCancelledError:]_block_invoke
+ ___44+[SUOSUError errorIsNotSnapshotBootedError:]_block_invoke
+ ___53-[SUOSUBackgroundScanPolicy isBackgroundScanAllowed:]_block_invoke
+ ___56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke_2
+ ___59-[SUOSUInBoxUpdateController scanForUpdatesWithCompletion:]_block_invoke
+ ___62-[SUOSUUpdateController applyMobileSoftwareUpdate:completion:]_block_invoke
+ ___62-[SUOSUUpdateController commitStashWithDescriptor:completion:]_block_invoke
+ ___63-[SUOSUInBoxUpdateController startInstallingUpdate:completion:]_block_invoke
+ ___64-[SUOSUInBoxUpdateController startDownloadingUpdate:completion:]_block_invoke
+ ___66-[SUOSUUpdateController rebootForInBoxUpdateWithDescriptor:error:]_block_invoke
+ ___68-[SUOSUServiceDaemon rebootForInBoxUpdateWithDescriptor:completion:]_block_invoke
+ ___77-[SUOSUServiceDaemon downloadAndPrepareInBoxUpdateWithDescriptor:completion:]_block_invoke
+ ___80-[SUOSUUpdateController downloadAndPrepareInBoxUpdateWithDescriptor:completion:]_block_invoke
+ ___81-[SUOSUShimController _registerForBetaEnrollmentChangedNotificationWithOutToken:]_block_invoke
+ ___84-[SUOSUServiceDaemon _scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]_block_invoke
+ ___84-[SUOSUServiceDaemon _scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]_block_invoke_2
+ ___block_descriptor_32_e17_B16?0"NSError"8l
+ ___block_descriptor_40_e8_32w_e8_v12?0i8l
+ ___block_descriptor_48_e8_32s40bs_e21_v20?0B8"NSString"12l
+ ___block_descriptor_48_e8_32s40bs_e22_v16?0"NSDictionary"8l
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ __block_literal_global.2
+ __block_literal_global.378
+ __block_literal_global.387
+ __block_literal_global.419
+ __block_literal_global.423
+ __block_literal_global.436
+ __block_literal_global.444
+ __block_literal_global.459
+ __block_literal_global.466
+ __block_literal_global.468
+ __block_literal_global.477
+ __block_literal_global.481
+ __block_literal_global.509
+ __block_literal_global.544
+ __block_literal_global.546
+ __block_literal_global.556
+ __block_literal_global.575
+ __block_literal_global.580
+ __block_literal_global.630
+ __block_literal_global.633
+ __block_literal_global.641
+ __block_literal_global.77
+ __block_literal_global.79
+ __block_literal_global.81
+ _kAppleInternalTimeInPreparedStateBeforeBackgroundScan
+ _kSUCoreControllerCleanupLevelKey
+ _kSUCoreControllerInBoxUpdateKey
+ _kSUCoreDDMSoftwareUpdateStatusDidChangeNotificationValueCount
+ _kSUCoreDDMSoftwareUpdateStatusDidChangeNotificationValueReason
+ _kSUCoreDDMSoftwareUpdateStatusDidChangeNotificationValueTimestamp
+ _objc_msgSend$_configureTelemetry
+ _objc_msgSend$_createDDMErrorWithErrorDescription:timestamp:incrementErrorCount:
+ _objc_msgSend$_proxyWithErrorHandler:
+ _objc_msgSend$_registerForBetaEnrollmentChangedNotificationWithOutToken:
+ _objc_msgSend$_scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:
+ _objc_msgSend$_shouldAutomaticallUnenrollFromBetaWithLastInstall:lastUnenroll:
+ _objc_msgSend$_shouldIncrementForError:timestamp:declaration:
+ _objc_msgSend$addDeclaration:returningError:
+ _objc_msgSend$automaticallyUnenrollFromBeta
+ _objc_msgSend$backgroundScanPolicy
+ _objc_msgSend$betaEnrollmentChangedForClient:
+ _objc_msgSend$commitStashWithDescriptor:completion:
+ _objc_msgSend$controller:downloadDidProgressForUpdate:percentComplete:
+ _objc_msgSend$ddmErrorReporter
+ _objc_msgSend$disablePSUS
+ _objc_msgSend$downloadAndPrepareInBoxUpdateWithDescriptor:completion:
+ _objc_msgSend$downloadAndPrepareMobileSoftwareUpdateWithDescriptor:inBackground:mdmInitiated:completion:
+ _objc_msgSend$emptyDownloadCompletionHandlers
+ _objc_msgSend$error:hasUnderlyingErrorMatching:
+ _objc_msgSend$initWithID:ddmErrorReporter:
+ _objc_msgSend$initWithServiceQueue:clientQueue:mobileSoftwareUpdateController:ddmErrorReporter:
+ _objc_msgSend$initWithSharedPrefs:clientManager:msuController:installTonightManager:
+ _objc_msgSend$initWithSharedPrefs:ddmConfiguration:
+ _objc_msgSend$isBackgroundScanAllowed:
+ _objc_msgSend$lastDDMDeclaration
+ _objc_msgSend$lastDDMErrorCode
+ _objc_msgSend$lastDDMErrorTime
+ _objc_msgSend$latestAutomaticBetaUnenrollmentDate
+ _objc_msgSend$latestMSUUpdateInstallDate
+ _objc_msgSend$launchedTaskWithLaunchPath:arguments:
+ _objc_msgSend$privilegedUnenroll
+ _objc_msgSend$rebootForInBoxUpdateWithDescriptor:completion:
+ _objc_msgSend$rebootForInBoxUpdateWithDescriptor:error:
+ _objc_msgSend$recordSuccessfulBackgroundScan
+ _objc_msgSend$setDDMPersistedError:
+ _objc_msgSend$setDDMPersistedErrorWithErrorCode:causedByError:
+ _objc_msgSend$setDDMPersistedErrorWithErrorCode:timestamp:causedByError:
+ _objc_msgSend$setDdmConfiguration:
+ _objc_msgSend$setDisablePSUS:
+ _objc_msgSend$setLastDDMDeclaration:
+ _objc_msgSend$setLastDDMErrorCode:
+ _objc_msgSend$setLastDDMErrorTime:
+ _objc_msgSend$setLatestAutomaticBetaUnenrollmentDate
+ _objc_msgSend$stringForErrorCode:
+ _objc_msgSend$waitUntilExit
- +[SUOSUNetworkReachabilityMonitor _isReachableWithFlags:]
- -[SUOSUMSUScanOptions buddyInitiated]
- -[SUOSUMSUScanOptions setBuddyInitiated:]
- -[SUOSUManagedServiceDaemon initWithServiceQueue:clientQueue:mobileSoftwareUpdateController:]
- -[SUOSUMobileSoftwareUpdateController commitStashCommitOnlyForDescriptor:withProgressCompletion:withCompletion:]
- -[SUOSUMobileSoftwareUpdateController initWithID:]
- -[SUOSUNetworkReachabilityMonitor .cxx_destruct]
- -[SUOSUNetworkReachabilityMonitor _reachabilityChangedWithTarget:flags:]
- -[SUOSUNetworkReachabilityMonitor _sendHTTPHeadRequestToTargetURL]
- -[SUOSUNetworkReachabilityMonitor active]
- -[SUOSUNetworkReachabilityMonitor dealloc]
- -[SUOSUNetworkReachabilityMonitor delegate]
- -[SUOSUNetworkReachabilityMonitor initWithTargetURL:delegate:]
- -[SUOSUNetworkReachabilityMonitor isReachable]
- -[SUOSUNetworkReachabilityMonitor queue]
- -[SUOSUNetworkReachabilityMonitor setActive:]
- -[SUOSUNetworkReachabilityMonitor setDelegate:]
- -[SUOSUNetworkReachabilityMonitor setQueue:]
- -[SUOSUNetworkReachabilityMonitor setTarget:]
- -[SUOSUNetworkReachabilityMonitor setTargetURL:]
- -[SUOSUNetworkReachabilityMonitor startMonitoring]
- -[SUOSUNetworkReachabilityMonitor startMonitoring].cold.1
- -[SUOSUNetworkReachabilityMonitor startMonitoring].cold.2
- -[SUOSUNetworkReachabilityMonitor stopMonitoring]
- -[SUOSUNetworkReachabilityMonitor targetURL]
- -[SUOSUNetworkReachabilityMonitor target]
- -[SUOSUServiceDaemon commitStashOnlyForDescriptor:withCompletion:]
- -[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]
- -[SUOSUServiceDaemon stashLoginCredentialsWithFLO:withCompletion:]
- -[SUOSUUpdateController _commitStashOnlyForDescriptor:withError:]
- -[SUOSUUpdateController scheduler]
- -[SUOSUUpdateController setScheduler:]
- GCC_except_table106
- GCC_except_table111
- GCC_except_table113
- GCC_except_table115
- GCC_except_table121
- GCC_except_table122
- GCC_except_table130
- GCC_except_table137
- GCC_except_table138
- GCC_except_table142
- GCC_except_table144
- GCC_except_table156
- GCC_except_table164
- GCC_except_table166
- GCC_except_table168
- GCC_except_table175
- GCC_except_table177
- GCC_except_table179
- GCC_except_table180
- GCC_except_table187
- GCC_except_table192
- GCC_except_table194
- GCC_except_table197
- GCC_except_table201
- GCC_except_table203
- GCC_except_table206
- GCC_except_table210
- GCC_except_table218
- GCC_except_table231
- GCC_except_table236
- GCC_except_table238
- GCC_except_table241
- GCC_except_table244
- GCC_except_table267
- GCC_except_table269
- GCC_except_table270
- GCC_except_table276
- GCC_except_table278
- GCC_except_table300
- GCC_except_table32
- GCC_except_table320
- GCC_except_table326
- GCC_except_table333
- GCC_except_table334
- GCC_except_table38
- GCC_except_table406
- GCC_except_table413
- GCC_except_table414
- GCC_except_table437
- GCC_except_table439
- GCC_except_table440
- GCC_except_table45
- GCC_except_table52
- GCC_except_table54
- GCC_except_table57
- GCC_except_table64
- GCC_except_table74
- GCC_except_table83
- GCC_except_table87
- GCC_except_table90
- GCC_except_table96
- GCC_except_table98
- OBJC_IVAR_$_SUOSUMSUScanOptions._buddyInitiated
- OBJC_IVAR_$_SUOSUNetworkReachabilityMonitor._active
- OBJC_IVAR_$_SUOSUNetworkReachabilityMonitor._delegate
- OBJC_IVAR_$_SUOSUNetworkReachabilityMonitor._queue
- OBJC_IVAR_$_SUOSUNetworkReachabilityMonitor._target
- OBJC_IVAR_$_SUOSUNetworkReachabilityMonitor._targetURL
- OBJC_IVAR_$_SUOSUUpdateController._scheduler
- _OBJC_CLASS_$_NSURLSessionConfiguration
- _OBJC_CLASS_$_SUOSUNetworkReachabilityMonitor
- _OBJC_METACLASS_$_SUOSUNetworkReachabilityMonitor
- _OUTLINED_FUNCTION_21
- _OUTLINED_FUNCTION_27
- _SCNetworkReachabilityCreateWithName
- _SCNetworkReachabilityGetFlags
- _SCNetworkReachabilitySetCallback
- _SCNetworkReachabilitySetDispatchQueue
- _SUOSUConfigurationDictionaryAutoAppUpdatesEnabledKey
- _SUScanPrefAutomaticCheckEnabledKey
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.341
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.342
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.346
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.351
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.351.cold.1
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.355
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.360
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.539
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.542
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.542.cold.1
- __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.339
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.394
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.403
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.407
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.398
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.398.cold.1
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.406
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.2
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.407
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.407.cold.1
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.462
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.465
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.466
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.cold.1
- __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.331
- __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.386
- __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.462
- __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.536
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.315
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.315.cold.1
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.376
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.377
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.378
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.445
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451.cold.1
- __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.610
- __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.530
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.333
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.343
- __43-[SUOSUUpdateController _serviceConnection]_block_invoke.308
- __43-[SUOSUUpdateController _serviceConnection]_block_invoke.308.cold.1
- __47-[SUOSUCatalogManager allTrainsWithCompletion:]_block_invoke.294
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.592
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.593
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.596
- __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9
- __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9.cold.1
- __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9.cold.2
- __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.441
- __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.599
- __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.313
- __49-[SUOSUUpdateController _legacyServiceConnection]_block_invoke.313.cold.1
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.379
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.379.cold.1
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.380
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.381
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.386
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.386.cold.1
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576.cold.1
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.576.cold.2
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.577
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.578
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.581
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357.cold.1
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.346
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349.cold.1
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.349.cold.2
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.363
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.366
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.366.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.616
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.618
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.618.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.619
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.619.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.617
- __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.456
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.403
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.404
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.353
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.354
- __60-[SUOSUPostLogoutInstallOperation _configureAndShowProgress]_block_invoke.354.cold.1
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.600
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.600.cold.1
- __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.487
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.545
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.545.cold.1
- __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.538
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.516
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.516.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.517
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.521
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.521.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.524
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.524.cold.1
- __66-[SUOSUServiceDaemon commitStashOnlyForDescriptor:withCompletion:]_block_invoke_2.cold.1
- __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.582
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.508
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.509
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.518
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.520
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.521
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.521.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.523
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.523.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.528
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.462
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.1
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.2
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.3
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.4
- __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.458
- __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.377
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.372
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.372.cold.1
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.373
- __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.585
- __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.489
- __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.378
- __83-[SUOSUPostLogoutInstallOperation _commitStashAndRebootAfterSuccessfulPreparation:]_block_invoke.378.cold.1
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.415
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.459
- __83-[SUOSUServiceDaemon scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]_block_invoke_2.cold.1
- __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.461
- __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.454
- __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.545
- __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.588
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.563.cold.2
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.564
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.565
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.565.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.566
- __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.479
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.563
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.567
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.570
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.328
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.334
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.335
- __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.464
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.401
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.401.cold.1
- __OBJC_$_CLASS_METHODS_SUOSUNetworkReachabilityMonitor
- __OBJC_$_INSTANCE_METHODS_SUOSUNetworkReachabilityMonitor
- __OBJC_$_INSTANCE_VARIABLES_SUOSUNetworkReachabilityMonitor
- __OBJC_$_PROP_LIST_SUOSUNetworkReachabilityMonitor
- __OBJC_CLASS_RO_$_SUOSUNetworkReachabilityMonitor
- __OBJC_METACLASS_RO_$_SUOSUNetworkReachabilityMonitor
- ___112-[SUOSUMobileSoftwareUpdateController commitStashCommitOnlyForDescriptor:withProgressCompletion:withCompletion:]_block_invoke
- ___112-[SUOSUMobileSoftwareUpdateController commitStashCommitOnlyForDescriptor:withProgressCompletion:withCompletion:]_block_invoke_2
- ___113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke
- ___113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2
- ___49-[SUOSUNetworkReachabilityMonitor stopMonitoring]_block_invoke
- ___65-[SUOSUUpdateController _commitStashOnlyForDescriptor:withError:]_block_invoke
- ___66-[SUOSUNetworkReachabilityMonitor _sendHTTPHeadRequestToTargetURL]_block_invoke
- ___66-[SUOSUServiceDaemon commitStashOnlyForDescriptor:withCompletion:]_block_invoke
- ___66-[SUOSUServiceDaemon commitStashOnlyForDescriptor:withCompletion:]_block_invoke_2
- ___83-[SUOSUServiceDaemon scanForMobileSoftwareUpdateDescriptorsWithOptions:completion:]_block_invoke_2
- ___block_descriptor_48_e8_32s40r_e45_v32?0"NSURL"8"NSURLResponse"16"NSError"24l
- __block_descriptor_tmp.159
- __block_literal_global.161
- __block_literal_global.31
- __block_literal_global.336
- __block_literal_global.344
- __block_literal_global.345
- __block_literal_global.348
- __block_literal_global.380
- __block_literal_global.397
- __block_literal_global.405
- __block_literal_global.418
- __block_literal_global.422
- __block_literal_global.424
- __block_literal_global.437
- __block_literal_global.438
- __block_literal_global.464
- __block_literal_global.503
- __block_literal_global.505
- __block_literal_global.507
- __block_literal_global.511
- __block_literal_global.530
- __block_literal_global.541
- __block_literal_global.587
- __block_literal_global.590
- __block_literal_global.595
- __connect
- __initialized
- __reachability_callback
- _objc_msgSend$_commitStashOnlyForDescriptor:withError:
- _objc_msgSend$_isReachableWithFlags:
- _objc_msgSend$_reachabilityChangedWithTarget:flags:
- _objc_msgSend$_sendHTTPHeadRequestToTargetURL
- _objc_msgSend$active
- _objc_msgSend$addDeclaration:withKey:returningError:
- _objc_msgSend$buddyInitiated
- _objc_msgSend$commitStashCommitOnlyForDescriptor:overrides:progressBlock:completion:
- _objc_msgSend$commitStashCommitOnlyForDescriptor:withProgressCompletion:withCompletion:
- _objc_msgSend$commitStashOnlyForDescriptor:withCompletion:
- _objc_msgSend$defaultSessionConfiguration
- _objc_msgSend$doesAppStoreAutoUpdates
- _objc_msgSend$downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:
- _objc_msgSend$downloadTaskWithRequest:completionHandler:
- _objc_msgSend$initWithID:
- _objc_msgSend$initWithServiceQueue:clientQueue:mobileSoftwareUpdateController:
- _objc_msgSend$networkDidBecomeReachableWithTargetURL:
- _objc_msgSend$networkDidBecomeUnreachableWithTargetURL:
- _objc_msgSend$queue
- _objc_msgSend$sessionWithConfiguration:
- _objc_msgSend$setActive:
- _objc_msgSend$setBuddyInitiated:
- _objc_msgSend$setDDMPersistedError:timestamp:
- _objc_msgSend$setTimeoutInterval:
- _objc_msgSend$stashLoginCredentialsEnablingFLO:
- _objc_msgSend$target
- _objc_msgSend$targetURL
- _objc_retainAutoreleaseReturnValue

```
