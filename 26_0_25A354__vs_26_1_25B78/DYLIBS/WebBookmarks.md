## WebBookmarks

> `/System/Library/PrivateFrameworks/WebBookmarks.framework/Versions/A/WebBookmarks`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0xb1360
-  __TEXT.__auth_stubs: 0xb60
-  __TEXT.__objc_methlist: 0x8464
+622.2.11.11.9
+  __TEXT.__text: 0xb1cf4
+  __TEXT.__auth_stubs: 0xb80
+  __TEXT.__objc_methlist: 0x84b4
   __TEXT.__const: 0x326
-  __TEXT.__gcc_except_tab: 0xb724
-  __TEXT.__cstring: 0xe07c
-  __TEXT.__oslogstring: 0x8e9b
+  __TEXT.__gcc_except_tab: 0xb7b0
+  __TEXT.__cstring: 0xe27c
+  __TEXT.__oslogstring: 0x8eee
   __TEXT.__dlopen_cstrs: 0x50
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x9
   __TEXT.__swift5_reflstr: 0x1c
   __TEXT.__swift5_fieldmd: 0x1c
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x4230
+  __TEXT.__unwind_info: 0x4278
   __TEXT.__objc_classname: 0xa26
-  __TEXT.__objc_methname: 0x15b9a
-  __TEXT.__objc_methtype: 0x2703
-  __TEXT.__objc_stubs: 0xe880
+  __TEXT.__objc_methname: 0x15c79
+  __TEXT.__objc_methtype: 0x2706
+  __TEXT.__objc_stubs: 0xe8c0
   __DATA_CONST.__got: 0x758
-  __DATA_CONST.__const: 0xc48
+  __DATA_CONST.__const: 0xc50
   __DATA_CONST.__objc_classlist: 0x220
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4c28
+  __DATA_CONST.__objc_selrefs: 0x4c60
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x1c0
   __DATA_CONST.__objc_arraydata: 0x358
-  __AUTH_CONST.__auth_got: 0x5c8
-  __AUTH_CONST.__const: 0x3910
-  __AUTH_CONST.__cfstring: 0x5fc0
-  __AUTH_CONST.__objc_const: 0x9908
+  __AUTH_CONST.__auth_got: 0x5d8
+  __AUTH_CONST.__const: 0x3940
+  __AUTH_CONST.__cfstring: 0x6000
+  __AUTH_CONST.__objc_const: 0x9910
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50

   __AUTH.__data: 0xb8
   __DATA.__objc_ivar: 0x5d0
   __DATA.__data: 0xf18
-  __DATA.__bss: 0x10c
+  __DATA.__bss: 0x11c
   __DATA_DIRTY.__objc_data: 0x1360
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x208
+  __DATA_DIRTY.__bss: 0x1f8
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreImage.framework/Versions/A/CoreImage

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 61A03B0C-BDB0-3889-AA43-92124F9C216E
-  Functions: 3642
-  Symbols:   8595
+  UUID: CBF4F110-0A9A-3060-8977-94B14A5A6F9E
+  Functions: 3652
+  Symbols:   8616
   CStrings:  0
 
