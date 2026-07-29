## SoftwareUpdate

> `/System/Library/PrivateFrameworks/SoftwareUpdate.framework/Versions/A/SoftwareUpdate`

```diff

-2219.80.49.0.0
-  __TEXT.__text: 0x82e18
-  __TEXT.__auth_stubs: 0x1040
-  __TEXT.__objc_methlist: 0x65d4
-  __TEXT.__const: 0x660
-  __TEXT.__gcc_except_tab: 0x1344
-  __TEXT.__cstring: 0x86d8
-  __TEXT.__oslogstring: 0xb61c
+2219.100.156.0.0
+  __TEXT.__text: 0x7fbc8
+  __TEXT.__auth_stubs: 0xfc0
+  __TEXT.__objc_methlist: 0x652c
+  __TEXT.__const: 0x670
+  __TEXT.__gcc_except_tab: 0x133c
+  __TEXT.__cstring: 0x85cd
+  __TEXT.__oslogstring: 0xb462
   __TEXT.__dof_SoftwareU: 0xc20
-  __TEXT.__unwind_info: 0x21c0
-  __TEXT.__eh_frame: 0x48
-  __TEXT.__objc_classname: 0x870
-  __TEXT.__objc_methname: 0x11c50
-  __TEXT.__objc_methtype: 0x1cbb
-  __TEXT.__objc_stubs: 0xc260
-  __DATA_CONST.__got: 0x780
+  __TEXT.__unwind_info: 0x21f8
+  __TEXT.__objc_classname: 0x84d
+  __TEXT.__objc_methname: 0x11aeb
+  __TEXT.__objc_methtype: 0x1c65
+  __TEXT.__objc_stubs: 0xc120
+  __DATA_CONST.__got: 0x6e0
   __DATA_CONST.__const: 0xaa0
-  __DATA_CONST.__objc_classlist: 0x238
+  __DATA_CONST.__objc_classlist: 0x230
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3fd8
+  __DATA_CONST.__objc_selrefs: 0x3f90
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x1e8
+  __DATA_CONST.__objc_superrefs: 0x1e0
   __DATA_CONST.__objc_arraydata: 0x70
-  __AUTH_CONST.__auth_got: 0x830
+  __AUTH_CONST.__auth_got: 0x7f0
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x2a60
-  __AUTH_CONST.__cfstring: 0x7600
-  __AUTH_CONST.__objc_const: 0x8ab8
+  __AUTH_CONST.__const: 0x29b0
+  __AUTH_CONST.__cfstring: 0x75c0
+  __AUTH_CONST.__objc_const: 0x8980
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0xc0
-  __AUTH.__objc_data: 0x7f8
-  __DATA.__objc_ivar: 0x7b0
+  __AUTH.__objc_data: 0x7a8
+  __DATA.__objc_ivar: 0x79c
   __DATA.__data: 0x5c0
-  __DATA.__bss: 0xb0
+  __DATA.__bss: 0xa8
   __DATA_DIRTY.__objc_data: 0xe38
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0x1d0

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpartition2_dynamic.dylib
-  UUID: 95B16263-A3A1-39BE-800A-F7508CEF75D8
-  Functions: 3227
-  Symbols:   7136
+  UUID: E11A2BF8-0C2D-3328-A472-A1ED7B69ACB9
+  Functions: 3221
+  Symbols:   7122
   CStrings:  0
 
Symbols:
+ +[SUUtilities auditSessionFromCurrentAuditToken]
+ +[SUUtilities auditSessionFromCurrentAuditToken].cold.1
+ -[SUSharedPrefs _daysToSeconds:]
+ -[SUSharedPrefs _shouldCheckUnderCurrentConditionsWithInterval:sinceLastCheck:]
+ -[SUSharedPrefs addManagedDoItLaterDeferralUserNotificationDate:]
+ -[SUSharedPrefs addRolledBackBuildVersion:]
+ -[SUSharedPrefs adminDeferredMajorOSInstallEnabled]
+ -[SUSharedPrefs adminDeferredNonOSInstallEnabled]
+ -[SUSharedPrefs adminDeferredOSInstallEnabled]
+ -[SUSharedPrefs adminInstallRequired]
+ -[SUSharedPrefs allDDMDeclarations]
+ -[SUSharedPrefs allowAllNonOSUpdatesToBeDeferrable]
+ -[SUSharedPrefs allowSameMSUVersion]
+ -[SUSharedPrefs allowSameOrOlderMajorOSVersion]
+ -[SUSharedPrefs appCloseNotificationDelay]
+ -[SUSharedPrefs appleConnectSSOToken]
+ -[SUSharedPrefs appleConnectUsername]
+ -[SUSharedPrefs backgroundActivityIntervalOverride]
+ -[SUSharedPrefs baseSystemSUDmgOverridePath]
+ -[SUSharedPrefs bridgeOSUpdatesEnabled]
+ -[SUSharedPrefs bridgeVersionOverride]
+ -[SUSharedPrefs bypassEVCertChecking]
+ -[SUSharedPrefs catalogURL]
+ -[SUSharedPrefs clearCriticalUpdateNotificationDate]
+ -[SUSharedPrefs clearManagedDoItLaterDeferralUserNotificationTimes]
+ -[SUSharedPrefs currentSystemVersion]
+ -[SUSharedPrefs customPersonalizationSigningServerURLString]
+ -[SUSharedPrefs customUpdatesAvailableNotificationBody]
+ -[SUSharedPrefs customUpdatesAvailableNotificationTitle]
+ -[SUSharedPrefs ddmPersistedError]
+ -[SUSharedPrefs defaultAdminDeferralPeriodOfType:]
+ -[SUSharedPrefs deviceInitiatedSplatRevokedForOSVersion]
+ -[SUSharedPrefs deviceInitiatedSplatRevokedOSVersion]
+ -[SUSharedPrefs disableAppleConnectAuthentication]
+ -[SUSharedPrefs disableAppleSoftwareLookupJsonDownload]
+ -[SUSharedPrefs disableSeedOptOut]
+ -[SUSharedPrefs disableSoftwareUpdateBadging]
+ -[SUSharedPrefs disableSoftwareUpdateBadging].cold.1
+ -[SUSharedPrefs disableSoftwareUpdateNotifications]
+ -[SUSharedPrefs disableSoftwareUpdateNotifications].cold.1
+ -[SUSharedPrefs doItLaterTonightNumberOfAttempts]
+ -[SUSharedPrefs doesAllowBGStageWithoutInactivity]
+ -[SUSharedPrefs doesAutomaticConfigDataInstall]
+ -[SUSharedPrefs doesAutomaticCriticalUpdateInstall]
+ -[SUSharedPrefs doesBackgroundDownload]
+ -[SUSharedPrefs doesMacOSAutoUpdate]
+ -[SUSharedPrefs enableCanarySplatForManagedInstall]
+ -[SUSharedPrefs enableSpecialTestMode]
+ -[SUSharedPrefs externalUpdateWaitTime]
+ -[SUSharedPrefs fakeAppliedUpate]
+ -[SUSharedPrefs fakeAssociatedSplatBuildVersion]
+ -[SUSharedPrefs fakeBootstrapTokenAvailable]
+ -[SUSharedPrefs fakeCacheDeleteTimeInSeconds]
+ -[SUSharedPrefs fakeCustomerProduct]
+ -[SUSharedPrefs fakeDisplayAsleep]
+ -[SUSharedPrefs fakeHarvestingMode]
+ -[SUSharedPrefs fakeMaxPreSUStagingSize]
+ -[SUSharedPrefs fakeMobileAssetEstimateBytesReclaimedSuccess]
+ -[SUSharedPrefs fakeNoLoggedInUser]
+ -[SUSharedPrefs fakePreparedUpdate]
+ -[SUSharedPrefs fakeProductionCatalog]
+ -[SUSharedPrefs fakeQueuedForLater]
+ -[SUSharedPrefs fakeRollback]
+ -[SUSharedPrefs fakeSafariUpdateContentPath]
+ -[SUSharedPrefs fakeSemiSplatEnabled]
+ -[SUSharedPrefs fakeSpeedyBackgroundDownload]
+ -[SUSharedPrefs fakeSplatCombo]
+ -[SUSharedPrefs fakeSplatRevokedByProgram]
+ -[SUSharedPrefs fakeSplatSafariAppsToQuit]
+ -[SUSharedPrefs fakeSplatUpdate]
+ -[SUSharedPrefs firstInstallTonightDateForProductKey:]
+ -[SUSharedPrefs firstInstallTonightDatesByProductKey]
+ -[SUSharedPrefs firstOfferDateForProductKey:]
+ -[SUSharedPrefs firstOfferDatesByProductKey]
+ -[SUSharedPrefs forceAutoUpdateEnabled]
+ -[SUSharedPrefs forcePostLogoutConfirmation]
+ -[SUSharedPrefs forceRequireAlternateInstaller]
+ -[SUSharedPrefs forceRequireFullReplacement]
+ -[SUSharedPrefs forceRestart]
+ -[SUSharedPrefs forceRosettaVersionMismatch]
+ -[SUSharedPrefs forceShowNonProdFusedCatalogs]
+ -[SUSharedPrefs forceSuccessfulApply]
+ -[SUSharedPrefs forceSuccessfulCommitStash]
+ -[SUSharedPrefs forceSuccessfulDownloadAndPrepare]
+ -[SUSharedPrefs forceSuccessfulRollback]
+ -[SUSharedPrefs forceSuccessfulSemiSplatActivation]
+ -[SUSharedPrefs forceSupervisedMSUScan]
+ -[SUSharedPrefs getReadmeOverridePath]
+ -[SUSharedPrefs globalSettings]
+ -[SUSharedPrefs hideCatalogEnrollment]
+ -[SUSharedPrefs hideCatalogSelector]
+ -[SUSharedPrefs ignoreExternalUpdatesClearing]
+ -[SUSharedPrefs ignoreMinimumBridgeVersionCheck]
+ -[SUSharedPrefs ignoreNotificationProductVersionCheck]
+ -[SUSharedPrefs ignorePallasMDMFiltering]
+ -[SUSharedPrefs incrementDoItLaterTonightNumberOfAttemptsForIdentifier:]
+ -[SUSharedPrefs installDatesByProductBuildVersion]
+ -[SUSharedPrefs isAutomaticConfigDataCriticalUpdateInstallManaged]
+ -[SUSharedPrefs isAutomaticallyCheckForUpdatesEnabled]
+ -[SUSharedPrefs isAutomaticallyCheckForUpdatesManaged]
+ -[SUSharedPrefs isCatalogURLManaged]
+ -[SUSharedPrefs isCheckScheduled]
+ -[SUSharedPrefs isMacOSAutoUpdateManaged]
+ -[SUSharedPrefs isPortable]
+ -[SUSharedPrefs isdoBackgroundDownloadManaged]
+ -[SUSharedPrefs lastCollectedCredentialDate]
+ -[SUSharedPrefs lastNotifiedProgramInitiatedSplatRollbackVersion]
+ -[SUSharedPrefs lastPostedMDMUpdateLaterNotificationDate]
+ -[SUSharedPrefs latestAutomaticBetaUnenrollmentDate]
+ -[SUSharedPrefs latestMSUUpdateInstallDate]
+ -[SUSharedPrefs livabilityBaseURL]
+ -[SUSharedPrefs localAuthenticationUserId]
+ -[SUSharedPrefs majorOSDeferralPeriod]
+ -[SUSharedPrefs majorOSDeferralPeriod].cold.1
+ -[SUSharedPrefs majorOSDeferralPeriod].cold.2
+ -[SUSharedPrefs majorOSVariant]
+ -[SUSharedPrefs managedAppStorePrefForKey:]
+ -[SUSharedPrefs managedDoItLaterDeferralCount]
+ -[SUSharedPrefs managedDoItLaterDeferralUserNotificationTimes]
+ -[SUSharedPrefs managedProductBuildVersion]
+ -[SUSharedPrefs managedProductKeys]
+ -[SUSharedPrefs managedProductMarketingVersion]
+ -[SUSharedPrefs managedUpdateLaterNotificationTimeInterval]
+ -[SUSharedPrefs maximumManagedDoItLaterDeferralCount]
+ -[SUSharedPrefs migratePreferenceFromCommerceWithKey:toSUKey:]
+ -[SUSharedPrefs minorOSDeferralPeriod]
+ -[SUSharedPrefs minorOSDeferralPeriod].cold.1
+ -[SUSharedPrefs minorOSDeferralPeriod].cold.2
+ -[SUSharedPrefs nonOSDeferralPeriod]
+ -[SUSharedPrefs nonOSDeferralPeriod].cold.1
+ -[SUSharedPrefs nonOSDeferralPeriod].cold.2
+ -[SUSharedPrefs okayToUseThirdPartyTestMode]
+ -[SUSharedPrefs pendingSplatRollbackPostRebootNotificationVersion]
+ -[SUSharedPrefs personalizationEnabled]
+ -[SUSharedPrefs postLogoutCountdownIntervalOverride]
+ -[SUSharedPrefs postSuccessfulMinorUpdatePostLogOutNotification]
+ -[SUSharedPrefs productKeysToAutoInstall]
+ -[SUSharedPrefs releaseTypeOverride]
+ -[SUSharedPrefs requireLocalAuthenticationContext]
+ -[SUSharedPrefs restartCountdownIntervalOverride]
+ -[SUSharedPrefs restrictMSUToFullReplacements]
+ -[SUSharedPrefs rolledBackBuildVersions]
+ -[SUSharedPrefs scanFrequencyInterval]
+ -[SUSharedPrefs scanFrequencyInterval].cold.1
+ -[SUSharedPrefs semiSplatProductTitle]
+ -[SUSharedPrefs setAutomaticConfigDataInstall:]
+ -[SUSharedPrefs setAutomaticCriticalUpdateInstall:]
+ -[SUSharedPrefs setBackgroundDownload:]
+ -[SUSharedPrefs setCatalogToProductionAndNotify]
+ -[SUSharedPrefs setDDMDeclarations:]
+ -[SUSharedPrefs setDDMPersistedError:]
+ -[SUSharedPrefs setDeviceInitiatedSplatRevokedForOSVersion:]
+ -[SUSharedPrefs setDoItLaterTonightNumberOfAttemptsCount:forIdentifier:]
+ -[SUSharedPrefs setFirstInstallTonightDateForProductKey:]
+ -[SUSharedPrefs setFirstOfferDateForProductKey:]
+ -[SUSharedPrefs setInstallDateForProductBuildVersion:]
+ -[SUSharedPrefs setLastCollectedCredentialDate:]
+ -[SUSharedPrefs setLastNotifiedProgramInitiatedSplatRollbackVersion:]
+ -[SUSharedPrefs setLastPostedMDMUpdateLaterNotificationDate:]
+ -[SUSharedPrefs setLatestAutomaticBetaUnenrollmentDate]
+ -[SUSharedPrefs setMacOSAutoUpdate:]
+ -[SUSharedPrefs setManagedDoItLaterDeferralCount:]
+ -[SUSharedPrefs setManagedProductBuildVersion:]
+ -[SUSharedPrefs setManagedProductKeys:]
+ -[SUSharedPrefs setManagedProductMarketingVersion:]
+ -[SUSharedPrefs setMaximumManagedDoItLaterDeferralCount:]
+ -[SUSharedPrefs setOneTimeForceScan]
+ -[SUSharedPrefs setPendingSplatRollbackPostRebootNotificationVersion:]
+ -[SUSharedPrefs setReadmeOverridePath:]
+ -[SUSharedPrefs setSemiSplatProductTitle:]
+ -[SUSharedPrefs setSpoofedMajorOSUpdate:]
+ -[SUSharedPrefs setSpoofedMinorOSUpdate:]
+ -[SUSharedPrefs setTimeOfSemiSplatCompletion:]
+ -[SUSharedPrefs setWaitingFirmwareProductKeys:]
+ -[SUSharedPrefs shouldAutoInstallCriticalUpdatesNowForDelay:]
+ -[SUSharedPrefs shouldChainStagedUpdatesWithActive]
+ -[SUSharedPrefs shouldConsiderOnlyStagedUpdates]
+ -[SUSharedPrefs shouldIgnoreMacOSStagingStatusForBridgeOSUpdates]
+ -[SUSharedPrefs shouldInvertStagedAndActiveStatesForTestingOnProduction]
+ -[SUSharedPrefs shouldPeriodicCheckFireNow]
+ -[SUSharedPrefs shouldScanAfterSystemVersionChanged]
+ -[SUSharedPrefs shouldSpoofMajorOSUpdate]
+ -[SUSharedPrefs shouldSpoofMinorOSUpdate]
+ -[SUSharedPrefs showCatalogSelector]
+ -[SUSharedPrefs skipAPFSSnapshotting]
+ -[SUSharedPrefs skipPostLogoutProgress]
+ -[SUSharedPrefs skipPostLogoutReboot]
+ -[SUSharedPrefs splatEnabled]
+ -[SUSharedPrefs splatManaged]
+ -[SUSharedPrefs splatRollbackDisabled]
+ -[SUSharedPrefs splatUpdatesHiddenByManagedSetting]
+ -[SUSharedPrefs suspendMATestingOptInPercentage]
+ -[SUSharedPrefs timeOfSemiSplatCompletion]
+ -[SUSharedPrefs updatesAvailableNotificationDelay]
+ -[SUSharedPrefs useFakePMVs]
+ -[SUSharedPrefs useOldInstallTonightPredictor]
+ -[SUSharedPrefs verboseDownloaderLogging]
+ -[SUSharedPrefs waitingFirmwareProductKeys]
+ -[SUUpdateServiceDaemon _runBackgroundActionsOnCurrentQueueIfAppropriate]
+ GCC_except_table118
+ GCC_except_table126
+ GCC_except_table127
+ GCC_except_table204
+ GCC_except_table36
+ GCC_except_table71
+ GCC_except_table77
+ GCC_except_table80
+ GCC_except_table86
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ __194-[SUUpdateServiceDaemon startUpdatesForProductKeys:usingClientAuthorization:holdingBoostDuringInstall:usingForeground:clientBlocksRestart:packageScriptUserID:sendingStatusUpdates:replyWhenDone:]_block_invoke.189
+ __194-[SUUpdateServiceDaemon startUpdatesForProductKeys:usingClientAuthorization:holdingBoostDuringInstall:usingForeground:clientBlocksRestart:packageScriptUserID:sendingStatusUpdates:replyWhenDone:]_block_invoke.189.cold.1
+ __45-[SUUpdateServiceDaemon dumpServiceDebugInfo]_block_invoke.265
+ __45-[SUUpdateServiceDaemon dumpServiceDebugInfo]_block_invoke.267
+ __48-[SUUpdateServiceDaemon evaluateProducts:reply:]_block_invoke.257
+ __48-[SUUpdateServiceDaemon evaluateProducts:reply:]_block_invoke.263
+ __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.131
+ __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.131.cold.1
+ __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.132
+ __70-[SUUpdateServiceDaemon startDownloadingForProductKeys:replyWhenDone:]_block_invoke.185
+ __70-[SUUpdateServiceDaemon startDownloadingForProductKeys:replyWhenDone:]_block_invoke.185.cold.1
+ __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.79
+ __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.84.cold.1
+ __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.86
+ __81-[SUUpdateServiceDaemon suspendBackgroundTasksTemporarily:desiredDuration:reply:]_block_invoke.249
+ __81-[SUUpdateServiceDaemon suspendBackgroundTasksTemporarily:desiredDuration:reply:]_block_invoke.250
+ __82-[SUUpdateServiceDaemon _refreshLocalUpdateObjects:afterScan:joinUpdateInfoQueue:]_block_invoke.272
+ __83-[SUUpdateServiceDaemon setAutomaticallyInstallLater:forProductKeys:replyWhenDone:]_block_invoke.243
+ __83-[SUUpdateServiceDaemon setAutomaticallyInstallLater:forProductKeys:replyWhenDone:]_block_invoke.244
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.258
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.258.cold.1
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.261
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.261.cold.1
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.262
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.270
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.263
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.263.cold.1
+ __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.271
+ __91-[SUSoftwareUpdateController(AdminInterface) overrideDeferralForProductKeys:replyWhenDone:]_block_invoke.251
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke.145
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke.150
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.146
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.146.cold.1
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.151
+ __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.151.cold.1
+ __OBJC_$_CLASS_METHODS_SUSharedPrefs(ScanStatus|SessionStatus|SystemSettingsUI|ForSUHelper|DevPrefs|Utilities)
+ __OBJC_$_INSTANCE_METHODS_SUSharedPrefs(ScanStatus|SessionStatus|SystemSettingsUI|ForSUHelper|DevPrefs|Utilities)
+ ___73-[SUUpdateServiceDaemon _runBackgroundActionsOnCurrentQueueIfAppropriate]_block_invoke
+ __block_literal_global.179
+ __block_literal_global.260
+ __block_literal_global.501
+ _audit_token_to_asid
+ _objc_msgSend$_runBackgroundActionsOnCurrentQueueIfAppropriate
+ _objc_msgSend$sortedArrayUsingSelector:
- +[SUReachabilityMonitor _directHostToCheckConsideringProxy:]
- +[SUReachabilityMonitor isHostReachable:]
- +[SUReachabilityMonitor waitForNetworkAvailabilityWithTimeout:forHost:]
- +[SUSharedPrefs(AnyUserPrefs) ddmErrorDictionaryWithExistingError:error:timestamp:]
- -[SUPreferenceManager setDDMPersistedError:timestamp:]
- -[SUReachabilityMonitor _handleChangeInReachability:]
- -[SUReachabilityMonitor _startListeningForReachabilityChanges]
- -[SUReachabilityMonitor _stopListeningForReachabilityChanges]
- -[SUReachabilityMonitor dealloc]
- -[SUReachabilityMonitor initWithHostName:notifyQueue:usingBlock:]
- -[SUReachabilityMonitor isHostReachable]
- -[SUReachabilityMonitor start]
- -[SUReachabilityMonitor stop]
- -[SUSharedPrefs(AnyUserPrefs) _daysToSeconds:]
- -[SUSharedPrefs(AnyUserPrefs) _shouldCheckUnderCurrentConditionsWithInterval:sinceLastCheck:]
- -[SUSharedPrefs(AnyUserPrefs) addManagedDoItLaterDeferralUserNotificationDate:]
- -[SUSharedPrefs(AnyUserPrefs) addRolledBackBuildVersion:]
- -[SUSharedPrefs(AnyUserPrefs) adminDeferredMajorOSInstallEnabled]
- -[SUSharedPrefs(AnyUserPrefs) adminDeferredNonOSInstallEnabled]
- -[SUSharedPrefs(AnyUserPrefs) adminDeferredOSInstallEnabled]
- -[SUSharedPrefs(AnyUserPrefs) adminInstallRequired]
- -[SUSharedPrefs(AnyUserPrefs) allDDMDeclarations]
- -[SUSharedPrefs(AnyUserPrefs) allowAllNonOSUpdatesToBeDeferrable]
- -[SUSharedPrefs(AnyUserPrefs) allowSameMSUVersion]
- -[SUSharedPrefs(AnyUserPrefs) allowSameOrOlderMajorOSVersion]
- -[SUSharedPrefs(AnyUserPrefs) appCloseNotificationDelay]
- -[SUSharedPrefs(AnyUserPrefs) appleConnectSSOToken]
- -[SUSharedPrefs(AnyUserPrefs) appleConnectUsername]
- -[SUSharedPrefs(AnyUserPrefs) backgroundActivityIntervalOverride]
- -[SUSharedPrefs(AnyUserPrefs) baseSystemSUDmgOverridePath]
- -[SUSharedPrefs(AnyUserPrefs) bridgeOSUpdatesEnabled]
- -[SUSharedPrefs(AnyUserPrefs) bridgeVersionOverride]
- -[SUSharedPrefs(AnyUserPrefs) bypassEVCertChecking]
- -[SUSharedPrefs(AnyUserPrefs) catalogURL]
- -[SUSharedPrefs(AnyUserPrefs) clearCriticalUpdateNotificationDate]
- -[SUSharedPrefs(AnyUserPrefs) clearManagedDoItLaterDeferralUserNotificationTimes]
- -[SUSharedPrefs(AnyUserPrefs) currentSystemVersion]
- -[SUSharedPrefs(AnyUserPrefs) customPersonalizationSigningServerURLString]
- -[SUSharedPrefs(AnyUserPrefs) customUpdatesAvailableNotificationBody]
- -[SUSharedPrefs(AnyUserPrefs) customUpdatesAvailableNotificationTitle]
- -[SUSharedPrefs(AnyUserPrefs) ddmPersistedError]
- -[SUSharedPrefs(AnyUserPrefs) defaultAdminDeferralPeriodOfType:]
- -[SUSharedPrefs(AnyUserPrefs) deviceInitiatedSplatRevokedForOSVersion]
- -[SUSharedPrefs(AnyUserPrefs) deviceInitiatedSplatRevokedOSVersion]
- -[SUSharedPrefs(AnyUserPrefs) disableAppleConnectAuthentication]
- -[SUSharedPrefs(AnyUserPrefs) disableAppleSoftwareLookupJsonDownload]
- -[SUSharedPrefs(AnyUserPrefs) disableSeedOptOut]
- -[SUSharedPrefs(AnyUserPrefs) disableSoftwareUpdateBadging]
- -[SUSharedPrefs(AnyUserPrefs) disableSoftwareUpdateBadging].cold.1
- -[SUSharedPrefs(AnyUserPrefs) disableSoftwareUpdateNotifications]
- -[SUSharedPrefs(AnyUserPrefs) disableSoftwareUpdateNotifications].cold.1
- -[SUSharedPrefs(AnyUserPrefs) doItLaterTonightNumberOfAttempts]
- -[SUSharedPrefs(AnyUserPrefs) doesAllowBGStageWithoutInactivity]
- -[SUSharedPrefs(AnyUserPrefs) doesAppStoreAutoUpdates]
- -[SUSharedPrefs(AnyUserPrefs) doesAutomaticConfigDataInstall]
- -[SUSharedPrefs(AnyUserPrefs) doesAutomaticCriticalUpdateInstall]
- -[SUSharedPrefs(AnyUserPrefs) doesBackgroundDownload]
- -[SUSharedPrefs(AnyUserPrefs) doesMacOSAutoUpdate]
- -[SUSharedPrefs(AnyUserPrefs) enableCanarySplatForManagedInstall]
- -[SUSharedPrefs(AnyUserPrefs) enableSpecialTestMode]
- -[SUSharedPrefs(AnyUserPrefs) externalUpdateWaitTime]
- -[SUSharedPrefs(AnyUserPrefs) fakeAppliedUpate]
- -[SUSharedPrefs(AnyUserPrefs) fakeAssociatedSplatBuildVersion]
- -[SUSharedPrefs(AnyUserPrefs) fakeBootstrapTokenAvailable]
- -[SUSharedPrefs(AnyUserPrefs) fakeCacheDeleteTimeInSeconds]
- -[SUSharedPrefs(AnyUserPrefs) fakeCustomerProduct]
- -[SUSharedPrefs(AnyUserPrefs) fakeDisplayAsleep]
- -[SUSharedPrefs(AnyUserPrefs) fakeHarvestingMode]
- -[SUSharedPrefs(AnyUserPrefs) fakeMaxPreSUStagingSize]
- -[SUSharedPrefs(AnyUserPrefs) fakeMobileAssetEstimateBytesReclaimedSuccess]
- -[SUSharedPrefs(AnyUserPrefs) fakeNoLoggedInUser]
- -[SUSharedPrefs(AnyUserPrefs) fakePreparedUpdate]
- -[SUSharedPrefs(AnyUserPrefs) fakeProductionCatalog]
- -[SUSharedPrefs(AnyUserPrefs) fakeQueuedForLater]
- -[SUSharedPrefs(AnyUserPrefs) fakeRollback]
- -[SUSharedPrefs(AnyUserPrefs) fakeSafariUpdateContentPath]
- -[SUSharedPrefs(AnyUserPrefs) fakeSemiSplatEnabled]
- -[SUSharedPrefs(AnyUserPrefs) fakeSpeedyBackgroundDownload]
- -[SUSharedPrefs(AnyUserPrefs) fakeSplatCombo]
- -[SUSharedPrefs(AnyUserPrefs) fakeSplatRevokedByProgram]
- -[SUSharedPrefs(AnyUserPrefs) fakeSplatSafariAppsToQuit]
- -[SUSharedPrefs(AnyUserPrefs) fakeSplatUpdate]
- -[SUSharedPrefs(AnyUserPrefs) firstInstallTonightDateForProductKey:]
- -[SUSharedPrefs(AnyUserPrefs) firstInstallTonightDatesByProductKey]
- -[SUSharedPrefs(AnyUserPrefs) firstOfferDateForProductKey:]
- -[SUSharedPrefs(AnyUserPrefs) firstOfferDatesByProductKey]
- -[SUSharedPrefs(AnyUserPrefs) forceAutoUpdateEnabled]
- -[SUSharedPrefs(AnyUserPrefs) forcePostLogoutConfirmation]
- -[SUSharedPrefs(AnyUserPrefs) forceRequireAlternateInstaller]
- -[SUSharedPrefs(AnyUserPrefs) forceRequireFullReplacement]
- -[SUSharedPrefs(AnyUserPrefs) forceRestart]
- -[SUSharedPrefs(AnyUserPrefs) forceRosettaVersionMismatch]
- -[SUSharedPrefs(AnyUserPrefs) forceShowNonProdFusedCatalogs]
- -[SUSharedPrefs(AnyUserPrefs) forceSuccessfulApply]
- -[SUSharedPrefs(AnyUserPrefs) forceSuccessfulCommitStash]
- -[SUSharedPrefs(AnyUserPrefs) forceSuccessfulDownloadAndPrepare]
- -[SUSharedPrefs(AnyUserPrefs) forceSuccessfulRollback]
- -[SUSharedPrefs(AnyUserPrefs) forceSuccessfulSemiSplatActivation]
- -[SUSharedPrefs(AnyUserPrefs) forceSupervisedMSUScan]
- -[SUSharedPrefs(AnyUserPrefs) getReadmeOverridePath]
- -[SUSharedPrefs(AnyUserPrefs) globalSettings]
- -[SUSharedPrefs(AnyUserPrefs) hideCatalogEnrollment]
- -[SUSharedPrefs(AnyUserPrefs) hideCatalogSelector]
- -[SUSharedPrefs(AnyUserPrefs) ignoreExternalUpdatesClearing]
- -[SUSharedPrefs(AnyUserPrefs) ignoreMinimumBridgeVersionCheck]
- -[SUSharedPrefs(AnyUserPrefs) ignoreNotificationProductVersionCheck]
- -[SUSharedPrefs(AnyUserPrefs) ignorePallasMDMFiltering]
- -[SUSharedPrefs(AnyUserPrefs) incrementDoItLaterTonightNumberOfAttemptsForIdentifier:]
- -[SUSharedPrefs(AnyUserPrefs) installDatesByProductBuildVersion]
- -[SUSharedPrefs(AnyUserPrefs) isAutomaticConfigDataCriticalUpdateInstallManaged]
- -[SUSharedPrefs(AnyUserPrefs) isAutomaticallyCheckForUpdatesEnabled]
- -[SUSharedPrefs(AnyUserPrefs) isAutomaticallyCheckForUpdatesManaged]
- -[SUSharedPrefs(AnyUserPrefs) isCatalogURLManaged]
- -[SUSharedPrefs(AnyUserPrefs) isCheckScheduled]
- -[SUSharedPrefs(AnyUserPrefs) isMacOSAutoUpdateManaged]
- -[SUSharedPrefs(AnyUserPrefs) isPortable]
- -[SUSharedPrefs(AnyUserPrefs) isdoBackgroundDownloadManaged]
- -[SUSharedPrefs(AnyUserPrefs) lastCollectedCredentialDate]
- -[SUSharedPrefs(AnyUserPrefs) lastNotifiedProgramInitiatedSplatRollbackVersion]
- -[SUSharedPrefs(AnyUserPrefs) lastPostedMDMUpdateLaterNotificationDate]
- -[SUSharedPrefs(AnyUserPrefs) livabilityBaseURL]
- -[SUSharedPrefs(AnyUserPrefs) localAuthenticationUserId]
- -[SUSharedPrefs(AnyUserPrefs) majorOSDeferralPeriod]
- -[SUSharedPrefs(AnyUserPrefs) majorOSDeferralPeriod].cold.1
- -[SUSharedPrefs(AnyUserPrefs) majorOSDeferralPeriod].cold.2
- -[SUSharedPrefs(AnyUserPrefs) majorOSVariant]
- -[SUSharedPrefs(AnyUserPrefs) managedAppStorePrefForKey:]
- -[SUSharedPrefs(AnyUserPrefs) managedDoItLaterDeferralCount]
- -[SUSharedPrefs(AnyUserPrefs) managedDoItLaterDeferralUserNotificationTimes]
- -[SUSharedPrefs(AnyUserPrefs) managedProductBuildVersion]
- -[SUSharedPrefs(AnyUserPrefs) managedProductKeys]
- -[SUSharedPrefs(AnyUserPrefs) managedProductMarketingVersion]
- -[SUSharedPrefs(AnyUserPrefs) managedUpdateLaterNotificationTimeInterval]
- -[SUSharedPrefs(AnyUserPrefs) maximumManagedDoItLaterDeferralCount]
- -[SUSharedPrefs(AnyUserPrefs) migratePreferenceFromCommerceWithKey:toSUKey:]
- -[SUSharedPrefs(AnyUserPrefs) minorOSDeferralPeriod]
- -[SUSharedPrefs(AnyUserPrefs) minorOSDeferralPeriod].cold.1
- -[SUSharedPrefs(AnyUserPrefs) minorOSDeferralPeriod].cold.2
- -[SUSharedPrefs(AnyUserPrefs) nonOSDeferralPeriod]
- -[SUSharedPrefs(AnyUserPrefs) nonOSDeferralPeriod].cold.1
- -[SUSharedPrefs(AnyUserPrefs) nonOSDeferralPeriod].cold.2
- -[SUSharedPrefs(AnyUserPrefs) okayToUseThirdPartyTestMode]
- -[SUSharedPrefs(AnyUserPrefs) pendingSplatRollbackPostRebootNotificationVersion]
- -[SUSharedPrefs(AnyUserPrefs) personalizationEnabled]
- -[SUSharedPrefs(AnyUserPrefs) postLogoutCountdownIntervalOverride]
- -[SUSharedPrefs(AnyUserPrefs) postSuccessfulMinorUpdatePostLogOutNotification]
- -[SUSharedPrefs(AnyUserPrefs) productKeysToAutoInstall]
- -[SUSharedPrefs(AnyUserPrefs) releaseTypeOverride]
- -[SUSharedPrefs(AnyUserPrefs) requireLocalAuthenticationContext]
- -[SUSharedPrefs(AnyUserPrefs) restartCountdownIntervalOverride]
- -[SUSharedPrefs(AnyUserPrefs) restrictMSUToFullReplacements]
- -[SUSharedPrefs(AnyUserPrefs) rolledBackBuildVersions]
- -[SUSharedPrefs(AnyUserPrefs) scanFrequencyInterval]
- -[SUSharedPrefs(AnyUserPrefs) scanFrequencyInterval].cold.1
- -[SUSharedPrefs(AnyUserPrefs) semiSplatProductTitle]
- -[SUSharedPrefs(AnyUserPrefs) setAutomaticConfigDataInstall:]
- -[SUSharedPrefs(AnyUserPrefs) setAutomaticCriticalUpdateInstall:]
- -[SUSharedPrefs(AnyUserPrefs) setBackgroundDownload:]
- -[SUSharedPrefs(AnyUserPrefs) setCatalogToProductionAndNotify]
- -[SUSharedPrefs(AnyUserPrefs) setDDMDeclarations:]
- -[SUSharedPrefs(AnyUserPrefs) setDDMPersistedError:timestamp:]
- -[SUSharedPrefs(AnyUserPrefs) setDeviceInitiatedSplatRevokedForOSVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setDoItLaterTonightNumberOfAttemptsCount:forIdentifier:]
- -[SUSharedPrefs(AnyUserPrefs) setFirstInstallTonightDateForProductKey:]
- -[SUSharedPrefs(AnyUserPrefs) setFirstOfferDateForProductKey:]
- -[SUSharedPrefs(AnyUserPrefs) setInstallDateForProductBuildVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setLastCollectedCredentialDate:]
- -[SUSharedPrefs(AnyUserPrefs) setLastNotifiedProgramInitiatedSplatRollbackVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setLastPostedMDMUpdateLaterNotificationDate:]
- -[SUSharedPrefs(AnyUserPrefs) setMacOSAutoUpdate:]
- -[SUSharedPrefs(AnyUserPrefs) setManagedDoItLaterDeferralCount:]
- -[SUSharedPrefs(AnyUserPrefs) setManagedProductBuildVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setManagedProductKeys:]
- -[SUSharedPrefs(AnyUserPrefs) setManagedProductMarketingVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setMaximumManagedDoItLaterDeferralCount:]
- -[SUSharedPrefs(AnyUserPrefs) setOneTimeForceScan]
- -[SUSharedPrefs(AnyUserPrefs) setPendingSplatRollbackPostRebootNotificationVersion:]
- -[SUSharedPrefs(AnyUserPrefs) setReadmeOverridePath:]
- -[SUSharedPrefs(AnyUserPrefs) setSemiSplatProductTitle:]
- -[SUSharedPrefs(AnyUserPrefs) setSpoofedMajorOSUpdate:]
- -[SUSharedPrefs(AnyUserPrefs) setSpoofedMinorOSUpdate:]
- -[SUSharedPrefs(AnyUserPrefs) setTimeOfSemiSplatCompletion:]
- -[SUSharedPrefs(AnyUserPrefs) setWaitingFirmwareProductKeys:]
- -[SUSharedPrefs(AnyUserPrefs) shouldAutoInstallCriticalUpdatesNowForDelay:]
- -[SUSharedPrefs(AnyUserPrefs) shouldChainStagedUpdatesWithActive]
- -[SUSharedPrefs(AnyUserPrefs) shouldConsiderOnlyStagedUpdates]
- -[SUSharedPrefs(AnyUserPrefs) shouldIgnoreMacOSStagingStatusForBridgeOSUpdates]
- -[SUSharedPrefs(AnyUserPrefs) shouldInvertStagedAndActiveStatesForTestingOnProduction]
- -[SUSharedPrefs(AnyUserPrefs) shouldPeriodicCheckFireNow]
- -[SUSharedPrefs(AnyUserPrefs) shouldScanAfterSystemVersionChanged]
- -[SUSharedPrefs(AnyUserPrefs) shouldSpoofMajorOSUpdate]
- -[SUSharedPrefs(AnyUserPrefs) shouldSpoofMinorOSUpdate]
- -[SUSharedPrefs(AnyUserPrefs) showCatalogSelector]
- -[SUSharedPrefs(AnyUserPrefs) skipAPFSSnapshotting]
- -[SUSharedPrefs(AnyUserPrefs) skipPostLogoutProgress]
- -[SUSharedPrefs(AnyUserPrefs) skipPostLogoutReboot]
- -[SUSharedPrefs(AnyUserPrefs) splatEnabled]
- -[SUSharedPrefs(AnyUserPrefs) splatManaged]
- -[SUSharedPrefs(AnyUserPrefs) splatRollbackDisabled]
- -[SUSharedPrefs(AnyUserPrefs) splatUpdatesHiddenByManagedSetting]
- -[SUSharedPrefs(AnyUserPrefs) suspendMATestingOptInPercentage]
- -[SUSharedPrefs(AnyUserPrefs) timeOfSemiSplatCompletion]
- -[SUSharedPrefs(AnyUserPrefs) updatesAvailableNotificationDelay]
- -[SUSharedPrefs(AnyUserPrefs) useFakePMVs]
- -[SUSharedPrefs(AnyUserPrefs) useOldInstallTonightPredictor]
- -[SUSharedPrefs(AnyUserPrefs) verboseDownloaderLogging]
- -[SUSharedPrefs(AnyUserPrefs) waitingFirmwareProductKeys]
- -[SUSoftwareUpdateController(AdminInterface) catalogAndScanInfoWithReply:]
- -[SUUpdateServiceDaemon _runBackgroundActionsOnCurrentQueueIfAppropriate:]
- -[SUUpdateServiceDaemon _scheduleTransientBackgroundActionWithDelay:grace:]
- GCC_except_table121
- GCC_except_table129
- GCC_except_table130
- GCC_except_table207
- GCC_except_table72
- GCC_except_table75
- GCC_except_table78
- GCC_except_table81
- GCC_except_table84
- OBJC_IVAR_$_SUReachabilityMonitor._directHostName
- OBJC_IVAR_$_SUReachabilityMonitor._hostName
- OBJC_IVAR_$_SUReachabilityMonitor._notifyBlock
- OBJC_IVAR_$_SUReachabilityMonitor._notifyQueue
- OBJC_IVAR_$_SUReachabilityMonitor._reachability
- _CFNetworkCopyProxiesForURL
- _CFNetworkCopySystemProxySettings
- _OBJC_CLASS_$_NSURLComponents
- _OBJC_CLASS_$_SUCore
- _OBJC_CLASS_$_SUReachabilityMonitor
- _OBJC_METACLASS_$_SUReachabilityMonitor
- _SCNetworkReachabilityCreateWithName
- _SCNetworkReachabilityGetFlags
- _SCNetworkReachabilityScheduleWithRunLoop
- _SCNetworkReachabilitySetCallback
- _SCNetworkReachabilityUnscheduleFromRunLoop
- _SUCorePolicyDDMStatusNotificationNameFailureReason
- _XPC_ACTIVITY_ALLOW_BATTERY
- _XPC_ACTIVITY_DELAY
- _XPC_ACTIVITY_GRACE_PERIOD
- _XPC_ACTIVITY_INTERVAL_15_MIN
- _XPC_ACTIVITY_INTERVAL_1_HOUR
- _XPC_ACTIVITY_PRIORITY
- _XPC_ACTIVITY_PRIORITY_MAINTENANCE
- _XPC_ACTIVITY_REPEATING
- _XPC_ACTIVITY_REQUIRE_NETWORK_CONNECTIVITY
- __194-[SUUpdateServiceDaemon startUpdatesForProductKeys:usingClientAuthorization:holdingBoostDuringInstall:usingForeground:clientBlocksRestart:packageScriptUserID:sendingStatusUpdates:replyWhenDone:]_block_invoke.193
- __194-[SUUpdateServiceDaemon startUpdatesForProductKeys:usingClientAuthorization:holdingBoostDuringInstall:usingForeground:clientBlocksRestart:packageScriptUserID:sendingStatusUpdates:replyWhenDone:]_block_invoke.193.cold.1
- __45-[SUUpdateServiceDaemon dumpServiceDebugInfo]_block_invoke.269
- __45-[SUUpdateServiceDaemon dumpServiceDebugInfo]_block_invoke.271
- __48-[SUUpdateServiceDaemon evaluateProducts:reply:]_block_invoke.261
- __48-[SUUpdateServiceDaemon evaluateProducts:reply:]_block_invoke.267
- __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.135
- __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.135.cold.1
- __69-[SUUpdateServiceDaemon fetchMajorOSInfoForProductKey:getIcon:reply:]_block_invoke.136
- __70-[SUUpdateServiceDaemon startDownloadingForProductKeys:replyWhenDone:]_block_invoke.189
- __70-[SUUpdateServiceDaemon startDownloadingForProductKeys:replyWhenDone:]_block_invoke.189.cold.1
- __74-[SUSoftwareUpdateController(AdminInterface) catalogAndScanInfoWithReply:]_block_invoke.245
- __74-[SUSoftwareUpdateController(AdminInterface) catalogAndScanInfoWithReply:]_block_invoke_2.cold.1
- __75-[SUUpdateServiceDaemon _scheduleTransientBackgroundActionWithDelay:grace:]_block_invoke.73
- __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.88
- __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.88.cold.1
- __79-[SUUpdateServiceDaemon schedulePeriodicActionsWithBackgroundActionCompletion:]_block_invoke.90
- __81-[SUUpdateServiceDaemon suspendBackgroundTasksTemporarily:desiredDuration:reply:]_block_invoke.253
- __81-[SUUpdateServiceDaemon suspendBackgroundTasksTemporarily:desiredDuration:reply:]_block_invoke.254
- __82-[SUUpdateServiceDaemon _refreshLocalUpdateObjects:afterScan:joinUpdateInfoQueue:]_block_invoke.276
- __83-[SUUpdateServiceDaemon setAutomaticallyInstallLater:forProductKeys:replyWhenDone:]_block_invoke.247
- __83-[SUUpdateServiceDaemon setAutomaticallyInstallLater:forProductKeys:replyWhenDone:]_block_invoke.248
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.263
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.263.cold.1
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.266.cold.1
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.267
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.271
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke.275
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.268
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.268.cold.1
- __90-[SUSoftwareUpdateController(AdminInterface) startAdminUpdatesInBackground:replyWhenDone:]_block_invoke_2.276
- __91-[SUSoftwareUpdateController(AdminInterface) overrideDeferralForProductKeys:replyWhenDone:]_block_invoke.256
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke.149
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke.154
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.150
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.150.cold.1
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.155
- __93-[SUUpdateServiceDaemon performDownloadAndStageWithProductKeys:downloadOnly:stageOnly:reply:]_block_invoke_2.155.cold.1
- __OBJC_$_CLASS_METHODS_SUReachabilityMonitor
- __OBJC_$_CLASS_METHODS_SUSharedPrefs(AnyUserPrefs|ScanStatus|SessionStatus|SystemSettingsUI|ForSUHelper|DevPrefs|Utilities)
- __OBJC_$_INSTANCE_METHODS_SUReachabilityMonitor
- __OBJC_$_INSTANCE_METHODS_SUSharedPrefs(AnyUserPrefs|ScanStatus|SessionStatus|SystemSettingsUI|ForSUHelper|DevPrefs|Utilities)
- __OBJC_$_INSTANCE_VARIABLES_SUReachabilityMonitor
- __OBJC_CLASS_RO_$_SUReachabilityMonitor
- __OBJC_METACLASS_RO_$_SUReachabilityMonitor
- ___53-[SUReachabilityMonitor _handleChangeInReachability:]_block_invoke
- ___71+[SUReachabilityMonitor waitForNetworkAvailabilityWithTimeout:forHost:]_block_invoke
- ___74-[SUSoftwareUpdateController(AdminInterface) catalogAndScanInfoWithReply:]_block_invoke
- ___74-[SUSoftwareUpdateController(AdminInterface) catalogAndScanInfoWithReply:]_block_invoke_2
- ___74-[SUUpdateServiceDaemon _runBackgroundActionsOnCurrentQueueIfAppropriate:]_block_invoke
- ___75-[SUUpdateServiceDaemon _scheduleTransientBackgroundActionWithDelay:grace:]_block_invoke
- ___block_descriptor_40_e8_32b_e50_v56?0"NSString"8B16"NSDate"20q28B36B40B44B48B52l
- ___block_descriptor_40_e8_32o_e33_v16?0"NSObject<OS_xpc_object>"8l
- ___block_descriptor_64_e8_32o40o48r_e21_v20?0"NSString"8B16l
- __block_literal_global.183
- __block_literal_global.244
- __block_literal_global.265
- __block_literal_global.498
- __networkReachabilityCallBack
- __observing
- _kCFProxyAutoConfigurationURLKey
- _kCFProxyHostNameKey
- _kCFProxyTypeAutoConfigurationURL
- _kCFProxyTypeHTTP
- _kCFProxyTypeKey
- _kSUCoreDDMSoftwareUpdateStatusDidChangeNotificationValueReason
- _kSUCoreDDMSoftwareUpdateStatusDidChangeNotificationValueTimestamp
- _objc_msgSend$_directHostToCheckConsideringProxy:
- _objc_msgSend$_handleChangeInReachability:
- _objc_msgSend$_runBackgroundActionsOnCurrentQueueIfAppropriate:
- _objc_msgSend$_scheduleTransientBackgroundActionWithDelay:grace:
- _objc_msgSend$_startListeningForReachabilityChanges
- _objc_msgSend$_stopListeningForReachabilityChanges
- _objc_msgSend$componentsWithString:
- _objc_msgSend$ddmErrorDictionaryWithExistingError:error:timestamp:
- _objc_msgSend$doesAppStoreAutoUpdates
- _objc_msgSend$initWithHostName:notifyQueue:usingBlock:
- _objc_msgSend$isHostReachable
- _objc_msgSend$setHTTPShouldUsePipelining:
- _xpc_dictionary_set_int64
- _xpc_dictionary_set_string

```
