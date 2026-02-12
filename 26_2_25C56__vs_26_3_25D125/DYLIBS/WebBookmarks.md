## WebBookmarks

> `/System/Library/PrivateFrameworks/WebBookmarks.framework/Versions/A/WebBookmarks`

```diff

-623.1.14.11.9
-  __TEXT.__text: 0xafefc
+623.2.7.11.6
+  __TEXT.__text: 0xaefd4
   __TEXT.__auth_stubs: 0xc60
-  __TEXT.__objc_methlist: 0x834c
+  __TEXT.__objc_methlist: 0x82cc
   __TEXT.__const: 0x326
-  __TEXT.__gcc_except_tab: 0xbbb8
-  __TEXT.__cstring: 0xe24c
+  __TEXT.__gcc_except_tab: 0xba88
+  __TEXT.__cstring: 0xe22c
   __TEXT.__oslogstring: 0x9477
   __TEXT.__dlopen_cstrs: 0x50
   __TEXT.__constg_swiftt: 0x60

   __TEXT.__swift5_types: 0x4
   __TEXT.__unwind_info: 0x4320
   __TEXT.__objc_classname: 0xa07
-  __TEXT.__objc_methname: 0x15e8b
-  __TEXT.__objc_methtype: 0x2757
-  __TEXT.__objc_stubs: 0xe920
+  __TEXT.__objc_methname: 0x15bcd
+  __TEXT.__objc_methtype: 0x26d7
+  __TEXT.__objc_stubs: 0xe880
   __DATA_CONST.__got: 0x770
   __DATA_CONST.__const: 0xc20
   __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4cf8
+  __DATA_CONST.__objc_selrefs: 0x4cd0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x358
   __AUTH_CONST.__auth_got: 0x648
-  __AUTH_CONST.__const: 0x37c0
-  __AUTH_CONST.__cfstring: 0x5dc0
-  __AUTH_CONST.__objc_const: 0x95e8
+  __AUTH_CONST.__const: 0x37e0
+  __AUTH_CONST.__cfstring: 0x5da0
+  __AUTH_CONST.__objc_const: 0x9558
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0xb8
-  __DATA.__objc_ivar: 0x5b0
+  __DATA.__objc_ivar: 0x5a8
   __DATA.__data: 0xf48
   __DATA.__bss: 0xbc
   __DATA_DIRTY.__objc_data: 0x1310

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 51C54CA3-65F4-30AA-A258-52745415285F
-  Functions: 3578
-  Symbols:   8516
+  UUID: F7950FC4-909D-35FB-8E50-89E5895F6EB5
+  Functions: 3567
+  Symbols:   8499
   CStrings:  0
 
Symbols:
+ +[WBDeviceParameters localDeviceWithTitle:creationDeviceIdentifier:]
+ +[WBDeviceParameters remoteDeviceWithTitle:]
+ +[WBMutableTabGroup unnamedTabGroupWithUUID:profileIdentifier:]
+ +[WBMutableTabGroup unnamedTabGroup]
+ +[WBTab pinnedTabWithTitle:url:]
+ +[WBTab startPageTab]
+ -[WBMutableTabGroup initWithTitle:profileIdentifier:]
+ -[WBProfile initWithTitle:]
+ -[WBProfile initWithTitle:symbolImageName:favoritesFolderServerID:]
+ -[WBTab initWithTitle:url:]
+ -[WBTab initWithUUID:]
+ -[WBTab initWithUUID:lastVisitTime:]
+ -[WBTab initWithUUID:title:url:]
+ -[WBTab initWithUUID:title:url:isPrivateBrowsing:]
+ -[WBTab initWithUUID:title:url:lastVisitTime:]
+ -[WBTab initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:cookiesUUID:localStorageUUID:sessionStorageUUID:]
+ -[WBTabGroup initWithTitle:]
+ -[WBTabGroup initWithTitle:uuid:]
+ -[WBWindowState localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:]
+ -[WebBookmark initFolderWithParentID:subtype:collectionType:]
+ -[WebBookmark initWithTitle:address:parentID:folder:collectionType:]
+ -[WebBookmark initWithTitle:address:parentID:subtype:collectionType:]
+ -[WebBookmark initWithTitle:address:parentID:subtype:collectionType:score:]
+ -[WebBookmark(Internal) initWithSQLiteStatement:collectionType:]
+ -[WebBookmark(Internal) initWithSQLiteStatement:collectionType:skipDecodingSyncData:]
+ -[WebBookmark(Internal) initWithSQLiteStatement:hasIcon:collectionType:skipDecodingSyncData:]
+ -[WebBookmark(Internal) initWithSQLiteStatement:hasIcon:collectionType:skipDecodingSyncData:].cold.1
+ -[WebBookmark(Internal) initWithSQLiteStatement:hasIcon:collectionType:skipDecodingSyncData:].cold.2
+ GCC_except_table328
+ GCC_except_table332
+ GCC_except_table338
+ GCC_except_table348
+ GCC_except_table365
+ GCC_except_table379
+ GCC_except_table384
+ GCC_except_table393
+ GCC_except_table399
+ GCC_except_table400
+ GCC_except_table404
+ GCC_except_table410
+ GCC_except_table411
+ GCC_except_table418
+ GCC_except_table419
+ GCC_except_table428
+ GCC_except_table431
+ GCC_except_table436
+ GCC_except_table437
+ GCC_except_table442
+ GCC_except_table445
+ GCC_except_table449
+ GCC_except_table467
+ GCC_except_table472
+ GCC_except_table473
+ GCC_except_table484
+ GCC_except_table485
+ GCC_except_table489
+ GCC_except_table490
+ GCC_except_table503
+ GCC_except_table509
+ GCC_except_table524
+ GCC_except_table528
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1159
+ __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1163
+ __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.857
+ ___block_descriptor_48_ea8_32s40s_e24_B24?0"WebBookmark"8q16l
+ __block_literal_global.1035
+ __block_literal_global.1082
+ __block_literal_global.1162
+ __block_literal_global.1179
+ __block_literal_global.1182
+ __block_literal_global.1924
+ __block_literal_global.1930
+ __block_literal_global.1944
+ __block_literal_global.230
+ __block_literal_global.310
+ __block_literal_global.315
+ __block_literal_global.317
+ __block_literal_global.325
+ __block_literal_global.327
+ __block_literal_global.335
+ __block_literal_global.337
+ __block_literal_global.663
+ _objc_msgSend$initFolderWithParentID:subtype:collectionType:
+ _objc_msgSend$initWithSQLiteStatement:collectionType:
+ _objc_msgSend$initWithSQLiteStatement:collectionType:skipDecodingSyncData:
+ _objc_msgSend$initWithSQLiteStatement:hasIcon:collectionType:skipDecodingSyncData:
+ _objc_msgSend$initWithTitle:
+ _objc_msgSend$initWithTitle:address:parentID:folder:collectionType:
+ _objc_msgSend$initWithTitle:address:parentID:subtype:collectionType:
+ _objc_msgSend$initWithTitle:symbolImageName:favoritesFolderServerID:
+ _objc_msgSend$initWithTitle:url:
+ _objc_msgSend$initWithTitle:uuid:
+ _objc_msgSend$initWithUUID:title:url:
+ _objc_msgSend$initWithUUID:title:url:lastVisitTime:
+ _objc_msgSend$initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:cookiesUUID:localStorageUUID:sessionStorageUUID:
+ _objc_msgSend$initWithValue:generation:
+ _objc_msgSend$initWithValueSource:valueProvider:valueUpdater:generation:
+ _objc_msgSend$localDeviceWithTitle:creationDeviceIdentifier:
+ _objc_msgSend$localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:
+ _objc_msgSend$startPageTab
+ _objc_msgSend$unnamedTabGroupWithUUID:profileIdentifier:
- +[WBDeviceParameters localDeviceWithTitle:creationDeviceIdentifier:deviceIdentifier:]
- +[WBDeviceParameters remoteDeviceWithTitle:deviceIdentifier:]
- +[WBMutableTabGroup unnamedTabGroupWithDeviceIdentifier:]
- +[WBMutableTabGroup unnamedTabGroupWithUUID:profileIdentifier:deviceIdentifier:]
- +[WBTab pinnedTabWithTitle:url:deviceIdentifier:]
- +[WBTab startPageTabWithDeviceIdentifier:]
- -[WBDeviceParameters deviceIdentifier]
- -[WBDeviceParameters setDeviceIdentifier:]
- -[WBMutableTabGroup initWithTitle:deviceIdentifier:profileIdentifier:]
- -[WBProfile deviceIdentifier]
- -[WBProfile initWithTitle:deviceIdentifier:]
- -[WBProfile initWithTitle:symbolImageName:favoritesFolderServerID:deviceIdentifier:]
- -[WBTab deviceIdentifier]
- -[WBTab initWithTitle:url:deviceIdentifier:]
- -[WBTab initWithUUID:deviceIdentifier:]
- -[WBTab initWithUUID:deviceIdentifier:lastVisitTime:]
- -[WBTab initWithUUID:title:url:deviceIdentifier:]
- -[WBTab initWithUUID:title:url:deviceIdentifier:isPrivateBrowsing:]
- -[WBTab initWithUUID:title:url:deviceIdentifier:lastVisitTime:]
- -[WBTab initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:deviceIdentifier:cookiesUUID:localStorageUUID:sessionStorageUUID:]
- -[WBTabGroup deviceIdentifier]
- -[WBTabGroup initWithDeviceIdentifier:]
- -[WBTabGroup initWithTitle:deviceIdentifier:]
- -[WBTabGroup initWithTitle:uuid:deviceIdentifier:]
- -[WBWindowState localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:deviceIdentifier:]
- -[WebBookmark deviceIdentifier]
- -[WebBookmark initFolderWithParentID:deviceIdentifier:collectionType:]
- -[WebBookmark initFolderWithParentID:subtype:deviceIdentifier:collectionType:]
- -[WebBookmark initWithTitle:address:parentID:deviceIdentifier:collectionType:]
- -[WebBookmark initWithTitle:address:parentID:folder:deviceIdentifier:collectionType:]
- -[WebBookmark initWithTitle:address:parentID:subtype:deviceIdentifier:collectionType:]
- -[WebBookmark initWithTitle:address:parentID:subtype:deviceIdentifier:collectionType:score:]
- -[WebBookmark setDeviceIdentifier:]
- -[WebBookmark(Internal) initWithSQLiteStatement:deviceIdentifier:collectionType:]
- -[WebBookmark(Internal) initWithSQLiteStatement:deviceIdentifier:collectionType:skipDecodingSyncData:]
- -[WebBookmark(Internal) initWithSQLiteStatement:deviceIdentifier:hasIcon:collectionType:skipDecodingSyncData:]
- -[WebBookmark(Internal) initWithSQLiteStatement:deviceIdentifier:hasIcon:collectionType:skipDecodingSyncData:].cold.1
- -[WebBookmark(Internal) initWithSQLiteStatement:deviceIdentifier:hasIcon:collectionType:skipDecodingSyncData:].cold.2
- GCC_except_table330
- GCC_except_table350
- GCC_except_table358
- GCC_except_table377
- GCC_except_table382
- GCC_except_table391
- GCC_except_table394
- GCC_except_table395
- GCC_except_table402
- GCC_except_table408
- GCC_except_table409
- GCC_except_table412
- GCC_except_table413
- GCC_except_table426
- GCC_except_table429
- GCC_except_table433
- GCC_except_table434
- GCC_except_table438
- GCC_except_table441
- GCC_except_table447
- GCC_except_table463
- GCC_except_table469
- GCC_except_table470
- GCC_except_table482
- GCC_except_table483
- GCC_except_table486
- GCC_except_table487
- GCC_except_table501
- GCC_except_table507
- GCC_except_table521
- GCC_except_table522
- GCC_except_table525
- GCC_except_table532
- OBJC_IVAR_$_WBDeviceParameters._deviceIdentifier
- OBJC_IVAR_$_WebBookmark._deviceIdentifier
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke.1157
- __60-[WebBookmarkCollection updateBookmarkSyncPositionIfNeeded:]_block_invoke_2.1161
- __78-[WebBookmarkCollection _saveBookmark:withSpecialID:updateGenerationIfNeeded:]_block_invoke.853
- ___35-[WebBookmark setDeviceIdentifier:]_block_invoke
- ___block_descriptor_56_ea8_32s40s48s_e24_B24?0"WebBookmark"8q16l
- __block_literal_global.1031
- __block_literal_global.1078
- __block_literal_global.1160
- __block_literal_global.1177
- __block_literal_global.1180
- __block_literal_global.1922
- __block_literal_global.1928
- __block_literal_global.1942
- __block_literal_global.233
- __block_literal_global.316
- __block_literal_global.318
- __block_literal_global.326
- __block_literal_global.328
- __block_literal_global.336
- __block_literal_global.338
- __block_literal_global.346
- _objc_msgSend$initFolderWithParentID:deviceIdentifier:collectionType:
- _objc_msgSend$initFolderWithParentID:subtype:deviceIdentifier:collectionType:
- _objc_msgSend$initWithDeviceIdentifier:
- _objc_msgSend$initWithSQLiteStatement:deviceIdentifier:collectionType:
- _objc_msgSend$initWithSQLiteStatement:deviceIdentifier:collectionType:skipDecodingSyncData:
- _objc_msgSend$initWithSQLiteStatement:deviceIdentifier:hasIcon:collectionType:skipDecodingSyncData:
- _objc_msgSend$initWithTitle:address:parentID:deviceIdentifier:collectionType:
- _objc_msgSend$initWithTitle:address:parentID:folder:deviceIdentifier:collectionType:
- _objc_msgSend$initWithTitle:address:parentID:subtype:deviceIdentifier:collectionType:
- _objc_msgSend$initWithTitle:deviceIdentifier:
- _objc_msgSend$initWithTitle:symbolImageName:favoritesFolderServerID:deviceIdentifier:
- _objc_msgSend$initWithTitle:url:deviceIdentifier:
- _objc_msgSend$initWithTitle:uuid:deviceIdentifier:
- _objc_msgSend$initWithUUID:deviceIdentifier:
- _objc_msgSend$initWithUUID:title:url:deviceIdentifier:
- _objc_msgSend$initWithUUID:title:url:deviceIdentifier:lastVisitTime:
- _objc_msgSend$initWithUUID:title:url:pinned:pinnedTitle:pinnedURL:localAttributes:deviceIdentifier:cookiesUUID:localStorageUUID:sessionStorageUUID:
- _objc_msgSend$initWithValue:generation:deviceIdentifier:
- _objc_msgSend$initWithValueSource:valueProvider:valueUpdater:generation:deviceIdentifier:
- _objc_msgSend$localDeviceWithTitle:creationDeviceIdentifier:deviceIdentifier:
- _objc_msgSend$localOrUnnamedTabGroupForRestoration:inProfileWithIdentifier:deviceIdentifier:
- _objc_msgSend$setDeviceIdentifier:
- _objc_msgSend$startPageTabWithDeviceIdentifier:
- _objc_msgSend$unnamedTabGroupWithUUID:profileIdentifier:deviceIdentifier:

```
