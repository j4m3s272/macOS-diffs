## iCloudDriveCore

> `/System/Library/PrivateFrameworks/iCloudDriveCore.framework/Versions/A/iCloudDriveCore`

```diff

-4257.0.23.0.0
-  __TEXT.__text: 0x3663bc
-  __TEXT.__auth_stubs: 0x1980
-  __TEXT.__objc_methlist: 0x1a1bc
+4257.40.69.0.0
+  __TEXT.__text: 0x36c1b0
+  __TEXT.__auth_stubs: 0x1a00
+  __TEXT.__objc_methlist: 0x1a5a4
   __TEXT.__const: 0x4f8
-  __TEXT.__cstring: 0x7d8a2
-  __TEXT.__oslogstring: 0x3cf2d
-  __TEXT.__gcc_except_tab: 0x1a994
+  __TEXT.__cstring: 0x7e119
+  __TEXT.__oslogstring: 0x3d2c1
+  __TEXT.__gcc_except_tab: 0x1ac7c
   __TEXT.__ustring: 0x88
-  __TEXT.__unwind_info: 0xa0f8
-  __TEXT.__objc_classname: 0x2a77
-  __TEXT.__objc_methname: 0x44768
-  __TEXT.__objc_methtype: 0x9103
-  __TEXT.__objc_stubs: 0x2f320
-  __DATA_CONST.__got: 0x1740
-  __DATA_CONST.__const: 0x1d38
-  __DATA_CONST.__objc_classlist: 0xa60
+  __TEXT.__unwind_info: 0xa240
+  __TEXT.__objc_classname: 0x2b21
+  __TEXT.__objc_methname: 0x44f8c
+  __TEXT.__objc_methtype: 0x91f1
+  __TEXT.__objc_stubs: 0x2f960
+  __DATA_CONST.__got: 0x1760
+  __DATA_CONST.__const: 0x1d68
+  __DATA_CONST.__objc_classlist: 0xa90
   __DATA_CONST.__objc_catlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x270
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe750
+  __DATA_CONST.__objc_selrefs: 0xe920
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x908
-  __DATA_CONST.__objc_arraydata: 0xf60
-  __AUTH_CONST.__auth_got: 0xcd0
+  __DATA_CONST.__objc_superrefs: 0x938
+  __DATA_CONST.__objc_arraydata: 0xf80
+  __AUTH_CONST.__auth_got: 0xd10
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0xb3d8
-  __AUTH_CONST.__cfstring: 0x22d20
-  __AUTH_CONST.__objc_const: 0x3ce38
-  __AUTH_CONST.__objc_intobj: 0xba0
-  __AUTH_CONST.__objc_arrayobj: 0x288
+  __AUTH_CONST.__const: 0xb4c0
+  __AUTH_CONST.__cfstring: 0x230e0
+  __AUTH_CONST.__objc_const: 0x3d428
+  __AUTH_CONST.__objc_intobj: 0xbd0
+  __AUTH_CONST.__objc_arrayobj: 0x2b8
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x50
-  __AUTH.__objc_data: 0x28a0
-  __AUTH.__data: 0x40
-  __DATA.__objc_ivar: 0x1f98
+  __AUTH.__objc_data: 0x2968
+  __AUTH.__data: 0x38
+  __DATA.__objc_ivar: 0x1fcc
   __DATA.__data: 0x2638
   __DATA.__bss: 0x258
-  __DATA_DIRTY.__objc_data: 0x3f20
+  __DATA_DIRTY.__objc_data: 0x4038
   __DATA_DIRTY.__data: 0xc8
-  __DATA_DIRTY.__bss: 0x410
+  __DATA_DIRTY.__bss: 0x418
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: D249137C-5C63-331C-8FD4-E5A9E1C10DE1
-  Functions: 13823
-  Symbols:   29979
+  UUID: 4E58C9B2-7CDD-37B3-A47C-8A856A5778FA
+  Functions: 13916
+  Symbols:   30204
   CStrings:  0
 
Symbols:
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) _errorsChainIfNecessaryForAppTelemetryIdentifier:error:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) _errorsChainIfNecessaryForAppTelemetryIdentifier:error:].cold.1
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) _newTelemetryEventWithIdentifier:error:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) _newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:error:errorDescription:itemIDString:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventWithIdentifier:zoneWithMangledID:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:fromError:errorDescription:itemIDString:]
+ +[BRCGlobalProgress _syncUpSizeWithVersionSize:]
+ +[BRCGlobalProgress _transferSizeWithVersionSize:]
+ +[BRCPQLInjectionDomainSyncState _getPQLInjectionWithDesiredSyncStates:]
+ +[BRCPQLInjectionJobStates _getPQLInjectionFromJobStates:]
+ +[BRCPQLInjectionJobStates _getPQLInjectionFromJobStates:].cold.1
+ +[BRCSharedServerChangeState supportsSecureCoding]
+ +[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:]
+ +[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:].cold.1
+ +[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:].cold.2
+ +[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:].cold.3
+ +[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:].cold.4
+ +[BRCUploadV1PerformanceTrackerManager sharedManager]
+ +[BRCUploadV1PerformanceTrackerManager sharedManager].cold.1
+ -[AppTelemetryInvestigation(AppTelemetryDriveTelemetryExtension) errorsChain]
+ -[AppTelemetryInvestigation(AppTelemetryDriveTelemetryExtension) hasErrorsChain]
+ -[AppTelemetryInvestigation(AppTelemetryDriveTelemetryExtension) setErrorsChain:]
+ -[BRCAccountSession performAsyncOnClientReadDatabaseWorkloop:]
+ -[BRCAppLibrary _bundleIDsDescription]
+ -[BRCAppLibrary didUpdatePristineness]
+ -[BRCClientDatabaseFacade getSyncState:ignoredZones:error:]
+ -[BRCClientDatabaseFacade item:hasSyncUpJobState:]
+ -[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]
+ -[BRCCloudDocsAppsMonitor _dumpAppIDsByAppLibraryIDToContext:]
+ -[BRCCloudDocsAppsMonitor _dumpCloudDocsAppLibrariesByAppIDToContext:]
+ -[BRCCloudDocsAppsMonitor _refetchPendingApps]
+ -[BRCCloudDocsAppsMonitor _updateMappingsAndNotifyObservers:appIDsByAppLibraryID:markInitialFetch:]
+ -[BRCCloudDocsAppsMonitor appListDidUpdateForBundleIDs:]
+ -[BRCCloudDocsAppsMonitor appListDidUpdateForBundleIDs:].cold.1
+ -[BRCContainerScheduler _pushTopicForIdentifier:]
+ -[BRCGlobalProgress _isSyncUpSuspendedForDocument:]
+ -[BRCGlobalProgress queue]
+ -[BRCGlobalProgress resumeGroup]
+ -[BRCLocalItem _trackUploadV1PerformanceIfNeeded]
+ -[BRCPQLConnection fetchWithExpectedIndex:sql:]
+ -[BRCPQLConnection fetchWithExpectedIndex:sql:].cold.1
+ -[BRCPQLInjectionDomainSyncState initWithDesiredSyncStates:]
+ -[BRCPQLInjectionJobStates initWithJobStates:]
+ -[BRCPeriodicSyncInvestigation completeInvestigation]
+ -[BRCPeriodicSyncInvestigation completeInvestigation].cold.1
+ -[BRCPeriodicSyncInvestigation completeInvestigation].cold.2
+ -[BRCServerZone _shouldSendNotification]
+ -[BRCServerZone _shouldSendNotification].cold.1
+ -[BRCServerZone plist].cold.1
+ -[BRCSharedServerChangeState copyWithZone:]
+ -[BRCSharedServerChangeState descriptionWithContext:]
+ -[BRCSharedServerChangeState encodeWithCoder:]
+ -[BRCSharedServerChangeState everCaughtUp]
+ -[BRCSharedServerChangeState forgetChangeTokens]
+ -[BRCSharedServerChangeState initWithCoder:]
+ -[BRCSharedServerChangeState initWithServerSyncState:]
+ -[BRCSharedServerChangeState newlyCreatedDuringInitialSync]
+ -[BRCSharedServerChangeState setEverCaughtUp:]
+ -[BRCSharedServerChangeState setNewlyCreatedDuringInitialSync:]
+ -[BRCSharedServerChangeState updateWithServerChangeToken:clientRequestID:caughtUp:]
+ -[BRCSignpostTracker .cxx_destruct]
+ -[BRCSignpostTracker _startSignpostEvent]
+ -[BRCSignpostTracker dealloc]
+ -[BRCSignpostTracker dealloc].cold.1
+ -[BRCSignpostTracker dropSignpostEvent]
+ -[BRCSignpostTracker endSignpostEvent]
+ -[BRCSignpostTracker initWithLabel:]
+ -[BRCSystemResourcesManager _handleAppsMonitorXPCEvent:]
+ -[BRCSystemResourcesManager _handleAppsMonitorXPCEvent:].cold.1
+ -[BRCUploadV1PerformanceTracker .cxx_destruct]
+ -[BRCUploadV1PerformanceTracker _initWithCapacity:]
+ -[BRCUploadV1PerformanceTracker _stopTrackingItemWithIdentifier:endEvent:]
+ -[BRCUploadV1PerformanceTracker cancelTrackingItemWithIdentifier:]
+ -[BRCUploadV1PerformanceTracker close]
+ -[BRCUploadV1PerformanceTracker dealloc]
+ -[BRCUploadV1PerformanceTracker finishTrackingItemWithIdentifier:]
+ -[BRCUploadV1PerformanceTracker startTrackingItemWithIdentifier:]
+ -[BRCUploadV1PerformanceTracker startTrackingItemWithIdentifier:].cold.1
+ -[BRCUploadV1PerformanceTrackerManager .cxx_destruct]
+ -[BRCUploadV1PerformanceTrackerManager _init]
+ -[BRCUploadV1PerformanceTrackerManager _removeAllTrackers]
+ -[BRCUploadV1PerformanceTrackerManager removeTrackerForCurrentPersona]
+ -[BRCUploadV1PerformanceTrackerManager trackerForCurrentPersona]
+ -[BRCUserDefaults signpostEnabled]
+ -[BRCUserDefaults supportsIncrementalAppsMonitoring]
+ -[BRCUserDefaults telemetryEventIdentifiersToReportErrorsChain]
+ -[BRCUserDefaults telemetryEventIdentifiersToReportErrorsChain].cold.1
+ -[BRCUserDefaults uploadV1PerformanceTrackerCap]
+ -[BRCUserNotificationRequestAccessApprovedRequestID iconAppIdentifier]
+ -[BRCUserNotificationRequestAccessRequestID iconAppIdentifier]
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]
+ -[NSError(BRCAdditions) _getErrorsChainWithErrorsCount:]
+ -[NSError(BRCAdditions) brc_getErrorsChainJSONStringWithErrorsCount:error:]
+ -[NSError(BRCAdditions) brc_getErrorsChainJSONStringWithErrorsCount:error:].cold.1
+ -[NSError(BRCAdditions) brc_isNetworkUnreachableDueToCellularError]
+ -[NSError(BRCAdditions) brc_obfuscate]
+ GCC_except_table145
+ GCC_except_table169
+ GCC_except_table189
+ GCC_except_table194
+ GCC_except_table203
+ GCC_except_table213
+ GCC_except_table280
+ GCC_except_table284
+ GCC_except_table594
+ OBJC_IVAR_$_AppTelemetryInvestigation._errorsChain
+ OBJC_IVAR_$_BRCCloudDocsAppsMonitor._incrementalRefetchPacer
+ OBJC_IVAR_$_BRCCloudDocsAppsMonitor._pendingBundleIDsToRefetch
+ OBJC_IVAR_$_BRCGlobalProgress._resumeGroup
+ OBJC_IVAR_$_BRCSharedServerChangeState._everCaughtUp
+ OBJC_IVAR_$_BRCSharedServerChangeState._newlyCreatedDuringInitialSync
+ OBJC_IVAR_$_BRCSignpostTracker._ended
+ OBJC_IVAR_$_BRCSignpostTracker._label
+ OBJC_IVAR_$_BRCSignpostTracker._log
+ OBJC_IVAR_$_BRCSignpostTracker._sid
+ OBJC_IVAR_$_BRCUploadV1PerformanceTracker._itemsToSignpostTracker
+ OBJC_IVAR_$_BRCUploadV1PerformanceTracker._maxCapacity
+ OBJC_IVAR_$_BRCUploadV1PerformanceTrackerManager._personaToTrackers
+ _BREntitledContainerIdentifiersForPropertyList
+ _BRiCloudIconUTI
+ _NSMultipleUnderlyingErrorsKey
+ _OBJC_CLASS_$_BRCPQLInjectionDomainSyncState
+ _OBJC_CLASS_$_BRCPQLInjectionJobStates
+ _OBJC_CLASS_$_BRCSharedServerChangeState
+ _OBJC_CLASS_$_BRCSignpostTracker
+ _OBJC_CLASS_$_BRCUploadV1PerformanceTracker
+ _OBJC_CLASS_$_BRCUploadV1PerformanceTrackerManager
+ _OBJC_CLASS_$_LSApplicationRecord
+ _OBJC_METACLASS_$_BRCPQLInjectionDomainSyncState
+ _OBJC_METACLASS_$_BRCPQLInjectionJobStates
+ _OBJC_METACLASS_$_BRCSharedServerChangeState
+ _OBJC_METACLASS_$_BRCSignpostTracker
+ _OBJC_METACLASS_$_BRCUploadV1PerformanceTracker
+ _OBJC_METACLASS_$_BRCUploadV1PerformanceTrackerManager
+ __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.83
+ __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.83.cold.1
+ __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.220
+ __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.220.cold.1
+ __109-[BRCXPCRegularIPCsClient startOperation:toProcessSubitemsWithItemID:maxSubsharesFailures:processType:reply:]_block_invoke.778
+ __113-[BRCAccountSession(BRCDatabaseManager) initializeOfflineDatabaseWhileUpgrading:loadClientState:forDBDump:error:]_block_invoke.378
+ __113-[BRCAccountSession(BRCDatabaseManager) initializeOfflineDatabaseWhileUpgrading:loadClientState:forDBDump:error:]_block_invoke.381
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.109
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.109.cold.1
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.111
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.115
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.115.cold.1
+ __120-[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.246
+ __125-[BRCXPCRegularIPCsClient(FPFSAdditions) uploadItemIdentifier:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.255
+ __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.197
+ __148-[BRCServerZone didSyncDownRequestID:serverChangeToken:editedRecords:deletedRecordIDs:deletedShareRecordIDs:allocRankZones:caughtUp:pendingChanges:]_block_invoke.269
+ __234-[BRCAppLibrary itemsEnumeratorWithRankMin:rankMax:namePrefix:withDeadItems:shouldIncludeFolders:shouldIncludeOnlyFolders:shouldIncludeDocumentsScope:shouldIncludeDataScope:shouldIncludeExternalScope:shouldIncludeTrashScope:count:db:]_block_invoke.145
+ __26-[BRCAccountSession close]_block_invoke.379
+ __31-[BRCCloudDocsAppsMonitor init]_block_invoke.34
+ __37-[BRCAccountSession destroyLocalData]_block_invoke.414
+ __37-[BRCAccountSession destroyLocalData]_block_invoke.414.cold.1
+ __37-[BRCServerZone forceMoveToCloudDocs]_block_invoke.297
+ __38-[BRCAccountSession resumeIfNecessary]_block_invoke.366
+ __39-[BRCAppLibrary setExcludedFromBackup:]_block_invoke.199
+ __39-[BRCAppLibrary setExcludedFromBackup:]_block_invoke.204
+ __39-[BRCServerZone collectTombstoneRanks:]_block_invoke.283
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.322
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.327
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.328
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.332
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.332.cold.1
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.336
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.336.cold.1
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.348
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.357
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke_2.340
+ __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.228
+ __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.228.cold.1
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke.641
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_2.642
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_3.643
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.418
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.418.cold.1
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.418.cold.2
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.418.cold.3
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.418.cold.4
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.425
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.425.cold.1
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.428
+ __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.457
+ __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.457.cold.1
+ __48-[BRCAppLibrary resumeQueryBasedSyncIfNecessary]_block_invoke.153
+ __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.803
+ __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.803.cold.1
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.485
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.487
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke_2.488
+ __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.577
+ __50-[BRCServerZone _updateParticipantsTableForShare:]_block_invoke.191
+ __52-[BRCAppLibrary waitForRootIngestionWithCompletion:]_block_invoke.190
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.1
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.2
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.3
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.4
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.300
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.1
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.2
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.3
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.4
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.1
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.2
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.3
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.4
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.317
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.297
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.307
+ __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.314
+ __53-[BRCXPCRegularIPCsClient currentNotifRankWithReply:]_block_invoke.584
+ __54-[BRCAccountSession(BRCDatabaseManager) _startWatcher]_block_invoke.44
+ __54-[BRCContainerScheduler _updatePushTopicsRegistration]_block_invoke.281
+ __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.877
+ __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.881
+ __56-[BRCClientZone(BRCZoneReset) _reset:completionHandler:]_block_invoke.13
+ __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.808
+ __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.808.cold.1
+ __58-[BRCAccountSession getOrCreateSharedZones:shareAcceptOp:]_block_invoke.468
+ __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.185
+ __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.185.cold.1
+ __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.188
+ __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.188.cold.1
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.544
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.544.cold.1
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.551
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.554
+ __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.375
+ __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.375.cold.1
+ __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.475
+ __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.476
+ __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.737
+ __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.737.cold.1
+ __62-[BRCXPCRegularIPCsClient copyCurrentUserIdentifierWithReply:]_block_invoke.726
+ __63-[BRCXPCRegularIPCsClient _t_getEntitlementsForBundleID:reply:]_block_invoke.865
+ __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.249
+ __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.250
+ __65-[BRCXPCRegularIPCsClient _handleAcceptingCKShareMetadata:reply:]_block_invoke.799
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795.cold.1
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795.cold.2
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.796
+ __66-[BRCAccountSession setOptimizeStorageEnabled:forKey:synchronous:]_block_invoke.504
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.739
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.740
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.742
+ __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke.106
+ __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke_2.107
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.783
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.785
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.785.cold.1
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.786
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.786.cold.1
+ __71-[BRCXPCRegularIPCsClient _t_extractMetadataForAllContainersWithReply:]_block_invoke.872
+ __71-[BRCXPCRegularIPCsClient _t_getEntitledContainerIDsForBundleID:reply:]_block_invoke.868
+ __71-[BRCXPCRegularIPCsClient startOperation:toCopyShareURLForShare:reply:]_block_invoke.791
+ __72-[BRCXPCRegularIPCsClient copyCurrentUserNameAndDisplayHandleWithReply:]_block_invoke.729
+ __72-[BRCXPCRegularIPCsClient startOperation:toCopyAvailableQuotaWithReply:]_block_invoke.719
+ __72-[BRCXPCRegularIPCsClient(FPFSAdditions) waitForStabilizationWithReply:]_block_invoke.253
+ __73-[BRCXPCRegularIPCsClient handleCloudKitShareMetadata:completionHandler:]_block_invoke.807
+ __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.684
+ __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.686
+ __73-[BRCXPCRegularIPCsClient(FPFSAdditions) getCKRecordIDsForFPItems:reply:]_block_invoke.261
+ __74+[BRCAccountSession(BRCDatabaseManager) _registerStaticDBFunctions:error:]_block_invoke.79
+ __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.751
+ __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.753
+ __75+[NSString(BRCPathAdditions) br_currentMobileDocumentsDirWithRefreshCache:]_block_invoke.15
+ __75+[NSString(BRCPathAdditions) br_currentMobileDocumentsDirWithRefreshCache:]_block_invoke.15.cold.1
+ __75-[BRCAccountSession(BRCDatabaseManager) _registerDynamicDBFunctions:error:]_block_invoke.95
+ __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.745
+ __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.746
+ __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.750
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.810
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.814
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.818.cold.1
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.821
+ __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.735
+ __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.735.cold.1
+ __76-[BRCXPCRegularIPCsClient startOperation:toCopySharingInfoWithItemID:reply:]_block_invoke.681
+ __76-[BRCXPCRegularIPCsClient startOperation:toUploadAllFilesInContainer:reply:]_block_invoke.724
+ __77-[BRCXPCRegularIPCsClient(FPFSAdditions) copyShareIDForItemIdentifier:reply:]_block_invoke.214
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.260
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.267
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.274
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.280
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.261
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.275
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_3.276
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_4.277
+ __80-[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]_block_invoke.58
+ __80-[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]_block_invoke.61
+ __80-[BRCXPCRegularIPCsClient _startOperation:toCopySharingInfoWithLocalItem:reply:]_block_invoke.672
+ __81-[BRCXPCRegularIPCsClient startOperation:toCopyParticipantTokenWithItemID:reply:]_block_invoke.774
+ __81-[BRCXPCRegularIPCsClient startOperation:toCopySharingAccessTokenOfItemID:reply:]_block_invoke.683
+ __81-[BRCXPCRegularIPCsClient startOperation:toPrepFolderForSharingWithItemID:reply:]_block_invoke.776
+ __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.463
+ __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.463.cold.1
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.274
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.274.cold.1
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.278
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.278.cold.1
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.286
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.286.cold.1
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.286.cold.2
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.287
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.293
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.293.cold.1
+ __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.293.cold.2
+ __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.152
+ __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.156
+ __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.158
+ __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.158.cold.1
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.1
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.2
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.3
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.592
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.606
+ __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.857
+ __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.858
+ __84-[BRCXPCRegularIPCsClient startOperation:toAcceptShareLink:skipAcceptDialogs:reply:]_block_invoke.782
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.199
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.200
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.200.cold.1
+ __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.540
+ __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.543
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.240
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.246
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) refreshSharingStateForItemIdentifier:reply:]_block_invoke.209
+ __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.607
+ __88-[BRCUserNotificationRequestAccessRequestID _saveShareOperationForShare:sessionContext:]_block_invoke.75
+ __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.618
+ __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.622
+ __88-[BRCXPCRegularIPCsClient startOperation:toCopySharingWebAuthTokenForContainerID:reply:]_block_invoke.688
+ __89-[BRCXPCRegularIPCsClient(FPFSAdditions) checkIfItemIsShareableWithItemIdentifier:reply:]_block_invoke.216
+ __89-[BRCXPCRegularIPCsClient(FPFSAdditions) startOperation:toWaitForFPFSMigrationWithReply:]_block_invoke.223
+ __90-[BRCServerZone _savePendingChangesDeletedRecordIDsIgnoringRecordIDs:pendingChangeStream:]_block_invoke.215
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.691
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.692
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.693
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.694
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.695
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.709
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.711
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.713
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke_2.707
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getCreatorNameComponentsForItemIdentifier:reply:]_block_invoke.217
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.247
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.248
+ __91-[BRCXPCRegularIPCsClient startOperation:toModifyRecordAccessWithItemID:allowAccess:reply:]_block_invoke.766
+ __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.207
+ __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.207.cold.1
+ __92-[BRCXPCRegularIPCsClient(FPFSAdditions) cloneLatestContentRevisionForItemIdentifier:reply:]_block_invoke.208
+ __94-[BRCXPCRegularIPCsClient _doesAnyRecordExistInContainerMetadataRecordName:completionHandler:]_block_invoke.824
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.735.cold.1
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.738
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.743.cold.1
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.743.cold.2
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.745
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.746
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.839
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.849
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.854
+ __95-[BRCXPCRegularIPCsClient(FPFSAdditions) launchItemCountMismatchChecksForItemIdentifier:reply:]_block_invoke.212
+ __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.434
+ __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.434.cold.1
+ __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.438
+ __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getClientSaltingVerificationKeysAtItemIdentifier:reply:]_block_invoke.230
+ __99-[BRCCloudDocsAppsMonitor _updateMappingsAndNotifyObservers:appIDsByAppLibraryID:markInitialFetch:]_block_invoke.1
+ __OBJC_$_CLASS_METHODS_BRCPQLInjectionDomainSyncState
+ __OBJC_$_CLASS_METHODS_BRCPQLInjectionJobStates
+ __OBJC_$_CLASS_METHODS_BRCSharedServerChangeState
+ __OBJC_$_CLASS_METHODS_BRCUploadV1PerformanceTrackerManager
+ __OBJC_$_INSTANCE_METHODS_BRCPQLInjectionDomainSyncState
+ __OBJC_$_INSTANCE_METHODS_BRCPQLInjectionJobStates
+ __OBJC_$_INSTANCE_METHODS_BRCSharedServerChangeState
+ __OBJC_$_INSTANCE_METHODS_BRCSignpostTracker
+ __OBJC_$_INSTANCE_METHODS_BRCUploadV1PerformanceTracker
+ __OBJC_$_INSTANCE_METHODS_BRCUploadV1PerformanceTrackerManager
+ __OBJC_$_INSTANCE_VARIABLES_BRCSharedServerChangeState
+ __OBJC_$_INSTANCE_VARIABLES_BRCSignpostTracker
+ __OBJC_$_INSTANCE_VARIABLES_BRCUploadV1PerformanceTracker
+ __OBJC_$_INSTANCE_VARIABLES_BRCUploadV1PerformanceTrackerManager
+ __OBJC_$_PROP_LIST_BRCSharedServerChangeState
+ __OBJC_CLASS_RO_$_BRCPQLInjectionDomainSyncState
+ __OBJC_CLASS_RO_$_BRCPQLInjectionJobStates
+ __OBJC_CLASS_RO_$_BRCSharedServerChangeState
+ __OBJC_CLASS_RO_$_BRCSignpostTracker
+ __OBJC_CLASS_RO_$_BRCUploadV1PerformanceTracker
+ __OBJC_CLASS_RO_$_BRCUploadV1PerformanceTrackerManager
+ __OBJC_METACLASS_RO_$_BRCPQLInjectionDomainSyncState
+ __OBJC_METACLASS_RO_$_BRCPQLInjectionJobStates
+ __OBJC_METACLASS_RO_$_BRCSharedServerChangeState
+ __OBJC_METACLASS_RO_$_BRCSignpostTracker
+ __OBJC_METACLASS_RO_$_BRCUploadV1PerformanceTracker
+ __OBJC_METACLASS_RO_$_BRCUploadV1PerformanceTrackerManager
+ ___38-[BRCAppLibrary _bundleIDsDescription]_block_invoke
+ ___39-[BRCCloudDocsAppsMonitor addObserver:]_block_invoke_2
+ ___46-[BRCCloudDocsAppsMonitor _refetchPendingApps]_block_invoke
+ ___53+[BRCUploadV1PerformanceTrackerManager sharedManager]_block_invoke
+ ___56-[BRCCloudDocsAppsMonitor appListDidUpdateForBundleIDs:]_block_invoke
+ ___62-[BRCAccountSession performAsyncOnClientReadDatabaseWorkloop:]_block_invoke
+ ___62-[BRCCloudDocsAppsMonitor _dumpAppIDsByAppLibraryIDToContext:]_block_invoke
+ ___62-[BRCCloudDocsAppsMonitor _dumpAppIDsByAppLibraryIDToContext:]_block_invoke_2
+ ___62-[BRCCloudDocsAppsMonitor _dumpAppIDsByAppLibraryIDToContext:]_block_invoke_3
+ ___63-[BRCUserDefaults telemetryEventIdentifiersToReportErrorsChain]_block_invoke
+ ___70-[BRCAccountSession(BRCDatabaseManager) _registerObfuscationFunction:]_block_invoke_4
+ ___70-[BRCAccountSession(BRCDatabaseManager) _registerObfuscationFunction:]_block_invoke_5
+ ___70-[BRCCloudDocsAppsMonitor _dumpCloudDocsAppLibrariesByAppIDToContext:]_block_invoke
+ ___70-[BRCCloudDocsAppsMonitor _dumpCloudDocsAppLibrariesByAppIDToContext:]_block_invoke_2
+ ___70-[BRCCloudDocsAppsMonitor _dumpCloudDocsAppLibrariesByAppIDToContext:]_block_invoke_3
+ ___80-[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]_block_invoke
+ ___84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke
+ ___86+[BRCSystemResourcesManager _fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:]_block_invoke
+ ___96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke_12
+ ___99-[BRCCloudDocsAppsMonitor _updateMappingsAndNotifyObservers:appIDsByAppLibraryID:markInitialFetch:]_block_invoke
+ ___block_descriptor_40_e8_32s_e22_v24?0"NSString"8^B16l
+ ___block_descriptor_40_e8_32s_e32_v32?0"NSString"8"NSSet"16^B24l
+ ___block_descriptor_40_e8_32s_e36_B24?0Q8"NSObject<OS_xpc_object>"16l
+ ___block_descriptor_56_e8_32s40bs_e33_v16?0"BRCClientDatabaseFacade"8l
+ ___block_descriptor_56_e8_32s40s48s_e23_B16?0"BRCAppLibrary"8l
+ __block_literal_global.105
+ __block_literal_global.1071
+ __block_literal_global.132
+ __block_literal_global.192
+ __block_literal_global.202
+ __block_literal_global.205
+ __block_literal_global.206
+ __block_literal_global.222
+ __block_literal_global.2499
+ __block_literal_global.2523
+ __block_literal_global.2539
+ __block_literal_global.2620
+ __block_literal_global.290
+ __block_literal_global.291
+ __block_literal_global.2915
+ __block_literal_global.2978
+ __block_literal_global.299
+ __block_literal_global.309
+ __block_literal_global.316
+ __block_literal_global.360
+ __block_literal_global.377
+ __block_literal_global.381
+ __block_literal_global.388
+ __block_literal_global.396
+ __block_literal_global.413
+ __block_literal_global.418
+ __block_literal_global.427
+ __block_literal_global.440
+ __block_literal_global.445
+ __block_literal_global.450
+ __block_literal_global.455
+ __block_literal_global.460
+ __block_literal_global.465
+ __block_literal_global.470
+ __block_literal_global.473
+ __block_literal_global.483
+ __block_literal_global.488
+ __block_literal_global.493
+ __block_literal_global.498
+ __block_literal_global.73
+ __block_literal_global.788
+ __block_literal_global.801
+ __block_literal_global.819
+ __block_literal_global.843
+ __block_literal_global.86
+ __block_literal_global.91
+ __block_literal_global.95
+ __block_literal_global.99
+ __brc_sqlite3_result_archived_value
+ __os_signpost_emit_with_name_impl
+ __xpc_type_array
+ __xpc_type_dictionary
+ __xpc_type_string
+ _br_db_fixup_9
+ _brc_signpost_log
+ _objc_msgSend$_bundleIDsDescription
+ _objc_msgSend$_dumpAppIDsByAppLibraryIDToContext:
+ _objc_msgSend$_dumpCloudDocsAppLibrariesByAppIDToContext:
+ _objc_msgSend$_errorsChainIfNecessaryForAppTelemetryIdentifier:error:
+ _objc_msgSend$_fetchBundleIDsFromAppRegisteredNotificationWithXPCEvent:
+ _objc_msgSend$_finishedReset:signpostTracker:completionHandler:
+ _objc_msgSend$_getErrorsChainWithErrorsCount:
+ _objc_msgSend$_getPQLInjectionFromJobStates:
+ _objc_msgSend$_getPQLInjectionWithDesiredSyncStates:
+ _objc_msgSend$_handleAppsMonitorXPCEvent:
+ _objc_msgSend$_initWithCapacity:
+ _objc_msgSend$_isSyncUpSuspendedForDocument:
+ _objc_msgSend$_newTelemetryEventWithIdentifier:error:
+ _objc_msgSend$_newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:error:errorDescription:itemIDString:
+ _objc_msgSend$_pushTopicForIdentifier:
+ _objc_msgSend$_refetchPendingApps
+ _objc_msgSend$_removeAllTrackers
+ _objc_msgSend$_shouldSendNotification
+ _objc_msgSend$_startSignpostEvent
+ _objc_msgSend$_stopTrackingItemWithIdentifier:endEvent:
+ _objc_msgSend$_syncUpSizeWithVersionSize:
+ _objc_msgSend$_trackUploadV1PerformanceIfNeeded
+ _objc_msgSend$_transferSizeWithVersionSize:
+ _objc_msgSend$_updateMappingsAndNotifyObservers:appIDsByAppLibraryID:markInitialFetch:
+ _objc_msgSend$allowsAccessRequests
+ _objc_msgSend$appListDidUpdateForBundleIDs:
+ _objc_msgSend$br_obfuscateAliasTarget
+ _objc_msgSend$br_obfuscatedDotOrTildaSeparatedComponents
+ _objc_msgSend$brc_errorItemIneligibleFromSyncForInode:localizedDescription:
+ _objc_msgSend$brc_errorNetworkUnreachableDueToCellularOverICDDisabled
+ _objc_msgSend$brc_getErrorsChainJSONStringWithErrorsCount:error:
+ _objc_msgSend$brc_isNetworkUnreachableDueToCellularError
+ _objc_msgSend$brc_obfuscate
+ _objc_msgSend$bundleRecordWithBundleIdentifier:allowPlaceholder:error:
+ _objc_msgSend$cachesDirForCurrentPersona
+ _objc_msgSend$cancelTrackingItemWithIdentifier:
+ _objc_msgSend$completeInvestigation
+ _objc_msgSend$didUpdatePristineness
+ _objc_msgSend$dropSignpostEvent
+ _objc_msgSend$endSignpostEvent
+ _objc_msgSend$entitlements
+ _objc_msgSend$everCaughtUp
+ _objc_msgSend$fetchWithExpectedIndex:sql:
+ _objc_msgSend$finishTrackingItemWithIdentifier:
+ _objc_msgSend$getSyncState:ignoredZones:error:
+ _objc_msgSend$iconAppIdentifier
+ _objc_msgSend$iconForApplicationIdentifier:
+ _objc_msgSend$iconWithUTI:
+ _objc_msgSend$initWithCString:encoding:
+ _objc_msgSend$initWithDesiredSyncStates:
+ _objc_msgSend$initWithJobStates:
+ _objc_msgSend$initWithLabel:
+ _objc_msgSend$item:hasSyncUpJobState:
+ _objc_msgSend$newTelemetryEventWithIdentifier:zoneWithMangledID:
+ _objc_msgSend$newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:
+ _objc_msgSend$newTelemetryEventWithIdentifier:zoneWithMangledID:enhancedDrivePrivacyEnabled:fromError:errorDescription:itemIDString:
+ _objc_msgSend$newlyCreatedDuringInitialSync
+ _objc_msgSend$performAsyncOnClientReadDatabaseWorkloop:
+ _objc_msgSend$removeTrackerForCurrentPersona
+ _objc_msgSend$setErrorsChain:
+ _objc_msgSend$setEverCaughtUp:
+ _objc_msgSend$setNewlyCreatedDuringInitialSync:
+ _objc_msgSend$signpostEnabled
+ _objc_msgSend$startTrackingItemWithIdentifier:
+ _objc_msgSend$stringWithString:
+ _objc_msgSend$supportsIncrementalAppsMonitoring
+ _objc_msgSend$telemetryEventIdentifiersToReportErrorsChain
+ _objc_msgSend$trackerForCurrentPersona
+ _objc_msgSend$uploadV1PerformanceTrackerCap
+ _os_signpost_enabled
+ _os_signpost_id_generate
+ _xpc_array_apply
+ _xpc_dictionary_get_value
+ _xpc_string_get_string_ptr
+ sharedManager.sharedInstance
+ telemetryEventIdentifiersToReportErrorsChain.defaultSet
+ telemetryEventIdentifiersToReportErrorsChain.onceToken
- +[AppTelemetryTimeSeriesEvent(BRCAdditions) _newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:error:errorDescription:itemIDString:]
- +[AppTelemetryTimeSeriesEvent(BRCAdditions) _newTelemetryEventWithError:]
- +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventInZoneWithMangledID:]
- +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:]
- +[AppTelemetryTimeSeriesEvent(BRCAdditions) newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:fromError:errorDescription:itemIDString:]
- +[BRCSharingUtil openApplicationForURL:completionHandler:]
- +[BRCSharingUtil openApplicationForURL:completionHandler:].cold.1
- +[NSString(BRCPathAdditions) brc_currentCachesDir].cold.1
- -[BRCClientZone(BRCZoneReset) _finishedReset:completionHandler:]
- -[BRCPeriodicSyncInvestigation completeInvestigationIfNecessary].cold.1
- -[BRCPeriodicSyncInvestigation completeInvestigationIfNecessary].cold.2
- -[CKRecord(BRCSharingAdditions) brc_iconTypeNameForUserNotification]
- -[NSError(BRCAdditions) brc_isNetworkUnreachableDueToCellularConstraintError]
- GCC_except_table107
- GCC_except_table147
- GCC_except_table190
- GCC_except_table196
- GCC_except_table197
- GCC_except_table205
- GCC_except_table209
- GCC_except_table210
- GCC_except_table250
- GCC_except_table278
- GCC_except_table282
- GCC_except_table589
- GCC_except_table89
- _AppKitLibrary
- _NSWorkspaceOpenConfigurationFunction
- _OBJC_CLASS_$_ISIcon
- _OBJC_CLASS_$_ISImageDescriptor
- __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.80
- __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.80.cold.1
- __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.216
- __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.216.cold.1
- __109-[BRCXPCRegularIPCsClient startOperation:toProcessSubitemsWithItemID:maxSubsharesFailures:processType:reply:]_block_invoke.784
- __113-[BRCAccountSession(BRCDatabaseManager) initializeOfflineDatabaseWhileUpgrading:loadClientState:forDBDump:error:]_block_invoke.380
- __113-[BRCAccountSession(BRCDatabaseManager) initializeOfflineDatabaseWhileUpgrading:loadClientState:forDBDump:error:]_block_invoke.383
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.106
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.106.cold.1
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.108
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.112
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.112.cold.1
- __120-[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.243
- __125-[BRCXPCRegularIPCsClient(FPFSAdditions) uploadItemIdentifier:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.251
- __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.193
- __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.194
- __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.195
- __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.195.cold.1
- __148-[BRCServerZone didSyncDownRequestID:serverChangeToken:editedRecords:deletedRecordIDs:deletedShareRecordIDs:allocRankZones:caughtUp:pendingChanges:]_block_invoke.262
- __234-[BRCAppLibrary itemsEnumeratorWithRankMin:rankMax:namePrefix:withDeadItems:shouldIncludeFolders:shouldIncludeOnlyFolders:shouldIncludeDocumentsScope:shouldIncludeDataScope:shouldIncludeExternalScope:shouldIncludeTrashScope:count:db:]_block_invoke.136
- __26-[BRCAccountSession close]_block_invoke.376
- __37-[BRCAccountSession destroyLocalData]_block_invoke.410
- __37-[BRCAccountSession destroyLocalData]_block_invoke.410.cold.1
- __37-[BRCServerZone forceMoveToCloudDocs]_block_invoke.290
- __38-[BRCAccountSession resumeIfNecessary]_block_invoke.363
- __39-[BRCAppLibrary setExcludedFromBackup:]_block_invoke.190
- __39-[BRCAppLibrary setExcludedFromBackup:]_block_invoke.195
- __39-[BRCCloudDocsAppsMonitor _refetchApps]_block_invoke.17
- __39-[BRCCloudDocsAppsMonitor _refetchApps]_block_invoke.20
- __39-[BRCCloudDocsAppsMonitor addObserver:]_block_invoke.22
- __39-[BRCServerZone collectTombstoneRanks:]_block_invoke.276
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.319
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.324
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.325
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.329
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.329.cold.1
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.330
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.333.cold.1
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.345
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.354
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke_2.337
- __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.225
- __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.225.cold.1
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke.638
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_2.639
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_3.640
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.414
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.414.cold.1
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.414.cold.2
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.414.cold.3
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.414.cold.4
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.421
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.421.cold.1
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424
- __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.453
- __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.453.cold.1
- __48-[BRCAppLibrary resumeQueryBasedSyncIfNecessary]_block_invoke.144
- __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.809
- __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.809.cold.1
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.481
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.483
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke_2.484
- __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.574
- __50-[BRCServerZone _updateParticipantsTableForShare:]_block_invoke.184
- __50-[BRCSystemResourcesManager _initAppListObservers]_block_invoke.cold.1
- __52-[BRCAppLibrary waitForRootIngestionWithCompletion:]_block_invoke.181
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.293
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.293.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.293.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.293.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.293.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.297
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.303
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.303.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.303.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.303.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.303.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.310
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.310.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.310.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.310.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.310.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.314
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.294
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.304
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.311
- __53-[BRCXPCRegularIPCsClient currentNotifRankWithReply:]_block_invoke.590
- __54-[BRCContainerScheduler _updatePushTopicsRegistration]_block_invoke.283
- __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.883
- __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.887
- __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.814
- __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.814.cold.1
- __58-[BRCAccountSession getOrCreateSharedZones:shareAcceptOp:]_block_invoke.464
- __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.176
- __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.176.cold.1
- __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.179
- __58-[BRCAppLibrary flushAndForceIngestRootAndDocumentsFolder]_block_invoke.179.cold.1
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.550
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.550.cold.1
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.557
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.560
- __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.368
- __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.368.cold.1
- __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.471
- __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.472
- __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.743
- __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.743.cold.1
- __62-[BRCXPCRegularIPCsClient copyCurrentUserIdentifierWithReply:]_block_invoke.732
- __63-[BRCXPCRegularIPCsClient _t_getEntitlementsForBundleID:reply:]_block_invoke.871
- __64-[BRCClientZone(BRCZoneReset) _finishedReset:completionHandler:]_block_invoke.54
- __64-[BRCClientZone(BRCZoneReset) _finishedReset:completionHandler:]_block_invoke.57
- __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.246
- __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.247
- __65-[BRCXPCRegularIPCsClient _handleAcceptingCKShareMetadata:reply:]_block_invoke.805
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.801
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.801.cold.1
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.801.cold.2
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.802
- __66-[BRCAccountSession setOptimizeStorageEnabled:forKey:synchronous:]_block_invoke.500
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.745
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.746
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.748
- __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke.101
- __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke_2.102
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.789
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.791
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.791.cold.1
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.792
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.792.cold.1
- __71-[BRCXPCRegularIPCsClient _t_extractMetadataForAllContainersWithReply:]_block_invoke.878
- __71-[BRCXPCRegularIPCsClient _t_getEntitledContainerIDsForBundleID:reply:]_block_invoke.874
- __71-[BRCXPCRegularIPCsClient startOperation:toCopyShareURLForShare:reply:]_block_invoke.797
- __72-[BRCXPCRegularIPCsClient copyCurrentUserNameAndDisplayHandleWithReply:]_block_invoke.735
- __72-[BRCXPCRegularIPCsClient startOperation:toCopyAvailableQuotaWithReply:]_block_invoke.725
- __72-[BRCXPCRegularIPCsClient(FPFSAdditions) waitForStabilizationWithReply:]_block_invoke.249
- __73-[BRCXPCRegularIPCsClient handleCloudKitShareMetadata:completionHandler:]_block_invoke.813
- __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.690
- __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.692
- __73-[BRCXPCRegularIPCsClient(FPFSAdditions) getCKRecordIDsForFPItems:reply:]_block_invoke.257
- __74+[BRCAccountSession(BRCDatabaseManager) _registerStaticDBFunctions:error:]_block_invoke.81
- __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.757
- __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.759
- __75+[NSString(BRCPathAdditions) br_currentMobileDocumentsDirWithRefreshCache:]_block_invoke.23
- __75+[NSString(BRCPathAdditions) br_currentMobileDocumentsDirWithRefreshCache:]_block_invoke.23.cold.1
- __75-[BRCAccountSession(BRCDatabaseManager) _registerDynamicDBFunctions:error:]_block_invoke.97
- __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.751
- __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.752
- __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.756
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.807
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.811
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.815
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.815.cold.1
- __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.741
- __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.741.cold.1
- __76-[BRCXPCRegularIPCsClient startOperation:toCopySharingInfoWithItemID:reply:]_block_invoke.687
- __76-[BRCXPCRegularIPCsClient startOperation:toUploadAllFilesInContainer:reply:]_block_invoke.730
- __77-[BRCXPCRegularIPCsClient(FPFSAdditions) copyShareIDForItemIdentifier:reply:]_block_invoke.210
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.257
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.264
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.268
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.277
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.258
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.272
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_3.273
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_4.274
- __80-[BRCXPCRegularIPCsClient _startOperation:toCopySharingInfoWithLocalItem:reply:]_block_invoke.678
- __81-[BRCXPCRegularIPCsClient startOperation:toCopyParticipantTokenWithItemID:reply:]_block_invoke.780
- __81-[BRCXPCRegularIPCsClient startOperation:toCopySharingAccessTokenOfItemID:reply:]_block_invoke.689
- __81-[BRCXPCRegularIPCsClient startOperation:toPrepFolderForSharingWithItemID:reply:]_block_invoke.782
- __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.459
- __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.459.cold.1
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.276
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.276.cold.1
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.280
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.280.cold.1
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.288
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.288.cold.1
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.288.cold.2
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.289
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.295
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.295.cold.1
- __84-[BRCAccountSession(BRCDatabaseManager) _finishClientTruthConnectionSetupWithError:]_block_invoke.295.cold.2
- __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.151
- __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.155
- __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.157
- __84-[BRCApplyScheduler _recoverAndReportMissingJobsWithCompletion:report:recoveryTask:]_block_invoke.157.cold.1
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.594
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.594.cold.1
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.594.cold.2
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.594.cold.3
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.598
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.612
- __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.863
- __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.864
- __84-[BRCXPCRegularIPCsClient startOperation:toAcceptShareLink:skipAcceptDialogs:reply:]_block_invoke.788
- __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.546
- __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.549
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.236
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.242
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) refreshSharingStateForItemIdentifier:reply:]_block_invoke.205
- __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.619
- __88-[BRCUserNotificationRequestAccessRequestID _saveShareOperationForShare:sessionContext:]_block_invoke.72
- __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.624
- __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.628
- __88-[BRCXPCRegularIPCsClient startOperation:toCopySharingWebAuthTokenForContainerID:reply:]_block_invoke.694
- __89-[BRCXPCRegularIPCsClient(FPFSAdditions) checkIfItemIsShareableWithItemIdentifier:reply:]_block_invoke.212
- __89-[BRCXPCRegularIPCsClient(FPFSAdditions) startOperation:toWaitForFPFSMigrationWithReply:]_block_invoke.219
- __90-[BRCServerZone _savePendingChangesDeletedRecordIDsIgnoringRecordIDs:pendingChangeStream:]_block_invoke.208
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.697
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.698
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.699
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.701
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.715
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.717
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.718
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.719
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke_2.713
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getCreatorNameComponentsForItemIdentifier:reply:]_block_invoke.213
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.243
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.244
- __91-[BRCXPCRegularIPCsClient startOperation:toModifyRecordAccessWithItemID:allowAccess:reply:]_block_invoke.772
- __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.199
- __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.199.cold.1
- __92-[BRCXPCRegularIPCsClient(FPFSAdditions) cloneLatestContentRevisionForItemIdentifier:reply:]_block_invoke.204
- __94-[BRCXPCRegularIPCsClient _doesAnyRecordExistInContainerMetadataRecordName:completionHandler:]_block_invoke.830
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.732
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.732.cold.1
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.740
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.740.cold.1
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.740.cold.2
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.742
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.845
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.855
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.860
- __95-[BRCXPCRegularIPCsClient(FPFSAdditions) launchItemCountMismatchChecksForItemIdentifier:reply:]_block_invoke.208
- __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.426
- __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.426.cold.1
- __96-[BRCAccountSession(BRCDatabaseManager) backupDatabaseToURL:includeServer:doNotObfuscate:error:]_block_invoke.430
- __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getClientSaltingVerificationKeysAtItemIdentifier:reply:]_block_invoke.226
- ___41-[BRCCloudDocsAppsMonitor dumpToContext:]_block_invoke
- ___41-[BRCCloudDocsAppsMonitor dumpToContext:]_block_invoke_2
- ___50+[NSString(BRCPathAdditions) brc_currentCachesDir]_block_invoke
- ___54-[BRCAccountSession(BRCDatabaseManager) _startWatcher]_block_invoke_2
- ___56-[BRCClientZone(BRCZoneReset) _reset:completionHandler:]_block_invoke_3
- ___58+[BRCSharingUtil openApplicationForURL:completionHandler:]_block_invoke
- ___64-[BRCClientZone(BRCZoneReset) _finishedReset:completionHandler:]_block_invoke
- ___block_descriptor_40_e8_32bs_e42_v24?0"NSRunningApplication"8"NSError"16l
- ___block_descriptor_56_e8_32s40bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56bs_e27_v24?0"NSURL"8"NSError"16l
- __block_literal_global.102
- __block_literal_global.1066
- __block_literal_global.134
- __block_literal_global.183
- __block_literal_global.195
- __block_literal_global.196
- __block_literal_global.218
- __block_literal_global.2508
- __block_literal_global.2524
- __block_literal_global.2609
- __block_literal_global.288
- __block_literal_global.2904
- __block_literal_global.292
- __block_literal_global.296
- __block_literal_global.2967
- __block_literal_global.306
- __block_literal_global.313
- __block_literal_global.318
- __block_literal_global.357
- __block_literal_global.378
- __block_literal_global.379
- __block_literal_global.385
- __block_literal_global.390
- __block_literal_global.398
- __block_literal_global.409
- __block_literal_global.415
- __block_literal_global.432
- __block_literal_global.437
- __block_literal_global.442
- __block_literal_global.447
- __block_literal_global.452
- __block_literal_global.457
- __block_literal_global.462
- __block_literal_global.467
- __block_literal_global.469
- __block_literal_global.480
- __block_literal_global.485
- __block_literal_global.794
- __block_literal_global.807
- __block_literal_global.825
- __block_literal_global.840
- __block_literal_global.85
- __block_literal_global.87
- __block_literal_global.96
- _classNSWorkspaceOpenConfiguration
- _getNSWorkspaceOpenConfigurationClass
- _initNSWorkspaceOpenConfiguration
- _kCFUserNotificationIconURLKey
- _kISImageDescriptorNotification
- _objc_msgSend$_finishedReset:completionHandler:
- _objc_msgSend$_iCloudDriveIconURL
- _objc_msgSend$_newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:error:errorDescription:itemIDString:
- _objc_msgSend$_newTelemetryEventWithError:
- _objc_msgSend$brc_errorItemIneligibleFromSyncForInode:
- _objc_msgSend$brc_iconTypeNameForUserNotification
- _objc_msgSend$brc_isNetworkUnreachableDueToCellularConstraintError
- _objc_msgSend$iconType
- _objc_msgSend$iconWithData:
- _objc_msgSend$imageDescriptorNamed:
- _objc_msgSend$initWithType:
- _objc_msgSend$newTelemetryEventInZoneWithMangledID:
- _objc_msgSend$newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:
- _objc_msgSend$newTelemetryEventInZoneWithMangledID:enhancedDrivePrivacyEnabled:fromError:errorDescription:itemIDString:
- _objc_msgSend$openApplicationAtURL:configuration:completionHandler:
- _objc_msgSend$openApplicationForURL:completionHandler:
- _objc_msgSend$prepareImageForDescriptor:
- _objc_msgSend$setIconType:
- _objc_msgSend$showJoinDialogForDocumentName:url:ownerDisplayName:ckContainer:isPublicShare:reply:
- brc_currentCachesDir.once
- brc_currentCachesDir.pathByPersonaID
- initNSWorkspaceOpenConfiguration.cold.1

```
