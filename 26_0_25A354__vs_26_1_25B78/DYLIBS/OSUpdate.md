## OSUpdate

> `/System/Library/PrivateFrameworks/OSUpdate.framework/Versions/A/OSUpdate`

```diff

-2219.0.60.0.0
-  __TEXT.__text: 0x979e8
-  __TEXT.__auth_stubs: 0xb70
-  __TEXT.__objc_methlist: 0x7434
+2219.40.41.0.1
+  __TEXT.__text: 0x9b8d0
+  __TEXT.__auth_stubs: 0xba0
+  __TEXT.__objc_methlist: 0x773c
   __TEXT.__const: 0x1b1
-  __TEXT.__cstring: 0x75df
-  __TEXT.__oslogstring: 0xcbfb
-  __TEXT.__gcc_except_tab: 0x200c
+  __TEXT.__cstring: 0x7dfa
+  __TEXT.__oslogstring: 0xd319
+  __TEXT.__gcc_except_tab: 0x20dc
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x1f10
-  __TEXT.__objc_classname: 0x8b0
-  __TEXT.__objc_methname: 0x161f5
-  __TEXT.__objc_methtype: 0x21f9
-  __TEXT.__objc_stubs: 0xeb20
-  __DATA_CONST.__got: 0xa18
-  __DATA_CONST.__const: 0xcc0
-  __DATA_CONST.__objc_classlist: 0x248
-  __DATA_CONST.__objc_catlist: 0x8
+  __TEXT.__unwind_info: 0x1f98
+  __TEXT.__objc_classname: 0x8f8
+  __TEXT.__objc_methname: 0x169ef
+  __TEXT.__objc_methtype: 0x2243
+  __TEXT.__objc_stubs: 0xf0c0
+  __DATA_CONST.__got: 0xa38
+  __DATA_CONST.__const: 0xd48
+  __DATA_CONST.__objc_classlist: 0x258
+  __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x47f0
+  __DATA_CONST.__objc_selrefs: 0x49b0
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x1c0
+  __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x5f8
-  __AUTH_CONST.__auth_got: 0x5c8
+  __AUTH_CONST.__auth_got: 0x5e0
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x2bc0
-  __AUTH_CONST.__cfstring: 0x5b00
-  __AUTH_CONST.__objc_const: 0x93a0
+  __AUTH_CONST.__const: 0x2c20
+  __AUTH_CONST.__cfstring: 0x5c80
+  __AUTH_CONST.__objc_const: 0x9998
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0xb40
-  __DATA.__objc_ivar: 0x6f0
+  __AUTH.__objc_data: 0xbe0
+  __DATA.__objc_ivar: 0x734
   __DATA.__data: 0x612
   __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_data: 0xb90
-  __DATA_DIRTY.__bss: 0x88
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 77E1F2C6-B7F9-3501-A8F3-70D88B804CB5
-  Functions: 3136
-  Symbols:   7393
+  UUID: 06E8E24A-3BAD-34E9-845D-BBFB1C15BC84
+  Functions: 3211
+  Symbols:   7569
   CStrings:  0
 
Symbols:
+ +[SUOSUFollowUpHelper _createSoftwareUpdateFollowUpItem:]
+ +[SUOSUFollowUpHelper _createSplatFollowUpItem]
+ +[SUOSUFollowUpHelper _createSplatFollowUpItem].cold.1
+ +[SUOSUFollowUpHelper _createSplatFollowUpItem].cold.2
+ +[SUOSUFollowUpHelper controller]
+ +[SUOSUFollowUpHelper controller].cold.1
+ +[SUOSUFollowUpHelper postFollowUp:]
+ +[SUOSUFollowUpHelper postFollowUp:].cold.1
+ +[SUOSUInstalledUpdateJournal addDescriptorsToInstalledUpdateJournal:]
+ +[SUOSUMachineState softwareUpdateSettingsIsActive]
+ +[SUOSUMachineState splatSettingsIsActive]
+ +[SUOSUUtilities promptForAppleConnect]
+ +[SUOSUUtilities restartForSoftwareUpdateWithForceClosingApps:doItLater:splat:]
+ -[NSAttributedString(Trimming) attributedStringByTrimmingTrailingWhitespace]
+ -[SUOSUBackgroundDownloadEvaluator initWithBackgroundDownloadsEnabled:splatEnabled:productKeysToAutoInstall:]
+ -[SUOSUBackgroundDownloadEvaluator splatEnabled]
+ -[SUOSUBadgePolicy firstOfferDatesByProductKey]
+ -[SUOSUBadgePolicy setFirstOfferDatesByProductKey:]
+ -[SUOSUBadgePolicy setSplatEnabled:]
+ -[SUOSUBadgePolicy shouldBadge:]
+ -[SUOSUBadgePolicy splatEnabled]
+ -[SUOSUClient isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled]
+ -[SUOSUClient isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceManaged]
+ -[SUOSUClient setIsAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled:]
+ -[SUOSUExternalUpdateProvider splatRollbackFinishedWithError:]
+ -[SUOSUMSUScanOptions setSplatOnly:]
+ -[SUOSUMSUScanOptions splatOnly]
+ -[SUOSUMobileSoftwareUpdateController _ssoTokenOverride]
+ -[SUOSUMobileSoftwareUpdateController _ssoTokenOverride].cold.1
+ -[SUOSUMobileSoftwareUpdateController _ssoTokenOverride].cold.2
+ -[SUOSUMobileSoftwareUpdateController _ssoTokenOverride].cold.3
+ -[SUOSUPostLogoutModeRestarter initWithShouldForceClose:doItLater:splat:]
+ -[SUOSUPostLogoutModeRestarter setSplat:]
+ -[SUOSUPostLogoutModeRestarter splat]
+ -[SUOSUProduct installDate]
+ -[SUOSUServiceClient splatRollbackFinishedWithError:]
+ -[SUOSUServiceDaemon setSplatRollbackInProgress:]
+ -[SUOSUServiceDaemon splatRollbackFinishedWithError:]
+ -[SUOSUServiceDaemon splatRollbackInProgressWithCompletion:]
+ -[SUOSUServiceDaemon splatRollbackInProgress]
+ -[SUOSUShimController _obtainLAContextWithProduct:options:error:]
+ -[SUOSUShimController isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled]
+ -[SUOSUShimController isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceManaged]
+ -[SUOSUShimController setIsAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled:]
+ -[SUOSUSplatController .cxx_destruct]
+ -[SUOSUSplatController autoUpdateEnabled]
+ -[SUOSUSplatController autoUpdateManaged]
+ -[SUOSUSplatController client:installDidBeginForUpdates:progress:mdmInitiated:]
+ -[SUOSUSplatController client:installDidFinishSuccessfullyForUpdates:mdmInitiated:]
+ -[SUOSUSplatController client:installDidFinishWithError:forUpdates:mdmInitiated:]
+ -[SUOSUSplatController client:installRequiresUserAction:details:completionHandler:]
+ -[SUOSUSplatController client:installRequiresUserAction:details:completionHandler:].cold.1
+ -[SUOSUSplatController client]
+ -[SUOSUSplatController delegate]
+ -[SUOSUSplatController fetchInstalledProduct:]
+ -[SUOSUSplatController init]
+ -[SUOSUSplatController osUpdateAvailable:]
+ -[SUOSUSplatController restart]
+ -[SUOSUSplatController rollbackAvailable]
+ -[SUOSUSplatController scanForAvailableProduct:]
+ -[SUOSUSplatController setAutoUpdate:completion:]
+ -[SUOSUSplatController setAutoUpdate:completion:].cold.1
+ -[SUOSUSplatController setClient:]
+ -[SUOSUSplatController setDelegate:]
+ -[SUOSUSplatController setUpdateController:]
+ -[SUOSUSplatController startInstall:]
+ -[SUOSUSplatController startObservingInProgressInstallForProduct:]
+ -[SUOSUSplatController startObservingInProgressRollback]
+ -[SUOSUSplatController startRollback]
+ -[SUOSUSplatController updateController]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent .cxx_destruct]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent addTelemetryWithDescriptor:failedAction:error:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent addTelemetryWithPMV:productKeys:buildVersion:failedAction:error:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent buildVersion]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent createReportableDictionary]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent error]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent eventName]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent failedAction]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent pmv]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent productKeys]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent setBuildVersion:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent setError:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent setFailedAction:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent setPmv:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent setProductKeys:]
+ -[SUOSUTelemetryBootstrapTokenErrorEvent telemetryServer]
+ -[SUOSUTelemetryManager bootstrapTokenErrorEvent]
+ -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate]
+ -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate].cold.1
+ -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate].cold.2
+ -[SUOSUUpdateController addSplatRollbackCompletionHandler:]
+ -[SUOSUUpdateController installedSplatProduct:]
+ -[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:nowIsLater:restartingNow:forceRestart:skipFLO:withError:]
+ -[SUOSUUpdateController scanForMobileSoftwareUpdatesWithOptions:completion:]
+ -[SUOSUUpdateController setSplatRollbackCompletionHandlers:]
+ -[SUOSUUpdateController splatRollbackCompletionHandlers]
+ -[SUOSUUpdateController splatRollbackFinishedWithError:]
+ -[SUOSUUpdateController splatRollbackInProgress]
+ -[SUOSUUpdatesAvailablePolicy _nowExceedsSplatNotificationDelay]
+ -[SUOSUUpdatesAvailablePolicy _shouldShowNotificationForSplatWithReason:]
+ -[SUOSUUpdatesAvailablePolicy firstOfferDates]
+ -[SUOSUUpdatesAvailablePolicy setFirstOfferDates:]
+ -[SUOSUUpdatesAvailablePolicy setSoftwareUpdateSettingsIsActive:]
+ -[SUOSUUpdatesAvailablePolicy setSplatEnabled:]
+ -[SUOSUUpdatesAvailablePolicy setSplatSettingsIsActive:]
+ -[SUOSUUpdatesAvailablePolicy softwareUpdateSettingsIsActive]
+ -[SUOSUUpdatesAvailablePolicy splatEnabled]
+ -[SUOSUUpdatesAvailablePolicy splatSettingsIsActive]
+ GCC_except_table105
+ GCC_except_table108
+ GCC_except_table119
+ GCC_except_table130
+ GCC_except_table132
+ GCC_except_table137
+ GCC_except_table156
+ GCC_except_table180
+ GCC_except_table206
+ GCC_except_table215
+ GCC_except_table216
+ GCC_except_table22
+ GCC_except_table238
+ GCC_except_table241
+ GCC_except_table243
+ GCC_except_table244
+ GCC_except_table267
+ GCC_except_table269
+ GCC_except_table270
+ GCC_except_table276
+ GCC_except_table278
+ GCC_except_table299
+ GCC_except_table320
+ GCC_except_table333
+ GCC_except_table334
+ GCC_except_table443
+ GCC_except_table47
+ GCC_except_table80
+ GCC_except_table87
+ GCC_except_table98
+ OBJC_IVAR_$_SUOSUBackgroundDownloadEvaluator._splatEnabled
+ OBJC_IVAR_$_SUOSUBadgePolicy._firstOfferDatesByProductKey
+ OBJC_IVAR_$_SUOSUBadgePolicy._splatEnabled
+ OBJC_IVAR_$_SUOSUMSUScanOptions._splatOnly
+ OBJC_IVAR_$_SUOSUPostLogoutModeRestarter._splat
+ OBJC_IVAR_$_SUOSUServiceDaemon._splatRollbackInProgress
+ OBJC_IVAR_$_SUOSUSplatController._client
+ OBJC_IVAR_$_SUOSUSplatController._delegate
+ OBJC_IVAR_$_SUOSUSplatController._updateController
+ OBJC_IVAR_$_SUOSUTelemetryBootstrapTokenErrorEvent._buildVersion
+ OBJC_IVAR_$_SUOSUTelemetryBootstrapTokenErrorEvent._error
+ OBJC_IVAR_$_SUOSUTelemetryBootstrapTokenErrorEvent._failedAction
+ OBJC_IVAR_$_SUOSUTelemetryBootstrapTokenErrorEvent._pmv
+ OBJC_IVAR_$_SUOSUTelemetryBootstrapTokenErrorEvent._productKeys
+ OBJC_IVAR_$_SUOSUUpdateController._splatRollbackCompletionHandlers
+ OBJC_IVAR_$_SUOSUUpdatesAvailablePolicy._firstOfferDates
+ OBJC_IVAR_$_SUOSUUpdatesAvailablePolicy._softwareUpdateSettingsIsActive
+ OBJC_IVAR_$_SUOSUUpdatesAvailablePolicy._splatEnabled
+ OBJC_IVAR_$_SUOSUUpdatesAvailablePolicy._splatSettingsIsActive
+ _AuthorizationCopyRightsAsync
+ _AuthorizationFreeItemSet
+ _LAErrorDomain
+ _OBJC_CLASS_$_SUOSUSplatController
+ _OBJC_CLASS_$_SUOSUTelemetryBootstrapTokenErrorEvent
+ _OBJC_METACLASS_$_SUOSUSplatController
+ _OBJC_METACLASS_$_SUOSUTelemetryBootstrapTokenErrorEvent
+ _SUNotificationRestartCountdownSplatRollbackType
+ _SUNotificationRestartCountdownSplatType
+ _SUNotificationSplatAutoUpdateScheduledType
+ _SUNotificationSplatInstalledType
+ _SUNotificationSplatRolledBackType
+ _SUOSUFollowUpTypeString
+ _SUOSUInstallOptionsIsSplatKey
+ _SUOSUNotificationUserInfoKeyContentTransition
+ _SUOSUPrefPaneSplatBundleID
+ _SUOSUPrefPaneURLSchemeSplat
+ _SUOSUTelemetryBootstrapTokenErrorEventKeyBuildVersion
+ _SUOSUTelemetryBootstrapTokenErrorEventKeyFailedAction
+ _SUOSUTelemetryBootstrapTokenErrorEventKeyPMV
+ _SUOSUTelemetryBootstrapTokenErrorEventKeyProductKeys
+ _SUOSUTelemetryQueueForInstallTonightEventKeyAutoUpdatesEnabled
+ _SUOSUTelemetryQueueForInstallTonightEventKeyReason
+ _SUOSUTelemetryStartLogoutEventKeyForceRestart
+ _SUOSUTelemetryStartLogoutEventKeyNowIsLater
+ _SUOSUTelemetryStartPostLogoutEventKeyLaunchedDirectly
+ _SUOSUTelemetryStartPostLogoutEventKeyNowIsLater
+ _SUOSUTelemetryStartPostLogoutEventKeyOpportunistic
+ _SUTelemetryEventTypeBootstrapTokenError
+ _SUTelemetryPreferencesEventKeyInstallSplatIsEnabled
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.351
+ __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke_3.cold.1
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.530
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.533
+ __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.533.cold.1
+ __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.330
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.385
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.398
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.389
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.389.cold.1
+ __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.397
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.461
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.461.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465.cold.1
+ __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.465.cold.2
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.398
+ __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.398.cold.1
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.453
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.456
+ __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.457
+ __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.322
+ __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.377
+ __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.453
+ __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.524
+ __129-[SUOSUNotificationManagerController postDDMNotificationForScheduledUpdate:updateVersion:ignoreDoNotDisturb:companyName:options:]_block_invoke.64
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.306
+ __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.306.cold.1
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.367
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.368
+ __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.369
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.436
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.442
+ __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.442.cold.1
+ __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.601
+ __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.521
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.324
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.334
+ __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.cold.1
+ __46-[SUOSUSplatController fetchInstalledProduct:]_block_invoke.cold.1
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.583
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.584
+ __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.587
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9.cold.1
+ __48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke.9.cold.2
+ __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.432
+ __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.590
+ __49-[SUOSUSplatController setAutoUpdate:completion:]_block_invoke.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.370
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.370.cold.1
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.371
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.372
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.377
+ __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.377.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567.cold.1
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.567.cold.2
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.568
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.569
+ __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.572
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.348
+ __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.348.cold.1
+ __53-[SUOSUServiceClient splatRollbackFinishedWithError:]_block_invoke.cold.1
+ __55-[SUOSUNotificationManagerController _connectToService]_block_invoke.79
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.337
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340.cold.1
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.340.cold.2
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.354
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.357
+ __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.357.cold.1
+ __56-[SUOSUSplatController startObservingInProgressRollback]_block_invoke.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.607
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.609
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.609.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.610
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.610.cold.1
+ __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.608
+ __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.447
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.394
+ __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.395
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.591
+ __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.591.cold.1
+ __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.478
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.533
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.533.cold.1
+ __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.529
+ __65-[SUOSUNotificationManagerController _authorizeServiceForInstall]_block_invoke.84
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.507
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.507.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.512
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.512.cold.1
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.515
+ __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.515.cold.1
+ __66-[SUOSUSplatController startObservingInProgressInstallForProduct:]_block_invoke_2.cold.1
+ __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.573
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.496
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.497
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.508
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.509
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.509.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.511
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.511.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.516
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.453
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.1
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.2
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.3
+ __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.456.cold.4
+ __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.449
+ __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.368
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.363
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.363.cold.1
+ __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.364
+ __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.576
+ __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.480
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.406
+ __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.450
+ __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.452
+ __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.445
+ __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.536
+ __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.579
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.554.cold.2
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.555
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.556
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.556.cold.1
+ __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.557
+ __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.470
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.552
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.556
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.559
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.319
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.325
+ __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.326
+ __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.455
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.392
+ __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.392.cold.1
+ __CFCopySystemVersionDictionary
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSAttributedString_$_Trimming
+ __OBJC_$_CATEGORY_NSAttributedString_$_Trimming
+ __OBJC_$_CLASS_PROP_LIST_SUOSUFollowUpHelper
+ __OBJC_$_INSTANCE_METHODS_SUOSUSplatController
+ __OBJC_$_INSTANCE_METHODS_SUOSUTelemetryBootstrapTokenErrorEvent
+ __OBJC_$_INSTANCE_VARIABLES_SUOSUSplatController
+ __OBJC_$_INSTANCE_VARIABLES_SUOSUTelemetryBootstrapTokenErrorEvent
+ __OBJC_$_PROP_LIST_SUOSUSplatController
+ __OBJC_$_PROP_LIST_SUOSUTelemetryBootstrapTokenErrorEvent
+ __OBJC_CLASS_PROTOCOLS_$_SUOSUSplatController
+ __OBJC_CLASS_PROTOCOLS_$_SUOSUTelemetryBootstrapTokenErrorEvent
+ __OBJC_CLASS_RO_$_SUOSUSplatController
+ __OBJC_CLASS_RO_$_SUOSUTelemetryBootstrapTokenErrorEvent
+ __OBJC_METACLASS_RO_$_SUOSUSplatController
+ __OBJC_METACLASS_RO_$_SUOSUTelemetryBootstrapTokenErrorEvent
+ ___33+[SUOSUFollowUpHelper controller]_block_invoke
+ ___37-[SUOSUSplatController startRollback]_block_invoke
+ ___46-[SUOSUSplatController fetchInstalledProduct:]_block_invoke
+ ___47-[SUOSUUpdateController installedSplatProduct:]_block_invoke
+ ___48-[SUOSUSplatController scanForAvailableProduct:]_block_invoke
+ ___48-[SUOSUUpdateController splatRollbackInProgress]_block_invoke
+ ___49-[SUOSUSplatController setAutoUpdate:completion:]_block_invoke
+ ___53-[SUOSUServiceClient splatRollbackFinishedWithError:]_block_invoke
+ ___56-[SUOSUSplatController startObservingInProgressRollback]_block_invoke
+ ___60-[SUOSUServiceDaemon splatRollbackInProgressWithCompletion:]_block_invoke
+ ___66-[SUOSUSplatController startObservingInProgressInstallForProduct:]_block_invoke
+ ___66-[SUOSUSplatController startObservingInProgressInstallForProduct:]_block_invoke_2
+ ___76-[SUOSUUpdateController scanForMobileSoftwareUpdatesWithOptions:completion:]_block_invoke
+ ___79+[SUOSUUtilities restartForSoftwareUpdateWithForceClosingApps:doItLater:splat:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e34_v24?0"SUOSUProduct"8"NSError"16l
+ ___block_descriptor_40_e8_32bs_e47_v24?0"SUMacControllerDescriptor"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e20_v20?0B8"NSError"12l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32w_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32s40bs_e20_v20?0i8^{?=I^{?}}12l
+ __block_literal_global.327
+ __block_literal_global.336
+ __block_literal_global.371
+ __block_literal_global.374
+ __block_literal_global.388
+ __block_literal_global.396
+ __block_literal_global.409
+ __block_literal_global.413
+ __block_literal_global.415
+ __block_literal_global.428
+ __block_literal_global.429
+ __block_literal_global.455
+ __block_literal_global.496
+ __block_literal_global.498
+ __block_literal_global.499
+ __block_literal_global.518
+ __block_literal_global.532
+ __block_literal_global.578
+ __block_literal_global.581
+ __block_literal_global.586
+ _kSplatNotificationMinimumDelaySinceFirstOffer
+ _objc_msgSend$_createSoftwareUpdateFollowUpItem:
+ _objc_msgSend$_createSplatFollowUpItem
+ _objc_msgSend$_nowExceedsSplatNotificationDelay
+ _objc_msgSend$_obtainLAContextWithProduct:options:error:
+ _objc_msgSend$_shouldShowNotificationForSplatWithReason:
+ _objc_msgSend$_ssoTokenOverride
+ _objc_msgSend$addSplatRollbackCompletionHandler:
+ _objc_msgSend$addTelemetryWithDescriptor:failedAction:error:
+ _objc_msgSend$addTelemetryWithPMV:productKeys:buildVersion:failedAction:error:
+ _objc_msgSend$anyClientIsPreventingBackgroundScans
+ _objc_msgSend$appleConnectSSOToken
+ _objc_msgSend$appleConnectUsername
+ _objc_msgSend$attributedStringByTrimmingTrailingWhitespace
+ _objc_msgSend$attributedSubstringFromRange:
+ _objc_msgSend$bootstrapTokenErrorEvent
+ _objc_msgSend$doItLaterEvent
+ _objc_msgSend$externalUpdateWaitTime
+ _objc_msgSend$failedAction
+ _objc_msgSend$firstOfferDates
+ _objc_msgSend$firstOfferDatesByProductKey
+ _objc_msgSend$initWithBackgroundDownloadsEnabled:splatEnabled:productKeysToAutoInstall:
+ _objc_msgSend$initWithShouldForceClose:doItLater:splat:
+ _objc_msgSend$installDatesByProductBuildVersion
+ _objc_msgSend$installDidBegin
+ _objc_msgSend$installDidFinish:
+ _objc_msgSend$installedSplatProduct:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled
+ _objc_msgSend$isAutomaticallyInstallBackgroundSecurityImprovementsPreferenceManaged
+ _objc_msgSend$pmv
+ _objc_msgSend$postConfigurationChangedNotification
+ _objc_msgSend$promptForAppleConnect
+ _objc_msgSend$queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:nowIsLater:restartingNow:forceRestart:skipFLO:withError:
+ _objc_msgSend$rangeOfCharacterFromSet:options:
+ _objc_msgSend$restartForSoftwareUpdateWithForceClosingApps:doItLater:splat:
+ _objc_msgSend$rollbackDidBegin
+ _objc_msgSend$rollbackDidFinish:
+ _objc_msgSend$rollbackSplatWithOptions:withCompletion:
+ _objc_msgSend$scanDidBegin
+ _objc_msgSend$scanDidFinish:
+ _objc_msgSend$scanForMobileSoftwareUpdatesWithOptions:completion:
+ _objc_msgSend$setAppleConnectSsoToken:
+ _objc_msgSend$setAutomaticallyInstallBackgroundSecurityImprovements:
+ _objc_msgSend$setFirstOfferDatesByProductKey:
+ _objc_msgSend$setInstallDateForProductBuildVersion:
+ _objc_msgSend$setIsAutomaticallyInstallBackgroundSecurityImprovementsPreferenceEnabled:
+ _objc_msgSend$setPendingSplatRollbackPostRebootNotificationVersion:
+ _objc_msgSend$setSplatEnabled:
+ _objc_msgSend$setSplatOnly:
+ _objc_msgSend$setSplatRollbackInProgress:
+ _objc_msgSend$softwareUpdateSettingsIsActive
+ _objc_msgSend$splat
+ _objc_msgSend$splatCryptex1BuildVersionOverride
+ _objc_msgSend$splatEnabled
+ _objc_msgSend$splatManaged
+ _objc_msgSend$splatRollbackCompletionHandlers
+ _objc_msgSend$splatRollbackFinishedWithError:
+ _objc_msgSend$splatRollbackInProgress
+ _objc_msgSend$splatRollbackInProgressWithCompletion:
+ _objc_msgSend$splatSettingsIsActive
+ _objc_msgSend$ssoFrameworkAvailable
+ _objc_msgSend$startInstallingUpdates:inForeground:
+ _objc_msgSend$usernameAndTicketBlobWithSSOData:withUsername:
+ controller.controller
+ controller.onceToken
- +[SUOSUFollowUpHelper _createFLFollowUpItemWithFollowUpHelperType:]
- +[SUOSUFollowUpHelper _postSUAvailableFollowUp]
- +[SUOSUFollowUpHelper _postSUAvailableFollowUp].cold.1
- +[SUOSUFollowUpHelper _postSUTonightFollowUp]
- +[SUOSUFollowUpHelper _postSUTonightFollowUp].cold.1
- +[SUOSUFollowUpHelper postFollowUpWithScheduledUpdates:]
- +[SUOSUFollowUpHelper sharedInstance]
- +[SUOSUFollowUpHelper sharedInstance].cold.1
- +[SUOSUInstalledUpdateJournal sharedJournal]
- +[SUOSUInstalledUpdateJournal sharedJournal].cold.1
- +[SUOSUMachineState prefPaneIsActive]
- +[SUOSUSplatRollbackController rollbackSplatWithOptions:withCompletion:].cold.1
- +[SUOSUUtilities requestAppleConnectWithCompletion:]
- +[SUOSUUtilities restartForSoftwareUpdateWithForceClosingApps:doItLater:]
- -[SUOSUBackgroundDownloadEvaluator initWithBackgroundDownloadsEnabled:productKeysToAutoInstall:]
- -[SUOSUBadgePolicy shouldBadge]
- -[SUOSUExternalUpdateProvider postSplatReadyNotificationWithOptions:]
- -[SUOSUInstalledUpdateJournal addDescriptorsToInstalledUpdateJournal:]
- -[SUOSUInstalledUpdateJournal addProductsToInstalledUpdateJournal:]
- -[SUOSUInstalledUpdateJournal init]
- -[SUOSUMobileSoftwareUpdateController downloadAndPrepareUpdate:inBackground:withProgressCompletion:withCompletion:]
- -[SUOSUNotificationManagerController postSemiSplatFailedNotification]
- -[SUOSUNotificationManagerController postSplatReadyNotificationWithOptions:]
- -[SUOSUNotificationManagerController triggerAppleConnectWithError:]
- -[SUOSUPostLogoutInstallOperation _waitForClientToRespondToExternalUpdate]
- -[SUOSUPostLogoutInstallOperation _waitForClientToRespondToExternalUpdate].cold.1
- -[SUOSUPostLogoutInstallOptions allowSplatPassengers]
- -[SUOSUPostLogoutInstallOptions setAllowSplatPassengers:]
- -[SUOSUPostLogoutModeRestarter initWithShouldForceClose:doItLater:]
- -[SUOSUServiceClient postSplatReadyNotificationWithOptions:]
- -[SUOSUServiceDaemon postSplatReadyNotificationToAllUsersWithOptions:]
- -[SUOSUServiceDaemon postSplatReadyNotificationWithOptions:]
- -[SUOSUShimController _obtainLAContextWithProduct:error:]
- -[SUOSUShimController _waitForClientToRespondToExternalUpdate]
- -[SUOSUShimController _waitForClientToRespondToExternalUpdate].cold.1
- -[SUOSUShimController _waitForClientToRespondToExternalUpdate].cold.2
- -[SUOSUShimController clientIDForClientType:]
- -[SUOSUUpdateController postSplatReadyNotificationWithOptions:]
- -[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:nowIsLater:restartingNow:forceRestart:skipFLO:allowSplatPassengers:withError:]
- -[SUOSUUpdateController restartCountdownDownloadProgress:status:].cold.1
- -[SUOSUUpdatesAvailablePolicy setSettingsIsActive:]
- -[SUOSUUpdatesAvailablePolicy settingsIsActive]
- GCC_except_table100
- GCC_except_table109
- GCC_except_table123
- GCC_except_table131
- GCC_except_table133
- GCC_except_table148
- GCC_except_table157
- GCC_except_table16
- GCC_except_table181
- GCC_except_table218
- GCC_except_table222
- GCC_except_table234
- GCC_except_table239
- GCC_except_table253
- GCC_except_table262
- GCC_except_table264
- GCC_except_table265
- GCC_except_table273
- GCC_except_table302
- GCC_except_table312
- GCC_except_table318
- GCC_except_table325
- GCC_except_table440
- GCC_except_table442
- GCC_except_table48
- GCC_except_table50
- GCC_except_table63
- GCC_except_table72
- GCC_except_table75
- GCC_except_table78
- GCC_except_table81
- GCC_except_table85
- GCC_except_table88
- OBJC_IVAR_$_SUOSUPostLogoutInstallOptions._allowSplatPassengers
- OBJC_IVAR_$_SUOSUUpdatesAvailablePolicy._settingsIsActive
- _SUNotificationUpdatesInstallLaterType
- _SUOSUInstallOptionsSemiSplatEnabledKey
- _SUOSUPostDoItLaterSuccessIdentifier
- _SUOSUPostLogoutInstallOptionsAllowSplatPassengersKey
- _SUOSUPrefPaneURLSchemeSplatRollback
- _SUOSUSemiSplatNeedsRebootType
- _SUOSUSplatReadyIdentifier
- _SUOSUSplatRebootRequiredIdentifier
- _SUOSUTelemetryInstallRestartEventKeyReportingEvent
- _SUTelemetryPayloadKeyResult
- __101-[SUOSUManagedServiceDaemon scheduleEnforcedManagedUpdateWithVersion:forDate:withOptions:completion:]_block_invoke.347
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.526
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.529
- __103-[SUOSUServiceDaemon setClientExternalizedLocalAuthenticationContext:userId:forHarvestMode:completion:]_block_invoke.529.cold.1
- __105-[SUOSUShimController startScanningForLegacyUpdatesOnlyEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.339
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.381
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke.390
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.385
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.385.cold.1
- __106-[SUOSUManagedServiceDaemon performLoggedOutMDMInstallWithProductMarketingVersion:options:withCompletion:]_block_invoke_2.393
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.470.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.1
- __106-[SUOSUShimController _startShowingProgressForUpdates:mdmInitiated:cancellationHandler:successCompletion:]_block_invoke.474.cold.2
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.395
- __109-[SUOSUUpdateController restartForPostLogoutInstallWithProductKeys:descriptors:postLogoutOptions:completion:]_block_invoke.395.cold.1
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.449
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke.452
- __113-[SUOSUServiceDaemon downloadAndPrepareMobileSoftwareUpdateWithDescriptors:inBackground:mdmInitiated:completion:]_block_invoke_2.453
- __116-[SUOSUMobileSoftwareUpdateController commitStashForDescriptor:withOverrides:withProgressCompletion:withCompletion:]_block_invoke.320
- __119-[SUOSUUpdateController queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:overrides:postLogoutOptions:error:]_block_invoke.374
- __122-[SUOSUUpdateController estimateBytesReclaimedBySuspendingMobileAssetWithAdditionalBytesRequired:outEvictableBytes:error:]_block_invoke.450
- __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.533
- __129-[SUOSUNotificationManagerController postDDMNotificationForScheduledUpdate:updateVersion:ignoreDoNotDisturb:companyName:options:]_block_invoke.72
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.304
- __132-[SUOSUMobileSoftwareUpdateController downloadAndPrepareDescriptor:inBackground:mdmInitiated:withProgressCompletion:withCompletion:]_block_invoke.304.cold.1
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.363
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.364
- __147-[SUOSUManagedServiceDaemon postDDMNotificationToAllUsersForScheduledUpdate:updateVersion:ignoreDoNoDisturb:companyName:options:client:completion:]_block_invoke.365
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.445
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451
- __165-[SUOSUShimController startInstallingMajorOSVersion:orWithMajorOSBundleIdentifier:majorOSVariant:shouldOpenIA:inForeground:isMDMInitiated:fromAvailableMajorUpdates:]_block_invoke.451.cold.1
- __39-[SUOSUServiceDaemon _laterDidNotOccur]_block_invoke.594
- __41-[SUOSUServiceDaemon armClientsWithMode:]_block_invoke.517
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.320
- __42-[SUOSUServiceDaemon doPeriodicMDMActions]_block_invoke.330
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.574
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.575
- __48-[SUOSUServiceDaemon invokeNowIsLaterWithReply:]_block_invoke.578
- __48-[SUOSUUpdateController installedUpdatesJournal]_block_invoke.429
- __49-[SUOSUServiceDaemon appQuitCompleteForObserver:]_block_invoke.581
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.366
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.366.cold.1
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.367
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.368
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.373
- __50-[SUOSUServiceDaemon _handleBackgroundSplatApply:]_block_invoke.373.cold.1
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke.563
- __50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke_2.cold.1
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357
- __51-[SUOSUShimController _handleForegroundSplatApply:]_block_invoke.357.cold.1
- __55-[SUOSUNotificationManagerController _connectToService]_block_invoke.87
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.333
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.336
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.336.cold.1
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.336.cold.2
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.350
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.353
- __56-[SUOSUServiceDaemon doBackgroundActionsWithCompletion:]_block_invoke.353.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.600
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.602
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.602.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.603
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke.603.cold.1
- __57-[SUOSUServiceDaemon listener:shouldAcceptNewConnection:]_block_invoke_2.601
- __57-[SUOSUShimController observeForegroundInstallInProgress]_block_invoke.456
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke.403
- __59-[SUOSUShimController _registerForStateChangeNotifications]_block_invoke_2.404
- __60-[SUOSUServiceClient postSplatReadyNotificationWithOptions:]_block_invoke.cold.1
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.582
- __62-[SUOSUServiceDaemon _downloadAndPrepareMDMUpdateWithOptions:]_block_invoke.582.cold.1
- __62-[SUOSUServiceDaemon applyMobileSoftwareUpdateWithCompletion:]_block_invoke.474
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.542
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.542.cold.1
- __64-[SUOSUServiceDaemon _scheduleInstallTonightHelperNotifications]_block_invoke.525
- __65-[SUOSUNotificationManagerController _authorizeServiceForInstall]_block_invoke.92
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.503
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.503.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.504
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.508.cold.1
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.511
- __65-[SUOSUServiceDaemon notificationOfferingInstallTonightDismissed]_block_invoke.511.cold.1
- __67-[SUOSUNotificationManagerController triggerAppleConnectWithError:]_block_invoke.68
- __67-[SUOSUNotificationManagerController triggerAppleConnectWithError:]_block_invoke.cold.1
- __67-[SUOSUServiceDaemon performSemiSplatForDescriptor:withCompletion:]_block_invoke.564
- __69-[SUOSUNotificationManagerController postSemiSplatFailedNotification]_block_invoke.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.505
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.515
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.517
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.518
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.518.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.520
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.520.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.525
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.462
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.1
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.2
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.3
- __72-[SUOSUShimController _startShowingProgressForProductKeys:mdmInitiated:]_block_invoke.465.cold.4
- __72-[SUOSUUpdateController cacheDeletePurgeableSpaceWithCompletionHandler:]_block_invoke.446
- __74-[SUOSUServiceDaemon _scheduleUpdatesAvailableBSDNotificationNearLastLock]_block_invoke.364
- __76-[SUOSUNotificationManagerController postSplatReadyNotificationWithOptions:]_block_invoke.cold.1
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.359
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.359.cold.1
- __78-[SUOSUManagedServiceDaemon scanForDescriptorWithPMV:buildVersion:completion:]_block_invoke.360
- __79-[SUOSUServiceDaemon startInstallingExternalUpdateWithProductKeys:withOptions:]_block_invoke.567
- __80-[SUOSUServiceDaemon _applyMobileSoftwareUpdateDescriptor:overrides:completion:]_block_invoke.476
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.402
- __83-[SUOSUServiceDaemon allAvailableMDMMobileSoftwareUpdateDescriptorsWithCompletion:]_block_invoke.446
- __85-[SUOSUServiceDaemon _updateFilteredAvailableMobileSoftwareDescriptors:mdmInitiated:]_block_invoke.448
- __86-[SUOSUUpdateController attemptToReclaimSpaceUsingCacheDeleteWithSpaceRequired:error:]_block_invoke.442
- __88-[SUOSUServiceDaemon triggerSplatRevokedNotificationWithVersion:options:withCompletion:]_block_invoke.532
- __89-[SUOSUServiceDaemon startPostLogoutActionsForExternalUpdateWithProductKeys:withOptions:]_block_invoke.570
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.550
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.550.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.550.cold.2
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.551
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.552
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.552.cold.1
- __91-[SUOSUServiceDaemon performMSUUpdateForProductKeys:orProductMarketingVersion:withOptions:]_block_invoke.553
- __93-[SUOSUShimController _startShowingProgressForExternalUpdate:mdmInitiated:successCompletion:]_block_invoke.479
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.561
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.565
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.568
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.328
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke.334
- __95-[SUOSUShimController startScanningForUpdatesEvenIfUnchanged:background:withCompletionHandler:]_block_invoke_2.335
- __95-[SUOSUUpdateController suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:error:]_block_invoke.452
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.388
- __97-[SUOSUServiceDaemon suspendMobileAssetToReclaimDiskSpaceWithAdditionalBytesRequired:completion:]_block_invoke.388.cold.1
- __OBJC_$_INSTANCE_METHODS_SUOSUInstalledUpdateJournal
- ___37+[SUOSUFollowUpHelper sharedInstance]_block_invoke
- ___44+[SUOSUInstalledUpdateJournal sharedJournal]_block_invoke
- ___50-[SUOSUServiceDaemon rollbackSplatWithCompletion:]_block_invoke_2
- ___60-[SUOSUServiceClient postSplatReadyNotificationWithOptions:]_block_invoke
- ___67-[SUOSUNotificationManagerController triggerAppleConnectWithError:]_block_invoke
- ___69-[SUOSUNotificationManagerController postSemiSplatFailedNotification]_block_invoke
- ___70-[SUOSUServiceDaemon postSplatReadyNotificationToAllUsersWithOptions:]_block_invoke
- ___70-[SUOSUServiceDaemon postSplatReadyNotificationToAllUsersWithOptions:]_block_invoke_2
- ___72+[SUOSUSplatRollbackController rollbackSplatWithOptions:withCompletion:]_block_invoke
- ___72+[SUOSUSplatRollbackController rollbackSplatWithOptions:withCompletion:]_block_invoke_2
- ___73+[SUOSUUtilities restartForSoftwareUpdateWithForceClosingApps:doItLater:]_block_invoke
- ___76-[SUOSUNotificationManagerController postSplatReadyNotificationWithOptions:]_block_invoke
- ___block_descriptor_56_e8_32s40s48r_e20_v20?0B8"NSError"12l
- ___block_descriptor_64_e8_32s40s48bs56r_e5_v8?0l
- ___copy_helper_block_e8_32s40s48b56r
- ___copy_helper_block_e8_32s40s48r
- __block_literal_global.323
- __block_literal_global.332
- __block_literal_global.367
- __block_literal_global.370
- __block_literal_global.384
- __block_literal_global.392
- __block_literal_global.405
- __block_literal_global.410
- __block_literal_global.412
- __block_literal_global.422
- __block_literal_global.425
- __block_literal_global.464
- __block_literal_global.490
- __block_literal_global.492
- __block_literal_global.508
- __block_literal_global.527
- __block_literal_global.528
- __block_literal_global.569
- __block_literal_global.572
- __block_literal_global.577
- _objc_msgSend$_createFLFollowUpItemWithFollowUpHelperType:
- _objc_msgSend$_obtainLAContextWithProduct:error:
- _objc_msgSend$_postSUAvailableFollowUp
- _objc_msgSend$_postSUTonightFollowUp
- _objc_msgSend$allowSplatPassengers
- _objc_msgSend$evaluateAndSetLocalAuthenticationContextWithError:
- _objc_msgSend$formatResult:
- _objc_msgSend$initWithBackgroundDownloadsEnabled:productKeysToAutoInstall:
- _objc_msgSend$initWithShouldForceClose:doItLater:
- _objc_msgSend$postSemiSplatFailedNotification
- _objc_msgSend$postSplatReadyNotificationToAllUsersWithOptions:
- _objc_msgSend$postSplatReadyNotificationWithOptions:
- _objc_msgSend$queueUpdatesForPostLogoutInstallWithProductKeys:descriptors:nowIsLater:restartingNow:forceRestart:skipFLO:allowSplatPassengers:withError:
- _objc_msgSend$restartForSoftwareUpdateWithForceClosingApps:doItLater:
- _objc_msgSend$settingsIsActive
- _objc_msgSend$splatDisabled
- _objc_msgSend$triggerAppleConnectWithCompletion:
- _objc_msgSend$triggerAppleConnectWithError:
- sharedInstance.controller
- sharedJournal.instance
- sharedJournal.onceToken

```
