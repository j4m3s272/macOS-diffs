## iCloudDriveCore

> `/System/Library/PrivateFrameworks/iCloudDriveCore.framework/Versions/A/iCloudDriveCore`

```diff

-4257.80.8.0.0
-  __TEXT.__text: 0x36cc4c
-  __TEXT.__auth_stubs: 0x1a00
-  __TEXT.__objc_methlist: 0x1a5c4
-  __TEXT.__const: 0x4f8
-  __TEXT.__cstring: 0x7e3a6
-  __TEXT.__oslogstring: 0x3d323
-  __TEXT.__gcc_except_tab: 0x1ac24
-  __TEXT.__ustring: 0x88
-  __TEXT.__unwind_info: 0xa258
-  __TEXT.__objc_classname: 0x2b21
-  __TEXT.__objc_methname: 0x45005
-  __TEXT.__objc_methtype: 0x91f1
-  __TEXT.__objc_stubs: 0x2fa00
-  __DATA_CONST.__got: 0x1760
-  __DATA_CONST.__const: 0x1d68
-  __DATA_CONST.__objc_classlist: 0xa90
-  __DATA_CONST.__objc_catlist: 0xe0
-  __DATA_CONST.__objc_protolist: 0x270
+4479.101.1.0.0
+  __TEXT.__text: 0x35e88c
+  __TEXT.__auth_stubs: 0x19d0
+  __TEXT.__objc_methlist: 0x1ac20
+  __TEXT.__const: 0x4d8
+  __TEXT.__cstring: 0x7e78f
+  __TEXT.__oslogstring: 0x3c826
+  __TEXT.__gcc_except_tab: 0x1a4fc
+  __TEXT.__ustring: 0x36
+  __TEXT.__unwind_info: 0xa940
+  __TEXT.__objc_classname: 0x2abe
+  __TEXT.__objc_methname: 0x46260
+  __TEXT.__objc_methtype: 0x960f
+  __TEXT.__objc_stubs: 0x301e0
+  __DATA_CONST.__got: 0x1788
+  __DATA_CONST.__const: 0x1cf0
+  __DATA_CONST.__objc_classlist: 0xa68
+  __DATA_CONST.__objc_catlist: 0xd8
+  __DATA_CONST.__objc_protolist: 0x280
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe940
+  __DATA_CONST.__objc_selrefs: 0xec80
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x938
-  __DATA_CONST.__objc_arraydata: 0xf98
-  __AUTH_CONST.__auth_got: 0xd10
+  __DATA_CONST.__objc_superrefs: 0x908
+  __DATA_CONST.__objc_arraydata: 0xfb8
+  __AUTH_CONST.__auth_got: 0xcf8
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0xb4c0
-  __AUTH_CONST.__cfstring: 0x23220
-  __AUTH_CONST.__objc_const: 0x3d3f8
-  __AUTH_CONST.__objc_intobj: 0xbd0
-  __AUTH_CONST.__objc_arrayobj: 0x2b8
+  __AUTH_CONST.__const: 0xb3a0
+  __AUTH_CONST.__cfstring: 0x22fa0
+  __AUTH_CONST.__objc_const: 0x3d780
+  __AUTH_CONST.__objc_intobj: 0xbe8
+  __AUTH_CONST.__objc_arrayobj: 0x300
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x50
-  __AUTH.__objc_data: 0x2968
+  __AUTH.__objc_data: 0x2738
   __AUTH.__data: 0x38
-  __DATA.__objc_ivar: 0x1fc8
-  __DATA.__data: 0x2638
+  __DATA.__objc_ivar: 0x1f5c
+  __DATA.__data: 0x26f8
   __DATA.__bss: 0x258
-  __DATA_DIRTY.__objc_data: 0x4038
+  __DATA_DIRTY.__objc_data: 0x40d8
   __DATA_DIRTY.__data: 0xc8
-  __DATA_DIRTY.__bss: 0x418
+  __DATA_DIRTY.__bss: 0x410
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications
-  - /System/Library/PrivateFrameworks/AOSKit.framework/Versions/A/AOSKit
   - /System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount
   - /System/Library/PrivateFrameworks/ApplePushService.framework/Versions/A/ApplePushService
   - /System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit
   - /System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks
   - /System/Library/PrivateFrameworks/C2.framework/Versions/A/C2
-  - /System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
   - /System/Library/PrivateFrameworks/CloudDocs.framework/Versions/A/CloudDocs
   - /System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics

   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 5D1BB240-E032-3575-BBD5-9635D64B208A
-  Functions: 13921
-  Symbols:   30215
+  UUID: 1B550D21-D03D-34BA-83A3-4CAB6A39357E
+  Functions: 14064
+  Symbols:   30714
   CStrings:  0
 
Symbols:
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) newClientDBCachedStatementsCountEventWithValue:]
+ +[AppTelemetryTimeSeriesEvent(BRCAdditions) newDiskSpaceReclaimedBytes:]
+ +[BRCAccountSession _readTelemetryInfoFileAtPath:]
+ +[BRCAccountSession(BRCDatabaseManager) upgradeOfflineDB:serverTruth:session:error:].cold.2
+ +[BRCRFAEmailSettingHandler isEmailSettingEnabledWithSyncContext:reply:]
+ +[BRCRFAEmailSettingHandler isEmailSettingEnabledWithSyncContext:reply:].cold.1
+ +[BRCRFAEmailSettingHandler setEmailSettingEnabled:syncContext:reply:]
+ +[BRCRFAEmailSettingHandler setEmailSettingEnabled:syncContext:reply:].cold.1
+ +[BRCSyncUpOperation pcsChainItem:forZone:sessionContext:]
+ +[BRCSyncUpOperationBuilder _checkIfShouldDedicateOpToPCSChainingItem:fullyChainedParentIDs:]
+ +[BRCSyncUpOperationBuilder _checkIfShouldDedicateOpToPCSChainingItem:fullyChainedParentIDs:].cold.1
+ +[BRCSyncUpOperationBuilder checkIfShouldDedicateOpToPCSChainingItem:]
+ +[BRCUserDefaults _personaToUserDefaultsManager]
+ +[BRCUserDefaults _personaToUserDefaultsManager].cold.1
+ +[CKOperationGroup(BRAdditions) br_rsaEmailSettingRetrieve]
+ +[CKOperationGroup(BRAdditions) br_rsaEmailSettingUpdate]
+ +[CKOperationGroup(BRAdditions) br_syncUpForPCSChain]
+ -[BRCAccountSession _loadSyncEngine]
+ -[BRCAccountSession _loadSyncEngine].cold.1
+ -[BRCAccountSession _loadSyncEngine].cold.2
+ -[BRCAccountSession _recoverNamespaceAndContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]
+ -[BRCAccountSession _registerBackgroundSystemTasks]
+ -[BRCAccountSession _submitDelayedTelemetryEventIfNeeded:wait:withBlock:].cold.1
+ -[BRCAccountSession captureDBCorruptionInfoWithDescription:error:].cold.2
+ -[BRCAccountSession captureSessionOpenFailedInfoWithError:].cold.2
+ -[BRCAccountSession enableEnhancedDrivePrivacyForZone:ownerName:completionHandler:]
+ -[BRCAccountSession fileProviderItemIdentifierForItemIdentifierString:zoneName:ownerName:completionHandler:]
+ -[BRCAccountSession generateRequestIDForZone:ownerName:completionHandler:]
+ -[BRCAccountSession hasSyncedDownZoneSinceStartup:ownerName:completionHandler:]
+ -[BRCAccountSession invokePCSChainOnItem:zoneName:completionHandler:]
+ -[BRCAccountSession learnNewItemIdentifier:forItemIdentifier:zoneName:ownerName:completionHandler:]
+ -[BRCAccountSession locateItemWithIdentifier:zoneName:ownerName:completionHandler:]
+ -[BRCAccountSession recoverAndReportNamespaceAndContentPolicyWithCompletion:]
+ -[BRCAccountSession reportDBIntegrityIssueWithError:]
+ -[BRCAccountSession serverItemForItemIdentifier:]
+ -[BRCAccountSession serverItemForItemIdentifierString:zoneName:ownerName:]
+ -[BRCAccountSession serverItemWithParent:filename:zoneName:ownerName:]
+ -[BRCAccountSession shouldPCSChainItem:zoneName:completionHandler:]
+ -[BRCAccountSession syncEngine]
+ -[BRCAccountSession updatePCSStateForItemIdentifier:newState:zoneName:ownerName:completionHandler:]
+ -[BRCAccountSession uploadV2Enabled]
+ -[BRCAccountSession waitForSyncDownOfZone:ownerName:completionHandler:]
+ -[BRCAccountsManager _enumerateAccountHandlers:withoutAdoptingPersona:]
+ -[BRCAccountsManager enumerateAccountHandlersWithoutAdoptingPersona:]
+ -[BRCAnalyticsReporter _sendCachedStatementsCountTelemetryEvent]
+ -[BRCAppLibrary trashItemIDWithFacade:]
+ -[BRCClientZone _activateZoneActiveStateIfNeededWithOrigState:]
+ -[BRCClientZone _cancelAndWaitForRunningOperations:dispatchOnDbQueue:]
+ -[BRCClientZone _cancelAndWaitForRunningOperations:dispatchOnDbQueue:].cold.1
+ -[BRCClientZone _cancelAndWaitForRunningOperations:dispatchOnDbQueue:].cold.2
+ -[BRCClientZone _cancelAndWaitForRunningOperations:dispatchOnDbQueue:].cold.3
+ -[BRCClientZone _closeHandlersAndBarriersBlocks]
+ -[BRCClientZone _deferredPlistFromPlist:]
+ -[BRCClientZone _getPrivateClientZone]
+ -[BRCClientZone _hasAnyItemInZoneOtherThanDocumentsFolder]
+ -[BRCClientZone _initializeZoneActiveStateIfNeeded]
+ -[BRCClientZone _initializeZoneActiveStateIfNeeded].cold.1
+ -[BRCClientZone _initializeZoneActiveStateIfNeeded].cold.2
+ -[BRCClientZone _initializeZoneActiveStateIfNeeded].cold.3
+ -[BRCClientZone _invalidateZoneActiveStateIfNeeded]
+ -[BRCClientZone _invalidateZoneActiveStateIfNeeded].cold.1
+ -[BRCClientZone _invalidateZoneActiveStateIfNeeded].cold.2
+ -[BRCClientZone _invalidateZoneActiveStateIfNeeded].cold.3
+ -[BRCClientZone _isResetting]
+ -[BRCClientZone _memoryOptimizationEnabled]
+ -[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary].cold.1
+ -[BRCClientZone _sendZoneResetAnalyticsAndTTRForError:resetReason:alternativeError:]
+ -[BRCClientZone clearSyncStateBits:].cold.1
+ -[BRCClientZone createPCSChainOperationForItem:]
+ -[BRCClientZone plist].cold.1
+ -[BRCClientZone plist].cold.2
+ -[BRCClientZone postContainerStatusChangeNotificationForKey:value:]
+ -[BRCClientZone postContainerStatusChangeNotificationForKey:value:].cold.1
+ -[BRCClientZone resume].cold.4
+ -[BRCClientZone scheduleResetServerAndClientTruthsWithError:]
+ -[BRCClientZone scheduleResetServerAndClientTruthsWithError:completionHandler:]
+ -[BRCClientZone scheduleSyncUp].cold.1
+ -[BRCClientZone setSyncStateBits:].cold.3
+ -[BRCClientZone shouldPCSChainItem:completionHandler:]
+ -[BRCClientZone updateWithPlist:isDeferredPlist:]
+ -[BRCClientZone waitForSyncDownWithCompletionHandler:]
+ -[BRCClientZoneActiveState .cxx_destruct]
+ -[BRCClientZoneActiveState addToPlist:]
+ -[BRCClientZoneActiveState allItemsDidUploadTrackers]
+ -[BRCClientZoneActiveState allocateSyncUpRequestID]
+ -[BRCClientZoneActiveState appliedTombstoneRanks]
+ -[BRCClientZoneActiveState blockedOperationsOnInitialSync]
+ -[BRCClientZoneActiveState close]
+ -[BRCClientZoneActiveState currentSyncDownBarriers]
+ -[BRCClientZoneActiveState decreaseSyncUpBatchSizeAfterError]
+ -[BRCClientZoneActiveState description]
+ -[BRCClientZoneActiveState directoriesCreatedLastSyncUp]
+ -[BRCClientZoneActiveState downloadedBlockToPerformForItemID]
+ -[BRCClientZoneActiveState faultsLiveBarriers]
+ -[BRCClientZoneActiveState fetchAndClearSyncStateBits:]
+ -[BRCClientZoneActiveState fetchAndSetSyncStateBits:]
+ -[BRCClientZoneActiveState fetchParentOperations]
+ -[BRCClientZoneActiveState fetchRecentsOperation]
+ -[BRCClientZoneActiveState hasWorkDidUpdateObserver]
+ -[BRCClientZoneActiveState increaseSyncUpBatchSizeAfterSuccess]
+ -[BRCClientZoneActiveState initWithMangledID:]
+ -[BRCClientZoneActiveState invokeFetchRecentsOperation]
+ -[BRCClientZoneActiveState lastAttemptedSyncDownDate]
+ -[BRCClientZoneActiveState lastInsertedRank]
+ -[BRCClientZoneActiveState lastSyncDownDate]
+ -[BRCClientZoneActiveState lastSyncDownError]
+ -[BRCClientZoneActiveState lastSyncUpErrorWasOnChainedItem]
+ -[BRCClientZoneActiveState lastSyncUpError]
+ -[BRCClientZoneActiveState locateBlocksToPerformForRecordID]
+ -[BRCClientZoneActiveState locateRecordOperations]
+ -[BRCClientZoneActiveState locateRecordsOperationThrottle]
+ -[BRCClientZoneActiveState markRequestIDAcked]
+ -[BRCClientZoneActiveState nextIdleHandlers]
+ -[BRCClientZoneActiveState nextSyncDownBarriers]
+ -[BRCClientZoneActiveState onDiskBlockToPerformForItemID]
+ -[BRCClientZoneActiveState osNameRequiredToSync]
+ -[BRCClientZoneActiveState outOfBandSyncOperations]
+ -[BRCClientZoneActiveState recursiveListOperations]
+ -[BRCClientZoneActiveState requestID]
+ -[BRCClientZoneActiveState resetAfterAppUninstallTimer]
+ -[BRCClientZoneActiveState resetSyncBudgetAndThrottle]
+ -[BRCClientZoneActiveState resetTimer]
+ -[BRCClientZoneActiveState runningListOperations]
+ -[BRCClientZoneActiveState serverStitchingOperationThrottle]
+ -[BRCClientZoneActiveState setAllItemsDidUploadTrackers:]
+ -[BRCClientZoneActiveState setAppliedTombstoneRanks:]
+ -[BRCClientZoneActiveState setBlockedOperationsOnInitialSync:]
+ -[BRCClientZoneActiveState setCurrentSyncDownBarriers:]
+ -[BRCClientZoneActiveState setDirectoriesCreatedLastSyncUp:]
+ -[BRCClientZoneActiveState setDownloadedBlockToPerformForItemID:]
+ -[BRCClientZoneActiveState setFaultsLiveBarriers:]
+ -[BRCClientZoneActiveState setFetchParentOperations:]
+ -[BRCClientZoneActiveState setFetchRecentsOperation:]
+ -[BRCClientZoneActiveState setHasWorkDidUpdateObserver:]
+ -[BRCClientZoneActiveState setInvokeFetchRecentsOperation:]
+ -[BRCClientZoneActiveState setLastAttemptedSyncDownDate:]
+ -[BRCClientZoneActiveState setLastInsertedRank:]
+ -[BRCClientZoneActiveState setLastSyncDownDate:]
+ -[BRCClientZoneActiveState setLastSyncDownError:]
+ -[BRCClientZoneActiveState setLastSyncUpError:]
+ -[BRCClientZoneActiveState setLastSyncUpErrorWasOnChainedItem:]
+ -[BRCClientZoneActiveState setLocateBlocksToPerformForRecordID:]
+ -[BRCClientZoneActiveState setLocateRecordOperations:]
+ -[BRCClientZoneActiveState setLocateRecordsOperationThrottle:]
+ -[BRCClientZoneActiveState setNextIdleHandlers:]
+ -[BRCClientZoneActiveState setNextSyncDownBarriers:]
+ -[BRCClientZoneActiveState setOnDiskBlockToPerformForItemID:]
+ -[BRCClientZoneActiveState setOsNameRequiredToSync:]
+ -[BRCClientZoneActiveState setOutOfBandSyncOperations:]
+ -[BRCClientZoneActiveState setRecursiveListOperations:]
+ -[BRCClientZoneActiveState setRequestID:]
+ -[BRCClientZoneActiveState setResetAfterAppUninstallTimer:]
+ -[BRCClientZoneActiveState setResetTimer:]
+ -[BRCClientZoneActiveState setRunningListOperations:]
+ -[BRCClientZoneActiveState setServerStitchingOperationThrottle:]
+ -[BRCClientZoneActiveState setShouldShowiCloudDriveAppInstallationNotification:]
+ -[BRCClientZoneActiveState setSyncDeadlineSource:]
+ -[BRCClientZoneActiveState setSyncDeadlineSourceResumer:]
+ -[BRCClientZoneActiveState setSyncDownBlockToPerformForBookmarkData:]
+ -[BRCClientZoneActiveState setSyncDownBlockToPerformForItemID:]
+ -[BRCClientZoneActiveState setSyncDownCompletionHandlers:]
+ -[BRCClientZoneActiveState setSyncDownDependencies:]
+ -[BRCClientZoneActiveState setSyncDownGroup:]
+ -[BRCClientZoneActiveState setSyncDownOperation:]
+ -[BRCClientZoneActiveState setSyncDownThrottle:]
+ -[BRCClientZoneActiveState setSyncThrottles:]
+ -[BRCClientZoneActiveState setSyncUpBackoffRatio:]
+ -[BRCClientZoneActiveState setSyncUpBatchSizeMultiplier:]
+ -[BRCClientZoneActiveState setSyncUpBudget:]
+ -[BRCClientZoneActiveState setSyncUpOperation:]
+ -[BRCClientZoneActiveState setSyncUpRetryAfter:]
+ -[BRCClientZoneActiveState setSyncUpThrottle:]
+ -[BRCClientZoneActiveState setTaskTracker:]
+ -[BRCClientZoneActiveState shouldShowiCloudDriveAppInstallationNotification]
+ -[BRCClientZoneActiveState syncDeadlineSourceResumer]
+ -[BRCClientZoneActiveState syncDeadlineSource]
+ -[BRCClientZoneActiveState syncDownBlockToPerformForBookmarkData]
+ -[BRCClientZoneActiveState syncDownBlockToPerformForItemID]
+ -[BRCClientZoneActiveState syncDownCompletionHandlers]
+ -[BRCClientZoneActiveState syncDownDependencies]
+ -[BRCClientZoneActiveState syncDownGroup]
+ -[BRCClientZoneActiveState syncDownOperation]
+ -[BRCClientZoneActiveState syncDownThrottle]
+ -[BRCClientZoneActiveState syncState]
+ -[BRCClientZoneActiveState syncThrottles]
+ -[BRCClientZoneActiveState syncUpBackoffRatio]
+ -[BRCClientZoneActiveState syncUpBatchSizeMultiplier]
+ -[BRCClientZoneActiveState syncUpBatchSize]
+ -[BRCClientZoneActiveState syncUpBudget]
+ -[BRCClientZoneActiveState syncUpOperation]
+ -[BRCClientZoneActiveState syncUpRetryAfter]
+ -[BRCClientZoneActiveState syncUpThrottle]
+ -[BRCClientZoneActiveState taskTracker]
+ -[BRCClientZoneActiveState updateFromPlist:]
+ -[BRCClientZoneActiveState updateFromPlist:].cold.1
+ -[BRCDaemon setUpSandbox].cold.1
+ -[BRCDatabaseFacade fetchRootItemIDAboveItemID:zoneRowID:serverTruth:itemState:depth:itemType:]
+ -[BRCDatabaseFacade fetchShareRootItemIDWithSharedChildItemID:zoneRowID:serverTruth:]
+ -[BRCDatabaseFacade serverItemFromClientRowID:itemBuilder:]
+ -[BRCDirectoryItem _performDatabaseIntegrityCheckIfNeededAfterDeleteWithDB:]
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:]
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.1
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.2
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.3
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.4
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.5
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.6
+ -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:].cold.7
+ -[BRCDiskSpaceReclaimer _downloadGroupContainerStageSize]
+ -[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]
+ -[BRCDiskSpaceReclaimer resume]
+ -[BRCFSUploader _rescheduleUploadJobsPendingState:].cold.3
+ -[BRCFetchRecordSubResourcesOperation finishWithResult:error:].cold.5
+ -[BRCFileProviderDaemonUtils _initWithSyncBubble:]
+ -[BRCFileProvidingRequestOperation initWithDocumentItem:sessionContext:downloadTrackersManager:]
+ -[BRCFileProvidingRequestOperation initWithDocumentItem:sessionContext:downloadTrackersManager:].cold.1
+ -[BRCFileProvidingRequestOperation initWithDocumentItem:sessionContext:downloadTrackersManager:etagIfLoser:stageFileName:options:]
+ -[BRCFileUnlinker _moveOldUnlinkDir]
+ -[BRCFileUnlinker init]
+ -[BRCFileUnlinker init].cold.1
+ -[BRCFileUnlinker resumeWithTapToRadarManager:]
+ -[BRCFileUnlinker resumeWithTapToRadarManager:].cold.1
+ -[BRCLocalItem _performDatabaseIntegrityCheckIfNeededWithDB:]
+ -[BRCLocalItem _performDatabaseIntegrityCheckIfNeededWithDB:].cold.1
+ -[BRCLocalItem _performDatabaseIntegrityCheckIfNeededWithDB:].cold.2
+ -[BRCLocalItem syncEngineMarkForceIdleWithVersion:]
+ -[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:completion:]
+ -[BRCMigrationQueryOperation _updatedContinuationCursor:fetchedRecords:alreadyOnServerTruth:reply:]
+ -[BRCNotification initWithFileProviderItem:appLibraryID:]
+ -[BRCPQLConnection flushWithoutPersonaCheck]
+ -[BRCProgress brc_publish].cold.1
+ -[BRCProgress brc_unpublish].cold.1
+ -[BRCProgress group]
+ -[BRCProgress initUploadProgressForDocument:totalUnitCount:completedUnitCount:]
+ -[BRCProgress initWithUploadProgress:]
+ -[BRCProgress initWithUploadProgress:].cold.1
+ -[BRCProgress init]
+ -[BRCProgress session]
+ -[BRCQueryItemUtil contentAndNamespacePolicyForItemInfo:sessionContext:contentPolicy:namespacePolicy:]
+ -[BRCQueryItemUtil contentAndNamespacePolicyForRootContainerWithSessionContext:contentPolicy:namespacePolicy:]
+ -[BRCServerChangeState lastResetDate]
+ -[BRCServerChangeState lastResetReason]
+ -[BRCServerChangeState setLastResetDate:]
+ -[BRCServerChangeState setLastResetReason:]
+ -[BRCServerItem _computeIsTrashed]
+ -[BRCServerItem _initWithItemID:ownerKey:sideCarCKInfo:st:latestVersion:serverMetrics:serverZone:clientZone:session:sharingOptions:pcsChainState:]
+ -[BRCServerItem appLibrary]
+ -[BRCServerItem appLibrary].cold.1
+ -[BRCServerItem childItemCount]
+ -[BRCServerItem contentETag]
+ -[BRCServerItem contentExtendedAttributesSignature]
+ -[BRCServerItem contentSignature]
+ -[BRCServerItem creationTime]
+ -[BRCServerItem favoriteRank]
+ -[BRCServerItem fileName]
+ -[BRCServerItem fileSystemMode]
+ -[BRCServerItem finderTagData]
+ -[BRCServerItem hasUnresolvedConflicts]
+ -[BRCServerItem isSharedByCurrentUser]
+ -[BRCServerItem isTrashed]
+ -[BRCServerItem isTrashed].cold.1
+ -[BRCServerItem itemIdentifierString]
+ -[BRCServerItem itemType]
+ -[BRCServerItem itemType].cold.1
+ -[BRCServerItem lastModifiedTime]
+ -[BRCServerItem lastUsedTime]
+ -[BRCServerItem parentItemIdentifier]
+ -[BRCServerItem parentZoneETag]
+ -[BRCServerItem sideCarETag]
+ -[BRCServerItem size]
+ -[BRCServerItem structuralExtendedAttributesSignature]
+ -[BRCServerItem structureETag]
+ -[BRCServerItem symlinkTargetPath]
+ -[BRCServerItem zoneName]
+ -[BRCServerItem zoneOwnerName]
+ -[BRCServerZone recordResetWithReason:]
+ -[BRCSharedServerItem appLibrary]
+ -[BRCSharedServerItem appLibrary].cold.1
+ -[BRCSharedServerItem topLevelSharedItemID]
+ -[BRCSharingAcceptFlowOperation _getBundleURLAndEntitlementsForBundle:bundleURL:entitlements:error:]
+ -[BRCSharingAcceptFlowOperation initWithShareMetadata:sessionContext:userNotifier:userActionsNavigator:]
+ -[BRCStageRegistry _garbageCollectSpace]
+ -[BRCStageRegistry _purgeSpaceUnderQueue]
+ -[BRCStageRegistry garbageCollectSpace]
+ -[BRCStageRegistry garbageCollectSpace].cold.1
+ -[BRCStageRegistry purgeGraveyardSpace]
+ -[BRCStageRegistry purgeGraveyardSpace].cold.1
+ -[BRCStageRegistry purgeSpace]
+ -[BRCStageRegistry workDirectoryForSyncEngine]
+ -[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:]
+ -[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:].cold.1
+ -[BRCSyncContext _nillifyMembers]
+ -[BRCSyncContext _setupCKContainerIfNeeded]
+ -[BRCSyncContext _setupCKContainerIfNeeded].cold.1
+ -[BRCSyncContext _setupDownloadStreamsIfNeeded]
+ -[BRCSyncContext _setupOperationQueuesIfNeeded]
+ -[BRCSyncContext _setupUploadStreamIfNeeded]
+ -[BRCSyncContext addOperation:allowsCellularAccess:]
+ -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:].cold.1
+ -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:].cold.2
+ -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:].cold.3
+ -[BRCSyncContext reclaimMemoryIfPossible]
+ -[BRCSyncContext reclaimMemoryIfPossible].cold.1
+ -[BRCSyncContextProvider dealloc]
+ -[BRCSyncContextProvider reclaimMemory]
+ -[BRCSyncUpOperation _clearErrorForRecord:inZone:]
+ -[BRCSyncUpOperation _localItemFromRecord:inZone:validateSyncUpState:]
+ -[BRCSyncUpOperation _localItemFromRecord:inZone:validateSyncUpState:].cold.1
+ -[BRCSystemResourcesManager _initReclaimMemory]
+ -[BRCSystemResourcesManager _initReclaimMemory].cold.1
+ -[BRCSystemResourcesManager _invalidateReclaimMemory]
+ -[BRCSystemResourcesManager _reclaimMemoryFromObserversDueToMemoryPressure:]
+ -[BRCSystemResourcesManager _reclaimMemoryFromObserversDueToMemoryPressure:].cold.1
+ -[BRCSystemResourcesManager addReclaimMemoryObserver:]
+ -[BRCSystemResourcesManager removeReclaimMemoryObserver:]
+ -[BRCUserDefaults _cacheValueLocally:forKey:]
+ -[BRCUserDefaults _checkLocalCacheForKey:inherit:validateWithBlock:]
+ -[BRCUserDefaults _checkLocalNSUserDefaultsForKey:validateWithBlock:]
+ -[BRCUserDefaults _checkServerOverrideForKey:validateWithBlock:]
+ -[BRCUserDefaults _handleGlobalFallbackForKey:validateWithBlock:]
+ -[BRCUserDefaults _handleGlobalFallbackForKey:validateWithBlock:].cold.1
+ -[BRCUserDefaults clientZoneMemoryOptimizationEnabled]
+ -[BRCUserDefaults dbFixupNamespaceAndContentPolicyRecoverAfterTimeInterval]
+ -[BRCUserDefaults dbIntegrityCheckParentItemReferences]
+ -[BRCUserDefaults diskSpaceReclaimedThresholdForSendingTelemetry]
+ -[BRCUserDefaults fpfsNamespacePolicyEnabled]
+ -[BRCUserDefaults graveyardAgeDelta]
+ -[BRCUserDefaults ignoredInternalCloudDocsErrorCodesForABCInReset]
+ -[BRCUserDefaults initAsGlobalWithServerConfiguration:localNSUserDefaultsDict:]
+ -[BRCUserDefaults initWithServerConfiguration:globalUserDefaults:localNSUserDefaultsDict:clientZoneIdentifier:]
+ -[BRCUserDefaults memoryReclaimerBGSystemTaskConfig]
+ -[BRCUserDefaults memoryReclaimerBGSystemTaskEnabled]
+ -[BRCUserDefaults periodicCacheDeleteBGSystemTaskConfig]
+ -[BRCUserDefaults skipEvictUploadedItemsForUninstalledAppLibraries]
+ -[BRCUserDefaults syncContextIdleTimeBeforeMemoryReclaim]
+ -[BRCUserDefaultsManager _prepopulateLocalNSUserDefaults]
+ -[BRCUserDefaultsManager defaultsForIdentifier:].cold.3
+ -[BRCXPCRegularIPCsClient backupDatabaseWithURLWrapper:doNotObfuscate:reply:]
+ -[BRCXPCRegularIPCsClient computePurgeableSpaceWithReply:]
+ -[BRCXPCRegularIPCsClient handleUserNotificationResponse:reply:]
+ -[BRCXPCRegularIPCsClient isAccountCZM:]
+ -[BRCXPCRegularIPCsClient isRFAEmailSettingEnabledWithReply:]
+ -[BRCXPCRegularIPCsClient reclaimDiskSpaceWithReply:]
+ -[BRCXPCRegularIPCsClient setRFAEmailSettingEnabled:reply:]
+ -[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:].cold.1
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:].cold.1
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:].cold.2
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) getFPItemIDsForCKRecordIDs:reply:]
+ -[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]
+ -[BRFieldStructureSignature StringAsFormatVersion:]
+ -[BRFieldStructureSignature formatVersionAsString:]
+ -[BRFieldStructureSignature formatVersion]
+ -[BRFieldStructureSignature hasFormatVersion]
+ -[BRFieldStructureSignature hasParentZoneEtag]
+ -[BRFieldStructureSignature hasSideCarEtag]
+ -[BRFieldStructureSignature parentZoneEtag]
+ -[BRFieldStructureSignature setFormatVersion:]
+ -[BRFieldStructureSignature setHasFormatVersion:]
+ -[BRFieldStructureSignature setParentZoneEtag:]
+ -[BRFieldStructureSignature setSideCarEtag:]
+ -[BRFieldStructureSignature sideCarEtag]
+ -[BRFieldXattrBlob(FPFSAdditions) extendedAttributesDictionary]
+ -[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]
+ -[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:]
+ GCC_except_table107
+ GCC_except_table132
+ GCC_except_table142
+ GCC_except_table144
+ GCC_except_table147
+ GCC_except_table162
+ GCC_except_table172
+ GCC_except_table190
+ GCC_except_table196
+ GCC_except_table197
+ GCC_except_table205
+ GCC_except_table207
+ GCC_except_table209
+ GCC_except_table210
+ GCC_except_table215
+ GCC_except_table224
+ GCC_except_table225
+ GCC_except_table227
+ GCC_except_table228
+ GCC_except_table229
+ GCC_except_table232
+ GCC_except_table237
+ GCC_except_table242
+ GCC_except_table244
+ GCC_except_table247
+ GCC_except_table252
+ GCC_except_table254
+ GCC_except_table258
+ GCC_except_table262
+ GCC_except_table263
+ GCC_except_table267
+ GCC_except_table271
+ GCC_except_table275
+ GCC_except_table277
+ GCC_except_table279
+ GCC_except_table282
+ GCC_except_table286
+ GCC_except_table288
+ GCC_except_table292
+ GCC_except_table293
+ GCC_except_table294
+ GCC_except_table300
+ GCC_except_table301
+ GCC_except_table309
+ GCC_except_table311
+ GCC_except_table315
+ GCC_except_table319
+ GCC_except_table321
+ GCC_except_table326
+ GCC_except_table331
+ GCC_except_table340
+ GCC_except_table346
+ GCC_except_table350
+ GCC_except_table353
+ GCC_except_table361
+ GCC_except_table363
+ GCC_except_table370
+ GCC_except_table371
+ GCC_except_table395
+ GCC_except_table402
+ GCC_except_table404
+ GCC_except_table406
+ GCC_except_table413
+ GCC_except_table418
+ GCC_except_table419
+ GCC_except_table423
+ GCC_except_table424
+ GCC_except_table429
+ GCC_except_table432
+ GCC_except_table433
+ GCC_except_table437
+ GCC_except_table439
+ GCC_except_table441
+ GCC_except_table447
+ GCC_except_table451
+ GCC_except_table453
+ GCC_except_table460
+ GCC_except_table467
+ GCC_except_table470
+ GCC_except_table473
+ GCC_except_table476
+ GCC_except_table479
+ GCC_except_table485
+ GCC_except_table488
+ GCC_except_table492
+ GCC_except_table501
+ GCC_except_table503
+ GCC_except_table506
+ GCC_except_table509
+ GCC_except_table521
+ GCC_except_table523
+ GCC_except_table525
+ GCC_except_table528
+ GCC_except_table532
+ GCC_except_table533
+ GCC_except_table534
+ GCC_except_table535
+ GCC_except_table550
+ GCC_except_table563
+ GCC_except_table592
+ GCC_except_table599
+ GCC_except_table607
+ GCC_except_table89
+ OBJC_IVAR_$_BRCAccountSession._syncEngine
+ OBJC_IVAR_$_BRCAppLibrary._trashItemID
+ OBJC_IVAR_$_BRCClientZone._deferredPlist
+ OBJC_IVAR_$_BRCClientZone._zoneActiveState
+ OBJC_IVAR_$_BRCClientZoneActiveState._allItemsDidUploadTrackers
+ OBJC_IVAR_$_BRCClientZoneActiveState._appliedTombstoneRanks
+ OBJC_IVAR_$_BRCClientZoneActiveState._blockedOperationsOnInitialSync
+ OBJC_IVAR_$_BRCClientZoneActiveState._currentSyncDownBarriers
+ OBJC_IVAR_$_BRCClientZoneActiveState._directoriesCreatedLastSyncUp
+ OBJC_IVAR_$_BRCClientZoneActiveState._downloadedBlockToPerformForItemID
+ OBJC_IVAR_$_BRCClientZoneActiveState._faultsLiveBarriers
+ OBJC_IVAR_$_BRCClientZoneActiveState._fetchParentOperations
+ OBJC_IVAR_$_BRCClientZoneActiveState._fetchRecentsOperation
+ OBJC_IVAR_$_BRCClientZoneActiveState._hasWorkDidUpdateObserver
+ OBJC_IVAR_$_BRCClientZoneActiveState._invokeFetchRecentsOperation
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastAttemptedSyncDownDate
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastInsertedRank
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastSyncDownDate
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastSyncDownError
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastSyncUpError
+ OBJC_IVAR_$_BRCClientZoneActiveState._lastSyncUpErrorWasOnChainedItem
+ OBJC_IVAR_$_BRCClientZoneActiveState._locateBlocksToPerformForRecordID
+ OBJC_IVAR_$_BRCClientZoneActiveState._locateRecordOperations
+ OBJC_IVAR_$_BRCClientZoneActiveState._locateRecordsOperationThrottle
+ OBJC_IVAR_$_BRCClientZoneActiveState._mangledID
+ OBJC_IVAR_$_BRCClientZoneActiveState._nextIdleHandlers
+ OBJC_IVAR_$_BRCClientZoneActiveState._nextSyncDownBarriers
+ OBJC_IVAR_$_BRCClientZoneActiveState._onDiskBlockToPerformForItemID
+ OBJC_IVAR_$_BRCClientZoneActiveState._osNameRequiredToSync
+ OBJC_IVAR_$_BRCClientZoneActiveState._outOfBandSyncOperations
+ OBJC_IVAR_$_BRCClientZoneActiveState._recursiveListOperations
+ OBJC_IVAR_$_BRCClientZoneActiveState._requestID
+ OBJC_IVAR_$_BRCClientZoneActiveState._resetAfterAppUninstallTimer
+ OBJC_IVAR_$_BRCClientZoneActiveState._resetTimer
+ OBJC_IVAR_$_BRCClientZoneActiveState._runningListOperations
+ OBJC_IVAR_$_BRCClientZoneActiveState._serverStitchingOperationThrottle
+ OBJC_IVAR_$_BRCClientZoneActiveState._shouldShowiCloudDriveAppInstallationNotification
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDeadlineSource
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDeadlineSourceResumer
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownBlockToPerformForBookmarkData
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownBlockToPerformForItemID
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownCompletionHandlers
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownDependencies
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownGroup
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownOperation
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncDownThrottle
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncState
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncThrottles
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpBackoffRatio
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpBatchSizeMultiplier
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpBudget
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpOperation
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpRetryAfter
+ OBJC_IVAR_$_BRCClientZoneActiveState._syncUpThrottle
+ OBJC_IVAR_$_BRCClientZoneActiveState._taskTracker
+ OBJC_IVAR_$_BRCFileUnlinker._internalDaemonContainerError
+ OBJC_IVAR_$_BRCServerChangeState._lastResetDate
+ OBJC_IVAR_$_BRCServerChangeState._lastResetReason
+ OBJC_IVAR_$_BRCServerItem._isTrashed
+ OBJC_IVAR_$_BRCSyncContext._activeOperationAdds
+ OBJC_IVAR_$_BRCSyncContext._lastActivityDate
+ OBJC_IVAR_$_BRCSystemResourcesManager._reclaimMemoryObservers
+ OBJC_IVAR_$_BRCUserDefaults._localNSUserDefaultsDict
+ OBJC_IVAR_$_BRCUserDefaultsManager._localNSUserDefaultsDict
+ OBJC_IVAR_$_BRFieldStructureSignature._formatVersion
+ OBJC_IVAR_$_BRFieldStructureSignature._has
+ OBJC_IVAR_$_BRFieldStructureSignature._parentZoneEtag
+ OBJC_IVAR_$_BRFieldStructureSignature._sideCarEtag
+ OBJC_IVAR_$_BRQueryItem._namespacePolicy
+ OBJC_IVAR_$_BRQueryItem._userInfo
+ _BRContainerDidChangeStatusDistributedNotification
+ _BRContainerIDKey
+ _BREntitlementRFAEmailSetting
+ _BREntitlementRFANotificationHandling
+ _NSFileModificationDate
+ _OBJC_CLASS_$_BRCClientZoneActiveState
+ _OBJC_CLASS_$_BRCRFAEmailSettingHandler
+ _OBJC_CLASS_$_BRContainersMonitor
+ _OBJC_CLASS_$_NSLock
+ _OBJC_METACLASS_$_BRCClientZoneActiveState
+ _OBJC_METACLASS_$_BRCRFAEmailSettingHandler
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.77
+ __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.77.cold.1
+ __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.255
+ __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.255.cold.1
+ __105-[BRCXPCRegularIPCsClient(FPFSAdditions) capabilityWhenTryingToReparentItemIdentifier:toNewParent:reply:]_block_invoke.202
+ __106-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:completion:]_block_invoke.65
+ __106-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:completion:]_block_invoke.67
+ __107-[BRCXPCRegularIPCsClient(FPFSAdditions) getPublishedURLForItemIdentifier:forStreaming:requestedTTL:reply:]_block_invoke.214
+ __107-[BRCXPCRegularIPCsClient(FPFSAdditions) getPublishedURLForItemIdentifier:forStreaming:requestedTTL:reply:]_block_invoke.214.cold.1
+ __108-[BRCXPCRegularIPCsClient(FPFSAdditions) _fetchLatestContentRevisionAndSharingStateForItemIdentifier:reply:]_block_invoke.230
+ __109-[BRCXPCRegularIPCsClient startOperation:toProcessSubitemsWithItemID:maxSubsharesFailures:processType:reply:]_block_invoke.774
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.138
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.138.cold.1
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.138.cold.2
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.142
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.142.cold.1
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.143
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.143.cold.1
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.145
+ __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.145.cold.1
+ __110-[BRCXPCRegularIPCsClient(FPFSAdditions) setiWorkPublishingInfoForItemIdentifier:isForPublish:readonly:reply:]_block_invoke.219
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.146
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.146.cold.1
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.150
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.150.cold.1
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.151
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.152
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke.164
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke_2.153
+ __113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke_2.cold.1
+ __115+[BRCServerChangesApplyUtil handleApplyChangesForUnliveServerItem:isDeleteOfShareRoot:rank:scheduler:zone:session:]_block_invoke.35
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.103
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.103.cold.1
+ __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.105
+ __123-[BRCXPCRegularIPCsClient(FPFSAdditions) _refreshLatestRevisionAndSharingStateForItemIdentifier:retryOnApplyFailure:reply:]_block_invoke.224
+ __125-[BRCXPCRegularIPCsClient(FPFSAdditions) uploadItemIdentifier:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.292
+ __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.191
+ __132-[BRCAccountSession _recoverNamespaceAndContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.308
+ __132-[BRCAccountSession _recoverNamespaceAndContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.cold.1
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke.167
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke.168
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke.170
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke.174
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke_2.169
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke_2.171
+ __138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke_2.cold.1
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.52
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.56
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.60
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.1
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.2
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.3
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.4
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.67
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.73
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.73.cold.1
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.75
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.75.cold.1
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.76
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke.83
+ __143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke_2.77
+ __148-[BRCServerZone didSyncDownRequestID:serverChangeToken:editedRecords:deletedRecordIDs:deletedShareRecordIDs:allocRankZones:caughtUp:pendingChanges:]_block_invoke.266
+ __18-[BRCDaemon start]_block_invoke.64
+ __23-[BRCDaemon selfCheck:]_block_invoke.115
+ __25-[BRCFSUploader schedule]_block_invoke.161
+ __26-[BRCAccountSession close]_block_invoke.442
+ __26-[BRCStageRegistry resume]_block_invoke.200
+ __27-[BRCClientZone _startSync]_block_invoke.492
+ __27-[BRCClientZone _startSync]_block_invoke.496
+ __27-[BRCClientZone _startSync]_block_invoke.496.cold.1
+ __27-[BRCClientZone _startSync]_block_invoke.496.cold.2
+ __30-[BRCNotificationPipe __flush]_block_invoke.148
+ __30-[BRCNotificationPipe __flush]_block_invoke.149
+ __31-[BRCDiskSpaceReclaimer resume]_block_invoke.cold.1
+ __34-[BRCAccountsManager loadAccounts]_block_invoke.37.cold.1
+ __34-[BRCAccountsManager loadAccounts]_block_invoke.38
+ __34-[BRCAccountsManager loadAccounts]_block_invoke.44
+ __37-[BRCAccountSession destroyLocalData]_block_invoke.476
+ __37-[BRCAccountSession destroyLocalData]_block_invoke.476.cold.1
+ __37-[BRCServerZone forceMoveToCloudDocs]_block_invoke.293
+ __38-[BRCAccountSession resumeIfNecessary]_block_invoke.423
+ __39-[BRCClientZone addSyncDownDependency:]_block_invoke.487
+ __39-[BRCClientZone addSyncDownDependency:]_block_invoke.487.cold.1
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.538
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.541
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.541.cold.1
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.541.cold.2
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.541.cold.3
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.541.cold.4
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.547
+ __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.547.cold.1
+ __39-[BRCServerZone collectTombstoneRanks:]_block_invoke.279
+ __39-[BRCXPCClient _setupAppLibrary:error:]_block_invoke.96
+ __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.125
+ __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.125.cold.1
+ __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.129
+ __40-[BRCDaemon networkReachabilityChanged:]_block_invoke_2.130
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.384
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.389
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.390
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.394
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.394.cold.1
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.394.cold.2
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.395
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.398
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.398.cold.1
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.410
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.414
+ __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke_2.402
+ __41-[BRCSyncContext reclaimMemoryIfPossible]_block_invoke_2.cold.1
+ __42-[BRCAppLibrary _activateState:origState:]_block_invoke.36
+ __42-[BRCClientZone removeSyncDownDependency:]_block_invoke.cold.1
+ __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.290
+ __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.290.cold.1
+ __43-[BRCStageRegistry _removeUnusedXattrBlobs]_block_invoke.169
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke.642
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_2.643
+ __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_3.644
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.480
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.480.cold.1
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.480.cold.2
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.480.cold.3
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.480.cold.4
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.487
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.487.cold.1
+ __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.490
+ __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.519
+ __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.519.cold.1
+ __45-[BRCXPCRegularIPCsClient getContainersByID:]_block_invoke.353
+ __45-[BRCXPCRegularIPCsClient getContainersByID:]_block_invoke.353.cold.1
+ __46-[BRCDirectoryItem _deleteFromDB:keepAliases:]_block_invoke.121
+ __46-[BRCFSUploader rescheduleJobsPendingCellular]_block_invoke.116
+ __46-[BRCStageRegistry cleanupStagedUploadWithID:]_block_invoke.cold.1
+ __46-[BRCXPCRegularIPCsClient getSyncState:reply:]_block_invoke.510
+ __46-[BRCXPCRegularIPCsClient resetBudgets:reply:]_block_invoke.366
+ __47-[BRCClientZone _crossZoneMoveDocumentsToZone:]_block_invoke.608
+ __47-[BRCNotificationPipe processUpdates:withRank:]_block_invoke.145
+ __47-[BRCSyncContext _setupDownloadStreamsIfNeeded]_block_invoke.51
+ __47-[BRCSyncContext _setupDownloadStreamsIfNeeded]_block_invoke.55
+ __47-[BRCSystemResourcesManager _initReclaimMemory]_block_invoke.37
+ __47-[BRCSystemResourcesManager _initReclaimMemory]_block_invoke_3.cold.1
+ __48-[BRCAccountSession openWithError:pushWorkloop:]_block_invoke.239
+ __48-[BRCAccountSession openWithError:pushWorkloop:]_block_invoke.243
+ __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.100
+ __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.100.cold.1
+ __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.108
+ __48-[BRCDiskSpaceReclaimer initWithAccountSession:]_block_invoke.2
+ __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.799
+ __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.799.cold.1
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.549
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.551
+ __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke_2.552
+ __49-[BRCAccountSession serverItemForItemIdentifier:]_block_invoke.595
+ __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.660
+ __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.661
+ __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.662
+ __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.667
+ __49-[BRCStageRegistry removeDatabaseObjectsForZone:]_block_invoke.165
+ __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.516
+ __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.520
+ __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.578
+ __50-[BRCServerZone _updateParticipantsTableForShare:]_block_invoke.197
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.358
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.358.cold.1
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.358.cold.2
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.358.cold.3
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.358.cold.4
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.362
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.368
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.368.cold.1
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.368.cold.2
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.368.cold.3
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.368.cold.4
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.375
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.375.cold.1
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.375.cold.2
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.375.cold.3
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.375.cold.4
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.379
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.cold.1
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.cold.2
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.cold.3
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke.cold.4
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke_2.359
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke_2.369
+ __51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke_2.376
+ __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.424
+ __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.425
+ __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.426
+ __51-[BRCFSUploader _scheduleQuotaFetchForDefaultOwner]_block_invoke.296
+ __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.247
+ __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.256
+ __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.259
+ __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke_2.261
+ __53-[BRCStageRegistry _garbageCollectDeltaSyncDatabases]_block_invoke.155
+ __53-[BRCXPCRegularIPCsClient currentNotifRankWithReply:]_block_invoke.580
+ __54-[BRCClientZone waitForSyncDownWithCompletionHandler:]_block_invoke.cold.1
+ __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.189.cold.1
+ __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.190
+ __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.190.cold.1
+ __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.191
+ __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.191.cold.1
+ __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.94
+ __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.94.cold.1
+ __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.94.cold.2
+ __54-[BRCXPCRegularIPCsClient forceSyncContainerID:reply:]_block_invoke.463
+ __54-[BRCXPCRegularIPCsClient forceSyncContainerID:reply:]_block_invoke.464
+ __54-[BRCXPCRegularIPCsClient getContainersNeedingUpload:]_block_invoke.499
+ __54-[BRCXPCRegularIPCsClient getContainersNeedingUpload:]_block_invoke.502
+ __54-[BRCXPCRegularIPCsClient userVerifiedTermsWithReply:]_block_invoke.496
+ __54-[BRCXPCRegularIPCsClient userVerifiedTermsWithReply:]_block_invoke.496.cold.1
+ __54-[BRCXPCRegularIPCsClient zoneNameForContainer:reply:]_block_invoke.446
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.16
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.16.cold.1
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.16.cold.2
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.16.cold.3
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.16.cold.4
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.30.cold.1
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.30.cold.2
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.30.cold.3
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.30.cold.4
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.30.cold.5
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.31
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.37.cold.1
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.37.cold.2
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.37.cold.3
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.37.cold.4
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.37.cold.5
+ __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.38
+ __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.878
+ __56-[BRCClientZone(BRCZoneReset) _reset:completionHandler:]_block_invoke.20
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.22
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.23
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.26
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.1
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.2
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.3
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.4
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.5
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.6
+ __56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke.cold.7
+ __56-[BRCXPCRegularIPCsClient dumpCoordinationInfoTo:reply:]_block_invoke.412
+ __56-[BRCXPCRegularIPCsClient dumpCoordinationInfoTo:reply:]_block_invoke.415
+ __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.804
+ __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.804.cold.1
+ __56-[BRCXPCRegularIPCsClient presyncContainerWithID:reply:]_block_invoke.307
+ __56-[BRCXPCRegularIPCsClient updateContainerMetadataForID:]_block_invoke.313
+ __56-[BRCXPCRegularIPCsClient updateContainerMetadataForID:]_block_invoke.316
+ __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.756
+ __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.756.cold.1
+ __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.756.cold.2
+ __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.757
+ __57-[BRCFSUploader _computeRecordForJobID:item:syncContext:]_block_invoke.190
+ __57-[BRCXPCRegularIPCsClient printStatus:containerID:reply:]_block_invoke.378
+ __57-[BRCXPCRegularIPCsClient printStatus:containerID:reply:]_block_invoke.381
+ __58-[BRCAccountSession getOrCreateSharedZones:shareAcceptOp:]_block_invoke.530
+ __58-[BRCFetchRecordSubResourcesOperation _scheduleXattrFetch]_block_invoke.49
+ __58-[BRCFetchRecordSubResourcesOperation _scheduleXattrFetch]_block_invoke.49.cold.1
+ __58-[BRCXPCRegularIPCsClient computePurgeableSpaceWithReply:]_block_invoke.466
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.540
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.540.cold.1
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.547
+ __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.550
+ __58-[BRCXPCRegularIPCsClient resumeSyncConsistencyWithReply:]_block_invoke.475
+ __58-[BRCXPCRegularIPCsClient resumeSyncConsistencyWithReply:]_block_invoke.476
+ __58-[BRCXPCRegularIPCsClient updateAccountDisplayName:reply:]_block_invoke.494
+ __58-[BRCXPCRegularIPCsClient updateAccountDisplayName:reply:]_block_invoke.494.cold.1
+ __59-[BRCClientZone _dumpItemsToContext:includeAllItems:error:]_block_invoke.856
+ __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.744
+ __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.744.cold.1
+ __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.748
+ __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke_2.749
+ __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.36
+ __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.36.cold.1
+ __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.38
+ __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.371
+ __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.371.cold.1
+ __59-[BRCXPCRegularIPCsClient setRFAEmailSettingEnabled:reply:]_block_invoke.390
+ __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.537
+ __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.538
+ __60-[BRCFetchRecordSubResourcesOperation _prepareToSaveRecords]_block_invoke.58
+ __60-[BRCFetchRecordSubResourcesOperation _prepareToSaveRecords]_block_invoke.61
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.1
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.2
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.3
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.4
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.5
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.6
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.176.cold.7
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.186
+ __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.192
+ __60-[BRCSharingAcceptFlowOperation _showSharingJoinDialog_step]_block_invoke.146
+ __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.733
+ __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.733.cold.1
+ __61-[BRCAccountSession _saltPartiallySaltedItemsWithSystemTask:]_block_invoke.270
+ __61-[BRCAccountSession _saltPartiallySaltedItemsWithSystemTask:]_block_invoke.273
+ __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.551
+ __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.551.cold.1
+ __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.551.cold.2
+ __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.555
+ __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.559
+ __61-[BRCSharingAcceptFlowOperation _locateSharedItemOnDisk_step]_block_invoke.220
+ __61-[BRCXPCRegularIPCsClient isRFAEmailSettingEnabledWithReply:]_block_invoke.391
+ __62-[BRCSharingAcceptFlowOperation _locateSharedItemOnOwner_step]_block_invoke.161
+ __62-[BRCXPCRegularIPCsClient copyCurrentUserIdentifierWithReply:]_block_invoke.722
+ __63-[BRCClientZone _activateZoneActiveStateIfNeededWithOrigState:]_block_invoke.399
+ __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke.453
+ __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke.453.cold.1
+ __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke.453.cold.2
+ __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke_2.cold.1
+ __63-[BRCClientZone(BRCZoneReset) scheduleReset:completionHandler:]_block_invoke.13
+ __63-[BRCClientZone(BRCZoneReset) scheduleReset:completionHandler:]_block_invoke.13.cold.1
+ __63-[BRCSyncContext _armForegroundGraceTimerForClientDescription:]_block_invoke.101
+ __63-[BRCXPCRegularIPCsClient _t_getEntitlementsForBundleID:reply:]_block_invoke.861
+ __64-[BRCUserDefaultsManager _setServerConfigurationURL:whenLoaded:]_block_invoke.253
+ __64-[BRCXPCRegularIPCsClient healthStatusStringForContainer:reply:]_block_invoke.445
+ __65-[BRCAccountsManager updateAccountDisplayName:completionHandler:]_block_invoke.77
+ __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke.242
+ __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke_2.243
+ __65-[BRCXPCRegularIPCsClient _handleAcceptingCKShareMetadata:reply:]_block_invoke.795
+ __65-[BRCXPCRegularIPCsClient getItemUpdateSenderWithReceiver:reply:]_block_invoke.330
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.791
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.791.cold.1
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.791.cold.2
+ __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.792
+ __66-[BRCAccountSession setOptimizeStorageEnabled:forKey:synchronous:]_block_invoke.568
+ __66-[BRCFetchRecordSubResourcesOperation saveRecordsWithQueryCursor:]_block_invoke.68
+ __66-[BRCFetchRecordSubResourcesOperation saveRecordsWithQueryCursor:]_block_invoke.69
+ __66-[BRCSharingAcceptFlowOperation _locateSharedItemOnRecipient_step]_block_invoke.207
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.735
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.736
+ __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.738
+ __66-[BRCXPCRegularIPCsClient(FPFSAdditions) notifyReimportCompleted:]_block_invoke.189
+ __67-[BRCXPCRegularIPCsClient createAccountWithACAccountID:dsid:reply:]_block_invoke.484
+ __67-[BRCXPCRegularIPCsClient createAccountWithACAccountID:dsid:reply:]_block_invoke.484.cold.1
+ __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke.107
+ __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke_2.108
+ __68-[BRCClientZone performBlock:whenSyncDownCompletesLookingForItemID:]_block_invoke.758
+ __68-[BRCClientZone performBlock:whenSyncDownCompletesLookingForItemID:]_block_invoke.763
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.179
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.179.cold.1
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.179.cold.2
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.182
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.182.cold.1
+ __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke_2.181
+ __68-[BRCXPCRegularIPCsClient getContainerForMangledID:personaID:reply:]_block_invoke.358
+ __69-[BRCAnalyticsReporter _waitForApplySchedulerToBeIdleWithCompletion:]_block_invoke.43
+ __69-[BRCXPCRegularIPCsClient getTotalApplicationDocumentUsageWithReply:]_block_invoke.336
+ __69-[BRCXPCRegularIPCsClient iWorkForceSyncContainerID:ownedByMe:reply:]_block_invoke.465
+ __70+[BRCRFAEmailSettingHandler setEmailSettingEnabled:syncContext:reply:]_block_invoke.cold.1
+ __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.905
+ __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.912
+ __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.919
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.779
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.781
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.781.cold.1
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.782
+ __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.782.cold.1
+ __71-[BRCAccountsManager _enumerateAccountHandlers:withoutAdoptingPersona:]_block_invoke.70
+ __71-[BRCAccountsManager _enumerateAccountHandlers:withoutAdoptingPersona:]_block_invoke.70.cold.1
+ __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.771
+ __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.774
+ __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.786
+ __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.786.cold.1
+ __71-[BRCXPCRegularIPCsClient _t_extractMetadataForAllContainersWithReply:]_block_invoke.868
+ __71-[BRCXPCRegularIPCsClient _t_getEntitledContainerIDsForBundleID:reply:]_block_invoke.864
+ __71-[BRCXPCRegularIPCsClient startOperation:toCopyShareURLForShare:reply:]_block_invoke.787
+ __71-[BRCXPCRegularIPCsClient(FPFSAdditions) reimportItemIdentifier:reply:]_block_invoke.177
+ __71-[BRCXPCRegularIPCsClient(FPFSAdditions) reimportItemIdentifier:reply:]_block_invoke.181
+ __71-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:]_block_invoke.132
+ __71-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:]_block_invoke.cold.1
+ __72+[BRCRFAEmailSettingHandler isEmailSettingEnabledWithSyncContext:reply:]_block_invoke.25
+ __72-[BRCXPCRegularIPCsClient copyCurrentUserNameAndDisplayHandleWithReply:]_block_invoke.725
+ __72-[BRCXPCRegularIPCsClient startOperation:toCopyAvailableQuotaWithReply:]_block_invoke.715
+ __72-[BRCXPCRegularIPCsClient(FPFSAdditions) waitForStabilizationWithReply:]_block_invoke.290
+ __73-[BRCAccountSession _submitDelayedTelemetryEventIfNeeded:wait:withBlock:]_block_invoke.cold.3
+ __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToBeOnDiskOnOwner_step]_block_invoke.173
+ __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnOwner_step]_block_invoke.165
+ __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnOwner_step]_block_invoke_2.166
+ __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.455
+ __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.455.cold.1
+ __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.458
+ __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.458.cold.1
+ __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.459
+ __73-[BRCXPCRegularIPCsClient handleCloudKitShareMetadata:completionHandler:]_block_invoke.803
+ __73-[BRCXPCRegularIPCsClient simulateHealthIssueWithContainer:status:reply:]_block_invoke.416
+ __73-[BRCXPCRegularIPCsClient simulateHealthIssueWithContainer:status:reply:]_block_invoke.432
+ __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.680
+ __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.682
+ __73-[BRCXPCRegularIPCsClient(FPFSAdditions) getCKRecordIDsForFPItems:reply:]_block_invoke.300
+ __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.747
+ __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.749
+ __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.447
+ __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.447.cold.1
+ __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.447.cold.2
+ __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.450
+ __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.450.cold.1
+ __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.741
+ __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.742
+ __75-[BRCXPCRegularIPCsClient(FPFSAdditions) getFPItemIDsForCKRecordIDs:reply:]_block_invoke.303
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.811
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.815
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.819
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.819.cold.1
+ __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.822
+ __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.197
+ __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.197.cold.1
+ __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.198
+ __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.198.cold.1
+ __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.198.cold.2
+ __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.731
+ __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.731.cold.1
+ __76-[BRCXPCRegularIPCsClient iCloudDesktopSettingsChangedWithAttributes:reply:]_block_invoke.351
+ __76-[BRCXPCRegularIPCsClient startOperation:toCopySharingInfoWithItemID:reply:]_block_invoke.677
+ __76-[BRCXPCRegularIPCsClient startOperation:toUploadAllFilesInContainer:reply:]_block_invoke.720
+ __77-[BRCAccountSession recoverAndReportNamespaceAndContentPolicyWithCompletion:]_block_invoke.311
+ __77-[BRCAccountSession recoverAndReportNamespaceAndContentPolicyWithCompletion:]_block_invoke.312
+ __77-[BRCSharingAcceptFlowOperation _waitForSharedItemToBeOnDiskOnRecipient_step]_block_invoke.219
+ __77-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnRecipient_step]_block_invoke.218
+ __77-[BRCXPCRegularIPCsClient launchSyncConsistencyChecksWithContainerIDs:reply:]_block_invoke.471
+ __77-[BRCXPCRegularIPCsClient(FPFSAdditions) copyShareIDForItemIdentifier:reply:]_block_invoke.249
+ __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.35
+ __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.35.cold.1
+ __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.35.cold.2
+ __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.382
+ __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.383
+ __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.386
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.322
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.329
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.333
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.336
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.342
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.323
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.337
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_3.338
+ __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_4.339
+ __80-[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]_block_invoke.63
+ __80-[BRCXPCRegularIPCsClient _startOperation:toCopySharingInfoWithLocalItem:reply:]_block_invoke.668
+ __80-[BRCXPCRegularIPCsClient getApplicationDocumentUsageInfoForBundleID:withReply:]_block_invoke.350
+ __80-[BRCXPCRegularIPCsClient setMigrationStatus:forDSID:shouldUpdateAccount:reply:]_block_invoke.503
+ __80-[BRCXPCRegularIPCsClient setMigrationStatus:forDSID:shouldUpdateAccount:reply:]_block_invoke.504
+ __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.56.cold.1
+ __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.57
+ __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.63.cold.1
+ __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.64
+ __81-[BRCXPCRegularIPCsClient startOperation:toCopyParticipantTokenWithItemID:reply:]_block_invoke.770
+ __81-[BRCXPCRegularIPCsClient startOperation:toCopySharingAccessTokenOfItemID:reply:]_block_invoke.679
+ __81-[BRCXPCRegularIPCsClient startOperation:toPrepFolderForSharingWithItemID:reply:]_block_invoke.772
+ __82-[BRCAccountsManager _scheduleExistingFileProviderDomainsMaintenanceWithAccounts:]_block_invoke.65
+ __83-[BRCAccountSession locateItemWithIdentifier:zoneName:ownerName:completionHandler:]_block_invoke.612
+ __83-[BRCProgress _setupDownloadProgressForDocument:totalUnitCount:completedUnitCount:]_block_invoke.40
+ __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.525
+ __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.525.cold.1
+ __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.161
+ __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.161.cold.1
+ __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.162
+ __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke_2.163
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.584
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.584.cold.1
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.584.cold.2
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.584.cold.3
+ __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.602
+ __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.853
+ __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.854
+ __84-[BRCXPCRegularIPCsClient startOperation:toAcceptShareLink:skipAcceptDialogs:reply:]_block_invoke.778
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.234
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.235
+ __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.235.cold.1
+ __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.536
+ __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.539
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.275
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.281
+ __85-[BRCXPCRegularIPCsClient(FPFSAdditions) refreshSharingStateForItemIdentifier:reply:]_block_invoke.244
+ __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.603
+ __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.609
+ __87-[BRCXPCRegularIPCsClient deleteAllContentsOfContainerID:onClient:onServer:wait:reply:]_block_invoke.324
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) enumerateTrashItemsFromRank:limit:completion:]_block_invoke.182
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) enumerateTrashItemsFromRank:limit:completion:]_block_invoke.186
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.87
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.87.cold.1
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.89
+ __87-[BRCXPCRegularIPCsClient(FPFSAdditions) unboostFilePresenterForItemIdentifiers:reply:]_block_invoke.200
+ __87-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]_block_invoke.cold.1
+ __87-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]_block_invoke.cold.2
+ __87-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]_block_invoke.cold.3
+ __87-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]_block_invoke.cold.4
+ __88-[BRCUserNotificationRequestAccessRequestID _saveShareOperationForShare:sessionContext:]_block_invoke.69
+ __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.614
+ __88-[BRCXPCRegularIPCsClient startOperation:toCopySharingWebAuthTokenForContainerID:reply:]_block_invoke.684
+ __88-[BRCXPCRegularIPCsClient(FPFSAdditions) generateSmallItemThumbnailForFileObject:reply:]_block_invoke.130
+ __88-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkPublishingInfoForItemIdentifier:reply:]_block_invoke.218
+ __89-[BRCXPCRegularIPCsClient(FPFSAdditions) checkIfItemIsShareableWithItemIdentifier:reply:]_block_invoke.251
+ __89-[BRCXPCRegularIPCsClient(FPFSAdditions) startOperation:toWaitForFPFSMigrationWithReply:]_block_invoke.258
+ __90-[BRCClientZone fetchDirectoryContentsIfNecessary:isUserWaiting:rescheduleApplyScheduler:]_block_invoke.638
+ __90-[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:]_block_invoke.cold.1
+ __90-[BRCServerZone _savePendingChangesDeletedRecordIDsIgnoringRecordIDs:pendingChangeStream:]_block_invoke.221
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.687
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.688
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.689
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.690
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.696
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.702
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.705
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.707
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.708
+ __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke_2.703
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getCreatorNameComponentsForItemIdentifier:reply:]_block_invoke.252
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.284
+ __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.285
+ __91-[BRCXPCRegularIPCsClient startOperation:toModifyRecordAccessWithItemID:allowAccess:reply:]_block_invoke.762
+ __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.242
+ __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.242.cold.1
+ __91-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkNeedsShareMigrateForItemIdentifier:reply:]_block_invoke.223
+ __92-[BRCXPCRegularIPCsClient(FPFSAdditions) cloneLatestContentRevisionForItemIdentifier:reply:]_block_invoke.243
+ __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.394
+ __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.395
+ __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.398
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.327
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.333
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.339
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.339.cold.1
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.340
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.337
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.337.cold.1
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.341
+ __94-[BRCXPCRegularIPCsClient _doesAnyRecordExistInContainerMetadataRecordName:completionHandler:]_block_invoke.820
+ __94-[BRCXPCRegularIPCsClient dumpDatabaseTo:containerID:personaID:includeAllItems:verbose:reply:]_block_invoke.401
+ __94-[BRCXPCRegularIPCsClient dumpDatabaseTo:containerID:personaID:includeAllItems:verbose:reply:]_block_invoke.402
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.736
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.736.cold.1
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.739
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.744
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.744.cold.1
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.744.cold.2
+ __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.747
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.835
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.845
+ __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.850
+ __95-[BRCXPCRegularIPCsClient(FPFSAdditions) launchItemCountMismatchChecksForItemIdentifier:reply:]_block_invoke.247
+ __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getClientSaltingVerificationKeysAtItemIdentifier:reply:]_block_invoke.265
+ __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkPublishingBadgingStatusForItemIdentifier:reply:]_block_invoke.222
+ __98-[BRCFSUploader _transferStreamOfSyncContext:didBecomeReadyWithMaxRecordsCount:sizeHint:priority:]_block_invoke.264
+ __99-[BRCAccountSession learnNewItemIdentifier:forItemIdentifier:zoneName:ownerName:completionHandler:]_block_invoke.608
+ __99-[BRCMigrationQueryOperation _updatedContinuationCursor:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke.55
+ __99-[BRCMigrationQueryOperation _updatedContinuationCursor:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke.58
+ __BGSTBirdRateLimitConfigurationName
+ __OBJC_$_CLASS_METHODS_BRCRFAEmailSettingHandler
+ __OBJC_$_CLASS_METHODS_BRCSyncUpOperationBuilder
+ __OBJC_$_INSTANCE_METHODS_BRCClientZoneActiveState
+ __OBJC_$_INSTANCE_METHODS_BRCFileProvidingRequestOperation
+ __OBJC_$_INSTANCE_VARIABLES_BRCClientZoneActiveState
+ __OBJC_$_PROP_LIST_BRCClientZoneActiveState
+ __OBJC_$_PROP_LIST_BRCSyncContextProvider
+ __OBJC_$_PROP_LIST_OSServerItem
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BRCReclaimMemoryDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OSServerItem
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OSServiceProviderProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SyncEngineProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BRCReclaimMemoryDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_OSServerItem
+ __OBJC_$_PROTOCOL_METHOD_TYPES_OSServiceProviderProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SyncEngineProtocol
+ __OBJC_$_PROTOCOL_REFS_BRCReclaimMemoryDelegate
+ __OBJC_$_PROTOCOL_REFS_OSServerItem
+ __OBJC_$_PROTOCOL_REFS_OSServiceProviderProtocol
+ __OBJC_$_PROTOCOL_REFS_SyncEngineProtocol
+ __OBJC_CLASS_PROTOCOLS_$_BRCSyncContextProvider
+ __OBJC_CLASS_RO_$_BRCClientZoneActiveState
+ __OBJC_CLASS_RO_$_BRCRFAEmailSettingHandler
+ __OBJC_LABEL_PROTOCOL_$_BRCReclaimMemoryDelegate
+ __OBJC_LABEL_PROTOCOL_$_OSServerItem
+ __OBJC_LABEL_PROTOCOL_$_OSServiceProviderProtocol
+ __OBJC_LABEL_PROTOCOL_$_SyncEngineProtocol
+ __OBJC_METACLASS_RO_$_BRCClientZoneActiveState
+ __OBJC_METACLASS_RO_$_BRCRFAEmailSettingHandler
+ __OBJC_PROTOCOL_$_BRCReclaimMemoryDelegate
+ __OBJC_PROTOCOL_$_OSServerItem
+ __OBJC_PROTOCOL_$_OSServiceProviderProtocol
+ __OBJC_PROTOCOL_$_SyncEngineProtocol
+ __OBJC_PROTOCOL_REFERENCE_$_SyncEngineProtocol
+ ___100-[BRCSharingAcceptFlowOperation _getBundleURLAndEntitlementsForBundle:bundleURL:entitlements:error:]_block_invoke
+ ___106-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:completion:]_block_invoke
+ ___108-[BRCAccountSession fileProviderItemIdentifierForItemIdentifierString:zoneName:ownerName:completionHandler:]_block_invoke
+ ___113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke
+ ___113-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:request:completionHandler:]_block_invoke_2
+ ___132-[BRCAccountSession _recoverNamespaceAndContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke
+ ___138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke
+ ___138-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:request:additionalAttrs:completionHandler:]_block_invoke_2
+ ___143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke
+ ___143-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:request:additionalItemAttributes:completionHandler:]_block_invoke_2
+ ___23-[BRCFileUnlinker init]_block_invoke
+ ___30-[BRCStageRegistry purgeSpace]_block_invoke
+ ___31-[BRCDiskSpaceReclaimer resume]_block_invoke
+ ___36-[BRCAccountSession _loadSyncEngine]_block_invoke
+ ___39-[BRCServerZone recordResetWithReason:]_block_invoke
+ ___39-[BRCStageRegistry purgeGraveyardSpace]_block_invoke
+ ___39-[BRCSyncContextProvider reclaimMemory]_block_invoke
+ ___41-[BRCSyncContext reclaimMemoryIfPossible]_block_invoke
+ ___41-[BRCSyncContext reclaimMemoryIfPossible]_block_invoke_2
+ ___44-[BRCSyncContext _setupUploadStreamIfNeeded]_block_invoke
+ ___46-[BRCStageRegistry cleanupStagedUploadWithID:]_block_invoke
+ ___46-[BRCStageRegistry workDirectoryForSyncEngine]_block_invoke
+ ___47-[BRCSyncContext _setupDownloadStreamsIfNeeded]_block_invoke
+ ___47-[BRCSystemResourcesManager _initReclaimMemory]_block_invoke
+ ___47-[BRCSystemResourcesManager _initReclaimMemory]_block_invoke_2
+ ___47-[BRCSystemResourcesManager _initReclaimMemory]_block_invoke_3
+ ___48+[BRCUserDefaults _personaToUserDefaultsManager]_block_invoke
+ ___49-[BRCAccountSession serverItemForItemIdentifier:]_block_invoke
+ ___51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke
+ ___51-[BRCAccountSession _registerBackgroundSystemTasks]_block_invoke_2
+ ___53-[BRCXPCRegularIPCsClient reclaimDiskSpaceWithReply:]_block_invoke
+ ___54-[BRCClientZone waitForSyncDownWithCompletionHandler:]_block_invoke
+ ___54-[BRCSystemResourcesManager addReclaimMemoryObserver:]_block_invoke
+ ___56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke
+ ___56-[BRCDiskSpaceReclaimer computePurgeableSpaceWithReply:]_block_invoke_2
+ ___57-[BRCSystemResourcesManager removeReclaimMemoryObserver:]_block_invoke
+ ___58-[BRCXPCRegularIPCsClient computePurgeableSpaceWithReply:]_block_invoke
+ ___59-[BRCDatabaseFacade serverItemFromClientRowID:itemBuilder:]_block_invoke
+ ___59-[BRCXPCRegularIPCsClient setRFAEmailSettingEnabled:reply:]_block_invoke
+ ___61-[BRCXPCRegularIPCsClient isRFAEmailSettingEnabledWithReply:]_block_invoke
+ ___63-[BRCClientZone _activateZoneActiveStateIfNeededWithOrigState:]_block_invoke
+ ___63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke_2
+ ___64-[BRCXPCRegularIPCsClient handleUserNotificationResponse:reply:]_block_invoke
+ ___67-[BRCAccountSession shouldPCSChainItem:zoneName:completionHandler:]_block_invoke
+ ___69-[BRCAccountSession invokePCSChainOnItem:zoneName:completionHandler:]_block_invoke
+ ___69-[BRCAccountSession invokePCSChainOnItem:zoneName:completionHandler:]_block_invoke_2
+ ___70+[BRCRFAEmailSettingHandler setEmailSettingEnabled:syncContext:reply:]_block_invoke
+ ___70-[BRCAccountSession serverItemWithParent:filename:zoneName:ownerName:]_block_invoke
+ ___70-[BRCClientZone _cancelAndWaitForRunningOperations:dispatchOnDbQueue:]_block_invoke
+ ___71-[BRCAccountsManager _enumerateAccountHandlers:withoutAdoptingPersona:]_block_invoke
+ ___71-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:]_block_invoke
+ ___72+[BRCRFAEmailSettingHandler isEmailSettingEnabledWithSyncContext:reply:]_block_invoke
+ ___74-[BRCAccountSession generateRequestIDForZone:ownerName:completionHandler:]_block_invoke
+ ___74-[BRCAccountSession serverItemForItemIdentifierString:zoneName:ownerName:]_block_invoke
+ ___75-[BRCXPCRegularIPCsClient(FPFSAdditions) getFPItemIDsForCKRecordIDs:reply:]_block_invoke
+ ___77-[BRCAccountSession recoverAndReportNamespaceAndContentPolicyWithCompletion:]_block_invoke
+ ___77-[BRCXPCRegularIPCsClient backupDatabaseWithURLWrapper:doNotObfuscate:reply:]_block_invoke
+ ___79-[BRCAccountSession hasSyncedDownZoneSinceStartup:ownerName:completionHandler:]_block_invoke
+ ___83-[BRCAccountSession enableEnhancedDrivePrivacyForZone:ownerName:completionHandler:]_block_invoke
+ ___83-[BRCAccountSession locateItemWithIdentifier:zoneName:ownerName:completionHandler:]_block_invoke
+ ___87-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:matchedError:]_block_invoke
+ ___90-[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary:]_block_invoke
+ ___96-[BRCFileProvidingRequestOperation initWithDocumentItem:sessionContext:downloadTrackersManager:]_block_invoke
+ ___99-[BRCAccountSession learnNewItemIdentifier:forItemIdentifier:zoneName:ownerName:completionHandler:]_block_invoke
+ ___99-[BRCAccountSession updatePCSStateForItemIdentifier:newState:zoneName:ownerName:completionHandler:]_block_invoke
+ ___99-[BRCMigrationQueryOperation _updatedContinuationCursor:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke
+ ___block_descriptor_112_e8_32s40s48s56s64s72s80s88bs_e5_v8?0l
+ ___block_descriptor_128_e8_32s40s48s56s64s72s80s88s96s104bs_e23_B16?0"PQLConnection"8l
+ ___block_descriptor_128_e8_32s40s48s56s64s72s80s88s96s104bs_e5_v8?0l
+ ___block_descriptor_137_e8_32s40s48s56s64s72s80s88s96s104bs112r_e5_B8?0l
+ ___block_descriptor_144_e8_32s40s48s56s64s72s80s88s96s104s112bs_e5_v8?0l
+ ___block_descriptor_148_e8_32s40s48s56s64s72s80s88s96s104s112s120bs_e17_B16?0"NSError"8l
+ ___block_descriptor_152_e8_32s40s48s56s64s72s80s88s96s104s112s120bs_e5_v8?0l
+ ___block_descriptor_164_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136bs_e5_v8?0l
+ ___block_descriptor_32_e41_v32?0"NSString"8"BRCSyncContext"16^B24l
+ ___block_descriptor_32_e8_i12?0i8l
+ ___block_descriptor_40_e8_32bs_e35_v24?0"CKQueryCursor"8"NSError"16l
+ ___block_descriptor_40_e8_32r_e16_v16?0"NSData"8l
+ ___block_descriptor_40_e8_32s_e31_v24?0"NSNumber"8"NSNumber"16l
+ ___block_descriptor_48_e8_32bs40r_e39_v36?0"BRQueryItem"8Q16B24"NSError"28l
+ ___block_descriptor_48_e8_32bs40w_e5_B8?0l
+ ___block_descriptor_48_e8_32r40r_e45_v32?0"CKRecordID"8"CKRecord"16"NSError"24l
+ ___block_descriptor_48_e8_32s40bs_e43_v32?0"NSNumber"8"NSNumber"16"NSError"24l
+ ___block_descriptor_48_e8_32s40bs_e80_v40?0"NSArray<NSFileProviderItem_Private>"8"NSArray"16"NSData"24"NSError"32l
+ ___block_descriptor_56_e8_32bs40r48r_e35_v24?0"CKQueryCursor"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48s_e5_B8?0l
+ ___block_descriptor_57_e8_32r40r_e17_B16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40r_e88_i24?0r*8^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}16l
+ ___block_descriptor_64_e8_32s40s48r56r_e44_v32?0"NSDictionary"8"NSURL"16"NSError"24l
+ ___block_descriptor_64_e8_32s40s48s56r_e5_B8?0l
+ ___block_descriptor_72_e8_32s40s48s56bs64r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56bs_e17_v16?0"NSError"8l
+ ___block_descriptor_76_e8_32s40s48s56s64bs_e42_v16?0"BRCReadWriteServerDatabaseFacade"8l
+ ___block_descriptor_80_e8_32s40bs48r56r64r72w_e47_v24?0"NSFileProviderItemVersion"8"NSError"16l
+ ___block_descriptor_80_e8_32s40s48s56r64w72w_e17_v16?0"NSError"8l
+ ___block_descriptor_80_e8_32s40s48s56s64bs_e48_v36?0"<NSFileProviderItem>"8Q16B24"NSError"28l
+ ___block_descriptor_80_e8_32s40s48s56s64r72w_e17_v16?0"NSError"8l
+ ___block_descriptor_81_e8_32s40s48s56s64bs_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs_e48_v36?0"<NSFileProviderItem>"8Q16B24"NSError"28l
+ ___block_descriptor_88_e8_32s40s48s56s64s72r80w_e5_v8?0l
+ ___block_descriptor_97_e8_32s40s48s56s64s72bs_e5_v8?0l
+ ___br_fixup_namspace_and_contentPolicy_block_invoke
+ ___br_fixup_namspace_and_contentPolicy_block_invoke_2
+ ___copy_helper_block_e8_32b40r48r
+ ___copy_helper_block_e8_32s40b48r56r64r72w
+ ___copy_helper_block_e8_32s40s48s56r64w72w
+ ___copy_helper_block_e8_32s40s48s56s64r72w
+ ___copy_helper_block_e8_32s40s48s56s64s72r80w
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104b112r
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120b
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136b
+ ___destroy_helper_block_e8_32s40s48r56r64r72w
+ ___destroy_helper_block_e8_32s40s48s56r64w72w
+ ___destroy_helper_block_e8_32s40s48s56s64r72w
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80w
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s136s
+ __block_literal_global.110
+ __block_literal_global.111
+ __block_literal_global.116
+ __block_literal_global.1184
+ __block_literal_global.121
+ __block_literal_global.122
+ __block_literal_global.123
+ __block_literal_global.128
+ __block_literal_global.133
+ __block_literal_global.134
+ __block_literal_global.148
+ __block_literal_global.168
+ __block_literal_global.1680
+ __block_literal_global.179
+ __block_literal_global.1828
+ __block_literal_global.1840
+ __block_literal_global.2005
+ __block_literal_global.211
+ __block_literal_global.2157
+ __block_literal_global.2192
+ __block_literal_global.2203
+ __block_literal_global.2283
+ __block_literal_global.2326
+ __block_literal_global.2329
+ __block_literal_global.2338
+ __block_literal_global.2349
+ __block_literal_global.2460
+ __block_literal_global.2484
+ __block_literal_global.2500
+ __block_literal_global.253
+ __block_literal_global.257
+ __block_literal_global.2581
+ __block_literal_global.27
+ __block_literal_global.276
+ __block_literal_global.278
+ __block_literal_global.2884
+ __block_literal_global.2947
+ __block_literal_global.33
+ __block_literal_global.353
+ __block_literal_global.361
+ __block_literal_global.371
+ __block_literal_global.378
+ __block_literal_global.40
+ __block_literal_global.410
+ __block_literal_global.417
+ __block_literal_global.444
+ __block_literal_global.452
+ __block_literal_global.47
+ __block_literal_global.489
+ __block_literal_global.52
+ __block_literal_global.537
+ __block_literal_global.575
+ __block_literal_global.610
+ __block_literal_global.76
+ __block_literal_global.784
+ __block_literal_global.797
+ __block_literal_global.815
+ __block_literal_global.82
+ __block_literal_global.84
+ __block_literal_global.844
+ __block_literal_global.87
+ __block_literal_global.96
+ __br_fixup_namspace_and_contentPolicy_block_invoke_2.cold.1
+ _br_update_tables_34_100
+ _br_update_tables_34_101
+ _br_update_tables_34_102
+ _kBRQueryItemDLErrorKey
+ _loadSyncEngine.library
+ _loadSyncEngine.onceToken
+ _loadSyncEngine.syncEngineClass
+ _objc_msgSend$__performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:completion:
+ _objc_msgSend$_activateZoneActiveStateIfNeededWithOrigState:
+ _objc_msgSend$_addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:
+ _objc_msgSend$_addSubOperation:overrideContext:allowsCellularAccess:
+ _objc_msgSend$_cacheValueLocally:forKey:
+ _objc_msgSend$_cancelAndWaitForRunningOperations:dispatchOnDbQueue:
+ _objc_msgSend$_checkIfShouldDedicateOpToPCSChainingItem:fullyChainedParentIDs:
+ _objc_msgSend$_checkLocalCacheForKey:inherit:validateWithBlock:
+ _objc_msgSend$_checkLocalNSUserDefaultsForKey:validateWithBlock:
+ _objc_msgSend$_checkServerOverrideForKey:validateWithBlock:
+ _objc_msgSend$_clearErrorForRecord:inZone:
+ _objc_msgSend$_closeHandlersAndBarriersBlocks
+ _objc_msgSend$_computeIsTrashed
+ _objc_msgSend$_deferredPlistFromPlist:
+ _objc_msgSend$_downloadGroupContainerStageSize
+ _objc_msgSend$_enumerateAccountHandlers:withoutAdoptingPersona:
+ _objc_msgSend$_garbageCollectSpace
+ _objc_msgSend$_getBundleURLAndEntitlementsForBundle:bundleURL:entitlements:error:
+ _objc_msgSend$_getPrivateClientZone
+ _objc_msgSend$_handleGlobalFallbackForKey:validateWithBlock:
+ _objc_msgSend$_hasAnyItemInZoneOtherThanDocumentsFolder
+ _objc_msgSend$_initReclaimMemory
+ _objc_msgSend$_initWithItemID:ownerKey:sideCarCKInfo:st:latestVersion:serverMetrics:serverZone:clientZone:session:sharingOptions:pcsChainState:
+ _objc_msgSend$_initWithSyncBubble:
+ _objc_msgSend$_initializeZoneActiveStateIfNeeded
+ _objc_msgSend$_invalidateReclaimMemory
+ _objc_msgSend$_invalidateZoneActiveStateIfNeeded
+ _objc_msgSend$_isResetting
+ _objc_msgSend$_loadSyncEngine
+ _objc_msgSend$_localItemFromRecord:inZone:validateSyncUpState:
+ _objc_msgSend$_memoryOptimizationEnabled
+ _objc_msgSend$_moveOldUnlinkDir
+ _objc_msgSend$_nillifyMembers
+ _objc_msgSend$_performDatabaseIntegrityCheckIfNeededAfterDeleteWithDB:
+ _objc_msgSend$_performDatabaseIntegrityCheckIfNeededWithDB:
+ _objc_msgSend$_personaToUserDefaultsManager
+ _objc_msgSend$_prepopulateLocalNSUserDefaults
+ _objc_msgSend$_purgeSpaceUnderQueue
+ _objc_msgSend$_readTelemetryInfoFileAtPath:
+ _objc_msgSend$_reclaimMemoryFromObserversDueToMemoryPressure:
+ _objc_msgSend$_recoverNamespaceAndContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:
+ _objc_msgSend$_registerBackgroundSystemTasks
+ _objc_msgSend$_sendCachedStatementsCountTelemetryEvent
+ _objc_msgSend$_sendZoneResetAnalyticsAndTTRForError:resetReason:alternativeError:
+ _objc_msgSend$_setupCKContainerIfNeeded
+ _objc_msgSend$_setupDownloadStreamsIfNeeded
+ _objc_msgSend$_setupOperationQueuesIfNeeded
+ _objc_msgSend$_setupUploadStreamIfNeeded
+ _objc_msgSend$_updatedContinuationCursor:fetchedRecords:alreadyOnServerTruth:reply:
+ _objc_msgSend$addOperation:allowsCellularAccess:
+ _objc_msgSend$addOperations:waitUntilFinished:
+ _objc_msgSend$addReclaimMemoryObserver:
+ _objc_msgSend$addToPlist:
+ _objc_msgSend$allItemsDidUploadTrackers
+ _objc_msgSend$alloc
+ _objc_msgSend$appliedTombstoneRanks
+ _objc_msgSend$blockedOperationsOnInitialSync
+ _objc_msgSend$br_isFileType
+ _objc_msgSend$br_rsaEmailSettingRetrieve
+ _objc_msgSend$br_rsaEmailSettingUpdate
+ _objc_msgSend$br_structureEtag
+ _objc_msgSend$br_syncUpForPCSChain
+ _objc_msgSend$brc_containerResetErrorForSharedZone:resetReason:matchedError:
+ _objc_msgSend$brc_errorDBIntegrityDeletingNonEmptyDirectory
+ _objc_msgSend$brc_errorDBIntegrityInsertingOrphanItem
+ _objc_msgSend$brc_errorZoneResetCrashRecovery
+ _objc_msgSend$brc_errorZoneResetHierarchyTooDeep
+ _objc_msgSend$brc_errorZoneResetOrphanLive
+ _objc_msgSend$brc_errorZoneResetOrphanTombstone
+ _objc_msgSend$brc_errorZoneResetStillWantsDataUnlinked
+ _objc_msgSend$brc_errorZoneResetZoneBecameHealthy
+ _objc_msgSend$checkIfShouldDedicateOpToPCSChainingItem:
+ _objc_msgSend$clientZoneMemoryOptimizationEnabled
+ _objc_msgSend$computePurgeableSpaceWithReply:
+ _objc_msgSend$contentAndNamespacePolicyForItemInfo:sessionContext:contentPolicy:namespacePolicy:
+ _objc_msgSend$contentAndNamespacePolicyForRootContainerWithSessionContext:contentPolicy:namespacePolicy:
+ _objc_msgSend$createItemBasedOnTemplate:createItemContext:fields:contents:options:request:completionHandler:
+ _objc_msgSend$createPCSChainOperationForItem:
+ _objc_msgSend$currentSyncDownBarriers
+ _objc_msgSend$dbFixupNamespaceAndContentPolicyRecoverAfterTimeInterval
+ _objc_msgSend$dbIntegrityCheckParentItemReferences
+ _objc_msgSend$decreaseSyncUpBatchSizeAfterError
+ _objc_msgSend$deleteItemWithIdentifier:baseVersion:options:request:completionHandler:
+ _objc_msgSend$directoriesCreatedLastSyncUp
+ _objc_msgSend$diskSpaceReclaimedThresholdForSendingTelemetry
+ _objc_msgSend$distinctCachedStatementsCount
+ _objc_msgSend$downloadedBlockToPerformForItemID
+ _objc_msgSend$downloadingError
+ _objc_msgSend$enumerateAccountHandlersWithoutAdoptingPersona:
+ _objc_msgSend$extendedAttributesDictionary
+ _objc_msgSend$faultsLiveBarriers
+ _objc_msgSend$fetchAndClearSyncStateBits:
+ _objc_msgSend$fetchAndSetSyncStateBits:
+ _objc_msgSend$fetchParentOperations
+ _objc_msgSend$fetchRecentsOperation
+ _objc_msgSend$fetchRootItemIDAboveItemID:zoneRowID:serverTruth:itemState:depth:itemType:
+ _objc_msgSend$fetchShareRootItemIDWithSharedChildItemID:zoneRowID:serverTruth:
+ _objc_msgSend$flushWithoutPersonaCheck
+ _objc_msgSend$fpfsNamespacePolicyEnabled
+ _objc_msgSend$garbageCollectSpace
+ _objc_msgSend$graveyardAgeDelta
+ _objc_msgSend$handlePathMatchConflictForDirectoryCreationIfNecessary:
+ _objc_msgSend$hasUnresolvedConflicts
+ _objc_msgSend$ignoredInternalCloudDocsErrorCodesForABCInReset
+ _objc_msgSend$increaseSyncUpBatchSizeAfterSuccess
+ _objc_msgSend$initAsGlobalWithServerConfiguration:localNSUserDefaultsDict:
+ _objc_msgSend$initUploadProgressForDocument:totalUnitCount:completedUnitCount:
+ _objc_msgSend$initWithAccountID:osServiceProvider:workDirectory:
+ _objc_msgSend$initWithDocumentItem:sessionContext:downloadTrackersManager:
+ _objc_msgSend$initWithDocumentItem:sessionContext:downloadTrackersManager:etagIfLoser:stageFileName:options:
+ _objc_msgSend$initWithFileProviderItem:appLibraryID:
+ _objc_msgSend$initWithMangledID:
+ _objc_msgSend$initWithReserverItemIDString:reservedFileProviderIdentifier:parentZoneName:parentZoneOwner:parentIdentifier:primaryZoneNeedsCreation:symlinkTarget:
+ _objc_msgSend$initWithServerConfiguration:globalUserDefaults:localNSUserDefaultsDict:clientZoneIdentifier:
+ _objc_msgSend$initWithShareMetadata:sessionContext:userNotifier:userActionsNavigator:
+ _objc_msgSend$initWithUploadProgress:
+ _objc_msgSend$internalDaemonContainerPathWithError:
+ _objc_msgSend$invokeFetchRecentsOperation
+ _objc_msgSend$isDownloaded
+ _objc_msgSend$isEmailSettingEnabledWithSyncContext:reply:
+ _objc_msgSend$isMostRecentVersionDownloaded
+ _objc_msgSend$isTrashed
+ _objc_msgSend$isUploaded
+ _objc_msgSend$isUploading
+ _objc_msgSend$lastResetDate
+ _objc_msgSend$lastResetReason
+ _objc_msgSend$lastSyncDownError
+ _objc_msgSend$lastSyncUpError
+ _objc_msgSend$lastSyncUpErrorWasOnChainedItem
+ _objc_msgSend$locateBlocksToPerformForRecordID
+ _objc_msgSend$locateRecordOperations
+ _objc_msgSend$locateRecordsOperationThrottle
+ _objc_msgSend$lock
+ _objc_msgSend$markRequestIDAcked
+ _objc_msgSend$memoryReclaimerBGSystemTaskConfig
+ _objc_msgSend$memoryReclaimerBGSystemTaskEnabled
+ _objc_msgSend$modifyItem:baseVersion:changedFields:contents:options:request:completionHandler:
+ _objc_msgSend$namespacePolicy
+ _objc_msgSend$newClientDBCachedStatementsCountEventWithValue:
+ _objc_msgSend$newDiskSpaceReclaimedBytes:
+ _objc_msgSend$nextIdleHandlers
+ _objc_msgSend$nextSyncDownBarriers
+ _objc_msgSend$notifyContainer:isForegroundState:
+ _objc_msgSend$obfuscatedDescription
+ _objc_msgSend$onDiskBlockToPerformForItemID
+ _objc_msgSend$operationCount
+ _objc_msgSend$outOfBandSyncOperations
+ _objc_msgSend$periodicCacheDeleteBGSystemTaskConfig
+ _objc_msgSend$persistentDomainForName:
+ _objc_msgSend$postContainerStatusChangeNotificationForKey:value:
+ _objc_msgSend$privateFrameworksURL
+ _objc_msgSend$purgeGraveyardSpace
+ _objc_msgSend$purgeSpace
+ _objc_msgSend$reclaimMemory
+ _objc_msgSend$reclaimMemoryIfPossible
+ _objc_msgSend$recordResetWithReason:
+ _objc_msgSend$recoverAndReportNamespaceAndContentPolicyWithCompletion:
+ _objc_msgSend$recursiveListOperations
+ _objc_msgSend$removeReclaimMemoryObserver:
+ _objc_msgSend$reportDBIntegrityIssueWithError:
+ _objc_msgSend$resetAfterAppUninstallTimer
+ _objc_msgSend$resetNotifications
+ _objc_msgSend$resetTimer
+ _objc_msgSend$resumeWithTapToRadarManager:
+ _objc_msgSend$runningListOperations
+ _objc_msgSend$scheduleResetServerAndClientTruthsWithError:
+ _objc_msgSend$scheduleResetServerAndClientTruthsWithError:completionHandler:
+ _objc_msgSend$serverItemFromClientRowID:itemBuilder:
+ _objc_msgSend$serverStitchingOperationThrottle
+ _objc_msgSend$setAllItemsDidUploadTrackers:
+ _objc_msgSend$setAppliedTombstoneRanks:
+ _objc_msgSend$setDownloadedBlockToPerformForItemID:
+ _objc_msgSend$setEmailSettingEnabled:syncContext:reply:
+ _objc_msgSend$setFaultsLiveBarriers:
+ _objc_msgSend$setFetchRecentsOperation:
+ _objc_msgSend$setInvokeFetchRecentsOperation:
+ _objc_msgSend$setItemNeedingPCSChaining:
+ _objc_msgSend$setLastInsertedRank:
+ _objc_msgSend$setLastResetDate:
+ _objc_msgSend$setLastResetReason:
+ _objc_msgSend$setLastSyncDownError:
+ _objc_msgSend$setLastSyncUpError:
+ _objc_msgSend$setLastSyncUpErrorWasOnChainedItem:
+ _objc_msgSend$setLocateBlocksToPerformForRecordID:
+ _objc_msgSend$setNextIdleHandlers:
+ _objc_msgSend$setNextSyncDownBarriers:
+ _objc_msgSend$setOnDiskBlockToPerformForItemID:
+ _objc_msgSend$setOsNameRequiredToSync:
+ _objc_msgSend$setParentZoneEtag:
+ _objc_msgSend$setRequestID:
+ _objc_msgSend$setResetAfterAppUninstallTimer:
+ _objc_msgSend$setResetTimer:
+ _objc_msgSend$setSideCarEtag:
+ _objc_msgSend$setSyncDeadlineSource:
+ _objc_msgSend$setSyncDeadlineSourceResumer:
+ _objc_msgSend$setSyncDownBlockToPerformForBookmarkData:
+ _objc_msgSend$setSyncDownBlockToPerformForItemID:
+ _objc_msgSend$setSyncDownCompletionHandlers:
+ _objc_msgSend$setSyncDownGroup:
+ _objc_msgSend$setSyncDownOperation:
+ _objc_msgSend$setSyncUpOperation:
+ _objc_msgSend$setSyncUpRetryAfter:
+ _objc_msgSend$setZoneRowID:
+ _objc_msgSend$shouldPCSChainItem:completionHandler:
+ _objc_msgSend$skipEvictUploadedItemsForUninstalledAppLibraries
+ _objc_msgSend$syncContextIdleTimeBeforeMemoryReclaim
+ _objc_msgSend$syncDeadlineSourceResumer
+ _objc_msgSend$syncDownBlockToPerformForBookmarkData
+ _objc_msgSend$syncDownBlockToPerformForItemID
+ _objc_msgSend$syncDownCompletionHandlers
+ _objc_msgSend$syncDownDependencies
+ _objc_msgSend$syncDownGroup
+ _objc_msgSend$syncDownOperation
+ _objc_msgSend$syncEngine
+ _objc_msgSend$syncEngineMarkForceIdleWithVersion:
+ _objc_msgSend$syncUpOperation
+ _objc_msgSend$syncUpRetryAfter
+ _objc_msgSend$topLevelSharedItemID
+ _objc_msgSend$trashItemIDWithFacade:
+ _objc_msgSend$unlock
+ _objc_msgSend$updateFromPlist:
+ _objc_msgSend$updateWithPlist:isDeferredPlist:
+ _objc_msgSend$uploadV2Enabled
+ _objc_msgSend$uploadingError
+ _objc_msgSend$waitForSyncDownWithCompletionHandler:
+ _objc_msgSend$workDirectoryForSyncEngine
+ _personaToUserDefaultsManager.once
+ _personaToUserDefaultsManager.personaToUserDefaultsManager
+ br_update_tables_5_000.cold.3
+ br_update_tables_5_000.cold.4
+ initWithDocumentItem:sessionContext:downloadTrackersManager:.onceToken
+ initWithDocumentItem:sessionContext:downloadTrackersManager:.queue
+ reclaimMemoryIfPossible.onceToken
+ reclaimMemoryIfPossible.specialContainers
- +[BRCDiskSpaceReclaimer accessTimeDeltaForUrgency:]
- +[BRCDiskSpaceReclaimer simpleUrgencyForCacheDeleteUrgency:]
- +[BRCProgress _progressForDocument:group:totalUnitCount:completedUnitCount:]
- +[BRCProgress progressToReplaceUploadProgress:]
- +[BRCProgress progressToReplaceUploadProgress:].cold.1
- +[BRCProgress uploadProgressForDocument:totalUnitCount:completedUnitCount:]
- +[BRCServerChangesApplyUtil shouldForceApplyContentForItem:]
- +[BRCServerChangesApplyUtil_Private localItemHasUnsyncedChanges:si:rank:scheduler:clientZone:zone:isDeleteOfShareRoot:session:].cold.7
- +[BRCSyncContext _contextIdentifierForMangledID:metadata:]
- +[BRCUploadSyncUpRequestsManager _fetchManagersDictionary]
- +[BRCUploadSyncUpRequestsManager _fetchManagersDictionary].cold.1
- +[BRCUploadSyncUpRequestsManager defaultManagerWithPersonaIdentifier:]
- +[BRCUserDefaults _userDefaultsManager].cold.1
- -[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]
- -[BRCAccountSession _registerBackgroundXPCActivities]
- -[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]
- -[BRCBGSystemTaskContext addReference]
- -[BRCBGSystemTaskContext initWithOptions:]
- -[BRCBGSystemTaskContext options]
- -[BRCBGSystemTaskContext releaseReference]
- -[BRCBGSystemTaskContext setOptions:]
- -[BRCClientZone _decreaseSyncUpBatchSizeAfterError]
- -[BRCClientZone _increaseSyncUpBatchSizeAfterSuccess]
- -[BRCClientZone _recreateSyncBudgetsAndThrottlesIfNeeded]
- -[BRCClientZone close].cold.2
- -[BRCClientZone close].cold.3
- -[BRCClientZone close].cold.4
- -[BRCClientZone itemIDsBlockedFromSyncForCZMProcessing]
- -[BRCClientZone parentsOfCZMFaults]
- -[BRCClientZone scheduleResetServerAndClientTruthsForReason:]
- -[BRCClientZone scheduleResetServerAndClientTruthsForReason:completionHandler:]
- -[BRCClientZone scheduleResetServerAndClientTruthsForReason:completionHandler:].cold.1
- -[BRCClientZone scheduleResetServerAndClientTruthsForReason:completionHandler:].cold.2
- -[BRCClientZone updateWithPlist:].cold.1
- -[BRCDaemon _setupCacheDelete]
- -[BRCDaemon resumeIPCAcceptation]
- -[BRCDaemon suspendIPCAcceptation]
- -[BRCDataOrDocsScopeGatherer invalidate].cold.1
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary]
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.1
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.2
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.3
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.4
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.5
- -[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary].cold.6
- -[BRCDiskSpaceReclaimer _asyncAutovacuumIfNeeds:]
- -[BRCDiskSpaceReclaimer _purgeSpaceUnderQueue:withUrgency:]
- -[BRCDiskSpaceReclaimer _purgeSpaceUnderQueue:withUrgency:].cold.1
- -[BRCDiskSpaceReclaimer _purgeSpaceUnderQueue:withUrgency:].cold.2
- -[BRCDiskSpaceReclaimer _vacuumDB:amount:withUrgency:]
- -[BRCDiskSpaceReclaimer cachedNonPurgeableSpace]
- -[BRCDiskSpaceReclaimer cachedPurgeableSpaceForUrgency:]
- -[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]
- -[BRCDiskSpaceReclaimer performOptimizeStorageWithTimeDelta:onDiskAccessTimeDelta:error:]
- -[BRCDiskSpaceReclaimer performOptimizeStorageWithTimeDelta:onDiskAccessTimeDelta:error:].cold.1
- -[BRCDiskSpaceReclaimer purgeSpace:withUrgency:]
- -[BRCDiskSpaceReclaimer renameAndUnlinkInBackgroundItemAt:path:]
- -[BRCDiskSpaceReclaimer urgencyForCacheDeleteUrgency:]
- -[BRCDocumentItem downloadStatus]
- -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:].cold.4
- -[BRCFileProviderDaemonUtils _initWithSyncBubble:isFPFS:]
- -[BRCFileProvidingRequestOperation initWithDocumentItem:client:sessionContext:downloadTrackersManager:]
- -[BRCFileProvidingRequestOperation initWithDocumentItem:client:sessionContext:downloadTrackersManager:].cold.1
- -[BRCFileProvidingRequestOperation(FPFSAdditions) initWithDocumentItem:client:sessionContext:downloadTrackersManager:etagIfLoser:stageFileName:options:]
- -[BRCFileUnlinker initWithCacheDirPath:]
- -[BRCFileUnlinker resume]
- -[BRCFileUnlinker resume].cold.1
- -[BRCLocalStatInfo checkStateWithItemID:logToFile:]
- -[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:asContinuationOf:completion:]
- -[BRCMigrationQueryOperation _updatedContinuationCursor:parentOperation:fetchedRecords:alreadyOnServerTruth:reply:]
- -[BRCNotification aliasSourceAppLibraryID]
- -[BRCNotification generateLogicalExtension:physicalExtension:]
- -[BRCNotification generateLogicalExtension:physicalExtension:].cold.1
- -[BRCNotification generateLogicalExtension:physicalExtension:].cold.2
- -[BRCPipeline .cxx_destruct]
- -[BRCPipeline _armResumeTimer]
- -[BRCPipeline _buildJobPlanForJob:error:]
- -[BRCPipeline _buildJobPlanForJob:error:].cold.1
- -[BRCPipeline _buildJobPlanForJob:error:].cold.2
- -[BRCPipeline _buildJobPlanForJob:error:].cold.3
- -[BRCPipeline _completedJob:forStage:recoveryStage:error:]
- -[BRCPipeline _completedJob:forStage:recoveryStage:error:].cold.1
- -[BRCPipeline _computeStageStringifier]
- -[BRCPipeline _generateProgressForJob:]
- -[BRCPipeline _pauseStageHandlerScheduling]
- -[BRCPipeline _resumeStageHandlerScheduling]
- -[BRCPipeline _sendJob:toStageHandlerWithStageID:]
- -[BRCPipeline _sendJob:toStageHandlerWithStageID:].cold.1
- -[BRCPipeline _setStageJobCompletionHandlers]
- -[BRCPipeline _validateStageHandlers]
- -[BRCPipeline addJob:moreComing:]
- -[BRCPipeline description]
- -[BRCPipeline dumpToContext:]
- -[BRCPipeline initWithName:stageHandlers:]
- -[BRCPipelineJob .cxx_destruct]
- -[BRCPipelineJob initWithCompletionHandler:]
- -[BRCPipelineJob initWithQualityOfService:completionHandler:]
- -[BRCPipelineJob qualityOfService]
- -[BRCPipelineJob subclassDescription]
- -[BRCPipelineJob(InternalPipeline) activeStageID]
- -[BRCPipelineJob(InternalPipeline) advanceJobToInitialStage]
- -[BRCPipelineJob(InternalPipeline) advanceJobToInitialStage].cold.1
- -[BRCPipelineJob(InternalPipeline) advanceJobToNextStage]
- -[BRCPipelineJob(InternalPipeline) advanceJobToNextStage].cold.1
- -[BRCPipelineJob(InternalPipeline) advanceJobToNextStage].cold.2
- -[BRCPipelineJob(InternalPipeline) advanceToRecoveryStage:]
- -[BRCPipelineJob(InternalPipeline) advanceToRecoveryStage:].cold.1
- -[BRCPipelineJob(InternalPipeline) completeWithError:]
- -[BRCPipelineJob(InternalPipeline) completeWithError:].cold.1
- -[BRCPipelineJob(InternalPipeline) descriptionWithContext:]
- -[BRCPipelineJob(InternalPipeline) description]
- -[BRCPipelineJob(InternalPipeline) dumpToContext:]
- -[BRCPipelineJob(InternalPipeline) jobPlan]
- -[BRCPipelineJob(InternalPipeline) setJobPlan:additionalToRequestingStageMap:]
- -[BRCPipelineJob(InternalPipeline) setJobPlan:additionalToRequestingStageMap:].cold.1
- -[BRCPipelineJob(InternalPipeline) setStageStringifier:]
- -[BRCPipelineJobQueue .cxx_destruct]
- -[BRCPipelineJobQueue addJob:withGroupIdentifier:]
- -[BRCPipelineJobQueue dequeueHighestQualityOfServiceJobsWithHandler:]
- -[BRCPipelineJobQueue dequeueHighestQualityOfServiceJobsWithHandler:].cold.1
- -[BRCPipelineJobQueue dumpToContext:]
- -[BRCPipelineJobQueue init]
- -[BRCPipelineJobQueue removeJob:withGroupIdentifier:]
- -[BRCPipelineStageHandlerBase .cxx_destruct]
- -[BRCPipelineStageHandlerBase _asJobCostVendor]
- -[BRCPipelineStageHandlerBase _cancelActiveBatchIfNecessary]
- -[BRCPipelineStageHandlerBase _cancelActiveBatchIfNecessary].cold.1
- -[BRCPipelineStageHandlerBase _cancelActiveBatchIfNecessary].cold.2
- -[BRCPipelineStageHandlerBase _completedJob:withRecoveryStage:error:]
- -[BRCPipelineStageHandlerBase _completedJob:withRecoveryStage:error:].cold.1
- -[BRCPipelineStageHandlerBase _pauseScheduling]
- -[BRCPipelineStageHandlerBase _resumeScheduling]
- -[BRCPipelineStageHandlerBase dealloc]
- -[BRCPipelineStageHandlerBase init]
- -[BRCPipelineStageHandlerBase schedule]
- -[BRCPipelineStageHandlerBase schedule].cold.1
- -[BRCPipelineStageHandlerBase(InternalPipeline) _groupIdentifierForJob:]
- -[BRCPipelineStageHandlerBase(InternalPipeline) _initializeSourceAndQueues]
- -[BRCPipelineStageHandlerBase(InternalPipeline) addJob:]
- -[BRCPipelineStageHandlerBase(InternalPipeline) cancelJob:]
- -[BRCPipelineStageHandlerBase(InternalPipeline) description]
- -[BRCPipelineStageHandlerBase(InternalPipeline) disableScheduling]
- -[BRCPipelineStageHandlerBase(InternalPipeline) dumpToContext:]
- -[BRCPipelineStageHandlerBase(InternalPipeline) enableScheduling]
- -[BRCPipelineStageHandlerBase(InternalPipeline) setupWithInternalPipelineJobCompletionHandler:]
- -[BRCProgress _updateToBeProgressForDocument:group:totalUnitCount:completedUnitCount:]
- -[BRCProgress initWithGroup:session:]
- -[BRCProgress setCompletedUnitCount:]
- -[BRCProgress setSession:group:]
- -[BRCQueryItemUtil contentPolicyForItemInfo:sessionContext:]
- -[BRCQueryItemUtil contentPolicyForRootContainerWithSessionContext:]
- -[BRCRequestData .cxx_destruct]
- -[BRCRequestData copyWithZone:]
- -[BRCRequestData description]
- -[BRCRequestData description].cold.1
- -[BRCRequestData finishBlock]
- -[BRCRequestData initWithProgress:requestType:finishBlock:]
- -[BRCRequestData progress]
- -[BRCRequestData requestType]
- -[BRCServerItem appLibraryForRootItem]
- -[BRCServerItem appLibraryForRootItem].cold.1
- -[BRCServerItem appLibraryForRootItem].cold.2
- -[BRCSharingAcceptFlowOperation _checkIfShouldWaitUntilDownloadCompletion_step]
- -[BRCSharingAcceptFlowOperation _checkIfShouldWaitUntilDownloadCompletion_step].cold.1
- -[BRCSharingAcceptFlowOperation _setSpotlightAttribute_step]
- -[BRCSharingAcceptFlowOperation _setSpotlightAttribute_step].cold.1
- -[BRCSharingAcceptFlowOperation initWithShareMetadata:client:sessionContext:userNotifier:userActionsNavigator:]
- -[BRCStageRegistry _garbageCollectSpace:]
- -[BRCStageRegistry _garbageCollectUnusedLiveItems]
- -[BRCStageRegistry _purgeSpaceUnderQueue:withUrgency:]
- -[BRCStageRegistry garbageCollectSpace:]
- -[BRCStageRegistry garbageCollectSpace:].cold.1
- -[BRCStageRegistry purgeGraveyardSpace:withUrgency:]
- -[BRCStageRegistry purgeGraveyardSpace:withUrgency:].cold.1
- -[BRCStageRegistry purgeSpace:withUrgency:]
- -[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]
- -[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:].cold.1
- -[BRCSyncContext _buildBGSystemTaskIdentifierForCKOperation:]
- -[BRCSyncContext _cancelBGSystemTasks]
- -[BRCSyncContext _cancelBgSystemTaskIfNeededForCKOperation:]
- -[BRCSyncContext _resumeAllDownloadStreams]
- -[BRCSyncContext _setupBGSystemTaskCompletionFor:]
- -[BRCSyncContext _setupBGSystemTaskCompletionFor:].cold.1
- -[BRCSyncContext _updateSubmittedBGSystemTasksWithState:]
- -[BRCSyncContext _updateSubmittedBGSystemTasksWithState:].cold.1
- -[BRCSyncContext _updateSubmittedBGSystemTasksWithState:submittedBGSystemTaskIdentifiers:]
- -[BRCSyncContext _updateWifiOnlyBGSystemTaskWithCancelledTaskIdentifiers:inexpensiveNetworkConnectivity:]
- -[BRCSyncContext addOperation:allowsCellularAccess:asCompletionOf:]
- -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:asCompletionOf:]
- -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:asCompletionOf:].cold.1
- -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:asCompletionOf:].cold.2
- -[BRCSyncContext addOperation:allowsCellularAccess:nonDiscretionary:asCompletionOf:].cold.3
- -[BRCSyncContext dealloc]
- -[BRCSyncContext numberOfSubmittedBGSystemTasks]
- -[BRCSyncContext readerThrottle]
- -[BRCSyncContext setupIfNeeded].cold.1
- -[BRCSyncContext submittedBGSystemTaskIdentifiers]
- -[BRCSyncUpOperation _handleErrorForRecord:inZone:error:].cold.2
- -[BRCSyncUpOperationBuilder _checkIfShouldDedicateOpToPCSChainingItem:].cold.1
- -[BRCSystemResourcesManager _didReceiveMemoryWarning]
- -[BRCSystemResourcesManager _didReceiveMemoryWarning].cold.1
- -[BRCSystemResourcesManager _initLowMemory]
- -[BRCSystemResourcesManager _initLowMemory].cold.1
- -[BRCSystemResourcesManager _invalidateLowMemory]
- -[BRCSystemResourcesManager addLowMemoryObserver:]
- -[BRCSystemResourcesManager removeLowMemoryObserver:]
- -[BRCUploadSyncUpRequestsManager .cxx_destruct]
- -[BRCUploadSyncUpRequestsManager _callFinishBlockOnDataRequest:finishError:]
- -[BRCUploadSyncUpRequestsManager _initWithPersonaIdentifier:]
- -[BRCUploadSyncUpRequestsManager _invalidateRequestsTableWithNewSource:]
- -[BRCUploadSyncUpRequestsManager cancelRequestForIdentifier:error:]
- -[BRCUploadSyncUpRequestsManager dumpToContext:]
- -[BRCUploadSyncUpRequestsManager finishRequestForIdentifer:finishError:error:]
- -[BRCUploadSyncUpRequestsManager finishRequestForItemsInZoneRowID:finishError:]
- -[BRCUploadSyncUpRequestsManager finishRequestForItemsInZoneRowID:finishError:].cold.1
- -[BRCUploadSyncUpRequestsManager getProgressForIdentifier:]
- -[BRCUploadSyncUpRequestsManager invalidateRequestsOfClient:]
- -[BRCUploadSyncUpRequestsManager invalidateRequestsOfClient:].cold.1
- -[BRCUploadSyncUpRequestsManager registerRequestForIdentifier:requestType:requestSource:progress:finishBlock:error:]
- -[BRCUserDefaults _loadObjectForKey:inheritFromGlobal:suiteName:validateWithBlock:]
- -[BRCUserDefaults _loadObjectForKey:inheritFromGlobal:suiteName:validateWithBlock:].cold.1
- -[BRCUserDefaults _shouldRampForKey:accountFacade:].cold.1
- -[BRCUserDefaults _shouldRampForKey:accountFacade:].cold.2
- -[BRCUserDefaults _shouldRampForKey:accountFacade:].cold.3
- -[BRCUserDefaults _shouldRampForKey:accountFacade:].cold.4
- -[BRCUserDefaults accessTimeDeltaInHighUrgency]
- -[BRCUserDefaults accessTimeDeltaInLowUrgency]
- -[BRCUserDefaults accessTimeDeltaInMedUrgency]
- -[BRCUserDefaults accessTimeDeltaInVeryHighUrgency]
- -[BRCUserDefaults cacheDeletePushBGSystemTaskConfig]
- -[BRCUserDefaults dbFixupContentPolicyRecoverAfterTimeInterval]
- -[BRCUserDefaults discretionaryOperationBGSystemTaskConfigForBackgroundContext]
- -[BRCUserDefaults discretionaryOperationBGSystemTaskConfigForForegroundContext]
- -[BRCUserDefaults discretionaryOperationBGSystemTaskConfigWithForegroundState:]
- -[BRCUserDefaults graveyardAgeDeltaInLowUrgency]
- -[BRCUserDefaults graveyardAgeDeltaInMedUrgency]
- -[BRCUserDefaults initAsGlobalWithServerConfiguration:]
- -[BRCUserDefaults initWithServerConfiguration:globalUserDefaults:clientZoneIdentifier:]
- -[BRCUserDefaults objectForKey:inheritFromGlobal:suiteName:validateWithBlock:]
- -[BRCUserDefaults onDiskAccessTimeDeltaInHighUrgency]
- -[BRCUserDefaults onDiskAccessTimeDeltaInLowUrgency]
- -[BRCUserDefaults onDiskAccessTimeDeltaInMedUrgency]
- -[BRCUserDefaults onDiskAccessTimeDeltaInVeryHighUrgency]
- -[BRCUserDefaults readerThrottleParams]
- -[BRCUserDefaults spotlightIndexingEnabled]
- -[BRCUserDefaults useBGSTForSchedulingDiscretionaryOperations]
- -[BRCXPCRegularIPCsClient backupDatabaseWithURLWrapper:reply:]
- -[BRCXPCRegularIPCsClient computePurgeableSpaceForAllUrgenciesWithReply:]
- -[BRCXPCRegularIPCsClient dropSpotlightIndexWithReply:]
- -[BRCXPCRegularIPCsClient purgeAmount:withUrgency:reply:]
- -[BRCXPCRegularIPCsClient reclaimAmount:withUrgency:reply:]
- -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]
- -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:].cold.1
- -[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:].cold.2
- -[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:completionHandler:]
- -[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:additionalAttrs:completionHandler:]
- -[BRContainer(Daemon) currentStatus]
- -[BRContainer(Daemon) currentStatus].cold.1
- -[BRContainer(Daemon) lastServerUpdate]
- -[BRContainer(Daemon) lastServerUpdate].cold.1
- -[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]
- -[NSProgress(BRCAdditions) brc_publish]
- -[NSProgress(BRCAdditions) brc_publish].cold.1
- -[NSProgress(BRCAdditions) brc_unpublish]
- -[NSProgress(BRCAdditions) brc_unpublish].cold.1
- -[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:asCompletionOf:]
- -[_BRCOperation addSubOperation:asCompletionOf:]
- -[_BRCOperation addSubOperation:asCompletionOf:].cold.1
- BRCMigrateLegacyUbiquityRoot.cold.1
- BRCMigrateLegacyUbiquityRoot.cold.2
- BRCMigrateLegacyUbiquityRoot.cold.3
- BRCMigrateLegacyUbiquityRoot.cold.4
- BRCMigrateLegacyUbiquityRoot.cold.5
- BRCMigrateLegacyUbiquityRoot.cold.6
- BRCRootIsOwnedByUbd.cold.1
- BRCRootIsOwnedByUbd.cold.2
- BRCSyncContextDidBecomeForeground_block_invoke.__personaOnceToken
- BRCSyncContextDidBecomeForeground_block_invoke.__personalPersona
- GCC_except_table111
- GCC_except_table129
- GCC_except_table145
- GCC_except_table149
- GCC_except_table167
- GCC_except_table174
- GCC_except_table176
- GCC_except_table188
- GCC_except_table191
- GCC_except_table193
- GCC_except_table198
- GCC_except_table200
- GCC_except_table203
- GCC_except_table211
- GCC_except_table213
- GCC_except_table216
- GCC_except_table218
- GCC_except_table226
- GCC_except_table231
- GCC_except_table233
- GCC_except_table236
- GCC_except_table238
- GCC_except_table241
- GCC_except_table243
- GCC_except_table246
- GCC_except_table248
- GCC_except_table257
- GCC_except_table259
- GCC_except_table264
- GCC_except_table266
- GCC_except_table268
- GCC_except_table270
- GCC_except_table280
- GCC_except_table281
- GCC_except_table285
- GCC_except_table289
- GCC_except_table291
- GCC_except_table302
- GCC_except_table303
- GCC_except_table304
- GCC_except_table305
- GCC_except_table312
- GCC_except_table314
- GCC_except_table318
- GCC_except_table320
- GCC_except_table328
- GCC_except_table352
- GCC_except_table354
- GCC_except_table360
- GCC_except_table362
- GCC_except_table376
- GCC_except_table389
- GCC_except_table394
- GCC_except_table396
- GCC_except_table403
- GCC_except_table407
- GCC_except_table415
- GCC_except_table420
- GCC_except_table431
- GCC_except_table438
- GCC_except_table443
- GCC_except_table449
- GCC_except_table452
- GCC_except_table456
- GCC_except_table457
- GCC_except_table459
- GCC_except_table466
- GCC_except_table469
- GCC_except_table472
- GCC_except_table475
- GCC_except_table477
- GCC_except_table484
- GCC_except_table491
- GCC_except_table497
- GCC_except_table502
- GCC_except_table505
- GCC_except_table511
- GCC_except_table513
- GCC_except_table522
- GCC_except_table524
- GCC_except_table526
- GCC_except_table529
- GCC_except_table69
- GCC_except_table91
- GCC_except_table93
- OBJC_IVAR_$_BRCAccountSession._isInCarry
- OBJC_IVAR_$_BRCBGSystemTaskContext._options
- OBJC_IVAR_$_BRCBGSystemTaskContext._referenceCounter
- OBJC_IVAR_$_BRCClientZone._allItemsDidUploadTrackers
- OBJC_IVAR_$_BRCClientZone._appliedTombstoneRanks
- OBJC_IVAR_$_BRCClientZone._blockedOperationsOnInitialSync
- OBJC_IVAR_$_BRCClientZone._currentSyncDownBarriers
- OBJC_IVAR_$_BRCClientZone._directoriesCreatedLastSyncUp
- OBJC_IVAR_$_BRCClientZone._downloadedBlockToPerformForItemID
- OBJC_IVAR_$_BRCClientZone._faultsLiveBarriers
- OBJC_IVAR_$_BRCClientZone._fetchParentOperations
- OBJC_IVAR_$_BRCClientZone._fetchRecentsOperation
- OBJC_IVAR_$_BRCClientZone._invokeFetchRecentsOperation
- OBJC_IVAR_$_BRCClientZone._itemIDsBlockedFromSyncForCZMProcessing
- OBJC_IVAR_$_BRCClientZone._lastAttemptedSyncDownDate
- OBJC_IVAR_$_BRCClientZone._lastInsertedRank
- OBJC_IVAR_$_BRCClientZone._lastSyncDownDate
- OBJC_IVAR_$_BRCClientZone._lastSyncDownError
- OBJC_IVAR_$_BRCClientZone._lastSyncUpError
- OBJC_IVAR_$_BRCClientZone._lastSyncUpErrorWasOnChainedItem
- OBJC_IVAR_$_BRCClientZone._locateBlocksToPerformForRecordID
- OBJC_IVAR_$_BRCClientZone._locateRecordOperations
- OBJC_IVAR_$_BRCClientZone._locateRecordsOperationThrottle
- OBJC_IVAR_$_BRCClientZone._nextIdleHandlers
- OBJC_IVAR_$_BRCClientZone._nextSyncDownBarriers
- OBJC_IVAR_$_BRCClientZone._onDiskBlockToPerformForItemID
- OBJC_IVAR_$_BRCClientZone._osNameRequiredToSync
- OBJC_IVAR_$_BRCClientZone._outOfBandSyncOperations
- OBJC_IVAR_$_BRCClientZone._parentsOfCZMFaults
- OBJC_IVAR_$_BRCClientZone._readerThrottle
- OBJC_IVAR_$_BRCClientZone._recursiveListOperations
- OBJC_IVAR_$_BRCClientZone._requestID
- OBJC_IVAR_$_BRCClientZone._resetAfterAppUninstallTimer
- OBJC_IVAR_$_BRCClientZone._resetTimer
- OBJC_IVAR_$_BRCClientZone._runningListOperations
- OBJC_IVAR_$_BRCClientZone._serverStitchingOperationThrottle
- OBJC_IVAR_$_BRCClientZone._shouldShowiCloudDriveAppInstallationNotification
- OBJC_IVAR_$_BRCClientZone._syncDeadlineSource
- OBJC_IVAR_$_BRCClientZone._syncDeadlineSourceResumer
- OBJC_IVAR_$_BRCClientZone._syncDownBlockToPerformForBookmarkData
- OBJC_IVAR_$_BRCClientZone._syncDownBlockToPerformForItemID
- OBJC_IVAR_$_BRCClientZone._syncDownDependencies
- OBJC_IVAR_$_BRCClientZone._syncDownGroup
- OBJC_IVAR_$_BRCClientZone._syncDownOperation
- OBJC_IVAR_$_BRCClientZone._syncDownThrottle
- OBJC_IVAR_$_BRCClientZone._syncState
- OBJC_IVAR_$_BRCClientZone._syncThrottles
- OBJC_IVAR_$_BRCClientZone._syncUpBackoffRatio
- OBJC_IVAR_$_BRCClientZone._syncUpBatchSizeMultiplier
- OBJC_IVAR_$_BRCClientZone._syncUpBudget
- OBJC_IVAR_$_BRCClientZone._syncUpOperation
- OBJC_IVAR_$_BRCClientZone._syncUpRetryAfter
- OBJC_IVAR_$_BRCClientZone._syncUpThrottle
- OBJC_IVAR_$_BRCClientZone._taskTracker
- OBJC_IVAR_$_BRCFileProviderDaemonUtils._isFPFS
- OBJC_IVAR_$_BRCFileProvidingRequestOperation._appLibrariesMonitored
- OBJC_IVAR_$_BRCFileProvidingRequestOperation._client
- OBJC_IVAR_$_BRCNotification._aliasSourceAppLibraryID
- OBJC_IVAR_$_BRCPipeline._cancelledJobs
- OBJC_IVAR_$_BRCPipeline._name
- OBJC_IVAR_$_BRCPipeline._pipelineAutoResumeTimer
- OBJC_IVAR_$_BRCPipeline._queue
- OBJC_IVAR_$_BRCPipeline._stageHandlers
- OBJC_IVAR_$_BRCPipeline._stageStringifier
- OBJC_IVAR_$_BRCPipelineJob._additionalToRequestingStageMap
- OBJC_IVAR_$_BRCPipelineJob._completionHandler
- OBJC_IVAR_$_BRCPipelineJob._currentStageID
- OBJC_IVAR_$_BRCPipelineJob._jobPlan
- OBJC_IVAR_$_BRCPipelineJob._qualityOfService
- OBJC_IVAR_$_BRCPipelineJob._stageStringifier
- OBJC_IVAR_$_BRCPipelineJob._stageToRecoveryPlanMap
- OBJC_IVAR_$_BRCPipelineJobQueue._activeQOSValues
- OBJC_IVAR_$_BRCPipelineJobQueue._qosToGroupingToJobMapping
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._activelyExecutingJobs
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._activelyExecutingProgress
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._cancelledActivelyExecutingJobs
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._enqueuedJobs
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._handlerQueue
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._schedulingEnabled
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._schedulingQueue
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._schedulingSource
- OBJC_IVAR_$_BRCPipelineStageHandlerBase._suspended
- OBJC_IVAR_$_BRCRequestData._finishBlock
- OBJC_IVAR_$_BRCRequestData._progress
- OBJC_IVAR_$_BRCRequestData._requestType
- OBJC_IVAR_$_BRCSharingAcceptFlowOperation._xpcClient
- OBJC_IVAR_$_BRCStageRegistry._stageDirectoryFileID
- OBJC_IVAR_$_BRCSyncContext._notifyTokenForFramework
- OBJC_IVAR_$_BRCSyncContext._readerThrottle
- OBJC_IVAR_$_BRCSyncContext._submittedBGSystemTaskIdentifiers
- OBJC_IVAR_$_BRCSystemResourcesManager._lowMemoryObservers
- OBJC_IVAR_$_BRCUploadSyncUpRequestsManager._latestSourceIdentifier
- OBJC_IVAR_$_BRCUploadSyncUpRequestsManager._personaIdentifer
- OBJC_IVAR_$_BRCUploadSyncUpRequestsManager._requestsByItemGlobalID
- OBJC_IVAR_$_BRCUploadSyncUpRequestsManager._zoneIDToItemIDs
- OBJC_IVAR_$_BRQueryItem._parentPath
- OBJC_IVAR_$_BRQueryItem._physicalName
- _BRCBGSystemTaskRateLimitConfigurationName
- _BRCMigrateLegacyUbiquityRoot
- _BRCPipelineStageNone
- _BRCRootIsOwnedByUbd
- _BRCTouchRootMergeWitness
- _BRNotifyNameForForegroundChangeWithContainerID
- _CacheDeleteRegisterInfoCallbacks
- _NSFilePosixPermissions
- _NSURLCreationDateKey
- _NSURLIsHiddenKey
- _OBJC_CLASS_$_BRCBGSystemTaskContext
- _OBJC_CLASS_$_BRCPipeline
- _OBJC_CLASS_$_BRCPipelineJob
- _OBJC_CLASS_$_BRCPipelineJobQueue
- _OBJC_CLASS_$_BRCPipelineStageHandlerBase
- _OBJC_CLASS_$_BRCRequestData
- _OBJC_CLASS_$_BRCUploadSyncUpRequestsManager
- _OBJC_METACLASS_$_BRCBGSystemTaskContext
- _OBJC_METACLASS_$_BRCPipeline
- _OBJC_METACLASS_$_BRCPipelineJob
- _OBJC_METACLASS_$_BRCPipelineJobQueue
- _OBJC_METACLASS_$_BRCPipelineStageHandlerBase
- _OBJC_METACLASS_$_BRCRequestData
- _OBJC_METACLASS_$_BRCUploadSyncUpRequestsManager
- __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.83
- __102-[BRCUserNotificationRequestAccessRequestID _approveRequester:share:sessionContext:completionHandler:]_block_invoke.83.cold.1
- __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.220
- __104-[BRCXPCRegularIPCsClient(FPFSAdditions) validateConnectionDomainWithDomainIdentifier:databaseID:reply:]_block_invoke.220.cold.1
- __105-[BRCXPCRegularIPCsClient(FPFSAdditions) capabilityWhenTryingToReparentItemIdentifier:toNewParent:reply:]_block_invoke.167
- __105-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:completionHandler:]_block_invoke.129
- __105-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:completionHandler:]_block_invoke.129.cold.1
- __105-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:completionHandler:]_block_invoke.133
- __107-[BRCXPCRegularIPCsClient(FPFSAdditions) getPublishedURLForItemIdentifier:forStreaming:requestedTTL:reply:]_block_invoke.179
- __107-[BRCXPCRegularIPCsClient(FPFSAdditions) getPublishedURLForItemIdentifier:forStreaming:requestedTTL:reply:]_block_invoke.179.cold.1
- __108-[BRCXPCRegularIPCsClient(FPFSAdditions) _fetchLatestContentRevisionAndSharingStateForItemIdentifier:reply:]_block_invoke.195
- __109-[BRCXPCRegularIPCsClient startOperation:toProcessSubitemsWithItemID:maxSubsharesFailures:processType:reply:]_block_invoke.778
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.119
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.119.cold.1
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.119.cold.2
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.123
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.123.cold.1
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.124
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.124.cold.1
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.126
- __109-[BRCXPCRegularIPCsClient(FPFSAdditions) startDownloadFileObject:existingContents:options:etagIfLoser:reply:]_block_invoke.126.cold.1
- __110-[BRCXPCRegularIPCsClient(FPFSAdditions) setiWorkPublishingInfoForItemIdentifier:isForPublish:readonly:reply:]_block_invoke.184
- __115+[BRCServerChangesApplyUtil handleApplyChangesForUnliveServerItem:isDeleteOfShareRoot:rank:scheduler:zone:session:]_block_invoke.36
- __115-[BRCMigrationQueryOperation _updatedContinuationCursor:parentOperation:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke.55
- __115-[BRCMigrationQueryOperation _updatedContinuationCursor:parentOperation:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke.58
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.111
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.115
- __118-[BRCUserNotificationRequestAccessRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.115.cold.1
- __120-[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.246
- __120-[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke.cold.1
- __123-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:asContinuationOf:completion:]_block_invoke.65
- __123-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:asContinuationOf:completion:]_block_invoke.67
- __123-[BRCXPCRegularIPCsClient(FPFSAdditions) _refreshLatestRevisionAndSharingStateForItemIdentifier:retryOnApplyFailure:reply:]_block_invoke.189
- __125-[BRCXPCRegularIPCsClient(FPFSAdditions) uploadItemIdentifier:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.255
- __126-[BRCUserNotificationRequestAccessApprovedRequestID performOnActionWithNotificationResponse:sessionContext:completionHandler:]_block_invoke.197
- __130-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:additionalAttrs:completionHandler:]_block_invoke.136
- __130-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:additionalAttrs:completionHandler:]_block_invoke.137
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.52
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.56
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.60
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.1
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.60.cold.2
- __135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke.67
- __148-[BRCServerZone didSyncDownRequestID:serverChangeToken:editedRecords:deletedRecordIDs:deletedShareRecordIDs:allocRankZones:caughtUp:pendingChanges:]_block_invoke.269
- __18-[BRCDaemon start]_block_invoke.112
- __22-[BRCClientZone close]_block_invoke.91
- __23-[BRCClientZone resume]_block_invoke.88
- __23-[BRCClientZone resume]_block_invoke.90
- __23-[BRCDaemon selfCheck:]_block_invoke.162
- __25-[BRCFSUploader schedule]_block_invoke.166
- __26-[BRCAccountSession close]_block_invoke.385
- __26-[BRCStageRegistry resume]_block_invoke.181
- __27-[BRCClientZone _startSync]_block_invoke.199
- __27-[BRCClientZone _startSync]_block_invoke.203
- __27-[BRCClientZone _startSync]_block_invoke.203.cold.1
- __27-[BRCClientZone _startSync]_block_invoke.203.cold.2
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.54
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.60
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.60.cold.1
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.61
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.63
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.69
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.77
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.77.cold.1
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.77.cold.2
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.77.cold.3
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.81
- __30-[BRCDaemon _setupCacheDelete]_block_invoke.cold.1
- __30-[BRCDaemon _setupCacheDelete]_block_invoke_2.66
- __30-[BRCDaemon _setupCacheDelete]_block_invoke_2.82
- __30-[BRCDaemon _setupCacheDelete]_block_invoke_2.82.cold.1
- __30-[BRCDaemon _setupCacheDelete]_block_invoke_2.82.cold.2
- __30-[BRCDaemon _setupCacheDelete]_block_invoke_2.82.cold.3
- __30-[BRCNotificationPipe __flush]_block_invoke.145
- __30-[BRCNotificationPipe __flush]_block_invoke.146
- __33-[BRCPipeline addJob:moreComing:]_block_invoke.cold.1
- __34-[BRCAccountsManager loadAccounts]_block_invoke.36
- __34-[BRCAccountsManager loadAccounts]_block_invoke.36.cold.1
- __34-[BRCAccountsManager loadAccounts]_block_invoke.43
- __37-[BRCAccountSession destroyLocalData]_block_invoke.420
- __37-[BRCAccountSession destroyLocalData]_block_invoke.420.cold.1
- __37-[BRCServerZone forceMoveToCloudDocs]_block_invoke.297
- __38-[BRCAccountSession resumeIfNecessary]_block_invoke.366
- __39-[BRCClientZone addSyncDownDependency:]_block_invoke.194
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.253
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.257
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.257.cold.1
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.257.cold.2
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.257.cold.3
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.257.cold.4
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.265
- __39-[BRCClientZone notifyClient:whenIdle:]_block_invoke.265.cold.1
- __39-[BRCPipeline _generateProgressForJob:]_block_invoke.44
- __39-[BRCPipeline _generateProgressForJob:]_block_invoke.44.cold.1
- __39-[BRCPipeline _generateProgressForJob:]_block_invoke.44.cold.2
- __39-[BRCPipelineStageHandlerBase schedule]_block_invoke.85
- __39-[BRCPipelineStageHandlerBase schedule]_block_invoke.85.cold.1
- __39-[BRCServerZone collectTombstoneRanks:]_block_invoke.283
- __39-[BRCXPCClient _setupAppLibrary:error:]_block_invoke.103
- __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.174
- __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.174.cold.1
- __40-[BRCDaemon networkReachabilityChanged:]_block_invoke.178
- __40-[BRCDaemon networkReachabilityChanged:]_block_invoke_2.179
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.322
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.327
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.328
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.332
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.332.cold.1
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.333
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.336
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.336.cold.1
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.348
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke.357
- __41-[BRCAccountSession _fixupItemsAtStartup]_block_invoke_2.340
- __42-[BRCAppLibrary _activateState:origState:]_block_invoke.35
- __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.228
- __43-[BRCAccountSession _reportBasehashSalting]_block_invoke.228.cold.1
- __43-[BRCStageRegistry _removeUnusedXattrBlobs]_block_invoke.150
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke.641
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_2.642
- __43-[BRCSyncHealthReport telemetryErrorEvents]_block_invoke_3.643
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424.cold.1
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424.cold.2
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424.cold.3
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.424.cold.4
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.431
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.431.cold.1
- __45-[BRCAccountSession _loadClientZonesFromDisk]_block_invoke.434
- __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.463
- __45-[BRCAccountSession destroySharedClientZone:]_block_invoke.463.cold.1
- __45-[BRCXPCRegularIPCsClient getContainersByID:]_block_invoke.360
- __45-[BRCXPCRegularIPCsClient getContainersByID:]_block_invoke.360.cold.1
- __46-[BRCDirectoryItem _deleteFromDB:keepAliases:]_block_invoke.116
- __46-[BRCFSUploader rescheduleJobsPendingCellular]_block_invoke.121
- __46-[BRCXPCRegularIPCsClient getSyncState:reply:]_block_invoke.514
- __46-[BRCXPCRegularIPCsClient resetBudgets:reply:]_block_invoke.373
- __47-[BRCAccountsManager enumerateAccountHandlers:]_block_invoke.69
- __47-[BRCAccountsManager enumerateAccountHandlers:]_block_invoke.69.cold.1
- __47-[BRCClientZone _crossZoneMoveDocumentsToZone:]_block_invoke.325
- __47-[BRCNotificationPipe processUpdates:withRank:]_block_invoke.142
- __48-[BRCAccountSession openWithError:pushWorkloop:]_block_invoke.177
- __48-[BRCAccountSession openWithError:pushWorkloop:]_block_invoke.181
- __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.147
- __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.147.cold.1
- __48-[BRCDaemon listener:shouldAcceptNewConnection:]_block_invoke.155
- __48-[BRCDiskSpaceReclaimer initWithAccountSession:]_block_invoke.3
- __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.803
- __48-[BRCXPCRegularIPCsClient willAcceptShareAtURL:]_block_invoke.803.cold.1
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.491
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke.493
- __49-[BRCAccountSession _cloudDocsAppsListDidChange:]_block_invoke_2.494
- __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.377
- __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.378
- __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.379
- __49-[BRCClientZone fetchRecentAndFavoriteDocuments:]_block_invoke.384
- __49-[BRCStageRegistry removeDatabaseObjectsForZone:]_block_invoke.146
- __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.515
- __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.519
- __49-[BRCSyncHealthReport generateReportWithSession:]_block_invoke.577
- __50-[BRCServerZone _updateParticipantsTableForShare:]_block_invoke.191
- __50-[BRCSyncContext _setupBGSystemTaskCompletionFor:]_block_invoke.cold.1
- __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.133
- __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.134
- __51-[BRCClientZone handleSaltingErrorIfNeeded:record:]_block_invoke.135
- __51-[BRCFSUploader _scheduleQuotaFetchForDefaultOwner]_block_invoke.298
- __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.185
- __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.194
- __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke.197
- __53-[BRCAccountSession _pcsChainAllItemsWithSystemTask:]_block_invoke_2.199
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.296.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.300
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.306.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.313.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.317
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.cold.1
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.cold.2
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.cold.3
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke.cold.4
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.297
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.307
- __53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2.314
- __53-[BRCStageRegistry _garbageCollectDeltaSyncDatabases]_block_invoke.136
- __53-[BRCXPCRegularIPCsClient currentNotifRankWithReply:]_block_invoke.584
- __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.185
- __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.186
- __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.187.cold.1
- __54-[BRCNotificationPipe _watchItem:options:gatherReply:]_block_invoke.188.cold.1
- __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.137
- __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.137.cold.1
- __54-[BRCSyncContext forceContainerForegroundForDuration:]_block_invoke.137.cold.2
- __54-[BRCXPCRegularIPCsClient forceSyncContainerID:reply:]_block_invoke.465
- __54-[BRCXPCRegularIPCsClient forceSyncContainerID:reply:]_block_invoke.466
- __54-[BRCXPCRegularIPCsClient getContainersNeedingUpload:]_block_invoke.503
- __54-[BRCXPCRegularIPCsClient getContainersNeedingUpload:]_block_invoke.506
- __54-[BRCXPCRegularIPCsClient userVerifiedTermsWithReply:]_block_invoke.500
- __54-[BRCXPCRegularIPCsClient userVerifiedTermsWithReply:]_block_invoke.500.cold.1
- __54-[BRCXPCRegularIPCsClient zoneNameForContainer:reply:]_block_invoke.448
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.15
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.15.cold.1
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.15.cold.2
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.15.cold.3
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.15.cold.4
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29.cold.1
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29.cold.2
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29.cold.3
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29.cold.4
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.29.cold.5
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36.cold.1
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36.cold.2
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36.cold.3
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36.cold.4
- __55-[BRCAnalyticsReporter registerBackgroundXPCActivities]_block_invoke.36.cold.5
- __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.877
- __55-[BRCXPCRegularIPCsClient waitUntilIdle:timeout:reply:]_block_invoke.881
- __56-[BRCClientZone(BRCZoneReset) _reset:completionHandler:]_block_invoke.13
- __56-[BRCPipelineStageHandlerBase(InternalPipeline) addJob:]_block_invoke.cold.1
- __56-[BRCPipelineStageHandlerBase(InternalPipeline) addJob:]_block_invoke.cold.2
- __56-[BRCXPCRegularIPCsClient dumpCoordinationInfoTo:reply:]_block_invoke.414
- __56-[BRCXPCRegularIPCsClient dumpCoordinationInfoTo:reply:]_block_invoke.417
- __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.808
- __56-[BRCXPCRegularIPCsClient keepDataLocalOnSignOut:reply:]_block_invoke.808.cold.1
- __56-[BRCXPCRegularIPCsClient presyncContainerWithID:reply:]_block_invoke.314
- __56-[BRCXPCRegularIPCsClient updateContainerMetadataForID:]_block_invoke.320
- __56-[BRCXPCRegularIPCsClient updateContainerMetadataForID:]_block_invoke.323
- __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.473
- __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.473.cold.1
- __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.473.cold.2
- __57-[BRCClientZone performBlock:whenItemWithIDIsDownloaded:]_block_invoke.474
- __57-[BRCFSUploader _computeRecordForJobID:item:syncContext:]_block_invoke.195
- __57-[BRCXPCRegularIPCsClient printStatus:containerID:reply:]_block_invoke.385
- __57-[BRCXPCRegularIPCsClient printStatus:containerID:reply:]_block_invoke.388
- __58-[BRCAccountSession getOrCreateSharedZones:shareAcceptOp:]_block_invoke.474
- __58-[BRCFetchRecordSubResourcesOperation _scheduleXattrFetch]_block_invoke.55
- __58-[BRCFetchRecordSubResourcesOperation _scheduleXattrFetch]_block_invoke.55.cold.1
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.544
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.544.cold.1
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.551
- __58-[BRCXPCRegularIPCsClient resolveBookmarkDataToURL:reply:]_block_invoke.554
- __58-[BRCXPCRegularIPCsClient resumeSyncConsistencyWithReply:]_block_invoke.477
- __58-[BRCXPCRegularIPCsClient resumeSyncConsistencyWithReply:]_block_invoke.478
- __58-[BRCXPCRegularIPCsClient updateAccountDisplayName:reply:]_block_invoke.498
- __58-[BRCXPCRegularIPCsClient updateAccountDisplayName:reply:]_block_invoke.498.cold.1
- __59-[BRCClientZone _dumpItemsToContext:includeAllItems:error:]_block_invoke.571
- __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.461
- __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.461.cold.1
- __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke.465
- __59-[BRCClientZone performBlock:whenItemWithRecordIDIsOnDisk:]_block_invoke_2.466
- __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.42
- __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.42.cold.1
- __59-[BRCFetchRecordSubResourcesOperation _scheduleDeserialize]_block_invoke.44
- __59-[BRCPipelineJob(InternalPipeline) descriptionWithContext:]_block_invoke.39
- __59-[BRCPipelineJob(InternalPipeline) descriptionWithContext:]_block_invoke.45
- __59-[BRCPipelineStageHandlerBase(InternalPipeline) cancelJob:]_block_invoke.cold.1
- __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.375
- __59-[BRCServerZone dumpTablesToContext:includeAllItems:error:]_block_invoke.375.cold.1
- __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.481
- __60-[BRCAccountSession fetchUserRecordIDWithCompletionHandler:]_block_invoke.482
- __60-[BRCFetchRecordSubResourcesOperation _prepareToSaveRecords]_block_invoke.64
- __60-[BRCFetchRecordSubResourcesOperation _prepareToSaveRecords]_block_invoke.67
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.1
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.2
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.3
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.4
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.5
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.6
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.178.cold.7
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.188
- __60-[BRCSharingAcceptFlowOperation _createSideFaultOnDisk_step]_block_invoke.194
- __60-[BRCSharingAcceptFlowOperation _showSharingJoinDialog_step]_block_invoke.148
- __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.737
- __60-[BRCXPCRegularIPCsClient createSharingInfoForItemID:reply:]_block_invoke.737.cold.1
- __61-[BRCAccountSession _saltPartiallySaltedItemsWithSystemTask:]_block_invoke.208
- __61-[BRCAccountSession _saltPartiallySaltedItemsWithSystemTask:]_block_invoke.211
- __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.269
- __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.269.cold.1
- __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.269.cold.2
- __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.273
- __61-[BRCClientZone syncDownOperation:didFinishWithError:status:]_block_invoke.277
- __61-[BRCSharingAcceptFlowOperation _locateSharedItemOnDisk_step]_block_invoke.222
- __61-[BRCSyncContext initWithSession:contextIdentifier:isShared:]_block_invoke.49
- __61-[BRCSyncContext initWithSession:contextIdentifier:isShared:]_block_invoke.57
- __61-[BRCSyncContext initWithSession:contextIdentifier:isShared:]_block_invoke.61
- __62-[BRCSharingAcceptFlowOperation _locateSharedItemOnOwner_step]_block_invoke.163
- __62-[BRCXPCRegularIPCsClient copyCurrentUserIdentifierWithReply:]_block_invoke.726
- __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke.cold.1
- __63-[BRCClientZone _scheduleZoneResetForUninstalledAppIfNecessary]_block_invoke.cold.2
- __63-[BRCClientZone(BRCZoneReset) scheduleReset:completionHandler:]_block_invoke.9
- __63-[BRCClientZone(BRCZoneReset) scheduleReset:completionHandler:]_block_invoke.9.cold.1
- __63-[BRCSyncContext _armForegroundGraceTimerForClientDescription:]_block_invoke.144
- __63-[BRCSyncContext _armForegroundGraceTimerForClientDescription:]_block_invoke.144.cold.1
- __63-[BRCXPCRegularIPCsClient _t_getEntitlementsForBundleID:reply:]_block_invoke.865
- __64-[BRCUserDefaultsManager _setServerConfigurationURL:whenLoaded:]_block_invoke.249
- __64-[BRCXPCRegularIPCsClient healthStatusStringForContainer:reply:]_block_invoke.447
- __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.249
- __65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke.250
- __65-[BRCAccountsManager updateAccountDisplayName:completionHandler:]_block_invoke.76
- __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke.244
- __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke_2.245
- __65-[BRCXPCRegularIPCsClient _handleAcceptingCKShareMetadata:reply:]_block_invoke.799
- __65-[BRCXPCRegularIPCsClient getItemUpdateSenderWithReceiver:reply:]_block_invoke.337
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795.cold.1
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.795.cold.2
- __65-[BRCXPCRegularIPCsClient getShareOptionsOfItemIdentifier:reply:]_block_invoke.796
- __66-[BRCAccountSession setOptimizeStorageEnabled:forKey:synchronous:]_block_invoke.510
- __66-[BRCFetchRecordSubResourcesOperation saveRecordsWithQueryCursor:]_block_invoke.74
- __66-[BRCFetchRecordSubResourcesOperation saveRecordsWithQueryCursor:]_block_invoke.75
- __66-[BRCSharingAcceptFlowOperation _locateSharedItemOnRecipient_step]_block_invoke.209
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.739
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.740
- __66-[BRCXPCRegularIPCsClient startOperation:toSaveSharingInfo:reply:]_block_invoke.742
- __66-[BRCXPCRegularIPCsClient(FPFSAdditions) notifyReimportCompleted:]_block_invoke.154
- __67-[BRCXPCRegularIPCsClient createAccountWithACAccountID:dsid:reply:]_block_invoke.486
- __67-[BRCXPCRegularIPCsClient createAccountWithACAccountID:dsid:reply:]_block_invoke.486.cold.1
- __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke.106
- __68-[BRCAccountSession(BRCZoneMigration) scheduleZoneMovesToCloudDocs:]_block_invoke_2.107
- __68-[BRCClientZone performBlock:whenSyncDownCompletesLookingForItemID:]_block_invoke.475
- __68-[BRCClientZone performBlock:whenSyncDownCompletesLookingForItemID:]_block_invoke.480
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.174
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.177
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.177.cold.1
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.177.cold.2
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke.180.cold.1
- __68-[BRCNotificationPipe watchScopes:trustedAppLibraryIDs:gatherReply:]_block_invoke_2.179
- __68-[BRCXPCRegularIPCsClient getContainerForMangledID:personaID:reply:]_block_invoke.365
- __69-[BRCAnalyticsReporter _waitForApplySchedulerToBeIdleWithCompletion:]_block_invoke.42
- __69-[BRCXPCRegularIPCsClient getTotalApplicationDocumentUsageWithReply:]_block_invoke.343
- __69-[BRCXPCRegularIPCsClient iWorkForceSyncContainerID:ownedByMe:reply:]_block_invoke.467
- __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.620
- __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.627
- __70-[BRCClientZone dumpActivityToContext:includeExpensiveActivity:error:]_block_invoke.634
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.783
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.785
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.785.cold.1
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.786
- __70-[BRCXPCRegularIPCsClient startOperation:toAutoAcceptShareLink:reply:]_block_invoke.786.cold.1
- __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.487
- __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.489
- __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.501
- __71-[BRCClientZone performBlock:whenLocatingCompletesForItemWithRecordID:]_block_invoke.501.cold.1
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.16
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.17
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.20
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.1
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.2
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.3
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.4
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.5
- __71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.cold.6
- __71-[BRCXPCRegularIPCsClient _t_extractMetadataForAllContainersWithReply:]_block_invoke.872
- __71-[BRCXPCRegularIPCsClient _t_getEntitledContainerIDsForBundleID:reply:]_block_invoke.868
- __71-[BRCXPCRegularIPCsClient startOperation:toCopyShareURLForShare:reply:]_block_invoke.791
- __71-[BRCXPCRegularIPCsClient(FPFSAdditions) reimportItemIdentifier:reply:]_block_invoke.142
- __71-[BRCXPCRegularIPCsClient(FPFSAdditions) reimportItemIdentifier:reply:]_block_invoke.146
- __72-[BRCXPCRegularIPCsClient copyCurrentUserNameAndDisplayHandleWithReply:]_block_invoke.729
- __72-[BRCXPCRegularIPCsClient startOperation:toCopyAvailableQuotaWithReply:]_block_invoke.719
- __72-[BRCXPCRegularIPCsClient(FPFSAdditions) waitForStabilizationWithReply:]_block_invoke.253
- __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToBeOnDiskOnOwner_step]_block_invoke.175
- __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnOwner_step]_block_invoke.167
- __73-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnOwner_step]_block_invoke_2.168
- __73-[BRCXPCRegularIPCsClient computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke.468
- __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.457
- __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.457.cold.1
- __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.460
- __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.460.cold.1
- __73-[BRCXPCRegularIPCsClient forceSyncWithBarrierContainerID:timeout:reply:]_block_invoke.461
- __73-[BRCXPCRegularIPCsClient handleCloudKitShareMetadata:completionHandler:]_block_invoke.807
- __73-[BRCXPCRegularIPCsClient simulateHealthIssueWithContainer:status:reply:]_block_invoke.418
- __73-[BRCXPCRegularIPCsClient simulateHealthIssueWithContainer:status:reply:]_block_invoke.434
- __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.684
- __73-[BRCXPCRegularIPCsClient startOperation:toCopyShortTokenOfItemID:reply:]_block_invoke.686
- __73-[BRCXPCRegularIPCsClient(FPFSAdditions) getCKRecordIDsForFPItems:reply:]_block_invoke.261
- __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.751
- __74-[BRCXPCRegularIPCsClient startOperation:toLookupShareParticipants:reply:]_block_invoke.753
- __74-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]_block_invoke.cold.1
- __74-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]_block_invoke.cold.2
- __74-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]_block_invoke.cold.3
- __74-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]_block_invoke.cold.4
- __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.449
- __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.449.cold.1
- __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.449.cold.2
- __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.452
- __75-[BRCXPCRegularIPCsClient forceSyncZoneHealthWithBarrierWithTimeout:reply:]_block_invoke.452.cold.1
- __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.745
- __75-[BRCXPCRegularIPCsClient startOperation:toUnshareShare:forceDelete:reply:]_block_invoke.750
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.810
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.814
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.818
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.818.cold.1
- __76+[BRCSyncConsistencyReport generateReportWithSession:mangledIDs:completion:]_block_invoke.821
- __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.199
- __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.199.cold.1
- __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.200
- __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.200.cold.1
- __76-[BRCSharingAcceptFlowOperation _createServerFaultIfPossibleWithCompletion:]_block_invoke.200.cold.2
- __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.735
- __76-[BRCXPCRegularIPCsClient copyCollaborationIdentifierForFileObjectID:reply:]_block_invoke.735.cold.1
- __76-[BRCXPCRegularIPCsClient iCloudDesktopSettingsChangedWithAttributes:reply:]_block_invoke.358
- __76-[BRCXPCRegularIPCsClient startOperation:toCopySharingInfoWithItemID:reply:]_block_invoke.681
- __76-[BRCXPCRegularIPCsClient startOperation:toUploadAllFilesInContainer:reply:]_block_invoke.724
- __77-[BRCSharingAcceptFlowOperation _waitForSharedItemToBeOnDiskOnRecipient_step]_block_invoke.221
- __77-[BRCSharingAcceptFlowOperation _waitForSharedItemToSyncDownOnRecipient_step]_block_invoke.220
- __77-[BRCXPCRegularIPCsClient launchSyncConsistencyChecksWithContainerIDs:reply:]_block_invoke.473
- __77-[BRCXPCRegularIPCsClient(FPFSAdditions) copyShareIDForItemIdentifier:reply:]_block_invoke.214
- __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.38
- __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.38.cold.1
- __79-[BRCBGSystemTaskManager submitBGSystemTaskWithIdentifier:configuration:block:]_block_invoke.38.cold.2
- __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.389
- __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.390
- __79-[BRCXPCRegularIPCsClient printShareRequests:personaID:isPending:asJSON:reply:]_block_invoke.393
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.260
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.267
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.271
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.274
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke.280
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.261
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_2.275
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_3.276
- __80-[BRCAccountSession _recoverAndReportStateIntegrityWithCompletion:recoveryTask:]_block_invoke_4.277
- __80-[BRCClientZone(BRCZoneReset) _finishedReset:signpostTracker:completionHandler:]_block_invoke.58
- __80-[BRCXPCRegularIPCsClient _startOperation:toCopySharingInfoWithLocalItem:reply:]_block_invoke.672
- __80-[BRCXPCRegularIPCsClient getApplicationDocumentUsageInfoForBundleID:withReply:]_block_invoke.357
- __80-[BRCXPCRegularIPCsClient setMigrationStatus:forDSID:shouldUpdateAccount:reply:]_block_invoke.507
- __80-[BRCXPCRegularIPCsClient setMigrationStatus:forDSID:shouldUpdateAccount:reply:]_block_invoke.508
- __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.54
- __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.55.cold.1
- __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.61
- __81-[BRCAccountsManager _maintainExistingFileProviderDomainsWithAccounts:withError:]_block_invoke.62.cold.1
- __81-[BRCXPCRegularIPCsClient startOperation:toCopyParticipantTokenWithItemID:reply:]_block_invoke.774
- __81-[BRCXPCRegularIPCsClient startOperation:toCopySharingAccessTokenOfItemID:reply:]_block_invoke.683
- __81-[BRCXPCRegularIPCsClient startOperation:toPrepFolderForSharingWithItemID:reply:]_block_invoke.776
- __82-[BRCAccountsManager _scheduleExistingFileProviderDomainsMaintenanceWithAccounts:]_block_invoke.64
- __83-[BRCProgress _setupDownloadProgressForDocument:totalUnitCount:completedUnitCount:]_block_invoke.50
- __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.469
- __84-[BRCAccountSession _getOrCreateAppLibraryAndPrivateZonesIfNecessary:creationFlags:]_block_invoke.469.cold.1
- __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.158
- __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.158.cold.1
- __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke.159
- __84-[BRCNotificationPipe __performBlockafterDBAndNotifFlush:session:description:error:]_block_invoke_2.160
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.1
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.2
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.588.cold.3
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.592
- __84-[BRCXPCRegularIPCsClient enumerateItemsInFolder:sortOrder:offset:limit:completion:]_block_invoke.606
- __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.857
- __84-[BRCXPCRegularIPCsClient getEnhancedDrivePrivacyStatusForContainer:onServer:reply:]_block_invoke.858
- __84-[BRCXPCRegularIPCsClient startOperation:toAcceptShareLink:skipAcceptDialogs:reply:]_block_invoke.782
- __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.199
- __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.200
- __84-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:reply:]_block_invoke.200.cold.1
- __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.540
- __85-[BRCXPCRegularIPCsClient resolveFileObjectIDsToContentRecordIDsForThumbnails:reply:]_block_invoke.543
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.240
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerSaltingKeysAtItemIdentifier:reply:]_block_invoke.246
- __85-[BRCXPCRegularIPCsClient(FPFSAdditions) refreshSharingStateForItemIdentifier:reply:]_block_invoke.209
- __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.607
- __86-[BRCXPCRegularIPCsClient enumerateWorkingSetChangesFromChangeToken:limit:completion:]_block_invoke.613
- __86-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:asCompletionOf:]_block_invoke.132
- __86-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:asCompletionOf:]_block_invoke.cold.1
- __87-[BRCXPCRegularIPCsClient deleteAllContentsOfContainerID:onClient:onServer:wait:reply:]_block_invoke.331
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) enumerateTrashItemsFromRank:limit:completion:]_block_invoke.147
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) enumerateTrashItemsFromRank:limit:completion:]_block_invoke.151
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.70
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.70.cold.1
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) listNonLocalVersionsWithItemIdentifier:reply:]_block_invoke.72
- __87-[BRCXPCRegularIPCsClient(FPFSAdditions) unboostFilePresenterForItemIdentifiers:reply:]_block_invoke.165
- __88-[BRCUserNotificationRequestAccessRequestID _saveShareOperationForShare:sessionContext:]_block_invoke.75
- __88-[BRCXPCRegularIPCsClient _getPublishedURLForLocalItem:forStreaming:requestedTTL:reply:]_block_invoke.622
- __88-[BRCXPCRegularIPCsClient startOperation:toCopySharingWebAuthTokenForContainerID:reply:]_block_invoke.688
- __88-[BRCXPCRegularIPCsClient(FPFSAdditions) generateSmallItemThumbnailForFileObject:reply:]_block_invoke.111
- __88-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkPublishingInfoForItemIdentifier:reply:]_block_invoke.183
- __89-[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary]_block_invoke.cold.1
- __89-[BRCXPCRegularIPCsClient(FPFSAdditions) checkIfItemIsShareableWithItemIdentifier:reply:]_block_invoke.216
- __89-[BRCXPCRegularIPCsClient(FPFSAdditions) startOperation:toWaitForFPFSMigrationWithReply:]_block_invoke.223
- __90-[BRCClientZone fetchDirectoryContentsIfNecessary:isUserWaiting:rescheduleApplyScheduler:]_block_invoke.355
- __90-[BRCServerZone _savePendingChangesDeletedRecordIDsIgnoringRecordIDs:pendingChangeStream:]_block_invoke.215
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.692
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.693
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.694
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.695
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.700
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.706
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.711
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.712
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke.713
- __90-[BRCXPCRegularIPCsClient startOperation:toCopyDocumentURLForRecordID:syncIfNeeded:reply:]_block_invoke_2.707
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getCreatorNameComponentsForItemIdentifier:reply:]_block_invoke.217
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.247
- __90-[BRCXPCRegularIPCsClient(FPFSAdditions) getServerContentSignatureAtItemIdentifier:reply:]_block_invoke.248
- __91-[BRCXPCRegularIPCsClient startOperation:toModifyRecordAccessWithItemID:allowAccess:reply:]_block_invoke.766
- __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.207
- __91-[BRCXPCRegularIPCsClient(FPFSAdditions) calculateSignatureForItemIdentifier:forURL:reply:]_block_invoke.207.cold.1
- __91-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkNeedsShareMigrateForItemIdentifier:reply:]_block_invoke.188
- __92-[BRCXPCRegularIPCsClient(FPFSAdditions) cloneLatestContentRevisionForItemIdentifier:reply:]_block_invoke.208
- __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.396
- __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.397
- __93-[BRCXPCRegularIPCsClient dumpFPFSMigrationStatusTo:personaID:includeNonMigratedItems:reply:]_block_invoke.400
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.329
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.332
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.337
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.337.cold.1
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.338
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.339
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.cold.1
- __94-[BRCXPCRegularIPCsClient _doesAnyRecordExistInContainerMetadataRecordName:completionHandler:]_block_invoke.824
- __94-[BRCXPCRegularIPCsClient dumpDatabaseTo:containerID:personaID:includeAllItems:verbose:reply:]_block_invoke.404
- __94-[BRCXPCRegularIPCsClient dumpDatabaseTo:containerID:personaID:includeAllItems:verbose:reply:]_block_invoke.407
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.735
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.735.cold.1
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.738
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.743
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.743.cold.1
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.743.cold.2
- __95+[BRCItemCountMismatchReport generateReportForSharedFolder:qualityOfService:completionHandler:]_block_invoke.745
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.839
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.849
- __95-[BRCXPCRegularIPCsClient setEnhancedDrivePrivacyEnabled:forContainer:onServer:onClient:reply:]_block_invoke.854
- __95-[BRCXPCRegularIPCsClient(FPFSAdditions) launchItemCountMismatchChecksForItemIdentifier:reply:]_block_invoke.212
- __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getClientSaltingVerificationKeysAtItemIdentifier:reply:]_block_invoke.230
- __97-[BRCXPCRegularIPCsClient(FPFSAdditions) getiWorkPublishingBadgingStatusForItemIdentifier:reply:]_block_invoke.187
- __98-[BRCFSUploader _transferStreamOfSyncContext:didBecomeReadyWithMaxRecordsCount:sizeHint:priority:]_block_invoke.266
- __98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke.99
- __98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke.cold.1
- __98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke.cold.2
- __98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke.cold.3
- __98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke.cold.4
- __OBJC_$_CATEGORY_BRContainer_$_Daemon
- __OBJC_$_CATEGORY_INSTANCE_METHODS_BRContainer_$_Daemon
- __OBJC_$_CLASS_METHODS_BRCDiskSpaceReclaimer
- __OBJC_$_CLASS_METHODS_BRCProgress
- __OBJC_$_CLASS_METHODS_BRCUploadSyncUpRequestsManager
- __OBJC_$_INSTANCE_METHODS_BRCBGSystemTaskContext
- __OBJC_$_INSTANCE_METHODS_BRCFileProvidingRequestOperation(FPFSAdditions)
- __OBJC_$_INSTANCE_METHODS_BRCPipeline
- __OBJC_$_INSTANCE_METHODS_BRCPipelineJob(InternalPipeline)
- __OBJC_$_INSTANCE_METHODS_BRCPipelineJobQueue
- __OBJC_$_INSTANCE_METHODS_BRCPipelineStageHandlerBase(InternalPipeline)
- __OBJC_$_INSTANCE_METHODS_BRCRequestData
- __OBJC_$_INSTANCE_METHODS_BRCUploadSyncUpRequestsManager
- __OBJC_$_INSTANCE_VARIABLES_BRCBGSystemTaskContext
- __OBJC_$_INSTANCE_VARIABLES_BRCPipeline
- __OBJC_$_INSTANCE_VARIABLES_BRCPipelineJob
- __OBJC_$_INSTANCE_VARIABLES_BRCPipelineJobQueue
- __OBJC_$_INSTANCE_VARIABLES_BRCPipelineStageHandlerBase
- __OBJC_$_INSTANCE_VARIABLES_BRCRequestData
- __OBJC_$_INSTANCE_VARIABLES_BRCUploadSyncUpRequestsManager
- __OBJC_$_PROP_LIST_BRCBGSystemTaskContext
- __OBJC_$_PROP_LIST_BRCPipelineStageHandlerJobCostVendor
- __OBJC_$_PROP_LIST_BRCPipelineStageHandlerProtocol
- __OBJC_$_PROP_LIST_BRCRequestData
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_BRCPipelineStageHandlerJobCostVendor
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_BRCPipelineStageHandlerProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_BRCPipelineStageHandlerJobCostVendor
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_BRCPipelineStageHandlerProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_BRCPipelineStageHandlerJobCostVendor
- __OBJC_$_PROTOCOL_METHOD_TYPES_BRCPipelineStageHandlerProtocol
- __OBJC_$_PROTOCOL_REFS_BRCPipelineStageHandlerJobCostVendor
- __OBJC_$_PROTOCOL_REFS_BRCPipelineStageHandlerProtocol
- __OBJC_CLASS_PROTOCOLS_$_BRCRequestData
- __OBJC_CLASS_RO_$_BRCBGSystemTaskContext
- __OBJC_CLASS_RO_$_BRCPipeline
- __OBJC_CLASS_RO_$_BRCPipelineJob
- __OBJC_CLASS_RO_$_BRCPipelineJobQueue
- __OBJC_CLASS_RO_$_BRCPipelineStageHandlerBase
- __OBJC_CLASS_RO_$_BRCRequestData
- __OBJC_CLASS_RO_$_BRCUploadSyncUpRequestsManager
- __OBJC_LABEL_PROTOCOL_$_BRCPipelineStageHandlerJobCostVendor
- __OBJC_LABEL_PROTOCOL_$_BRCPipelineStageHandlerProtocol
- __OBJC_METACLASS_RO_$_BRCBGSystemTaskContext
- __OBJC_METACLASS_RO_$_BRCPipeline
- __OBJC_METACLASS_RO_$_BRCPipelineJob
- __OBJC_METACLASS_RO_$_BRCPipelineJobQueue
- __OBJC_METACLASS_RO_$_BRCPipelineStageHandlerBase
- __OBJC_METACLASS_RO_$_BRCRequestData
- __OBJC_METACLASS_RO_$_BRCUploadSyncUpRequestsManager
- __OBJC_PROTOCOL_$_BRCPipelineStageHandlerJobCostVendor
- __OBJC_PROTOCOL_$_BRCPipelineStageHandlerProtocol
- __OBJC_PROTOCOL_REFERENCE_$_BRCPipelineStageHandlerJobCostVendor
- ___103-[BRCFileProvidingRequestOperation initWithDocumentItem:client:sessionContext:downloadTrackersManager:]_block_invoke
- ___105-[BRCSyncContext _updateWifiOnlyBGSystemTaskWithCancelledTaskIdentifiers:inexpensiveNetworkConnectivity:]_block_invoke
- ___105-[BRCXPCRegularIPCsClient(FPFSAdditions) deleteItemWithIdentifier:baseVersion:options:completionHandler:]_block_invoke
- ___115-[BRCMigrationQueryOperation _updatedContinuationCursor:parentOperation:fetchedRecords:alreadyOnServerTruth:reply:]_block_invoke
- ___120-[BRCAccountSession _recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:]_block_invoke
- ___123-[BRCMigrationQueryOperation __performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:asContinuationOf:completion:]_block_invoke
- ___130-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:additionalAttrs:completionHandler:]_block_invoke
- ___130-[BRCXPCRegularIPCsClient(FPFSAdditions) modifyItem:baseVersion:changedFields:contents:options:additionalAttrs:completionHandler:]_block_invoke_2
- ___135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke
- ___135-[BRCXPCRegularIPCsClient(FPFSAdditions) createItemBasedOnTemplate:fields:contents:options:additionalItemAttributes:completionHandler:]_block_invoke_2
- ___18-[BRCDaemon start]_block_invoke_4
- ___30-[BRCDaemon _setupCacheDelete]_block_invoke
- ___30-[BRCDaemon _setupCacheDelete]_block_invoke_2
- ___30-[BRCPipeline _armResumeTimer]_block_invoke
- ___33-[BRCPipeline addJob:moreComing:]_block_invoke
- ___37-[BRCPipelineJobQueue dumpToContext:]_block_invoke
- ___37-[BRCPipelineJobQueue dumpToContext:]_block_invoke_2
- ___39+[BRCUserDefaults _userDefaultsManager]_block_invoke
- ___39-[BRCPipeline _computeStageStringifier]_block_invoke
- ___39-[BRCPipeline _generateProgressForJob:]_block_invoke
- ___39-[BRCPipelineStageHandlerBase schedule]_block_invoke
- ___39-[BRCUserDefaults readerThrottleParams]_block_invoke
- ___40-[BRCFileUnlinker initWithCacheDirPath:]_block_invoke
- ___43-[BRCStageRegistry purgeSpace:withUrgency:]_block_invoke
- ___43-[BRCSystemResourcesManager _initLowMemory]_block_invoke
- ___43-[BRCSystemResourcesManager _initLowMemory]_block_invoke_2
- ___45-[BRCPipeline _setStageJobCompletionHandlers]_block_invoke
- ___45-[BRCPipeline _setStageJobCompletionHandlers]_block_invoke_2
- ___47-[BRCAccountsManager enumerateAccountHandlers:]_block_invoke
- ___48-[BRCDiskSpaceReclaimer purgeSpace:withUrgency:]_block_invoke
- ___48-[BRCUploadSyncUpRequestsManager dumpToContext:]_block_invoke
- ___49-[BRCDiskSpaceReclaimer _asyncAutovacuumIfNeeds:]_block_invoke
- ___49-[BRCSystemResourcesManager _invalidateLowMemory]_block_invoke
- ___50-[BRCSyncContext _setupBGSystemTaskCompletionFor:]_block_invoke
- ___50-[BRCSystemResourcesManager addLowMemoryObserver:]_block_invoke
- ___52-[BRCStageRegistry purgeGraveyardSpace:withUrgency:]_block_invoke
- ___53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke
- ___53-[BRCAccountSession _registerBackgroundXPCActivities]_block_invoke_2
- ___53-[BRCSharingAcceptFlowOperation _isAppInstalled_step]_block_invoke
- ___53-[BRCSystemResourcesManager removeLowMemoryObserver:]_block_invoke
- ___56-[BRCPipelineStageHandlerBase(InternalPipeline) addJob:]_block_invoke
- ___56-[BRCSystemResourcesManager _invalidateProcessObservers]_block_invoke
- ___57-[BRCXPCRegularIPCsClient purgeAmount:withUrgency:reply:]_block_invoke
- ___58+[BRCUploadSyncUpRequestsManager _fetchManagersDictionary]_block_invoke
- ___59-[BRCPipelineJob(InternalPipeline) descriptionWithContext:]_block_invoke
- ___59-[BRCPipelineStageHandlerBase(InternalPipeline) cancelJob:]_block_invoke
- ___59-[BRCXPCRegularIPCsClient reclaimAmount:withUrgency:reply:]_block_invoke
- ___61-[BRCPipelineJob initWithQualityOfService:completionHandler:]_block_invoke
- ___61-[BRCSyncContext initWithSession:contextIdentifier:isShared:]_block_invoke
- ___62-[BRCXPCRegularIPCsClient backupDatabaseWithURLWrapper:reply:]_block_invoke
- ___63-[BRCPipelineStageHandlerBase(InternalPipeline) dumpToContext:]_block_invoke
- ___65-[BRCAccountSession recoverAndReportContentPolicyWithCompletion:]_block_invoke
- ___65-[BRCPipelineStageHandlerBase(InternalPipeline) enableScheduling]_block_invoke
- ___66-[BRCPipelineStageHandlerBase(InternalPipeline) disableScheduling]_block_invoke
- ___69-[BRCPipelineJobQueue dequeueHighestQualityOfServiceJobsWithHandler:]_block_invoke
- ___71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke
- ___71-[BRCDiskSpaceReclaimer computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke_2
- ___73-[BRCXPCRegularIPCsClient computePurgeableSpaceForAllUrgenciesWithReply:]_block_invoke
- ___74-[NSError(BRCAdditions) brc_containerResetErrorForSharedZone:resetReason:]_block_invoke
- ___75-[BRCPipelineStageHandlerBase(InternalPipeline) _initializeSourceAndQueues]_block_invoke
- ___79-[BRCClientZone scheduleResetServerAndClientTruthsForReason:completionHandler:]_block_invoke
- ___86-[_BRCOperation _addSubOperation:overrideContext:allowsCellularAccess:asCompletionOf:]_block_invoke
- ___89-[BRCDirectoryItem(FPFSAdditions) handlePathMatchConflictForDirectoryCreationIfNecessary]_block_invoke
- ___95-[BRCPipelineStageHandlerBase(InternalPipeline) setupWithInternalPipelineJobCompletionHandler:]_block_invoke
- ___95-[BRCPipelineStageHandlerBase(InternalPipeline) setupWithInternalPipelineJobCompletionHandler:]_block_invoke_2
- ___98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke
- ___98-[BRCSyncContext _addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:]_block_invoke_2
- ___block_descriptor_104_e8_32s40s48s56s64s72s80s88bs_e23_B16?0"PQLConnection"8l
- ___block_descriptor_129_e8_32s40s48s56s64s72s80s88s96bs104r_e5_v8?0l
- ___block_descriptor_140_e8_32s40s48s56s64s72s80s88s96s104s112bs_e17_B16?0"NSError"8l
- ___block_descriptor_156_e8_32s40s48s56s64s72s80s88s96s104s112s120s128bs_e5_v8?0l
- ___block_descriptor_32_e18_"NSString"16?0Q8l
- ___block_descriptor_32_e25_v16?0"BRCBGSystemTask"8l
- ___block_descriptor_32_e45_^{__CFDictionary=}20?0i8^{__CFDictionary=}12l
- ___block_descriptor_40_e8_32r_e27_v16?0"BRCAccountHandler"8l
- ___block_descriptor_40_e8_32s_e25_"NSMutableString"16?0Q8l
- ___block_descriptor_40_e8_32s_e27_v16?0"BRCAccountHandler"8l
- ___block_descriptor_40_e8_32s_e31_v32?08"NSMutableArray"16^B24l
- ___block_descriptor_40_e8_32s_e35_v24?0"NSDictionary"8"NSNumber"16l
- ___block_descriptor_40_e8_32s_e45_^{__CFDictionary=}20?0i8^{__CFDictionary=}12l
- ___block_descriptor_40_e8_32s_e48_v32?0"BRCItemGlobalID"8"BRCRequestData"16^B24l
- ___block_descriptor_40_e8_32w_e18_"NSString"16?0Q8l
- ___block_descriptor_40_e8_32w_e5_B8?0l
- ___block_descriptor_41_e8_32s_e49_v32?0"NSString"8"BRCBGSystemTaskContext"16^B24l
- ___block_descriptor_48_e8_32bs40r_e36_v32?0"BRQueryItem"8Q16"NSError"24l
- ___block_descriptor_48_e8_32bs40w_e39_v32?0"BRCPipelineJob"8Q16"NSError"24l
- ___block_descriptor_48_e8_32r40r_e31_v32?08"NSMutableArray"16^B24l
- ___block_descriptor_48_e8_32r40w_e17_v16?0"NSError"8l
- ___block_descriptor_48_e8_32s40bs_e47_v32?0"NSDictionary"8"NSNumber"16"NSError"24l
- ___block_descriptor_48_e8_32s40bs_e72_v40?0"NSArray<NSFileProviderItem>"8"NSArray"16"NSData"24"NSError"32l
- ___block_descriptor_48_e8_32s40r_e16_v16?0"NSData"8l
- ___block_descriptor_48_e8_32s40r_e47_v32?0"NSDictionary"8"NSNumber"16"NSError"24l
- ___block_descriptor_48_e8_32s40s_e18_"NSString"16?0Q8l
- ___block_descriptor_48_e8_32w_e39_v32?0"BRCPipelineJob"8Q16"NSError"24l
- ___block_descriptor_49_e8_32r_e17_B16?0"NSError"8l
- ___block_descriptor_52_e8_32s40s_e27_v16?0"BRCAccountSession"8l
- ___block_descriptor_56_e8_32s40s48r_e44_v32?0"NSDictionary"8"NSURL"16"NSError"24l
- ___block_descriptor_60_e8_32s40r_e5_v8?0l
- ___block_descriptor_60_e8_32s40s48s_e27_v16?0"BRCAccountSession"8l
- ___block_descriptor_64_e8_32s40bs48w56w_e5_v8?0l
- ___block_descriptor_64_e8_32s40r48w56w_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48r_e24_B16?0"BRCPipelineJob"8l
- ___block_descriptor_72_e8_32s40r_e88_i24?0r*8^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}16l
- ___block_descriptor_72_e8_32s40s48s56bs64bs_e12_v24?0Q8^B16l
- ___block_descriptor_72_e8_32s40s48s56r64w_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s_e5_v8?0l
- ___block_descriptor_80_e8_32s40s48bs56r64r72r_e47_v24?0"NSFileProviderItemVersion"8"NSError"16l
- ___block_descriptor_88_e8_32s40s48s56r64w72w80w_e22_v16?0"BGSystemTask"8l
- ___br_fixup_contentPolicy_block_invoke
- ___br_fixup_contentPolicy_block_invoke_2
- ___copy_helper_block_e8_32s40b48w56w
- ___copy_helper_block_e8_32s40r48w56w
- ___copy_helper_block_e8_32s40s48s56b64b
- ___copy_helper_block_e8_32s40s48s56r64w72w80w
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96b104r
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128b
- ___destroy_helper_block_e8_32s40r48w56w
- ___destroy_helper_block_e8_32s40s48s56r64w72w80w
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104s112s120s128s
- __block_literal_global.105
- __block_literal_global.107
- __block_literal_global.1077
- __block_literal_global.138
- __block_literal_global.140
- __block_literal_global.143
- __block_literal_global.158
- __block_literal_global.1678
- __block_literal_global.170
- __block_literal_global.177
- __block_literal_global.182
- __block_literal_global.1833
- __block_literal_global.184
- __block_literal_global.1845
- __block_literal_global.187
- __block_literal_global.2016
- __block_literal_global.205
- __block_literal_global.222
- __block_literal_global.2233
- __block_literal_global.2239
- __block_literal_global.2244
- __block_literal_global.2265
- __block_literal_global.2308
- __block_literal_global.2311
- __block_literal_global.2320
- __block_literal_global.2331
- __block_literal_global.248
- __block_literal_global.2499
- __block_literal_global.2523
- __block_literal_global.2539
- __block_literal_global.262
- __block_literal_global.2620
- __block_literal_global.280
- __block_literal_global.283
- __block_literal_global.291
- __block_literal_global.2915
- __block_literal_global.292
- __block_literal_global.2978
- __block_literal_global.299
- __block_literal_global.30
- __block_literal_global.309
- __block_literal_global.316
- __block_literal_global.32
- __block_literal_global.327
- __block_literal_global.360
- __block_literal_global.387
- __block_literal_global.389
- __block_literal_global.39
- __block_literal_global.408
- __block_literal_global.419
- __block_literal_global.433
- __block_literal_global.479
- __block_literal_global.502
- __block_literal_global.51
- __block_literal_global.65
- __block_literal_global.68
- __block_literal_global.71
- __block_literal_global.788
- __block_literal_global.80
- __block_literal_global.801
- __block_literal_global.819
- __block_literal_global.843
- __block_literal_global.88
- __block_literal_global.95
- __br_fixup_contentPolicy_block_invoke_2.cold.1
- __issueReadWriteSandboxExtensionForURL
- _fetchManagersDictionary.managersByPersona
- _fetchManagersDictionary.onceToken
- _issueReadWriteSandboxExtensionForURL.cold.1
- _kBRCCacheDeleteID
- _kBRCUserDefaultsFSReaderCoordinationThrottleKey
- _kBRRecordKeyFinderBookmarkTarget
- _objc_msgSend$__performQuery:recordFetchedBlock:cursorUpdatedBlock:desiredKeys:asContinuationOf:completion:
- _objc_msgSend$_addCKOperationToCKDatabaseQueue:allowsCellularAccess:ckDatabase:asCompletionOf:
- _objc_msgSend$_addSubOperation:overrideContext:allowsCellularAccess:asCompletionOf:
- _objc_msgSend$_armResumeTimer
- _objc_msgSend$_asJobCostVendor
- _objc_msgSend$_asyncAutovacuumIfNeeds:
- _objc_msgSend$_buildBGSystemTaskIdentifierForCKOperation:
- _objc_msgSend$_buildJobPlanForJob:error:
- _objc_msgSend$_callFinishBlockOnDataRequest:finishError:
- _objc_msgSend$_cancelActiveBatchIfNecessary
- _objc_msgSend$_cancelBGSystemTasks
- _objc_msgSend$_cancelBgSystemTaskIfNeededForCKOperation:
- _objc_msgSend$_completedJob:forStage:recoveryStage:error:
- _objc_msgSend$_completedJob:withRecoveryStage:error:
- _objc_msgSend$_computeStageStringifier
- _objc_msgSend$_decreaseSyncUpBatchSizeAfterError
- _objc_msgSend$_didReceiveMemoryWarning
- _objc_msgSend$_fetchManagersDictionary
- _objc_msgSend$_garbageCollectSpace:
- _objc_msgSend$_garbageCollectUnusedLiveItems
- _objc_msgSend$_generateProgressForJob:
- _objc_msgSend$_groupIdentifierForJob:
- _objc_msgSend$_increaseSyncUpBatchSizeAfterSuccess
- _objc_msgSend$_initLowMemory
- _objc_msgSend$_initWithPersonaIdentifier:
- _objc_msgSend$_initWithSyncBubble:isFPFS:
- _objc_msgSend$_initializeSourceAndQueues
- _objc_msgSend$_invalidateLowMemory
- _objc_msgSend$_invalidateRequestsTableWithNewSource:
- _objc_msgSend$_loadObjectForKey:inheritFromGlobal:suiteName:validateWithBlock:
- _objc_msgSend$_pauseScheduling
- _objc_msgSend$_pauseStageHandlerScheduling
- _objc_msgSend$_progressForDocument:group:totalUnitCount:completedUnitCount:
- _objc_msgSend$_purgeSpaceUnderQueue:withUrgency:
- _objc_msgSend$_recoverContentPolicyIfNecessaryForItemID:appLibrary:isAppLibraryRoot:isDocumentsFolder:completion:
- _objc_msgSend$_recreateSyncBudgetsAndThrottlesIfNeeded
- _objc_msgSend$_registerBackgroundXPCActivities
- _objc_msgSend$_resumeAllDownloadStreams
- _objc_msgSend$_resumeScheduling
- _objc_msgSend$_resumeStageHandlerScheduling
- _objc_msgSend$_sendJob:toStageHandlerWithStageID:
- _objc_msgSend$_setStageJobCompletionHandlers
- _objc_msgSend$_setupBGSystemTaskCompletionFor:
- _objc_msgSend$_setupCacheDelete
- _objc_msgSend$_updateSubmittedBGSystemTasksWithState:
- _objc_msgSend$_updateSubmittedBGSystemTasksWithState:submittedBGSystemTaskIdentifiers:
- _objc_msgSend$_updateToBeProgressForDocument:group:totalUnitCount:completedUnitCount:
- _objc_msgSend$_updateWifiOnlyBGSystemTaskWithCancelledTaskIdentifiers:inexpensiveNetworkConnectivity:
- _objc_msgSend$_updatedContinuationCursor:parentOperation:fetchedRecords:alreadyOnServerTruth:reply:
- _objc_msgSend$_vacuumDB:amount:withUrgency:
- _objc_msgSend$_validateStageHandlers
- _objc_msgSend$accessTimeDeltaInHighUrgency
- _objc_msgSend$accessTimeDeltaInLowUrgency
- _objc_msgSend$accessTimeDeltaInMedUrgency
- _objc_msgSend$accessTimeDeltaInVeryHighUrgency
- _objc_msgSend$activeStageID
- _objc_msgSend$addExecutionBlock:
- _objc_msgSend$addJob:
- _objc_msgSend$addJob:withGroupIdentifier:
- _objc_msgSend$addOperation:allowsCellularAccess:asCompletionOf:
- _objc_msgSend$addOperation:allowsCellularAccess:nonDiscretionary:asCompletionOf:
- _objc_msgSend$addReference
- _objc_msgSend$addSubOperation:asCompletionOf:
- _objc_msgSend$advanceJobToInitialStage
- _objc_msgSend$advanceJobToNextStage
- _objc_msgSend$advanceToRecoveryStage:
- _objc_msgSend$aliasSourceAppLibraryID
- _objc_msgSend$brc_containerResetErrorForSharedZone:resetReason:
- _objc_msgSend$brc_errorCantCallFPInSyncBubble
- _objc_msgSend$brc_errorCantRegisterBGSystemTask
- _objc_msgSend$cacheDeletePushBGSystemTaskConfig
- _objc_msgSend$cachedNonPurgeableSpace
- _objc_msgSend$cachedPurgeableSpaceForUrgency:
- _objc_msgSend$cancelJob:
- _objc_msgSend$cancelTaskRequestWithIdentifier:error:
- _objc_msgSend$completeWithError:
- _objc_msgSend$computePurgeableSpaceForAllUrgenciesWithReply:
- _objc_msgSend$contentPolicyForItemInfo:sessionContext:
- _objc_msgSend$contentPolicyForRootContainerWithSessionContext:
- _objc_msgSend$costForJob:
- _objc_msgSend$dbFixupContentPolicyRecoverAfterTimeInterval
- _objc_msgSend$defaultManagerWithPersonaIdentifier:
- _objc_msgSend$defaultOnDiskAccessTimeDefaultForEviction
- _objc_msgSend$defaultTimeDeltaForEviction
- _objc_msgSend$dequeueHighestQualityOfServiceJobsWithHandler:
- _objc_msgSend$dictionaryForKey:
- _objc_msgSend$didReceiveMemoryWarning
- _objc_msgSend$disableScheduling
- _objc_msgSend$discretionaryOperationBGSystemTaskConfigForBackgroundContext
- _objc_msgSend$discretionaryOperationBGSystemTaskConfigForForegroundContext
- _objc_msgSend$discretionaryOperationBGSystemTaskConfigWithForegroundState:
- _objc_msgSend$downloadStatus
- _objc_msgSend$enableScheduling
- _objc_msgSend$enumerateIndexesWithOptions:usingBlock:
- _objc_msgSend$exceptionWithName:reason:userInfo:
- _objc_msgSend$finishRequestForIdentifer:finishError:error:
- _objc_msgSend$garbageCollectSpace:
- _objc_msgSend$graveyardAgeDeltaInLowUrgency
- _objc_msgSend$graveyardAgeDeltaInMedUrgency
- _objc_msgSend$groupByIdentifierForJob:
- _objc_msgSend$handleJobsBatch:
- _objc_msgSend$handlePathMatchConflictForDirectoryCreationIfNecessary
- _objc_msgSend$indexGreaterThanIndex:
- _objc_msgSend$initAsGlobalWithServerConfiguration:
- _objc_msgSend$initWithCacheDirPath:
- _objc_msgSend$initWithDocumentItem:client:sessionContext:downloadTrackersManager:
- _objc_msgSend$initWithDocumentItem:client:sessionContext:downloadTrackersManager:etagIfLoser:stageFileName:options:
- _objc_msgSend$initWithGroup:session:
- _objc_msgSend$initWithOptions:
- _objc_msgSend$initWithProgress:requestType:finishBlock:
- _objc_msgSend$initWithQualityOfService:completionHandler:
- _objc_msgSend$initWithServerConfiguration:globalUserDefaults:clientZoneIdentifier:
- _objc_msgSend$initWithShareMetadata:client:sessionContext:userNotifier:userActionsNavigator:
- _objc_msgSend$invalidateRequestsOfClient:
- _objc_msgSend$isCancellable
- _objc_msgSend$isReadonly
- _objc_msgSend$itemIDsBlockedFromSyncForCZMProcessing
- _objc_msgSend$jobPlan
- _objc_msgSend$lastIndex
- _objc_msgSend$maxJobsPerBatch
- _objc_msgSend$needsToHandleJob:
- _objc_msgSend$needsToHandleJob:asRequestedByStage:
- _objc_msgSend$objectForKey:inheritFromGlobal:suiteName:validateWithBlock:
- _objc_msgSend$parentsOfCZMFaults
- _objc_msgSend$perJobCompletionHandler
- _objc_msgSend$performOptimizeStorageWithTimeDelta:onDiskAccessTimeDelta:error:
- _objc_msgSend$performWithSessionForVolume:action:
- _objc_msgSend$pipelineAutoResumeTimeout
- _objc_msgSend$postContainerStatusChangeNotificationWithID:key:value:
- _objc_msgSend$progressToReplaceUploadProgress:
- _objc_msgSend$purgeGraveyardSpace:withUrgency:
- _objc_msgSend$purgeSpace:withUrgency:
- _objc_msgSend$raise
- _objc_msgSend$readerThrottleParams
- _objc_msgSend$recoverAndReportContentPolicyWithCompletion:
- _objc_msgSend$releaseReference
- _objc_msgSend$removeJob:withGroupIdentifier:
- _objc_msgSend$requestedAdditionalStages
- _objc_msgSend$requiresInexpensiveNetworkConnectivity
- _objc_msgSend$scheduleResetServerAndClientTruthsForReason:
- _objc_msgSend$scheduleResetServerAndClientTruthsForReason:completionHandler:
- _objc_msgSend$setGroupConcurrencyLimit:
- _objc_msgSend$setGroupName:
- _objc_msgSend$setJobPlan:additionalToRequestingStageMap:
- _objc_msgSend$setPerJobCompletionHandler:
- _objc_msgSend$setRequiresInexpensiveNetworkConnectivity:
- _objc_msgSend$setSession:group:
- _objc_msgSend$setStageStringifier:
- _objc_msgSend$setSystemTask:
- _objc_msgSend$setupWithInternalPipelineJobCompletionHandler:
- _objc_msgSend$shouldForceApplyContentForItem:
- _objc_msgSend$simpleUrgencyForCacheDeleteUrgency:
- _objc_msgSend$softCostLimit
- _objc_msgSend$spotlightIndexingEnabled
- _objc_msgSend$subclassDescription
- _objc_msgSend$submittedBGSystemTaskIdentifiers
- _objc_msgSend$systemTask
- _objc_msgSend$taskRequestForIdentifier:
- _objc_msgSend$updateTaskRequest:error:
- _objc_msgSend$uploadProgressForDocument:totalUnitCount:completedUnitCount:
- _objc_msgSend$urgencyForCacheDeleteUrgency:
- _objc_msgSend$useBGSTForSchedulingDiscretionaryOperations
- _objc_msgSend$writeToURL:atomically:
- _objc_retainAutoreleaseReturnValue
- _userDefaultsManager.once
- _userDefaultsManager.userDefaultsManagers
- initWithDocumentItem:client:sessionContext:downloadTrackersManager:.onceToken
- initWithDocumentItem:client:sessionContext:downloadTrackersManager:.queue
- scheduleResetServerAndClientTruthsForReason:completionHandler:.onceToken
- scheduleResetServerAndClientTruthsForReason:completionHandler:.reasonsToIgnoreForABC

```
