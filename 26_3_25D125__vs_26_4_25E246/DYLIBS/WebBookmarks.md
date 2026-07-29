## WebBookmarks

> `/System/Library/PrivateFrameworks/WebBookmarks.framework/Versions/A/WebBookmarks`

```diff

-623.2.7.11.6
-  __TEXT.__text: 0xaefd4
-  __TEXT.__auth_stubs: 0xc60
-  __TEXT.__objc_methlist: 0x82cc
-  __TEXT.__const: 0x326
-  __TEXT.__gcc_except_tab: 0xba88
-  __TEXT.__cstring: 0xe22c
-  __TEXT.__oslogstring: 0x9477
+624.1.16.11.4
+  __TEXT.__text: 0xb0290
+  __TEXT.__auth_stubs: 0xc50
+  __TEXT.__objc_methlist: 0x82f4
+  __TEXT.__const: 0x336
+  __TEXT.__gcc_except_tab: 0xbc84
+  __TEXT.__cstring: 0xe314
+  __TEXT.__oslogstring: 0x9bc1
   __TEXT.__dlopen_cstrs: 0x50
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x9
   __TEXT.__swift5_reflstr: 0x1c
   __TEXT.__swift5_fieldmd: 0x1c
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x4320
-  __TEXT.__objc_classname: 0xa07
-  __TEXT.__objc_methname: 0x15bcd
-  __TEXT.__objc_methtype: 0x26d7
-  __TEXT.__objc_stubs: 0xe880
+  __TEXT.__unwind_info: 0x43a8
+  __TEXT.__objc_classname: 0xa48
+  __TEXT.__objc_methname: 0x15db9
+  __TEXT.__objc_methtype: 0x26b2
+  __TEXT.__objc_stubs: 0xe8e0
   __DATA_CONST.__got: 0x770
-  __DATA_CONST.__const: 0xc20
+  __DATA_CONST.__const: 0xc18
   __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4cd0
+  __DATA_CONST.__objc_selrefs: 0x4d18
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x358
-  __AUTH_CONST.__auth_got: 0x648
-  __AUTH_CONST.__const: 0x37e0
-  __AUTH_CONST.__cfstring: 0x5da0
-  __AUTH_CONST.__objc_const: 0x9558
+  __AUTH_CONST.__auth_got: 0x640
+  __AUTH_CONST.__const: 0x3830
+  __AUTH_CONST.__cfstring: 0x5e00
+  __AUTH_CONST.__objc_const: 0x9598
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0xb8
-  __DATA.__objc_ivar: 0x5a8
-  __DATA.__data: 0xf48
-  __DATA.__bss: 0xbc
+  __DATA.__objc_ivar: 0x5b0
+  __DATA.__data: 0xf50
+  __DATA.__bss: 0x8c
   __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x178
+  __DATA_DIRTY.__bss: 0x1a8
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreImage.framework/Versions/A/CoreImage

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: F7950FC4-909D-35FB-8E50-89E5895F6EB5
-  Functions: 3567
-  Symbols:   8499
+  UUID: 0877CD01-F0D2-34B4-8C88-489431838EA8
+  Functions: 3589
+  Symbols:   8559
   CStrings:  0
 
Symbols:
+ +[WebBookmarkCollection maintainsSyncMetadata]
+ +[WebBookmarkTabCollection maintainsSyncMetadata]
+ +[WebBookmarkTitleWordTokenizer test_cjkIdeographCharacterSet]
+ -[WBTab initWithTitle:url:deviceIdentifier:]
+ -[WBTabGroupManager uncacheTabGroup:]
+ -[WebBookmark setSyncState:incrementGeneration:]
+ -[WebBookmark syncStateGeneration]
+ -[WebBookmarkCollection _archivedDataWithRootObject:]
+ -[WebBookmarkCollection _enumerateContentsOfBookmarkFolder:includingSubfolders:includeHidden:usingBlock:]
+ -[WebBookmarkCollection _migrateSchemaVersion61ToVersion62]
+ -[WebBookmarkCollection _saveAndMoveBookmark:toFolderID:].cold.1
+ -[WebBookmarkCollection _unarchivedObjectOfClass:fromData:]
+ -[WebBookmarkCollection enumerateDescendantsOfBookmarkID:includeHidden:usingBlock:]
+ -[WebBookmarkCollection expectedOrderIndexOfSpecialID:]
+ -[WebBookmarkCollection interruptDatabase]
+ -[WebBookmarkCollection interruptDatabase].cold.1
+ -[WebBookmarkCollection performDatabaseUpdatesWithTransaction:applyInMemoryChanges:secureDelete:].cold.1
+ -[WebBookmarkCollection(Sync) clearAllLocalBookmarksForAutomatedTesting]
+ -[WebBookmarkCollection(Sync) performDeduplicationWithMode:]
+ -[WebBookmarksSettingsGateway exportReadingListToURL:sandboxExtension:completionHandler:]
+ -[WebBookmarksSettingsGateway importBookmarksFromURL:completionHandler:]
+ -[WebBookmarksSettingsGateway importBookmarksFromURL:completionHandler:].cold.1
+ GCC_except_table101
+ GCC_except_table117
+ GCC_except_table128
+ GCC_except_table156
+ GCC_except_table189
+ GCC_except_table209
+ GCC_except_table211
+ GCC_except_table213
+ GCC_except_table217
+ GCC_except_table244
+ GCC_except_table262
+ GCC_except_table263
+ GCC_except_table276
+ GCC_except_table280
+ GCC_except_table281
+ GCC_except_table303
+ GCC_except_table330
+ GCC_except_table352
+ GCC_except_table358
+ GCC_except_table377
+ GCC_except_table382
+ GCC_except_table391
+ GCC_except_table394
+ GCC_except_table396
+ GCC_except_table397
+ GCC_except_table398
+ GCC_except_table402
+ GCC_except_table412
+ GCC_except_table413
+ GCC_except_table414
+ GCC_except_table416
+ GCC_except_table417
+ GCC_except_table433
+ GCC_except_table434
+ GCC_except_table435
+ GCC_except_table438
+ GCC_except_table440
+ GCC_except_table441
+ GCC_except_table443
+ GCC_except_table463
+ GCC_except_table465
+ GCC_except_table469
+ GCC_except_table470
+ GCC_except_table471
+ GCC_except_table486
+ GCC_except_table487
+ GCC_except_table488
+ GCC_except_table507
+ GCC_except_table522
+ GCC_except_table523
+ GCC_except_table525
+ GCC_except_table526
+ GCC_except_table527
+ GCC_except_table533
+ GCC_except_table541
+ GCC_except_table559
+ GCC_except_table560
+ GCC_except_table561
+ GCC_except_table562
+ GCC_except_table563
+ GCC_except_table564
+ GCC_except_table566
+ GCC_except_table567
+ GCC_except_table575
+ GCC_except_table578
+ GCC_except_table579
+ GCC_except_table99
+ OBJC_IVAR_$_WebBookmarkCollection._transactionRevertBlocks
+ OBJC_IVAR_$_WebBookmarksXPCConnection._connectionLock
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.435
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.439
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.439.cold.1
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.439.cold.2
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.439.cold.3
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.439.cold.4
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.441
+ __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke_2.440
+ __64-[WBTabCyclerCommandHandler syncBookmarksWithCompletionHandler:]_block_invoke.60
+ __71-[WBTabCyclerCommandHandler _clearRemoteProfilesWithCompletionHandler:]_block_invoke.29
+ __72-[WebBookmarksSettingsGateway importBookmarksFromURL:completionHandler:]_block_invoke.cold.1
+ __77-[WBTabCyclerCommandHandler _startMonitoringSyncStatusWithCompletionHandler:]_block_invoke.65
+ __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.878
+ __81-[WBTabCyclerCommandHandler _moveTabGroup:toProfileWithIdentifier:atIndex:reply:]_block_invoke.50
+ __89-[WebBookmarksSettingsGateway exportReadingListToURL:sandboxExtension:completionHandler:]_block_invoke.cold.1
+ __ZL36deviceIdentifierKeyForCollectionType16WBCollectionType
+ ___139-[WebBookmarkCollection _moveBookmark:toFolderWithID:orderIndex:detectCycles:incrementGeneration:shouldMerge:generateSyncPositionIfNeeded:]_block_invoke
+ ___182-[WebBookmarkCollection _addBookmarkWithTitle:address:parentID:orderIndex:isFolder:externalUUID:associatedBookmark:updateParentChildCount:updateAncestorEntries:incrementGenerations:]_block_invoke
+ ___48-[WebBookmark setSyncState:incrementGeneration:]_block_invoke
+ ___59-[WebBookmarkCollection _migrateSchemaVersion61ToVersion62]_block_invoke
+ ___62-[WebBookmarkCollection updateSyncDataForBookmark:usingBlock:]_block_invoke
+ ___70-[WBTabCyclerCommandHandler _clearLocalProfilesWithCompletionHandler:]_block_invoke_2
+ ___72-[WebBookmarksSettingsGateway importBookmarksFromURL:completionHandler:]_block_invoke
+ ___79-[WebBookmarkCollection _reorderBookmark:toIndex:generateSyncPositionIfNeeded:]_block_invoke
+ ___89-[WebBookmarksSettingsGateway exportReadingListToURL:sandboxExtension:completionHandler:]_block_invoke
+ ___97-[WebBookmarkCollection performDatabaseUpdatesWithTransaction:applyInMemoryChanges:secureDelete:]_block_invoke
+ ___block_descriptor_32_e21_v32?0?<v?>8Q16^B24l
+ ___block_descriptor_52_ea8_32s40s_e5_v8?0l
+ ___block_descriptor_56_ea8_32s40r_e5_v8?0l
+ ___block_descriptor_65_ea8_32s40s48s_e5_v8?0l
+ __block_literal_global.1056
+ __block_literal_global.1106
+ __block_literal_global.1196
+ __block_literal_global.1199
+ __block_literal_global.168
+ __block_literal_global.1950
+ __block_literal_global.1956
+ __block_literal_global.1970
+ __block_literal_global.201
+ __block_literal_global.307
+ __block_literal_global.679
+ _cjkIdeographCharacterSet
+ _kWebBookmarksExportReadingListMessageName
+ _kWebBookmarksExportReadingListSandboxExtensionKey
+ _kWebBookmarksExportReadingListURLKey
+ _objc_msgSend$_enumerateContentsOfBookmarkFolder:includingSubfolders:includeHidden:usingBlock:
+ _objc_msgSend$_migrateSchemaVersion61ToVersion62
+ _objc_msgSend$clearAllLocalBookmarksForAutomatedTesting
+ _objc_msgSend$enumerateDescendantsOfBookmarkID:includeHidden:usingBlock:
+ _objc_msgSend$enumerateObjectsWithOptions:usingBlock:
+ _objc_msgSend$interruptDatabase
+ _objc_msgSend$performDeduplicationWithMode:
+ _objc_msgSend$positionBetweenPosition:andPosition:
+ _objc_msgSend$processName
+ _objc_msgSend$reportDatabaseTransactionFailureWithProcessName:revertedChangesCount:stacktrace:sqliteError:
+ _objc_msgSend$safari_safariApplicationPlatformBundleIdentifier
+ _objc_msgSend$setSyncState:incrementGeneration:
+ _objc_msgSend$unarchivedObjectOfClass:fromData:error:
+ _objc_msgSend$uncacheTabGroup:
+ cjkIdeographCharacterSet.cold.1
- +[WebBookmarkTabCollection isLockedSync]
- +[WebBookmarkTabCollection lockSync]
- +[WebBookmarkTabCollection unlockSync]
- -[WBTabGroupManager _nextInMemoryPositionChangeID]
- -[WBTabGroupManager _uncacheTabGroup:]
- -[WBTabGroupManager deviceIdentifierForPositionGenerator:]
- -[WBTabGroupManager nextChangeIDForPositionInPositionGenerator:]
- -[WebBookmarkCollection _enumerateContentsOfBookmarkFolder:includingSubfolders:usingBlock:]
- -[WebBookmarkCollection _interruptDatabase]
- -[WebBookmarkCollection _interruptDatabase].cold.1
- -[WebBookmarkCollection nextDatabaseSyncChangeID]
- -[WebBookmarkTabCollection _saveWindowState:].cold.7
- -[WebBookmarkTabCollection _windowStatesWithFilter:].cold.2
- -[WebBookmarkTabCollection _windowStatesWithFilter:].cold.3
- -[WebBookmarkTabCollection maintainsSyncMetadata]
- -[WebBookmarkTitleWordTokenizer advanceToNextToken].cold.1
- -[WebBookmarksSettingsGateway importBookmarksFromURL:inFolderWithSuggestedName:completionHandler:]
- -[WebBookmarksSettingsGateway importBookmarksFromURL:inFolderWithSuggestedName:completionHandler:].cold.1
- GCC_except_table104
- GCC_except_table106
- GCC_except_table110
- GCC_except_table229
- GCC_except_table266
- GCC_except_table267
- GCC_except_table268
- GCC_except_table304
- GCC_except_table305
- GCC_except_table324
- GCC_except_table357
- GCC_except_table365
- GCC_except_table366
- GCC_except_table371
- GCC_except_table372
- GCC_except_table373
- GCC_except_table374
- GCC_except_table375
- GCC_except_table376
- GCC_except_table390
- GCC_except_table404
- GCC_except_table407
- GCC_except_table410
- GCC_except_table411
- GCC_except_table421
- GCC_except_table422
- GCC_except_table425
- GCC_except_table427
- GCC_except_table428
- GCC_except_table430
- GCC_except_table439
- GCC_except_table442
- GCC_except_table446
- GCC_except_table448
- GCC_except_table451
- GCC_except_table453
- GCC_except_table454
- GCC_except_table456
- GCC_except_table460
- GCC_except_table476
- GCC_except_table478
- GCC_except_table484
- GCC_except_table495
- GCC_except_table496
- GCC_except_table499
- GCC_except_table500
- GCC_except_table515
- GCC_except_table535
- GCC_except_table537
- GCC_except_table539
- GCC_except_table540
- GCC_except_table548
- GCC_except_table551
- GCC_except_table569
- GCC_except_table74
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.422
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.1
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.2
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.3
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke.426.cold.4
- __57-[WebBookmarkCollection _updateBookmarks:inFolderWithID:]_block_invoke_2.427
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1159
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1163
- __77-[WBTabCyclerCommandHandler _startMonitoringSyncStatusWithCompletionHandler:]_block_invoke.62
- __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.857
- __81-[WBTabCyclerCommandHandler _moveTabGroup:toProfileWithIdentifier:atIndex:reply:]_block_invoke.48
- __98-[WebBookmarksSettingsGateway importBookmarksFromURL:inFolderWithSuggestedName:completionHandler:]_block_invoke.cold.1
- ___28-[WebBookmark setSyncState:]_block_invoke
- ___49-[WebBookmarkCollection nextDatabaseSyncChangeID]_block_invoke
- ___64-[WBTabCyclerCommandHandler syncBookmarksWithCompletionHandler:]_block_invoke_2
- ___71-[WBTabCyclerCommandHandler _clearRemoteProfilesWithCompletionHandler:]_block_invoke_2
- ___98-[WebBookmarksSettingsGateway importBookmarksFromURL:inFolderWithSuggestedName:completionHandler:]_block_invoke
- ___block_descriptor_32_e34_B16?0"WBSCRDTPositionSortValue"8l
- ___block_descriptor_40_ea8_32r_e64_"WBBookmarkDatabaseSyncData"16?0"WBBookmarkDatabaseSyncData"8l
- ___block_descriptor_40_ea8_32s_e60_"WBSCRDTPositionSortValue"16?0"WBSCRDTPositionSortValue"8l
- __block_literal_global.1035
- __block_literal_global.1082
- __block_literal_global.1162
- __block_literal_global.1179
- __block_literal_global.1182
- __block_literal_global.165
- __block_literal_global.1924
- __block_literal_global.1930
- __block_literal_global.1944
- __block_literal_global.199
- __block_literal_global.663
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_WebBookmarks
- _inMemoryChangeIDLock
- _kWebBookmarksImportBookmarksSuggestedNameKey
- _nextInMemoryPositionChangeID
- _objc_msgSend$_enumerateContentsOfBookmarkFolder:includingSubfolders:usingBlock:
- _objc_msgSend$_interruptDatabase
- _objc_msgSend$_nextInMemoryPositionChangeID
- _objc_msgSend$_uncacheTabGroup:
- _objc_msgSend$changeID
- _objc_msgSend$initWithSortValues:
- _objc_msgSend$nextChangeID
- _objc_msgSend$nextDatabaseSyncChangeID
- _objc_msgSend$positionBetweenPosition:andPosition:withDeviceIdentifier:changeID:
- _objc_msgSend$positionSortValueWithChangeID:
- _objc_msgSend$sortValues
- _objc_retainAutoreleaseReturnValue

```