Symbols:
+ -[WBTabCollection deleteWindowsNotInLastSessionWithCompletionHandler:]
+ -[WBTabGroupManager deleteWindowsNotInLastSessionWithCompletionHandler:]
+ -[WebBookmark(ReadingList) migrateToBookmarkItem]
+ -[WebBookmark(ReadingList) migrateToReadingListItem]
+ -[WebBookmarkCollection _fetchBookmarkIDsInFolder:onlyFolders:includingHiddenBookmarks:sortedByOrderIndex:]
+ -[WebBookmarkCollection _interruptDatabase]
+ -[WebBookmarkCollection _interruptDatabase].cold.1
+ -[WebBookmarkCollection _test_checkDatabaseIntegrity]
+ BookmarkSQLiteColumnsWithoutIcon.cold.1
+ BookmarkSQLiteColumnsWithoutIcon.columnsStringWithoutIcon
+ BookmarkSQLiteColumnsWithoutIcon.onceToken
+ GCC_except_table113
+ GCC_except_table154
+ GCC_except_table194
+ GCC_except_table195
+ GCC_except_table203
+ GCC_except_table212
+ GCC_except_table216
+ GCC_except_table228
+ GCC_except_table230
+ GCC_except_table238
+ GCC_except_table242
+ GCC_except_table250
+ GCC_except_table261
+ GCC_except_table267
+ GCC_except_table272
+ GCC_except_table275
+ GCC_except_table289
+ GCC_except_table312
+ GCC_except_table318
+ GCC_except_table319
+ GCC_except_table329
+ GCC_except_table331
+ GCC_except_table335
+ GCC_except_table370
+ GCC_except_table373
+ GCC_except_table374
+ GCC_except_table381
+ GCC_except_table387
+ GCC_except_table388
+ GCC_except_table391
+ GCC_except_table392
+ GCC_except_table405
+ GCC_except_table408
+ GCC_except_table412
+ GCC_except_table413
+ GCC_except_table417
+ GCC_except_table418
+ GCC_except_table423
+ GCC_except_table429
+ GCC_except_table445
+ GCC_except_table450
+ GCC_except_table462
+ GCC_except_table463
+ GCC_except_table466
+ GCC_except_table467
+ GCC_except_table481
+ GCC_except_table487
+ GCC_except_table501
+ GCC_except_table502
+ GCC_except_table505
+ GCC_except_table511
+ GCC_except_table516
+ GCC_except_table519
+ GCC_except_table530
+ GCC_except_table531
+ GCC_except_table538
+ GCC_except_table541
+ GCC_except_table542
+ GCC_except_table58
+ GCC_except_table60
+ _BookmarkDictionaryKey
+ _BookmarkSQLiteColumnsWithoutIcon
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1147
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1151
+ __61-[WBTabGroupManager _notifySyncDidFinishedForScopedBookmarks]_block_invoke.256
+ __68-[WBTabGroupManager _dequeueNextAcceptCloudKitShareMetadataIfNeeded]_block_invoke.226
+ __69-[WBTabGroupManager updateTabsInTabGroupWithUUID:options:usingBlock:]_block_invoke.213
+ __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.846
+ ___70-[WBTabCollection deleteWindowsNotInLastSessionWithCompletionHandler:]_block_invoke
+ ___BookmarkSQLiteColumnsWithoutIcon_block_invoke
+ ___block_descriptor_48_e8_32s40s_e34_v32?0"WBMutableTabGroup"8Q16^B24l
+ __block_literal_global.1024
+ __block_literal_global.1068
+ __block_literal_global.1150
+ __block_literal_global.1167
+ __block_literal_global.1170
+ __block_literal_global.1881
+ __block_literal_global.1884
+ __block_literal_global.1892
+ __block_literal_global.239
+ _objc_msgSend$_fetchBookmarkIDsInFolder:onlyFolders:includingHiddenBookmarks:sortedByOrderIndex:
+ _objc_msgSend$_interruptDatabase
+ _objc_msgSend$_localTabGroups
+ _objc_msgSend$deleteWindowsNotInLastSessionWithCompletionHandler:
+ _objc_msgSend$isInternalInstall
+ _objc_msgSend$tabGroupManagerDidDeletedAllLocalTabs:
+ _sqlite3_interrupt
+ _sqlite3_is_interrupted
- -[WebBookmarkCollection _fetchBookmarkIDsInFolder:onlyFolders:includingHiddenBookmarks:]
- BookmarkInFolderWithoutIconColumnsSelectQueryWithOptions.cold.1
- BookmarkInFolderWithoutIconColumnsSelectQueryWithOptions.columnsStringWithoutIcon
- BookmarkInFolderWithoutIconColumnsSelectQueryWithOptions.onceToken
- GCC_except_table101
- GCC_except_table156
- GCC_except_table197
- GCC_except_table204
- GCC_except_table217
- GCC_except_table229
- GCC_except_table23
- GCC_except_table231
- GCC_except_table245
- GCC_except_table263
- GCC_except_table280
- GCC_except_table320
- GCC_except_table321
- GCC_except_table328
- GCC_except_table330
- GCC_except_table334
- GCC_except_table358
- GCC_except_table372
- GCC_except_table378
- GCC_except_table379
- GCC_except_table383
- GCC_except_table389
- GCC_except_table390
- GCC_except_table397
- GCC_except_table398
- GCC_except_table407
- GCC_except_table410
- GCC_except_table415
- GCC_except_table416
- GCC_except_table421
- GCC_except_table424
- GCC_except_table427
- GCC_except_table431
- GCC_except_table452
- GCC_except_table453
- GCC_except_table464
- GCC_except_table465
- GCC_except_table469
- GCC_except_table470
- GCC_except_table483
- GCC_except_table489
- GCC_except_table503
- GCC_except_table507
- GCC_except_table508
- GCC_except_table513
- GCC_except_table518
- GCC_except_table521
- GCC_except_table536
- GCC_except_table539
- GCC_except_table540
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1139
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1143
- __61-[WBTabGroupManager _notifySyncDidFinishedForScopedBookmarks]_block_invoke.250
- __68-[WBTabGroupManager _dequeueNextAcceptCloudKitShareMetadataIfNeeded]_block_invoke.220
- __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.843
- ___BookmarkInFolderWithoutIconColumnsSelectQueryWithOptions_block_invoke
- __block_literal_global.1021
- __block_literal_global.1060
- __block_literal_global.1142
- __block_literal_global.1159
- __block_literal_global.1162
- __block_literal_global.1871
- __block_literal_global.1874
- __block_literal_global.1882
- _objc_msgSend$_fetchBookmarkIDsInFolder:onlyFolders:includingHiddenBookmarks:
- _objc_msgSend$duplicatesToKeep
- _objc_msgSend$foundDuplicates
- _objc_msgSend$shouldPrepareBackgroundTaskExpiration

```
