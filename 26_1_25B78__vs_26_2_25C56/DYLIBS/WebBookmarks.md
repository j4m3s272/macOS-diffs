## WebBookmarks

> `/System/Library/PrivateFrameworks/WebBookmarks.framework/Versions/A/WebBookmarks`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0xb1cf4
-  __TEXT.__auth_stubs: 0xb80
-  __TEXT.__objc_methlist: 0x84b4
+623.1.14.11.9
+  __TEXT.__text: 0xafefc
+  __TEXT.__auth_stubs: 0xc60
+  __TEXT.__objc_methlist: 0x834c
   __TEXT.__const: 0x326
-  __TEXT.__gcc_except_tab: 0xb7b0
-  __TEXT.__cstring: 0xe27c
-  __TEXT.__oslogstring: 0x8eee
+  __TEXT.__gcc_except_tab: 0xbbb8
+  __TEXT.__cstring: 0xe24c
+  __TEXT.__oslogstring: 0x9477
   __TEXT.__dlopen_cstrs: 0x50
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x9
   __TEXT.__swift5_reflstr: 0x1c
   __TEXT.__swift5_fieldmd: 0x1c
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x4278
-  __TEXT.__objc_classname: 0xa26
-  __TEXT.__objc_methname: 0x15c79
-  __TEXT.__objc_methtype: 0x2706
-  __TEXT.__objc_stubs: 0xe8c0
-  __DATA_CONST.__got: 0x758
-  __DATA_CONST.__const: 0xc50
-  __DATA_CONST.__objc_classlist: 0x220
+  __TEXT.__unwind_info: 0x4320
+  __TEXT.__objc_classname: 0xa07
+  __TEXT.__objc_methname: 0x15e8b
+  __TEXT.__objc_methtype: 0x2757
+  __TEXT.__objc_stubs: 0xe920
+  __DATA_CONST.__got: 0x770
+  __DATA_CONST.__const: 0xc20
+  __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4c60
+  __DATA_CONST.__objc_selrefs: 0x4cf8
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x1c0
+  __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x358
-  __AUTH_CONST.__auth_got: 0x5d8
-  __AUTH_CONST.__const: 0x3940
-  __AUTH_CONST.__cfstring: 0x6000
-  __AUTH_CONST.__objc_const: 0x9910
+  __AUTH_CONST.__auth_got: 0x648
+  __AUTH_CONST.__const: 0x37c0
+  __AUTH_CONST.__cfstring: 0x5dc0
+  __AUTH_CONST.__objc_const: 0x95e8
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0xb8
-  __DATA.__objc_ivar: 0x5d0
-  __DATA.__data: 0xf18
-  __DATA.__bss: 0x11c
-  __DATA_DIRTY.__objc_data: 0x1360
+  __DATA.__objc_ivar: 0x5b0
+  __DATA.__data: 0xf48
+  __DATA.__bss: 0xbc
+  __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x1f8
+  __DATA_DIRTY.__bss: 0x178
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreImage.framework/Versions/A/CoreImage

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: CBF4F110-0A9A-3060-8977-94B14A5A6F9E
-  Functions: 3652
-  Symbols:   8616
+  UUID: 51C54CA3-65F4-30AA-A258-52745415285F
+  Functions: 3578
+  Symbols:   8516
   CStrings:  0
 
