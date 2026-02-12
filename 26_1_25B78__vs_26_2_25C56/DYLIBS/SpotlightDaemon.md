## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

```diff

-2400.14.402.0.0
-  __TEXT.__text: 0xb3428
-  __TEXT.__auth_stubs: 0x1c60
-  __TEXT.__objc_methlist: 0x4374
-  __TEXT.__const: 0x370
-  __TEXT.__cstring: 0x817e
-  __TEXT.__oslogstring: 0x9606
-  __TEXT.__gcc_except_tab: 0x3ec0
-  __TEXT.__unwind_info: 0x21b8
-  __TEXT.__objc_classname: 0x4da
-  __TEXT.__objc_methname: 0xe5fb
-  __TEXT.__objc_methtype: 0x258a
-  __TEXT.__objc_stubs: 0xb300
-  __DATA_CONST.__got: 0xa68
+2400.18.405.0.0
+  __TEXT.__text: 0xafc0c
+  __TEXT.__auth_stubs: 0x1c50
+  __TEXT.__objc_methlist: 0x42bc
+  __TEXT.__const: 0x360
+  __TEXT.__cstring: 0x7c93
+  __TEXT.__oslogstring: 0x8f91
+  __TEXT.__gcc_except_tab: 0x3d70
+  __TEXT.__unwind_info: 0x22b8
+  __TEXT.__objc_classname: 0x4db
+  __TEXT.__objc_methname: 0xe525
+  __TEXT.__objc_methtype: 0x254c
+  __TEXT.__objc_stubs: 0xb280
+  __DATA_CONST.__got: 0xa78
   __DATA_CONST.__const: 0x480
   __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3460
+  __DATA_CONST.__objc_selrefs: 0x3440
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x100
-  __DATA_CONST.__objc_arraydata: 0x2d8
-  __AUTH_CONST.__auth_got: 0xe48
+  __DATA_CONST.__objc_arraydata: 0x290
+  __AUTH_CONST.__auth_got: 0xe40
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x4af8
-  __AUTH_CONST.__cfstring: 0x7180
-  __AUTH_CONST.__objc_const: 0x5a18
+  __AUTH_CONST.__const: 0x4b08
+  __AUTH_CONST.__cfstring: 0x6820
+  __AUTH_CONST.__objc_const: 0x51c8
   __AUTH_CONST.__objc_arrayobj: 0x2b8
-  __AUTH_CONST.__objc_intobj: 0x228
-  __AUTH_CONST.__objc_dictobj: 0x78
+  __AUTH_CONST.__objc_intobj: 0x1f8
+  __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x444
+  __DATA.__objc_ivar: 0x448
   __DATA.__data: 0x848
-  __DATA.__bss: 0xda
+  __DATA.__bss: 0xea
   __DATA.__common: 0x4
   __DATA_DIRTY.__objc_data: 0xd70
-  __DATA_DIRTY.__data: 0x2e8
-  __DATA_DIRTY.__bss: 0x500
+  __DATA_DIRTY.__data: 0x158
+  __DATA_DIRTY.__bss: 0x4f0
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  UUID: 726C725E-F536-39E5-95A8-BE04D03EA6F3
-  Functions: 2847
-  Symbols:   6638
+  UUID: 17FCE4B3-7929-3AE5-958D-F01E0D176218
+  Functions: 2929
+  Symbols:   6703
   CStrings:  0
 
Symbols:
+ -[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:]
+ -[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:].cold.1
+ -[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:]
+ -[SPConcreteCoreSpotlightIndexer _shouldPurge].cold.1
+ -[SPCoreSpotlightIndexer analytics]
+ GCC_except_table1033
+ GCC_except_table1075
+ GCC_except_table1081
+ GCC_except_table1082
+ GCC_except_table1088
+ GCC_except_table1089
+ GCC_except_table1090
+ GCC_except_table1099
+ GCC_except_table1112
+ GCC_except_table1116
+ GCC_except_table1127
+ GCC_except_table1137
+ GCC_except_table1151
+ GCC_except_table1158
+ GCC_except_table1165
+ GCC_except_table1182
+ GCC_except_table1238
+ GCC_except_table1240
+ GCC_except_table1246
+ GCC_except_table1293
+ GCC_except_table1300
+ GCC_except_table1464
+ GCC_except_table1467
+ GCC_except_table1468
+ GCC_except_table1469
+ GCC_except_table1591
+ GCC_except_table1620
+ GCC_except_table189
+ GCC_except_table196
+ GCC_except_table198
+ GCC_except_table199
+ GCC_except_table209
+ GCC_except_table220
+ GCC_except_table224
+ GCC_except_table228
+ GCC_except_table231
+ GCC_except_table237
+ GCC_except_table249
+ GCC_except_table251
+ GCC_except_table252
+ GCC_except_table266
+ GCC_except_table268
+ GCC_except_table270
+ GCC_except_table272
+ GCC_except_table284
+ GCC_except_table292
+ GCC_except_table329
+ GCC_except_table339
+ GCC_except_table353
+ GCC_except_table385
+ GCC_except_table410
+ GCC_except_table438
+ GCC_except_table453
+ GCC_except_table454
+ GCC_except_table481
+ GCC_except_table505
+ GCC_except_table518
+ GCC_except_table521
+ GCC_except_table576
+ GCC_except_table587
+ GCC_except_table613
+ GCC_except_table619
+ GCC_except_table632
+ GCC_except_table633
+ GCC_except_table644
+ GCC_except_table690
+ GCC_except_table691
+ GCC_except_table692
+ GCC_except_table716
+ GCC_except_table777
+ GCC_except_table798
+ GCC_except_table833
+ GCC_except_table837
+ GCC_except_table841
+ GCC_except_table881
+ GCC_except_table892
+ GCC_except_table921
+ GCC_except_table922
+ GCC_except_table931
+ GCC_except_table94
+ GCC_except_table969
+ OBJC_IVAR_$_SPCoreSpotlightIndexer._analytics
+ _OBJC_CLASS_$_CSIdentifierCodedArray
+ _OBJC_CLASS_$_SIAnalytics
+ _SICopyError
+ _SIGetIndexDirectorySize
+ _SIReleaseError
+ _SISetError
+ __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1609
+ __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke_2.1610
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1387
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke_2.1391
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke_2.cold.1
+ __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3550
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1656
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.1647
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.cold.1
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.cold.2
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke_2.cold.3
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2665
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2667
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2667.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2671
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2671.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2672
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2672.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2673
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1568
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1577
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1587
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1594
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1569
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1590
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1597
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.cold.1
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.cold.2
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_3.1591
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1290.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1313
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1315.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1318.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1321
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1294
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1314
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.cold.2
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.1
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.2
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.3
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1241.cold.4
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1266
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1280
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1281
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1270
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1270.cold.1
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1282
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.cold.2
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.cold.3
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.cold.4
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.cold.5
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.cold.6
+ __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.353
+ __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.354
+ __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.366
+ __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2309
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2324
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2328
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2333
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2334
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2340
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2352
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2360
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2372
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2381
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2381.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2382
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2387
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2387.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2388
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2396
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2406
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2410
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2410.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2418
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2418.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2418.cold.2
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2419
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2429
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2436
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2436.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2437
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2438
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2438.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2442
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2456
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2462
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2310
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2337
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2355
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2363
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2373
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2385
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2391
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2430
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2458
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2458.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2311
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2366
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_4.2320
+ __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2656
+ __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke_2.cold.1
+ __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.622
+ __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.623
+ __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke_2.cold.1
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3626
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3633
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3655
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2.3659
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3567
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3568
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_3.3571
+ __41-[SPCoreSpotlightIndexer startQueryTask:]_block_invoke_2.cold.1
+ __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2649
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2226
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2226.cold.1
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1357
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1362
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke_2.1365
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1782
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1783
+ __57-[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:]_block_invoke.cold.1
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1484
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1494
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1487
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_3.1488
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.667
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.668
+ __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke_2.671
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1552
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1555
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3535
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3536
+ __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke.636
+ __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke_2.640
+ __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2589
+ __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1006
+ __60-[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:]_block_invoke.cold.1
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.313
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.321
+ __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.321.cold.1
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1214
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1217
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1220
+ __61-[SPCoreSpotlightIndexer commitUpdatesWithCompletionHandler:]_block_invoke.2534
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.734
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.734.cold.1
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.735
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.735.cold.1
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.738
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.738.cold.1
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.739
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.745
+ __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke_2.749
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.685
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.685.cold.1
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.691
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.691.cold.1
+ __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.695
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.295
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.296
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.304
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.304.cold.1
+ __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.308
+ __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.865
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2240
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2241
+ __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.2803
+ __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke_2.2806
+ __68-[SPCoreSpotlightIndexer issueDuplicateOidCheckWithGroup:protected:]_block_invoke.2622
+ __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1106
+ __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke.725
+ __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke_2.731
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1156
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1165
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1157
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1171
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_3.1175
+ __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1013
+ __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_2.1016
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.995
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.996
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke_2.999
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1504
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1504.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1508
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1508.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1511
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1525
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1529
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1535
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1532
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_2.1538
+ __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.2813
+ __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke_2.2816
+ __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3590
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1328
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1333
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1344
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1329
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1334
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1347
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1347.cold.1
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.886
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.898
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.925
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.927
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.933
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.934
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.941
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.947
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.948
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.952
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.958
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.964
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.973
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.977
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.890
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.901
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.926
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.930
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.937
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.937.cold.1
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.944
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.951
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.955
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.961
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.967
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.978
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.894
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.904
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.981
+ __78-[SPConcreteCoreSpotlightIndexer scheduleMaintenance:description:forDarkWake:]_block_invoke.654
+ __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3580
+ __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3583
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1065
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1066
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1084
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1069
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1087
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1087.cold.1
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_3.1070
+ __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.2793
+ __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke_2.2796
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2728
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2732
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2731
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2733
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_3.2736
+ __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2565
+ __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke_2.2566
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2879
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2884
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.2888
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285.cold.1
+ __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.285.cold.2
+ __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3546
+ __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke_2.3549
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3466
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3466.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3468
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3472
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3472.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3473
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3474
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3474.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3475
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3479
+ __87-[SPConcreteCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.1471
+ __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2690
+ __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke_2.2693
+ __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3599
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2967
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2979
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3002
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3038
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3042
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3046
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3066
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3080
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3093
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3279
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3334
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3337
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3347
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3353
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3354
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3360
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3364
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3383
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3443
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.2982
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3070
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3094
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3310
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3340
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3408
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.2983
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3104
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3311
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3412
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3105
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3314
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3436
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_5.3324
+ __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1404
+ __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1405
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1020
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1021
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1028
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2777
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2783
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2784
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.762
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.763
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.764
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.768
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.767
+ __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke_2.771
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1431
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1440
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1440.cold.1
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1444
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1450
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1445
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1453
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2543
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2543.cold.1
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2544
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2552
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2557
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2560
+ __BootTimeDate
+ __SIGetErrorIsIntentional
+ __SIGetErrorString
+ ___105-[SPConcreteCoreSpotlightIndexer deleteItemsForEnumerator:traceID:bundleID:fromClient:completionHandler:]_block_invoke_3
+ ___117-[SPCoreSpotlightIndexer fetchAttributesForProtectionClass:attributes:bundleID:identifiers:userCtx:flags:completion:]_block_invoke_2
+ ___125-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithDomainIdentifiers:forBundleID:fromClient:reason:completionHandler:]_block_invoke_5
+ ___133-[SPCoreSpotlightIndexer deleteAllSearchableItemsWithBundleID:fromClient:protectionClass:shouldGC:deleteAllReason:completionHandler:]_block_invoke_4
+ ___186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_3
+ ___199-[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:cancelBlock:]_block_invoke_3
+ ___22-[_SPBucketSet decay:]_block_invoke_2
+ ___223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_5
+ ___23-[SPUAProgressItem add]_block_invoke_2
+ ___27-[SPUAProgressItem update:]_block_invoke_2
+ ___31-[SPCoreSpotlightIndexer flush]_block_invoke_3
+ ___33-[SPCoreSpotlightIndexer preheat]_block_invoke_3
+ ___33-[SPCoreSpotlightIndexer shrink:]_block_invoke_3
+ ___34-[SPCoreSpotlightIndexer coolDown]_block_invoke_3
+ ___37-[SPCoreSpotlightIndexer issueSplit:]_block_invoke_3
+ ___38-[SPCoreSpotlightIndexer issueRepair:]_block_invoke_3
+ ___39-[SPCoreSpotlightIndexer commitUpdates]_block_invoke_3
+ ___39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke_2
+ ___39-[SPCoreSpotlightIndexer recycleIndex:]_block_invoke_2
+ ___40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke_2
+ ___40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_3
+ ___41-[SPCoreSpotlightIndexer issuePathFixup:]_block_invoke_3
+ ___41-[SPCoreSpotlightIndexer startQueryTask:]_block_invoke_2
+ ___42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke_3
+ ___43-[SPCoreSpotlightIndexer powerStateChanged]_block_invoke_3
+ ___44-[SPCoreSpotlightIndexer issueDefrag:group:]_block_invoke_3
+ ___45-[SPConcreteCoreSpotlightIndexer addClients:]_block_invoke_2
+ ___45-[SPCoreSpotlightIndexer issueCleanup:flags:]_block_invoke_3
+ ___45-[SPCoreSpotlightIndexer issueMessagesFixup:]_block_invoke_2
+ ___45-[SPCoreSpotlightIndexer markIndexPurgeable:]_block_invoke_2
+ ___48-[SPCoreSpotlightIndexer issueConsistencyCheck:]_block_invoke_3
+ ___49-[SPCoreSpotlightIndexer issueDuplicateOidCheck:]_block_invoke_3
+ ___50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke_2
+ ___50-[SPCoreSpotlightIndexer _closeIndexWithIndexers:]_block_invoke_2
+ ___51+[SPUAProgressItem queueRelatedDelete:forBundleID:]_block_invoke_2
+ ___51-[SPConcreteCoreSpotlightIndexer powerStateChanged]_block_invoke_2
+ ___57-[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:]_block_invoke
+ ___58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke_2
+ ___58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_3
+ ___58-[SPCoreSpotlightIndexer asyncOpenIndex:forInit:readOnly:]_block_invoke_2
+ ___58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_4
+ ___59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke_2
+ ___59-[SPConcreteCoreSpotlightIndexer updateKnownBundles:group:]_block_invoke_2
+ ___60-[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:]_block_invoke
+ ___61-[SPCoreSpotlightIndexer issueBundleFixup:completionHandler:]_block_invoke_4
+ ___61-[SPCoreSpotlightIndexer issueDumpForward:completionHandler:]_block_invoke_3
+ ___61-[SPCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke_3
+ ___63-[SPCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_4
+ ___63-[SPCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_5
+ ___64-[SPCoreSpotlightIndexer revokeExpiredItems:activity:protected:]_block_invoke_3
+ ___68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke_4
+ ___69-[SPConcreteCoreSpotlightIndexer _scheduleStringsCleanupForBundleID:]_block_invoke_4
+ ___71-[SPConcreteCoreSpotlightIndexer addCompletedBundleIDs:forIndexerTask:]_block_invoke_2
+ ___71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke_3
+ ___72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke_3
+ ___73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke_3
+ ___73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke_4
+ ___78-[SPConcreteCoreSpotlightIndexer finishIndexingWhileLocked:completionHandler:]_block_invoke_2
+ ___78-[SPConcreteCoreSpotlightIndexer scheduleMaintenance:description:forDarkWake:]_block_invoke_2
+ ___78-[SPCoreSpotlightIndexer deleteAllInteractionsWithBundleID:completionHandler:]_block_invoke_5
+ ___79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke_4
+ ___79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_4
+ ___79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_5
+ ___80-[SPCoreSpotlightIndexer deleteSearchableItemsWithPersonaIds:completionHandler:]_block_invoke_3
+ ___84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke_4
+ ___85-[SPCoreSpotlightIndexer clientDidCheckin:protectionClass:service:completionHandler:]_block_invoke_2
+ ___87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke_4
+ ___88-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithPersonaIds:completionHandler:]_block_invoke_6
+ ___88-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithPersonaIds:completionHandler:]_block_invoke_7
+ ___89-[SPCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_3
+ ___92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke_2
+ ___93-[SPConcreteCoreSpotlightIndexer fetchAllCompletedBundleIDsForIndexerTask:completionHandler:]_block_invoke_2
+ ___96-[SPConcreteCoreSpotlightIndexer prepareIndexingWhileLocked:holdAssertionFor:completionHandler:]_block_invoke_2
+ ___97-[SPCoreSpotlightIndexer transferDeleteJournalsForProtectionClass:toDirectory:completionHandler:]_block_invoke_2
+ ____indexCrossedWorkBoundary_block_invoke_2
+ ___block_descriptor_32_e9_v16?0^8l
+ ___block_descriptor_48_e8_32s40w_e31_v16?0"BGRepeatingSystemTask"8l
+ ___logForCSLogCategoryDrop_block_invoke
+ __block_literal_global.1205
+ __block_literal_global.1210
+ __block_literal_global.1216
+ __block_literal_global.1219
+ __block_literal_global.1222
+ __block_literal_global.1268
+ __block_literal_global.1286
+ __block_literal_global.1317
+ __block_literal_global.1320
+ __block_literal_global.1678
+ __block_literal_global.1690
+ __block_literal_global.2203
+ __block_literal_global.2208
+ __block_literal_global.2218
+ __block_literal_global.2222
+ __block_literal_global.2243
+ __block_literal_global.2245
+ __block_literal_global.2247
+ __block_literal_global.2261
+ __block_literal_global.2281
+ __block_literal_global.2314
+ __block_literal_global.2330
+ __block_literal_global.2362
+ __block_literal_global.2375
+ __block_literal_global.2398
+ __block_literal_global.2460
+ __block_literal_global.2542
+ __block_literal_global.2572
+ __block_literal_global.2610
+ __block_literal_global.2617
+ __block_literal_global.2619
+ __block_literal_global.2628
+ __block_literal_global.2648
+ __block_literal_global.2651
+ __block_literal_global.2658
+ __block_literal_global.2710
+ __block_literal_global.2762
+ __block_literal_global.2786
+ __block_literal_global.283
+ __block_literal_global.287
+ __block_literal_global.2915
+ __block_literal_global.315
+ __block_literal_global.317
+ __block_literal_global.3217
+ __block_literal_global.3222
+ __block_literal_global.3227
+ __block_literal_global.3232
+ __block_literal_global.3237
+ __block_literal_global.3242
+ __block_literal_global.3247
+ __block_literal_global.3252
+ __block_literal_global.3257
+ __block_literal_global.34
+ __block_literal_global.3491
+ __block_literal_global.3566
+ __block_literal_global.3593
+ __block_literal_global.4211
+ __block_literal_global.4253
+ __block_literal_global.4261
+ __block_literal_global.4288
+ __block_literal_global.4295
+ __block_literal_global.43
+ __block_literal_global.47
+ __block_literal_global.683
+ __block_literal_global.727
+ __block_literal_global.835
+ __block_literal_global.856
+ __block_literal_global.859
+ __block_literal_global.861
+ __block_literal_global.888
+ __block_literal_global.893
+ __block_literal_global.900
+ __block_literal_global.903
+ __block_literal_global.906
+ __block_literal_global.946
+ __block_literal_global.957
+ __block_literal_global.963
+ __block_literal_global.969
+ __block_literal_global.975
+ __getCountsForItems
+ __updatedFrom2024Seed_block_invoke.cold.3
+ _logForCSLogCategoryDrop
+ _objc_msgSend$_saveCorruptIndexWithPath:
+ _objc_msgSend$_sendIndexDropABCEvent:
+ _objc_msgSend$addCount
+ _objc_msgSend$getCurrentSpotlightVersionWithRoots:
+ _objc_msgSend$getPreviousBuild
+ _objc_msgSend$initWithDeletes:
+ _objc_msgSend$initWithParentDirectoryPath:corespotlight:heartbeatIndex:resourcesCallback:
+ _objc_msgSend$isIndexDropReportingDisabled
+ _objc_msgSend$otaBundleVersion
+ _objc_msgSend$recordRequestsForIndex:adds:updates:deletes:
+ _objc_msgSend$reportHeartbeats
+ _objc_msgSend$runCommand:
+ _objc_msgSend$sendHeartbeatEvent
+ _objc_msgSend$sendIndexDropEventWithCorruptIndex:path:readOnly:reason:
+ _objc_msgSend$setPurgeTimestampForIndex:start:
+ _objc_msgSend$setPurgeability:forIndex:
+ _objc_msgSend$updateCount
+ is2024Seed.cold.2
+ is2024Seed.cold.3
+ logForCSLogCategoryDrop.cold.1
+ logForCSLogCategoryDrop.onceToken
+ logForCSLogCategoryDrop.sDropLog
- -[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:shouldSendABC:fullyCreated:markedPurgeable:]
- -[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:shouldSendABC:fullyCreated:markedPurgeable:].cold.1
- -[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:markedPurgeable:]
- -[SPConcreteCoreSpotlightIndexer getAggregateIndexWipeCount]
- -[SPConcreteCoreSpotlightIndexer getIndexDirectorySize:]
- -[SPConcreteCoreSpotlightIndexer getIndexDirectorySize:].cold.1
- -[SPConcreteCoreSpotlightIndexer getIndexDirectorySize:].cold.2
- -[SPConcreteCoreSpotlightIndexer incrementIndexWipeCount]
- -[SPConcreteCoreSpotlightIndexer incrementIndexWipeCount].cold.1
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:]
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.1
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.2
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.3
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.4
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.5
- -[SPConcreteCoreSpotlightIndexer indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:].cold.6
- -[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:].cold.13
- -[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:].cold.14
- -[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:].cold.15
- -[SPConcreteCoreSpotlightIndexer shouldNotLogIndexDrop:ignoreParentDirectoryAge:]
- -[SPConcreteCoreSpotlightIndexer vectorIndexDropsPath]
- -[SPConcreteCoreSpotlightIndexer writeIndexCreationDate:]
- -[SPConcreteCoreSpotlightIndexer writeIndexCreationDate:].cold.1
- -[SPConcreteCoreSpotlightIndexer writeIndexCreationDate:].cold.2
- -[SPConcreteCoreSpotlightIndexer writeIndexDropAnalyticsDate:]
- -[SPConcreteCoreSpotlightIndexer writeIndexDropAnalyticsDate:].cold.1
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:]
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.1
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.2
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.3
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.4
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.5
- -[SPConcreteCoreSpotlightIndexer writeIndexLossEventToFile:vector:].cold.6
- -[SPConcreteCoreSpotlightIndexer writeIndexSuccessfulOpenDate:]
- -[SPConcreteCoreSpotlightIndexer writeIndexSuccessfulOpenDate:].cold.1
- -[SPConcreteCoreSpotlightIndexer writeSDBObjectCount:]
- -[SPConcreteCoreSpotlightIndexer writeSDBObjectCount:].cold.1
- -[SPCoreSpotlightIndexer dumpIndexAgesAtPath:]
- -[SPCoreSpotlightIndexer dumpIndexAges]
- -[SPCoreSpotlightIndexer dumpIndexAnalyticsAtPath:]
- -[SPCoreSpotlightIndexer dumpIndexAnalytics]
- -[SPCoreSpotlightIndexer issueHeartbeat].cold.1
- -[SPCoreSpotlightIndexer sendAnalytics:]
- -[SPDASManager context]
- -[SPDASManager setContext:]
- GCC_except_table1001
- GCC_except_table1002
- GCC_except_table1008
- GCC_except_table1009
- GCC_except_table1010
- GCC_except_table1018
- GCC_except_table1031
- GCC_except_table1034
- GCC_except_table1044
- GCC_except_table1053
- GCC_except_table1058
- GCC_except_table1063
- GCC_except_table1068
- GCC_except_table1074
- GCC_except_table1091
- GCC_except_table1142
- GCC_except_table1149
- GCC_except_table1190
- GCC_except_table1196
- GCC_except_table1372
- GCC_except_table1375
- GCC_except_table1376
- GCC_except_table1377
- GCC_except_table1511
- GCC_except_table154
- GCC_except_table1540
- GCC_except_table183
- GCC_except_table190
- GCC_except_table191
- GCC_except_table192
- GCC_except_table201
- GCC_except_table210
- GCC_except_table211
- GCC_except_table215
- GCC_except_table218
- GCC_except_table222
- GCC_except_table226
- GCC_except_table238
- GCC_except_table240
- GCC_except_table241
- GCC_except_table253
- GCC_except_table271
- GCC_except_table273
- GCC_except_table275
- GCC_except_table286
- GCC_except_table294
- GCC_except_table324
- GCC_except_table331
- GCC_except_table343
- GCC_except_table371
- GCC_except_table394
- GCC_except_table421
- GCC_except_table433
- GCC_except_table434
- GCC_except_table459
- GCC_except_table477
- GCC_except_table489
- GCC_except_table492
- GCC_except_table539
- GCC_except_table548
- GCC_except_table570
- GCC_except_table575
- GCC_except_table585
- GCC_except_table586
- GCC_except_table597
- GCC_except_table641
- GCC_except_table642
- GCC_except_table643
- GCC_except_table668
- GCC_except_table729
- GCC_except_table750
- GCC_except_table776
- GCC_except_table780
- GCC_except_table784
- GCC_except_table813
- GCC_except_table825
- GCC_except_table836
- GCC_except_table860
- GCC_except_table861
- GCC_except_table909
- GCC_except_table92
- GCC_except_table960
- GCC_except_table997
- _MDBootTime
- _OUTLINED_FUNCTION_38
- _OUTLINED_FUNCTION_39
- _OUTLINED_FUNCTION_40
- _OUTLINED_FUNCTION_41
- _OUTLINED_FUNCTION_42
- _SIGetObjectCount
- _SIGetPreviousError
- _SIGetRebuildReason
- __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1628
- __103-[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:shouldSendABC:fullyCreated:markedPurgeable:]_block_invoke.cold.1
- __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1451
- __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.cold.1
- __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3457
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1671
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.cold.1
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.cold.2
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.cold.3
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2662
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2664
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2664.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2668
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2668.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2670
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1596
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1604
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1614
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1618
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.cold.1
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.cold.2
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1615
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1394
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1402
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1395
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.1
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.2
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.3
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.4
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1354
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1367
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1368
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.1
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.2
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.3
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.4
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.5
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.cold.6
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1369
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.350
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.351
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke.360
- __223-[SPConcreteCoreSpotlightIndexer reindexAttributes:ofItemsMatchingQuery:indexAttrName:withVersion:perItemCompletionAttributeArray:completionValueArray:alwaysReindexWithCompletionAttribute:force:postFilter:group:forceMerge:]_block_invoke_4.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2337
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2346
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2350
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2355
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2356
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2371
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2375
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2385
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2389
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2391
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2391.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2392
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2394
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2394.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2397
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2397.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2401
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2403
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2407.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2415
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2415.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2415.cold.2
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2416
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2426
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2433
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2433.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2434
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2435
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2435.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2439
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2450
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2459
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2459.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2459.cold.2
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2342
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2386
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2427
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2455
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2455.cold.1
- __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2653
- __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.cold.1
- __40+[SPCoreSpotlightIndexer sharedInstance]_block_invoke.cold.2
- __40+[SPCoreSpotlightIndexer sharedInstance]_block_invoke.cold.3
- __40+[SPCoreSpotlightIndexer sharedInstance]_block_invoke.cold.4
- __40+[SPCoreSpotlightIndexer sharedInstance]_block_invoke.cold.5
- __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.615
- __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.616
- __40-[SPConcreteCoreSpotlightIndexer dirty:]_block_invoke.cold.1
- __40-[SPCoreSpotlightIndexer issueHeartbeat]_block_invoke.2607
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3523
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3530
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3552
- __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2.3556
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3472
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3473
- __41-[SPCoreSpotlightIndexer startQueryTask:]_block_invoke.cold.1
- __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2648
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2254
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2254.cold.1
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1430
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1435
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1795
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1796
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1528
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1529
- __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.650
- __58-[SPConcreteCoreSpotlightIndexer reindexSystemPreferences]_block_invoke.651
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1584
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1585
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3449
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3450
- __59-[SPConcreteCoreSpotlightIndexer _performXPCActivity:name:]_block_invoke.627
- __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2566
- __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1122
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.310
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.318
- __60-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOff]_block_invoke.318.cold.1
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1307
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1310
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1313
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.709
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.709.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.710
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.710.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.713
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.713.cold.1
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.714
- __62-[SPConcreteCoreSpotlightIndexer revokeExpiredItems:activity:]_block_invoke.718
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.665
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.665.cold.1
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.671
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.671.cold.1
- __63-[SPConcreteCoreSpotlightIndexer indexFinishedDrainingJournal:]_block_invoke.675
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.292
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.293
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.301
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.301.cold.1
- __64-[SPConcreteCoreSpotlightIndexer issuePriorityIndexFixupOn:key:]_block_invoke.305
- __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.1002
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2268
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2269
- __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.2768
- __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1202
- __70-[SPConcreteCoreSpotlightIndexer removeExpiredItemsForBundleId:group:]_block_invoke.703
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1252
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1264
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1253
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1268
- __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1127
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1116
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1117
- __73-[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:markedPurgeable:]_block_invoke.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1542.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1546
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1546.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1549
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1563
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1567
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1570
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1574
- __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.2773
- __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3489
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1407
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1411
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1422
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1422.cold.1
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1412
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1021
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1032
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1064
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1072
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1074
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1077
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1078
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1078.cold.1
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1082
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1085
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1086
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1087
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1090
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1093
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1099
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1103
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1025
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1035
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1073
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1104
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1038
- __78-[SPConcreteCoreSpotlightIndexer scheduleMaintenance:description:forDarkWake:]_block_invoke.639
- __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3482
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1167
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1168
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1183
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1183.cold.1
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1169
- __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.2763
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2714
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2715
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2716
- __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2551
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2830
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2835
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.2839
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.282
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.282.cold.1
- __84-[SPConcreteCoreSpotlightIndexer notifyClientForItemUpdates:updatedItems:batchMask:]_block_invoke.282.cold.2
- __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3456
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3386
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3386.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3388
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3392
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3392.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3393
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3394
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3394.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3395
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3399
- __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2683
- __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3498
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2918
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2926
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2946
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2982
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2986
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2990
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3010
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3024
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3037
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3218
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3270
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3273
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3280
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3286
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3287
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3293
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3297
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3316
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3367
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.2927
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3014
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3038
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3249
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3332
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3250
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3336
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3260
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3360
- __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1467
- __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1468
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1131
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1132
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2751
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2757
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2758
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.734
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.735
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.736
- __94-[SPConcreteCoreSpotlightIndexer requestRequiresImportWithoutSandboxExtension:maxCount:depth:]_block_invoke.737
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1486
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1495
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1495.cold.1
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1499
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1500
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2532
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2532.cold.1
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2533
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2541
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2546
- __CFURLGetVolumePropertyFlags
- __SIGetFieldNameForId
- __SISetVectorIndexDropCallback
- ___103-[SPConcreteCoreSpotlightIndexer _saveCorruptIndexWithPath:shouldSendABC:fullyCreated:markedPurgeable:]_block_invoke
- ___30-[SPCoreSpotlightIndexer init]_block_invoke_6
- ___40-[SPCoreSpotlightIndexer issueHeartbeat]_block_invoke
- ___40-[SPCoreSpotlightIndexer sendAnalytics:]_block_invoke
- ___46-[SPCoreSpotlightIndexer dumpIndexAgesAtPath:]_block_invoke
- ___51-[SPCoreSpotlightIndexer dumpIndexAnalyticsAtPath:]_block_invoke
- ___73-[SPConcreteCoreSpotlightIndexer _sendIndexDropABCEvent:markedPurgeable:]_block_invoke
- ___block_descriptor_32_e12_v20?0I8^v12l
- ___block_descriptor_40_e8_32s_e26_"NSMutableDictionary"8?0l
- ___block_descriptor_48_e8_32s_e15_v32?0816^B24l
- ___reportVectorIndexDrop_block_invoke
- __block_literal_global.1023
- __block_literal_global.1028
- __block_literal_global.1034
- __block_literal_global.1037
- __block_literal_global.1040
- __block_literal_global.1084
- __block_literal_global.1089
- __block_literal_global.1092
- __block_literal_global.1095
- __block_literal_global.1101
- __block_literal_global.1298
- __block_literal_global.1303
- __block_literal_global.1309
- __block_literal_global.1312
- __block_literal_global.1315
- __block_literal_global.1356
- __block_literal_global.1371
- __block_literal_global.1398
- __block_literal_global.1401
- __block_literal_global.1691
- __block_literal_global.1703
- __block_literal_global.2231
- __block_literal_global.2236
- __block_literal_global.2246
- __block_literal_global.2271
- __block_literal_global.2273
- __block_literal_global.2275
- __block_literal_global.2278
- __block_literal_global.2289
- __block_literal_global.2309
- __block_literal_global.2352
- __block_literal_global.2378
- __block_literal_global.2388
- __block_literal_global.2457
- __block_literal_global.2462
- __block_literal_global.2525
- __block_literal_global.2553
- __block_literal_global.2630
- __block_literal_global.2635
- __block_literal_global.2637
- __block_literal_global.2641
- __block_literal_global.2647
- __block_literal_global.2650
- __block_literal_global.2655
- __block_literal_global.2700
- __block_literal_global.2742
- __block_literal_global.2760
- __block_literal_global.284
- __block_literal_global.2866
- __block_literal_global.312
- __block_literal_global.314
- __block_literal_global.3156
- __block_literal_global.3161
- __block_literal_global.3166
- __block_literal_global.3171
- __block_literal_global.3176
- __block_literal_global.3181
- __block_literal_global.3186
- __block_literal_global.3191
- __block_literal_global.3196
- __block_literal_global.3405
- __block_literal_global.3471
- __block_literal_global.3492
- __block_literal_global.40
- __block_literal_global.4130
- __block_literal_global.4169
- __block_literal_global.4177
- __block_literal_global.4213
- __block_literal_global.4220
- __block_literal_global.44
- __block_literal_global.663
- __block_literal_global.705
- __block_literal_global.972
- __block_literal_global.993
- __block_literal_global.996
- __block_literal_global.998
- _createResetTouchFileForUUID
- _indexHeartbeatPath
- _indexOpenRecordPath
- _newHeartbeatDict
- _newIndexOpensDict
- _objc_msgSend$_saveCorruptIndexWithPath:shouldSendABC:fullyCreated:markedPurgeable:
- _objc_msgSend$_sendIndexDropABCEvent:markedPurgeable:
- _objc_msgSend$dumpIndexAges
- _objc_msgSend$dumpIndexAgesAtPath:
- _objc_msgSend$dumpIndexAnalytics
- _objc_msgSend$dumpIndexAnalyticsAtPath:
- _objc_msgSend$getAggregateIndexWipeCount
- _objc_msgSend$getIndexDirectorySize:
- _objc_msgSend$incrementIndexWipeCount
- _objc_msgSend$indexLossAnalyticsDictWithPreviousIndexCreationDate:size:openingInReadOnly:fullyCreated:markedPurgeable:vectorIndexDrop:forAnalytics:
- _objc_msgSend$initWithTimeIntervalSince1970:
- _objc_msgSend$lastLoadedBundleVersion
- _objc_msgSend$numberWithLong:
- _objc_msgSend$processIdentifier
- _objc_msgSend$shouldNotLogIndexDrop:ignoreParentDirectoryAge:
- _objc_msgSend$vectorIndexDropsPath
- _objc_msgSend$writeIndexCreationDate:
- _objc_msgSend$writeIndexDropAnalyticsDate:
- _objc_msgSend$writeIndexLossEventToFile:vector:
- _objc_msgSend$writeIndexSuccessfulOpenDate:
- _objc_msgSend$writeSDBObjectCount:
- _pthread_rwlock_rdlock
- _rebuildReasonString
- _sIndexHeartbeatLock
- _sIndexOpenRecordLock
- _sRootsInstalled
- newHeartbeatDict.cold.1

```