Symbols:
+ +[WebBookmarkCollection _deviceIdentifierManagerForCloudKitWithCollectionType:]
+ +[WebBookmarkCollection deviceIdentifierManagerForCloudKitWithCollectionType:generateIfNeeded:]
+ -[WBBookmarkDBAccess generateChangesForAllRecordsWithDatabase:]
+ -[WBSettingsSyncEngineAccess _didUpdateIOSDefaultBrowserWithRecord:]
+ -[WBTabGroupManager _tabWithUUIDIncludingFallbackSearch:]
+ -[WBTabGroupManager _tabWithUUIDIncludingFallbackSearch:].cold.1
+ -[WBTabGroupManager initWithCollection:profileDataManager:]
+ -[WBTabGroupManager profileDataManager]
+ -[WebBookmark isSpecialFolder]
+ -[WebBookmarkCollection _boolForDatabaseProperty:]
+ -[WebBookmarkCollection _dataForDatabaseProperty:]
+ -[WebBookmarkCollection _databasePropertySelectStatementForKey:]
+ -[WebBookmarkCollection _databasePropertyUpdateStatementForKey:]
+ -[WebBookmarkCollection _deduplicateBookmarksForBookmarkDAVWithHomeURL:]
+ -[WebBookmarkCollection _deviceIdentifierDidChange:]
+ -[WebBookmarkCollection _doubleForDatabaseProperty:]
+ -[WebBookmarkCollection _hasValueForKey:]
+ -[WebBookmarkCollection _insertTombstoneWithServerID:itemType:subtype:orderIndex:syncData:]
+ -[WebBookmarkCollection _integerForDatabaseProperty:]
+ -[WebBookmarkCollection _isBookmarkMarkedAsReadingListItem:]
+ -[WebBookmarkCollection _isSafariVersionAffected]
+ -[WebBookmarkCollection _isVersionInTargetRange:]
+ -[WebBookmarkCollection _markCleanupAsCompleted]
+ -[WebBookmarkCollection _migrateReadingListMarkedFromBookmarksFolder:excludingFolderID:]
+ -[WebBookmarkCollection _migrateSchemaVersion56Or57Or58ToVersion59]
+ -[WebBookmarkCollection _migrateSchemaVersion59Or60ToVersion61]
+ -[WebBookmarkCollection _needsDeduplicationForBookmarkDAVWithHomeURL:]
+ -[WebBookmarkCollection _orderByClauseForArchiveQuery]
+ -[WebBookmarkCollection _performReadingListMigration]
+ -[WebBookmarkCollection _performReadingListMigration].cold.1
+ -[WebBookmarkCollection _removeValueForKey:]
+ -[WebBookmarkCollection _removeValuesForKeyPrefix:]
+ -[WebBookmarkCollection _setBool:forDatabaseProperty:]
+ -[WebBookmarkCollection _setData:forDatabaseProperty:]
+ -[WebBookmarkCollection _setDouble:forDatabaseProperty:]
+ -[WebBookmarkCollection _setInteger:forDatabaseProperty:]
+ -[WebBookmarkCollection _setString:forDatabaseProperty:]
+ -[WebBookmarkCollection _stringForDatabaseProperty:]
+ -[WebBookmarkCollection _whereClauseForArchiveMode:]
+ -[WebBookmarkCollection _whereClauseForArchiveMode:automaticArchivingEnabled:]
+ -[WebBookmarkCollection migrateBookmarksMarkedAsReadingListItemsIfNeeded]
+ GCC_except_table145
+ GCC_except_table197
+ GCC_except_table204
+ GCC_except_table229
+ GCC_except_table320
+ GCC_except_table321
+ GCC_except_table330
+ GCC_except_table334
+ GCC_except_table358
+ GCC_except_table372
+ GCC_except_table375
+ GCC_except_table376
+ GCC_except_table377
+ GCC_except_table378
+ GCC_except_table383
+ GCC_except_table389
+ GCC_except_table390
+ GCC_except_table394
+ GCC_except_table395
+ GCC_except_table407
+ GCC_except_table420
+ GCC_except_table421
+ GCC_except_table422
+ GCC_except_table424
+ GCC_except_table425
+ GCC_except_table427
+ GCC_except_table447
+ GCC_except_table451
+ GCC_except_table452
+ GCC_except_table453
+ GCC_except_table464
+ GCC_except_table468
+ GCC_except_table469
+ GCC_except_table470
+ GCC_except_table483
+ GCC_except_table504
+ GCC_except_table506
+ GCC_except_table507
+ GCC_except_table508
+ GCC_except_table513
+ GCC_except_table518
+ GCC_except_table521
+ GCC_except_table532
+ GCC_except_table534
+ GCC_except_table535
+ GCC_except_table536
+ GCC_except_table537
+ GCC_except_table539
+ GCC_except_table540
+ GCC_except_table543
+ GCC_except_table544
+ GCC_except_table545
+ GCC_except_table546
+ GCC_except_table547
+ GCC_except_table548
+ GCC_except_table549
+ GCC_except_table550
+ GCC_except_table551
+ GCC_except_table552
+ GCC_except_table553
+ GCC_except_table554
+ GCC_except_table555
+ GCC_except_table556
+ GCC_except_table557
+ GCC_except_table558
+ GCC_except_table565
+ GCC_except_table568
+ GCC_except_table569
+ _OBJC_CLASS_$_WBSAnalyticsLogger
+ _OBJC_CLASS_$_WBSDeviceIdentifierManager
+ _WBSDeviceIdentifierManagerDidChangeNotification
+ _WBSIOSDefaultBrowserSelectionStateKey
+ _WBSIPadOSDefaultBrowserSelectionStateKey
+ _WBSOSLogBookmarkSync
+ _WBSOSLogBookmarks
+ _WBSOSLogCloudBookmarks
+ _WBSOSLogCloudSettings
+ _WBSOSLogCycler
+ _WBSOSLogDataMigration
+ _WBSOSLogDatabaseJournal
+ _WBSOSLogExport
+ _WBSOSLogImport
+ _WBSOSLogProfiles
+ _WBSOSLogReadingList
+ _WBSOSLogReadingListIcons
+ _WBSOSLogTabGroup
+ _WBSOSLogTabs
+ _WBSOSLogWebBookmarkServer
+ _WBSOSLogWebsiteData
+ _ZL19sqliteTraceCallbackjPvS_S_.cold.1
+ __151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke.63
+ __151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke.66
+ __151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke.70
+ __32-[WBMutableTabGroup deleteTabs:]_block_invoke.16
+ __42-[WBTabGroupManager closeAllTabsOnDevice:]_block_invoke.182
+ __43-[WBTabGroupManager insertUnnamedTabGroup:]_block_invoke.170
+ __46-[WBTabGroupManager deletePrivateWindowState:]_block_invoke.96
+ __46-[WBTabGroupManager deletePrivateWindowState:]_block_invoke_2.97
+ __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.35
+ __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.35.cold.1
+ __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.35.cold.2
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.422
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.1
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.2
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.3
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.4
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke_2.427
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1157
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1161
+ __61-[WBTabGroupManager _notifySyncDidFinishedForScopedBookmarks]_block_invoke.266
+ __68-[WBTabGroupManager _dequeueNextAcceptCloudKitShareMetadataIfNeeded]_block_invoke.236
+ __69-[WBTabGroupManager updateTabsInTabGroupWithUUID:options:usingBlock:]_block_invoke.223
+ __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.853
+ __80-[WBTabGroupManager _reloadProfilesAndTabGroupsAndNotify:withCompletionHandler:]_block_invoke.61
+ __86-[WBTabGroupManager updateProfileWithIdentifier:persist:usingBlock:completionHandler:]_block_invoke.157
+ __88-[WBTabGroupManager loadAllSessionStateDataForBrowserState:tabGroups:completionHandler:]_block_invoke.106
+ __92-[WBTabGroupManager moveTabs:toTabGroup:afterTab:withoutPersistingTabGroupsWithUUIDStrings:]_block_invoke.204
+ __95+[WebBookmarkCollection deviceIdentifierManagerForCloudKitWithCollectionType:generateIfNeeded:]_block_invoke.cold.1
+ __OBJC_CLASS_PROTOCOLS_$_WebBookmark
+ __ZGVZL19sqliteTraceCallbackjPvS_S_E11persistLogs
+ __ZGVZL49collectionTypeToDeviceIdentifierManagerDictionaryvE10dictionary
+ __ZL19sqliteTraceCallbackjPvS_S_
+ __ZL49collectionTypeToDeviceIdentifierManagerDictionaryv
+ __ZZL19sqliteTraceCallbackjPvS_S_E11persistLogs
+ __ZZL49collectionTypeToDeviceIdentifierManagerDictionaryvE10dictionary
+ ___52-[WebBookmarkCollection _deviceIdentifierDidChange:]_block_invoke
+ ___57-[WBTabGroupManager _tabWithUUIDIncludingFallbackSearch:]_block_invoke
+ ___59-[WBTabGroupManager initWithCollection:profileDataManager:]_block_invoke
+ ___95+[WebBookmarkCollection deviceIdentifierManagerForCloudKitWithCollectionType:generateIfNeeded:]_block_invoke
+ ___95+[WebBookmarkCollection deviceIdentifierManagerForCloudKitWithCollectionType:generateIfNeeded:]_block_invoke_2
+ ___block_descriptor_40_e8_32s_e22_B16?0"WBMutableTab"8l
+ ___block_descriptor_40_ea8_32s_e24_B24?0"WebBookmark"8q16l
+ ___block_descriptor_56_ea8_32s40s48s_e24_B24?0"WebBookmark"8q16l
+ __block_literal_global.1031
+ __block_literal_global.1078
+ __block_literal_global.109
+ __block_literal_global.111
+ __block_literal_global.1160
+ __block_literal_global.1177
+ __block_literal_global.1180
+ __block_literal_global.138
+ __block_literal_global.140
+ __block_literal_global.143
+ __block_literal_global.162
+ __block_literal_global.175
+ __block_literal_global.189
+ __block_literal_global.191
+ __block_literal_global.1922
+ __block_literal_global.1928
+ __block_literal_global.1942
+ __block_literal_global.21
+ __block_literal_global.242
+ __block_literal_global.249
+ __block_literal_global.313
+ __block_literal_global.316
+ __block_literal_global.318
+ __block_literal_global.320
+ __block_literal_global.323
+ __block_literal_global.328
+ __block_literal_global.330
+ __block_literal_global.333
+ __block_literal_global.338
+ __block_literal_global.340
+ __block_literal_global.343
+ __block_literal_global.61
+ __block_literal_global.79
+ __block_literal_global.86
+ __block_literal_global.92
+ __block_literal_global.99
+ _kWebBookmarksExtensionEnabledKey
+ _kWebBookmarksExtensionIdentifiersKey
+ _kWebBookmarksGetExtensionEnabledState
+ _kWebBookmarksNoExtensionFoundKey
+ _kWebBookmarksOpenSafariWebExtensionsSettings
+ _kWebBookmarksSFSafariSettingsExceededRateLimitKey
+ _kWebBookmarksSFSafariSettingsFailedKey
+ _kWebBookmarksSFSafariSettingsMissingEntitlementKey
+ _kWebBookmarksSFSafariSettingsNotRunningForegroundKey
+ _kWebBookmarksSFSafariSettingsTestingModeKey
+ _objc_msgSend$_databasePropertySelectStatementForKey:
+ _objc_msgSend$_databasePropertyUpdateStatementForKey:
+ _objc_msgSend$_deviceIdentifierManagerForCloudKitWithCollectionType:
+ _objc_msgSend$_didUpdateIOSDefaultBrowserWithRecord:
+ _objc_msgSend$_insertTombstoneWithServerID:itemType:subtype:orderIndex:syncData:
+ _objc_msgSend$_isBookmarkMarkedAsReadingListItem:
+ _objc_msgSend$_isSafariVersionAffected
+ _objc_msgSend$_isVersionInTargetRange:
+ _objc_msgSend$_markCleanupAsCompleted
+ _objc_msgSend$_migrateReadingListMarkedFromBookmarksFolder:excludingFolderID:
+ _objc_msgSend$_migrateSchemaVersion56Or57Or58ToVersion59
+ _objc_msgSend$_migrateSchemaVersion59Or60ToVersion61
+ _objc_msgSend$_orderByClauseForArchiveQuery
+ _objc_msgSend$_performReadingListMigration
+ _objc_msgSend$_tabWithUUIDIncludingFallbackSearch:
+ _objc_msgSend$_whereClauseForArchiveMode:
+ _objc_msgSend$_whereClauseForArchiveMode:automaticArchivingEnabled:
+ _objc_msgSend$clearDeviceIdentifier
+ _objc_msgSend$deviceIdentifierManagerForCloudKitWithCollectionType:generateIfNeeded:
+ _objc_msgSend$didFailToMigratePlist
+ _objc_msgSend$didMigrateDeviceIdentifier
+ _objc_msgSend$fileURLWithPath:isDirectory:
+ _objc_msgSend$initWithCollection:profileDataManager:
+ _objc_msgSend$initWithDataRepresentation:relativeToURL:
+ _objc_msgSend$initWithKey:readOnly:
+ _objc_msgSend$migrateDeviceIdentifierIfNeeded:
+ _objc_msgSend$migrateFromPlistAtURLIfNeeded:
+ _objc_msgSend$migrateToBookmarkItem
+ _objc_msgSend$reportUnexpectedTabDeletionWithPreviousTabCount:newTabCount:stackTrace:
+ _objc_msgSend$safari_browserSharedDefaults
+ _objc_msgSend$safari_callStackChunksWithMaxLength:
+ _objc_msgSend$safari_cloudBookmarksDefaults
+ _objc_msgSend$safari_deviceUDID
+ _objc_msgSend$safari_sha256Hash
+ _objc_msgSend$setInteger:forKey:
+ _objc_msgSend$sharedLogger
+ _objc_msgSend$shouldMigrateDeviceIdentifier
+ _objc_msgSend$shouldShowInternalUI
+ _objc_msgSend$startObservingChanges
+ _objc_msgSend$synchronize
+ _sqlite3_expanded_sql
+ _sqlite3_free
+ _sqlite3_get_autocommit
+ _sqlite3_trace_v2
- +[WBBookmarkLabel supportsSecureCoding]
- +[WBBookmarkLocation supportsSecureCoding]
- +[WBBrowserState supportsSecureCoding]
- +[WBLocalTabAttributes supportsSecureCoding]
- +[WBTab supportsSecureCoding]
- +[WBTabGroup supportsSecureCoding]
- +[WBWindowState supportsSecureCoding]
- +[WebBookmark(Internal) supportsSecureCoding]
- +[WebBookmarkChange supportsSecureCoding]
- +[WebBookmarkChangeSet supportsSecureCoding]
- +[WebBookmarkCollection _deviceIdentifierForCloudKitWithCollectionType:]
- +[WebBookmarkCollection deviceIdentifierForCloudKitWithCollectionType:generateIfNeeded:]
- +[WebBookmarkDeviceIdentifier _postWebBookmarkMetaDataChangeDistributedNotification:]
- +[WebBookmarkDeviceIdentifier clearDeviceIdentifierWithPlistURL:]
- -[WBBookmarkDBAccess addItem:underFolderWithServerId:database:].cold.1
- -[WBBookmarkDBAccess beginMergingChangesWithDatabase:]
- -[WBBookmarkDBAccess finishMergingChangesWithDatabase:]
- -[WBBookmarkLabel encodeWithCoder:]
- -[WBBookmarkLabel initWithCoder:]
- -[WBBookmarkLocation encodeWithCoder:]
- -[WBBookmarkLocation initWithCoder:]
- -[WBBrowserState encodeWithCoder:]
- -[WBBrowserState initWithCoder:]
- -[WBLocalTabAttributes encodeWithCoder:]
- -[WBLocalTabAttributes initWithCoder:]
- -[WBTab encodeWithCoder:]
- -[WBTab initWithCoder:]
- -[WBTabGroup encodeWithCoder:]
- -[WBTabGroup initWithCoder:]
- -[WBWindowState encodeWithCoder:]
- -[WBWindowState initWithCoder:]
- -[WebBookmark(Internal) encodeWithCoder:]
- -[WebBookmark(Internal) initWithCoder:]
- -[WebBookmarkChange encodeWithCoder:]
- -[WebBookmarkChange initWithCoder:]
- -[WebBookmarkChangeSet encodeWithCoder:]
- -[WebBookmarkChangeSet initWithCoder:]
- -[WebBookmarkCollection _insertTombstoneWithServerID:itemType:subtype:syncData:]
- -[WebBookmarkCollection _mergeCandidateBookmarkWithTitle:address:parent:mergeMode:]
- -[WebBookmarkCollection _mergeCandidateFolderWithTitle:parent:mergeMode:]
- -[WebBookmarkCollection _mergeMode]
- -[WebBookmarkCollection _metaDataFileChanged:]
- -[WebBookmarkCollection _migrateSchemaVersion57And58ToVersion59]
- -[WebBookmarkCollection _moveBookmark:toFolderWithID:orderIndex:detectCycles:incrementGeneration:shouldMerge:generateSyncPositionIfNeeded:].cold.1
- -[WebBookmarkCollection _setMergeMode:]
- -[WebBookmarkCollection isMerging]
- -[WebBookmarkDeviceIdentifier .cxx_destruct]
- -[WebBookmarkDeviceIdentifier UUID]
- -[WebBookmarkDeviceIdentifier _cancelMonitoringMetaDataFile]
- -[WebBookmarkDeviceIdentifier _createOrLoadMetaData]
- -[WebBookmarkDeviceIdentifier _createOrLoadMetaData].cold.1
- -[WebBookmarkDeviceIdentifier _createOrLoadMetaData].cold.2
- -[WebBookmarkDeviceIdentifier _listensForMetaDataChangeNotification]
- -[WebBookmarkDeviceIdentifier _metaDataDidChange:]
- -[WebBookmarkDeviceIdentifier _resumeMonitoringMetaDataFile]
- -[WebBookmarkDeviceIdentifier _setListensForMetaDataChangeNotification:]
- -[WebBookmarkDeviceIdentifier _setUpWithPlistURL:readOnly:queue:]
- -[WebBookmarkDeviceIdentifier dealloc]
- -[WebBookmarkDeviceIdentifier description]
- -[WebBookmarkDeviceIdentifier encounteredErrorWhileObtainingUUID]
- -[WebBookmarkDeviceIdentifier initWithPlistURL:readOnly:]
- -[WebBookmarkDeviceIdentifier isReadOnly]
- -[WebBookmarkDeviceIdentifier setReadOnly:]
- -[WebBookmarkDeviceIdentifier stopObservingChanges]
- GCC_except_table117
- GCC_except_table128
- GCC_except_table189
- GCC_except_table209
- GCC_except_table211
- GCC_except_table213
- GCC_except_table239
- GCC_except_table248
- GCC_except_table249
- GCC_except_table251
- GCC_except_table276
- GCC_except_table281
- GCC_except_table290
- GCC_except_table292
- GCC_except_table303
- GCC_except_table332
- GCC_except_table338
- GCC_except_table348
- GCC_except_table349
- GCC_except_table352
- GCC_except_table365
- GCC_except_table384
- GCC_except_table399
- GCC_except_table400
- GCC_except_table404
- GCC_except_table411
- GCC_except_table417
- GCC_except_table418
- GCC_except_table428
- GCC_except_table435
- GCC_except_table436
- GCC_except_table437
- GCC_except_table440
- GCC_except_table442
- GCC_except_table443
- GCC_except_table445
- GCC_except_table467
- GCC_except_table471
- GCC_except_table472
- GCC_except_table473
- GCC_except_table484
- GCC_except_table485
- GCC_except_table488
- GCC_except_table490
- GCC_except_table509
- GCC_except_table523
- GCC_except_table524
- GCC_except_table526
- GCC_except_table527
- GCC_except_table528
- GCC_except_table538
- GCC_except_table541
- GCC_except_table99
- OBJC_IVAR_$_WebBookmarkCollection._mergeMode
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._UUID
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._encounteredErrorWhileObtainingUUID
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._fileMonitor
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._listensForMetaDataChangeNotification
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._plistURL
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._queue
- OBJC_IVAR_$_WebBookmarkDeviceIdentifier._readOnly
- WBS_LOG_CHANNEL_PREFIXBookmarkSync.cold.1
- WBS_LOG_CHANNEL_PREFIXBookmarkSync.log
- WBS_LOG_CHANNEL_PREFIXBookmarkSync.onceToken
- WBS_LOG_CHANNEL_PREFIXBookmarks.cold.1
- WBS_LOG_CHANNEL_PREFIXBookmarks.log
- WBS_LOG_CHANNEL_PREFIXBookmarks.onceToken
- WBS_LOG_CHANNEL_PREFIXCloudBookmarks.cold.1
- WBS_LOG_CHANNEL_PREFIXCloudBookmarks.log
- WBS_LOG_CHANNEL_PREFIXCloudBookmarks.onceToken
- WBS_LOG_CHANNEL_PREFIXCloudSettings.cold.1
- WBS_LOG_CHANNEL_PREFIXCloudSettings.log
- WBS_LOG_CHANNEL_PREFIXCloudSettings.onceToken
- WBS_LOG_CHANNEL_PREFIXCycler.cold.1
- WBS_LOG_CHANNEL_PREFIXCycler.log
- WBS_LOG_CHANNEL_PREFIXCycler.onceToken
- WBS_LOG_CHANNEL_PREFIXDataMigration.cold.1
- WBS_LOG_CHANNEL_PREFIXDataMigration.log
- WBS_LOG_CHANNEL_PREFIXDataMigration.onceToken
- WBS_LOG_CHANNEL_PREFIXExport.cold.1
- WBS_LOG_CHANNEL_PREFIXExport.log
- WBS_LOG_CHANNEL_PREFIXExport.onceToken
- WBS_LOG_CHANNEL_PREFIXImport.cold.1
- WBS_LOG_CHANNEL_PREFIXImport.log
- WBS_LOG_CHANNEL_PREFIXImport.onceToken
- WBS_LOG_CHANNEL_PREFIXProfiles.cold.1
- WBS_LOG_CHANNEL_PREFIXProfiles.log
- WBS_LOG_CHANNEL_PREFIXProfiles.onceToken
- WBS_LOG_CHANNEL_PREFIXReadingList.cold.1
- WBS_LOG_CHANNEL_PREFIXReadingList.log
- WBS_LOG_CHANNEL_PREFIXReadingList.onceToken
- WBS_LOG_CHANNEL_PREFIXReadingListIcons.cold.1
- WBS_LOG_CHANNEL_PREFIXReadingListIcons.log
- WBS_LOG_CHANNEL_PREFIXReadingListIcons.onceToken
- WBS_LOG_CHANNEL_PREFIXTabGroup.cold.1
- WBS_LOG_CHANNEL_PREFIXTabGroup.log
- WBS_LOG_CHANNEL_PREFIXTabGroup.onceToken
- WBS_LOG_CHANNEL_PREFIXTabs.cold.1
- WBS_LOG_CHANNEL_PREFIXTabs.log
- WBS_LOG_CHANNEL_PREFIXTabs.onceToken
- WBS_LOG_CHANNEL_PREFIXWebBookmarkServer.cold.1
- WBS_LOG_CHANNEL_PREFIXWebBookmarkServer.log
- WBS_LOG_CHANNEL_PREFIXWebBookmarkServer.onceToken
- WBS_LOG_CHANNEL_PREFIXWebsiteData.cold.1
- WBS_LOG_CHANNEL_PREFIXWebsiteData.log
- WBS_LOG_CHANNEL_PREFIXWebsiteData.onceToken
- _OBJC_CLASS_$_WebBookmarkDeviceIdentifier
- _OBJC_METACLASS_$_WebBookmarkDeviceIdentifier
- _WBS_LOG_CHANNEL_PREFIXBookmarkSync
- _WBS_LOG_CHANNEL_PREFIXBookmarks
- _WBS_LOG_CHANNEL_PREFIXCloudBookmarks
- _WBS_LOG_CHANNEL_PREFIXCloudSettings
- _WBS_LOG_CHANNEL_PREFIXCycler
- _WBS_LOG_CHANNEL_PREFIXDataMigration
- _WBS_LOG_CHANNEL_PREFIXExport
- _WBS_LOG_CHANNEL_PREFIXImport
- _WBS_LOG_CHANNEL_PREFIXProfiles
- _WBS_LOG_CHANNEL_PREFIXReadingList
- _WBS_LOG_CHANNEL_PREFIXReadingListIcons
- _WBS_LOG_CHANNEL_PREFIXTabGroup
- _WBS_LOG_CHANNEL_PREFIXTabs
- _WBS_LOG_CHANNEL_PREFIXWebBookmarkServer
- _WBS_LOG_CHANNEL_PREFIXWebsiteData
- __151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke.62
- __151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke.65
- __32-[WBMutableTabGroup deleteTabs:]_block_invoke.9
- __42-[WBTabGroupManager closeAllTabsOnDevice:]_block_invoke.178
- __43-[WBTabGroupManager insertUnnamedTabGroup:]_block_invoke.166
- __46-[WBTabGroupManager deletePrivateWindowState:]_block_invoke.92
- __46-[WBTabGroupManager deletePrivateWindowState:]_block_invoke_2.93
- __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.39
- __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.39.cold.1
- __53-[WebBookmarkChangeSet persistChangesWithCompletion:]_block_invoke.39.cold.2
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.403
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.407
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.407.cold.1
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.407.cold.2
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.407.cold.3
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.407.cold.4
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke_2.408
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1147
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1151
- __60-[WebBookmarkDeviceIdentifier _resumeMonitoringMetaDataFile]_block_invoke.16
- __61-[WBTabGroupManager _notifySyncDidFinishedForScopedBookmarks]_block_invoke.256
- __68-[WBTabGroupManager _dequeueNextAcceptCloudKitShareMetadataIfNeeded]_block_invoke.226
- __69-[WBTabGroupManager updateTabsInTabGroupWithUUID:options:usingBlock:]_block_invoke.213
- __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.846
- __86-[WBTabGroupManager updateProfileWithIdentifier:persist:usingBlock:completionHandler:]_block_invoke.153
- __88+[WebBookmarkCollection deviceIdentifierForCloudKitWithCollectionType:generateIfNeeded:]_block_invoke.cold.1
- __88-[WBTabGroupManager loadAllSessionStateDataForBrowserState:tabGroups:completionHandler:]_block_invoke.102
- __92-[WBTabGroupManager moveTabs:toTabGroup:afterTab:withoutPersistingTabGroupsWithUUIDStrings:]_block_invoke.201
- __OBJC_$_CLASS_METHODS_WBBookmarkLabel
- __OBJC_$_CLASS_METHODS_WBBookmarkLocation
- __OBJC_$_CLASS_METHODS_WBBrowserState
- __OBJC_$_CLASS_METHODS_WBLocalTabAttributes
- __OBJC_$_CLASS_METHODS_WBTabGroup
- __OBJC_$_CLASS_METHODS_WBWindowState
- __OBJC_$_CLASS_METHODS_WebBookmarkChangeSet
- __OBJC_$_CLASS_METHODS_WebBookmarkDeviceIdentifier
- __OBJC_$_CLASS_PROP_LIST_WBBookmarkLabel
- __OBJC_$_CLASS_PROP_LIST_WBBookmarkLocation
- __OBJC_$_CLASS_PROP_LIST_WBBrowserState
- __OBJC_$_CLASS_PROP_LIST_WBLocalTabAttributes
- __OBJC_$_CLASS_PROP_LIST_WBTab
- __OBJC_$_CLASS_PROP_LIST_WBTabGroup
- __OBJC_$_CLASS_PROP_LIST_WBWindowState
- __OBJC_$_CLASS_PROP_LIST_WebBookmarkChange
- __OBJC_$_CLASS_PROP_LIST_WebBookmarkChangeSet
- __OBJC_$_INSTANCE_METHODS_WebBookmarkDeviceIdentifier
- __OBJC_$_INSTANCE_VARIABLES_WebBookmarkDeviceIdentifier
- __OBJC_$_PROP_LIST_WebBookmarkDeviceIdentifier
- __OBJC_CLASS_PROTOCOLS_$_WBBrowserState
- __OBJC_CLASS_PROTOCOLS_$_WebBookmark(Internal|ReadingList|ReadingListArchives|ReadingListInternal)
- __OBJC_CLASS_PROTOCOLS_$_WebBookmarkChangeSet
- __OBJC_CLASS_RO_$_WebBookmarkDeviceIdentifier
- __OBJC_METACLASS_RO_$_WebBookmarkDeviceIdentifier
- __ZGVZL42collectionTypeToDeviceIdentifierDictionaryvE10dictionary
- __ZL42collectionTypeToDeviceIdentifierDictionaryv
- __ZZL42collectionTypeToDeviceIdentifierDictionaryvE10dictionary
- ___151-[WBTabGroupManager _performCRDTMergeAndMapTabsToParentIdentifiersWithProfilesByIdentifier:devicesByUUID:uninsertedSyncableTabsFromSyncableTabsByUUID:]_block_invoke_2
- ___35-[WebBookmarkDeviceIdentifier UUID]_block_invoke
- ___40-[WBTabGroupManager initWithCollection:]_block_invoke
- ___40-[WebBookmarkChangeSet encodeWithCoder:]_block_invoke
- ___46-[WebBookmarkCollection _metaDataFileChanged:]_block_invoke
- ___50-[WebBookmarkDeviceIdentifier _metaDataDidChange:]_block_invoke
- ___51-[WebBookmarkDeviceIdentifier stopObservingChanges]_block_invoke
- ___52-[WebBookmarkDeviceIdentifier _createOrLoadMetaData]_block_invoke
- ___60-[WebBookmarkDeviceIdentifier _resumeMonitoringMetaDataFile]_block_invoke
- ___65-[WebBookmarkDeviceIdentifier _setUpWithPlistURL:readOnly:queue:]_block_invoke
- ___65-[WebBookmarkDeviceIdentifier encounteredErrorWhileObtainingUUID]_block_invoke
- ___80-[WBTabGroupManager _reloadProfilesAndTabGroupsAndNotify:withCompletionHandler:]_block_invoke_3
- ___88+[WebBookmarkCollection deviceIdentifierForCloudKitWithCollectionType:generateIfNeeded:]_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXBookmarkSync_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXBookmarks_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXCloudBookmarks_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXCloudSettings_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXCycler_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXDataMigration_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXExport_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXImport_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXProfiles_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXReadingListIcons_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXReadingList_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXTabGroup_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXTabs_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXWebBookmarkServer_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXWebsiteData_block_invoke
- ___block_descriptor_36_e5_v8?0l
- ___block_descriptor_56_ea8_32s40s48s_e21_B16?0"WebBookmark"8l
- __block_literal_global.10
- __block_literal_global.1024
- __block_literal_global.105
- __block_literal_global.1068
- __block_literal_global.107
- __block_literal_global.1150
- __block_literal_global.1167
- __block_literal_global.1170
- __block_literal_global.134
- __block_literal_global.14
- __block_literal_global.158
- __block_literal_global.16
- __block_literal_global.169
- __block_literal_global.171
- __block_literal_global.185
- __block_literal_global.187
- __block_literal_global.1881
- __block_literal_global.1884
- __block_literal_global.1892
- __block_literal_global.22
- __block_literal_global.230
- __block_literal_global.239
- __block_literal_global.25
- __block_literal_global.31
- __block_literal_global.319
- __block_literal_global.32
- __block_literal_global.322
- __block_literal_global.324
- __block_literal_global.329
- __block_literal_global.332
- __block_literal_global.334
- __block_literal_global.339
- __block_literal_global.34
- __block_literal_global.342
- __block_literal_global.344
- __block_literal_global.349
- __block_literal_global.352
- __block_literal_global.37
- __block_literal_global.40
- __block_literal_global.42
- __block_literal_global.52
- __block_literal_global.57
- __block_literal_global.60
- __block_literal_global.62
- __block_literal_global.68
- __block_literal_global.7
- __block_literal_global.82
- __block_literal_global.88
- __dispatch_source_type_vnode
- _dispatch_resume
- _dispatch_source_cancel
- _dispatch_source_create
- _dispatch_source_set_cancel_handler
- _dispatch_source_set_event_handler
- _kWebBookmarksOpenSafariExportSettingsFailedKey
- _kWebBookmarksOpenSafariExportSettingsMissingEntitlementKey
- _kWebBookmarksOpenSafariExportSettingsNotRunningForegroundKey
- _kWebBookmarksOpenSafariExportSettingsTestingModeKey
- _objc_msgSend$_cancelMonitoringMetaDataFile
- _objc_msgSend$_clearSyncKeysUnderBookmarkID:isFolder:
- _objc_msgSend$_createOrLoadMetaData
- _objc_msgSend$_deviceIdentifierForCloudKitWithCollectionType:
- _objc_msgSend$_insertTombstoneWithServerID:itemType:subtype:syncData:
- _objc_msgSend$_mergeCandidateBookmarkWithTitle:address:parent:mergeMode:
- _objc_msgSend$_mergeCandidateFolderWithTitle:parent:mergeMode:
- _objc_msgSend$_mergeMode
- _objc_msgSend$_migrateSchemaVersion57And58ToVersion59
- _objc_msgSend$_postWebBookmarkMetaDataChangeDistributedNotification:
- _objc_msgSend$_resumeMonitoringMetaDataFile
- _objc_msgSend$_setListensForMetaDataChangeNotification:
- _objc_msgSend$_setMergeMode:
- _objc_msgSend$_setUpWithPlistURL:readOnly:queue:
- _objc_msgSend$addChanges:
- _objc_msgSend$clearDeviceIdentifierWithPlistURL:
- _objc_msgSend$decodeDoubleForKey:
- _objc_msgSend$decodeInt32ForKey:
- _objc_msgSend$decodeIntForKey:
- _objc_msgSend$deviceIdentifierForCloudKitWithCollectionType:generateIfNeeded:
- _objc_msgSend$dictionaryWithContentsOfURL:
- _objc_msgSend$encodeDouble:forKey:
- _objc_msgSend$encodeInt32:forKey:
- _objc_msgSend$encodeInt:forKey:
- _objc_msgSend$encounteredErrorWhileObtainingUUID
- _objc_msgSend$fileSystemRepresentation
- _objc_msgSend$initWithArray:
- _objc_msgSend$initWithPlistURL:readOnly:
- _objc_msgSend$initWithProfileProvider:
- _objc_msgSend$isInternalInstall
- _objc_msgSend$isMerging
- _objc_msgSend$isSafariProfilesEnabled
- _objc_msgSend$removeObserver:name:object:
- _objc_msgSend$setBookmarks:
- _objc_msgSend$setGeneration:
- _objc_msgSend$setSpecialFolderID:
- _objc_msgSend$writeToURL:atomically:
- _os_log_create
- _webBookmarksMetaDataDeviceUUIDKey
- _webBookmarksMetaDataDidChangeNotification

```
