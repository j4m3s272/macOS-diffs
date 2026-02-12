## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

```diff

-2393.405.0.0.0
-  __TEXT.__text: 0xb2618
-  __TEXT.__auth_stubs: 0x1c30
-  __TEXT.__objc_methlist: 0x436c
+2400.14.402.0.0
+  __TEXT.__text: 0xb3428
+  __TEXT.__auth_stubs: 0x1c60
+  __TEXT.__objc_methlist: 0x4374
   __TEXT.__const: 0x370
-  __TEXT.__cstring: 0x7e59
-  __TEXT.__oslogstring: 0x9607
+  __TEXT.__cstring: 0x817e
+  __TEXT.__oslogstring: 0x9606
   __TEXT.__gcc_except_tab: 0x3ec0
-  __TEXT.__unwind_info: 0x21a0
+  __TEXT.__unwind_info: 0x21b8
   __TEXT.__objc_classname: 0x4da
-  __TEXT.__objc_methname: 0xe58d
-  __TEXT.__objc_methtype: 0x2576
-  __TEXT.__objc_stubs: 0xb280
-  __DATA_CONST.__got: 0xa50
+  __TEXT.__objc_methname: 0xe5fb
+  __TEXT.__objc_methtype: 0x258a
+  __TEXT.__objc_stubs: 0xb300
+  __DATA_CONST.__got: 0xa68
   __DATA_CONST.__const: 0x480
   __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3440
+  __DATA_CONST.__objc_selrefs: 0x3460
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x100
-  __DATA_CONST.__objc_arraydata: 0x2b0
-  __AUTH_CONST.__auth_got: 0xe30
+  __DATA_CONST.__objc_arraydata: 0x2d8
+  __AUTH_CONST.__auth_got: 0xe48
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x4a38
-  __AUTH_CONST.__cfstring: 0x6ee0
-  __AUTH_CONST.__objc_const: 0x5a48
+  __AUTH_CONST.__const: 0x4af8
+  __AUTH_CONST.__cfstring: 0x7180
+  __AUTH_CONST.__objc_const: 0x5a18
   __AUTH_CONST.__objc_arrayobj: 0x2b8
   __AUTH_CONST.__objc_intobj: 0x228
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x448
+  __AUTH.__objc_data: 0xa0
+  __DATA.__objc_ivar: 0x444
   __DATA.__data: 0x848
-  __DATA.__bss: 0xea
-  __DATA.__common: 0x10
-  __DATA_DIRTY.__objc_data: 0xd20
+  __DATA.__bss: 0xda
+  __DATA.__common: 0x4
+  __DATA_DIRTY.__objc_data: 0xd70
   __DATA_DIRTY.__data: 0x2e8
-  __DATA_DIRTY.__bss: 0x4f0
-  __DATA_DIRTY.__common: 0x8
+  __DATA_DIRTY.__bss: 0x500
+  __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  UUID: 51DCCDA6-8684-30FF-91E2-C9E5C42BC479
-  Functions: 2837
-  Symbols:   6615
+  UUID: 726C725E-F536-39E5-95A8-BE04D03EA6F3
+  Functions: 2847
+  Symbols:   6638
   CStrings:  0
 
Symbols:
+ -[MDSearchableIndexService _issueDiagnose:bundleID:logQuery:completionHandler:]
+ -[MDSearchableIndexService _issueDiagnose:bundleID:logQuery:completionHandler:].cold.1
+ -[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:cancelBlock:]
+ -[SPCoreSpotlightIndexer _issueDiagnose:bundleID:logQuery:completionHandler:]
+ -[SPCoreSpotlightIndexer _issueDiagnose:bundleID:logQuery:completionHandler:].cold.1
+ -[SPCoreSpotlightIndexer leakDebugDump:]
+ GCC_except_table1001
+ GCC_except_table1002
+ GCC_except_table1008
+ GCC_except_table1009
+ GCC_except_table1010
+ GCC_except_table1018
+ GCC_except_table1031
+ GCC_except_table1034
+ GCC_except_table1044
+ GCC_except_table1068
+ GCC_except_table1074
+ GCC_except_table1091
+ GCC_except_table1142
+ GCC_except_table1149
+ GCC_except_table1190
+ GCC_except_table1196
+ GCC_except_table1372
+ GCC_except_table1375
+ GCC_except_table1376
+ GCC_except_table1377
+ GCC_except_table1511
+ GCC_except_table1540
+ GCC_except_table433
+ GCC_except_table434
+ GCC_except_table459
+ GCC_except_table477
+ GCC_except_table489
+ GCC_except_table492
+ GCC_except_table539
+ GCC_except_table548
+ GCC_except_table570
+ GCC_except_table575
+ GCC_except_table585
+ GCC_except_table586
+ GCC_except_table597
+ GCC_except_table641
+ GCC_except_table642
+ GCC_except_table643
+ GCC_except_table668
+ GCC_except_table729
+ GCC_except_table750
+ GCC_except_table784
+ GCC_except_table813
+ GCC_except_table825
+ GCC_except_table836
+ GCC_except_table860
+ GCC_except_table861
+ GCC_except_table869
+ GCC_except_table909
+ GCC_except_table960
+ _XPC_ACTIVITY_REQUIRES_CLASS_A
+ _XPC_ACTIVITY_REQUIRES_CLASS_B
+ _XPC_ACTIVITY_REQUIRES_CLASS_C
+ __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1628
+ __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1451
+ __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3457
+ __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1671
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2662
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2668
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2668.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2669.cold.1
+ __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2670
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1596
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1604
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1618
+ __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1615
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1373.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1394
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1396.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399.cold.1
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1399.cold.2
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1402
+ __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1395
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.1
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.2
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.3
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1329.cold.4
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1354
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1368
+ __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1369
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2337
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2346
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2350
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2355
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2356
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2359
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2371
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2375
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2376
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2389
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2391
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2391.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2392
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2394.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2395
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2397.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2401
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2403
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2404
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2407
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2407.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2415
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2415.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2415.cold.2
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2416
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2433
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2433.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2434
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2435
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2435.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2439
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2450
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2453
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2459
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2459.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2459.cold.2
+ __30-[SPCoreSpotlightIndexer init]_block_invoke.2473
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2342
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2386
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2427
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2455
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2455.cold.1
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2463
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2464
+ __30-[SPCoreSpotlightIndexer init]_block_invoke_4.2465
+ __31-[SPCoreSpotlightIndexer start]_block_invoke.2505
+ __31-[SPCoreSpotlightIndexer start]_block_invoke.2508
+ __31-[SPCoreSpotlightIndexer start]_block_invoke_2.2509
+ __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2653
+ __40-[SPCoreSpotlightIndexer issueHeartbeat]_block_invoke.2607
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3523
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3530
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke.3552
+ __40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2.3556
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3472
+ __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3473
+ __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2648
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2254
+ __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2254.cold.1
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1430
+ __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1435
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1795
+ __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1796
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1528
+ __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1529
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1584
+ __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1585
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3449
+ __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3450
+ __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2566
+ __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1122
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1307
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1310
+ __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1313
+ __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.1002
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2268
+ __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2269
+ __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.2768
+ __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1202
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1252
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1264
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1253
+ __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1268
+ __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1127
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1116
+ __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1117
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1542
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1542.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1546
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1546.cold.1
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1549
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1567
+ __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1574
+ __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.2773
+ __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3489
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1407
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1411
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1422
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1422.cold.1
+ __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1412
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1021
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1032
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1064
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1072
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1077
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1078
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1078.cold.1
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1085
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1086
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1093
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1099
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1103
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1025
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1035
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1073
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1104
+ __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1038
+ __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3482
+ __78-[SpotlightDaemonServer handleJob:bundleID:protectionClass:completionHandler:]_block_invoke.25
+ __78-[SpotlightDaemonServer handleJob:bundleID:protectionClass:completionHandler:]_block_invoke_2.27
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1167
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1168
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1183
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1183.cold.1
+ __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1169
+ __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.2763
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2714
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2715
+ __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2716
+ __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2551
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2830
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2835
+ __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.2839
+ __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3456
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3386
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3386.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3388
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3392
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3392.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3393
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3394
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3394.cold.1
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3395
+ __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3399
+ __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2683
+ __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3498
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2918
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2926
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2946
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2982
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2986
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2990
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3010
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3024
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3037
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3218
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3270
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3273
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3286
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3293
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3297
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3316
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3367
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.2927
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3014
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3038
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3249
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3332
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3250
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3336
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3260
+ __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3360
+ __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1468
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1131
+ __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1132
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2757
+ __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2758
+ __96-[SpotlightDaemonServer handleJob:protectionClass:perClientCompletionHandler:completionHandler:]_block_invoke.73
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1486
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1495
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1495.cold.1
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1499
+ __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1500
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2532
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2532.cold.1
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2533
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2541
+ __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2546
+ __SIDumpIndexSetRefs
+ __SIDumpJobRefs
+ __SIDumpQueryInfo
+ ___199-[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:cancelBlock:]_block_invoke
+ ___199-[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:cancelBlock:]_block_invoke_2
+ ___40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke
+ ___40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_2
+ ___40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_3
+ ___40-[SPCoreSpotlightIndexer leakDebugDump:]_block_invoke_4
+ ___block_descriptor_104_e8_32s40s48s56s64s72s80s88s96r_e18_v20?0^{__SI=}8C16l
+ ___block_descriptor_112_e8_32s40s48s56s64s72s80s88s96s104r_e5_v8?0l
+ ___block_descriptor_40_e8_32r_e5_B8?0l
+ ___block_descriptor_40_e8_32s_e11_v24?0Q8Q16l
+ ___block_descriptor_40_e8_32s_e26_v32?0Q8Q16^{__SIQuery=}24l
+ ___block_descriptor_48_e8_32s_e22_v40?0^i8B16i20^*24d32l
+ ___block_descriptor_88_e8_32s40s48r56r64r_e5_v8?0l
+ ___block_descriptor_89_e8_32s40s48s56s64s72s80bs_e18_v20?0^{__SI=}8C16l
+ ___block_descriptor_96_e8_32s40s48r56r64r72r_e5_v8?0l
+ ___block_descriptor_97_e8_32s40s48s56s64s72s80bs88w_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80b88w
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s104r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88w
+ __block_literal_global.1023
+ __block_literal_global.1028
+ __block_literal_global.1040
+ __block_literal_global.1084
+ __block_literal_global.1095
+ __block_literal_global.1101
+ __block_literal_global.1298
+ __block_literal_global.1303
+ __block_literal_global.1315
+ __block_literal_global.1356
+ __block_literal_global.1371
+ __block_literal_global.1398
+ __block_literal_global.1401
+ __block_literal_global.1691
+ __block_literal_global.1703
+ __block_literal_global.2231
+ __block_literal_global.2236
+ __block_literal_global.2250
+ __block_literal_global.2273
+ __block_literal_global.2275
+ __block_literal_global.2278
+ __block_literal_global.2289
+ __block_literal_global.2309
+ __block_literal_global.2352
+ __block_literal_global.2378
+ __block_literal_global.2388
+ __block_literal_global.2457
+ __block_literal_global.2462
+ __block_literal_global.2525
+ __block_literal_global.2527
+ __block_literal_global.2531
+ __block_literal_global.2553
+ __block_literal_global.2635
+ __block_literal_global.2637
+ __block_literal_global.2641
+ __block_literal_global.2647
+ __block_literal_global.2650
+ __block_literal_global.2655
+ __block_literal_global.2700
+ __block_literal_global.2742
+ __block_literal_global.2760
+ __block_literal_global.2866
+ __block_literal_global.30
+ __block_literal_global.3156
+ __block_literal_global.3161
+ __block_literal_global.3166
+ __block_literal_global.3171
+ __block_literal_global.3176
+ __block_literal_global.3181
+ __block_literal_global.3186
+ __block_literal_global.3191
+ __block_literal_global.3196
+ __block_literal_global.3405
+ __block_literal_global.3471
+ __block_literal_global.3492
+ __block_literal_global.4130
+ __block_literal_global.4169
+ __block_literal_global.4177
+ __block_literal_global.4213
+ __block_literal_global.4220
+ __block_literal_global.487
+ __block_literal_global.489
+ __block_literal_global.534
+ __block_literal_global.629
+ __block_literal_global.972
+ __block_literal_global.996
+ __block_literal_global.998
+ _objc_msgSend$_issueDiagnose:bundleID:logQuery:completionHandler:
+ _objc_msgSend$dateSortedL1
+ _objc_msgSend$jobOptions
+ _objc_msgSend$jobOptionsFromProvideOptions:
+ _objc_msgSend$leakDebugDump:
+ _objc_msgSend$processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:cancelBlock:
+ _objc_msgSend$provideOptionsFromJobOptions:
- -[MDSearchableIndexService _issueDiagnose:logQuery:completionHandler:]
- -[MDSearchableIndexService _issueDiagnose:logQuery:completionHandler:].cold.1
- -[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:]
- -[SPCoreSpotlightIndexer _issueDiagnose:logQuery:completionHandler:]
- -[SPCoreSpotlightIndexer _issueDiagnose:logQuery:completionHandler:].cold.1
- -[SpotlightReceiverConnection suspended]
- GCC_except_table1003
- GCC_except_table1004
- GCC_except_table1005
- GCC_except_table1013
- GCC_except_table1026
- GCC_except_table1029
- GCC_except_table1039
- GCC_except_table1048
- GCC_except_table1069
- GCC_except_table1086
- GCC_except_table1137
- GCC_except_table1139
- GCC_except_table1185
- GCC_except_table1191
- GCC_except_table1358
- GCC_except_table1361
- GCC_except_table1362
- GCC_except_table1363
- GCC_except_table1497
- GCC_except_table1526
- GCC_except_table431
- GCC_except_table432
- GCC_except_table457
- GCC_except_table475
- GCC_except_table487
- GCC_except_table490
- GCC_except_table537
- GCC_except_table546
- GCC_except_table566
- GCC_except_table571
- GCC_except_table581
- GCC_except_table582
- GCC_except_table593
- GCC_except_table637
- GCC_except_table638
- GCC_except_table639
- GCC_except_table664
- GCC_except_table725
- GCC_except_table746
- GCC_except_table772
- GCC_except_table809
- GCC_except_table821
- GCC_except_table832
- GCC_except_table856
- GCC_except_table857
- GCC_except_table865
- GCC_except_table905
- GCC_except_table956
- GCC_except_table992
- GCC_except_table996
- OBJC_IVAR_$_SpotlightReceiverConnection._suspended
- __101-[SPConcreteCoreSpotlightIndexer _deleteSearchableItemsMatchingQuery:forBundleIds:completionHandler:]_block_invoke.1624
- __105-[SPConcreteCoreSpotlightIndexer willModifySearchableItemsWithIdentifiers:forBundleID:completionHandler:]_block_invoke.1450
- __107-[SPCoreSpotlightIndexer _migrateIndexExtensionsWithEnumerator:forced:migratedBundleIds:completionHandler:]_block_invoke.3445
- __108-[SPConcreteCoreSpotlightIndexer fetchLastClientStateForBundleID:clientStateName:options:completionHandler:]_block_invoke.1667
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2655
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2659
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2659.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2663
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2663.cold.1
- __114-[SPCoreSpotlightIndexer _taskForQueryWithQueryString:queryContext:eventHandler:resultsHandler:completionHandler:]_block_invoke.2665
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1592
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1600
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke.1610
- __124-[SPConcreteCoreSpotlightIndexer deleteAllSearchableItemsForBundleID:fromClient:shouldGC:deleteAllReason:completionHandler:]_block_invoke_2.1611
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1372
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1372.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1372.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1393
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1395
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1395.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1395.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1398
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1398.cold.1
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1398.cold.2
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke.1401
- __178-[SPConcreteCoreSpotlightIndexer indexSearchableItems:deleteSearchableItemsWithIdentifiers:clientState:expectedClientState:clientStateName:forBundleID:options:completionHandler:]_block_invoke_2.1394
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1328
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1328.cold.1
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1328.cold.2
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1328.cold.3
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1328.cold.4
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1353
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke.1366
- __186-[SPConcreteCoreSpotlightIndexer indexFromBundle:personaID:options:items:itemsText:itemsHTML:clientState:expectedClientState:clientStateName:deletes:canCreateNewIndex:completionHandler:]_block_invoke_2.1368
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2330
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2339
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2343
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2348
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2349
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2352
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2364
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2368
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2369
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2378
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2382
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2384
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2384.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2387
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2387.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2388
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2390
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2390.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2396
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2400
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2400.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2408
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2408.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2408.cold.2
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2409
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2419
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2426.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2427
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2428
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2428.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2432
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2443
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2446
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2452
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2452.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2452.cold.2
- __30-[SPCoreSpotlightIndexer init]_block_invoke.2466
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2335
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2372
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2420
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2448
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2448.cold.1
- __30-[SPCoreSpotlightIndexer init]_block_invoke_2.2456
- __30-[SPCoreSpotlightIndexer init]_block_invoke_3.2457
- __30-[SPCoreSpotlightIndexer init]_block_invoke_4.2458
- __31-[SPCoreSpotlightIndexer start]_block_invoke.2494
- __31-[SPCoreSpotlightIndexer start]_block_invoke.2498
- __31-[SPCoreSpotlightIndexer start]_block_invoke_2.2502
- __39-[SPCoreSpotlightIndexer queryPreheat:]_block_invoke.2646
- __40-[SPCoreSpotlightIndexer issueHeartbeat]_block_invoke.2600
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke.3460
- __40-[SPCoreSpotlightIndexer migrateForced:]_block_invoke_2.3461
- __42-[SPCoreSpotlightIndexer handleLikelyExit]_block_invoke.2641
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2250
- __44-[SPCoreSpotlightIndexer purgeIndexForSize:]_block_invoke.2250.cold.1
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1429
- __50-[SPConcreteCoreSpotlightIndexer validateVectors:]_block_invoke.1434
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1791
- __52-[SPConcreteCoreSpotlightIndexer setHasPhotosOrText]_block_invoke.1792
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke.1527
- __57-[SPConcreteCoreSpotlightIndexer zombifyAllContactItems:]_block_invoke_2.1528
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke.1580
- __58-[SPConcreteCoreSpotlightIndexer removeSandboxExtensions:]_block_invoke_2.1581
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke.3437
- __58-[SPCoreSpotlightIndexer handleRankingCommand:completion:]_block_invoke_2.3438
- __59-[SPCoreSpotlightIndexer issueSharedDocumentAttributeFixup]_block_invoke.2559
- __60-[SPConcreteCoreSpotlightIndexer _addNewClientWithBundleID:]_block_invoke.1119
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke.1304
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_2.1307
- __60-[SPConcreteCoreSpotlightIndexer suspendIndexForDeviceLock:]_block_invoke_3.1310
- __65-[SPConcreteCoreSpotlightIndexer openIndexForUpgradeSynchronous:]_block_invoke.999
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2264
- __67-[SPCoreSpotlightIndexer registerCacheDeleteCallbackForVolumePath:]_block_invoke.2265
- __68-[SPCoreSpotlightIndexer deleteActionsBeforeTime:completionHandler:]_block_invoke.2762
- __69-[SPConcreteCoreSpotlightIndexer issueDumpReverse:completionHandler:]_block_invoke.1199
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1249
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke.1261
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1250
- __70-[SPConcreteCoreSpotlightIndexer writeDiagnostic:bundleID:identifier:]_block_invoke_2.1265
- __71-[SPConcreteCoreSpotlightIndexer performIndexerTask:completionHandler:]_block_invoke.1124
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1113
- __72-[SPConcreteCoreSpotlightIndexer checkInWithBundleID:completionHandler:]_block_invoke.1114
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1541
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1541.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1545
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1545.cold.1
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1548
- __73-[SPConcreteCoreSpotlightIndexer restartAttachmentImport:maxCount:depth:]_block_invoke.1564
- __73-[SPCoreSpotlightIndexer deleteActionsWithIdentifiers:completionHandler:]_block_invoke.2767
- __75-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndCompletionBlock:]_block_invoke.3477
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1406
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1410
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1421
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke.1421.cold.1
- __76-[SPConcreteCoreSpotlightIndexer validateConcreteIndexer:outFileDescriptor:]_block_invoke_2.1411
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1018
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1029
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1061
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1069
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1071
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1075
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1075.cold.1
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1079
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1083
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1084
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1096
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke.1100
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1022
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1032
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1070
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_2.1101
- __78-[SPConcreteCoreSpotlightIndexer openIndex:shouldReindexAll:readOnly:forcePC:]_block_invoke_3.1035
- __78-[SPCoreSpotlightIndexer _reindexAllIdentifiersWithExtension:completionBlock:]_block_invoke.3470
- __78-[SpotlightDaemonServer handleJob:bundleID:protectionClass:completionHandler:]_block_invoke.24
- __78-[SpotlightDaemonServer handleJob:bundleID:protectionClass:completionHandler:]_block_invoke_2.26
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1164
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1165
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1180
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke.1180.cold.1
- __79-[SPConcreteCoreSpotlightIndexer fixupMessageAttachmentsWithCompletionHandler:]_block_invoke_2.1166
- __79-[SPCoreSpotlightIndexer deleteAllUserActivities:fromClient:completionHandler:]_block_invoke.2757
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2708
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke.2709
- __79-[SPCoreSpotlightIndexer reindexAllItemsWithIndexers:reason:completionHandler:]_block_invoke_2.2710
- __80-[SPCoreSpotlightIndexer cleanupStringsWithProtectionClasses:completionHandler:]_block_invoke.2544
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2824
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke.2829
- __81-[SPCoreSpotlightIndexer _issueCacheCommand:xpc:searchContext:completionHandler:]_block_invoke_2.2833
- __84-[SPCoreSpotlightIndexer _fetchAccumulatedStorageSizeForBundleId:completionHandler:]_block_invoke.3444
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3374
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3374.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3376
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3380
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3380.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3381
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3382
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3382.cold.1
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3383
- __85-[SPCoreSpotlightIndexer performIndexerTask:withIndexExtensionsAndCompletionHandler:]_block_invoke.3387
- __87-[SPCoreSpotlightIndexer rewriteQueryWithQueryString:context:matchInfo:rewriteHandler:]_block_invoke.2677
- __89-[SPCoreSpotlightIndexer _reindexAllItemsWithExtensionsAndIdentifiersAndCompletionBlock:]_block_invoke.3486
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2912
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2920
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2940
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2976
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2980
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.2984
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3004
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3018
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3031
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3212
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3264
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3267
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3274
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3281
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3291
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3310
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke.3361
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.2921
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3008
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3032
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3243
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_2.3326
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3244
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_3.3330
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3254
- __90-[SPCoreSpotlightIndexer _issueCommand:outFileDescriptor:searchContext:completionHandler:]_block_invoke_4.3354
- __92-[SPConcreteCoreSpotlightIndexer deleteItemsForQuery:bundleID:fromClient:completionHandler:]_block_invoke.1466
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1128
- __92-[SPConcreteCoreSpotlightIndexer performIndexerTask:withIndexDelegatesAndCompletionHandler:]_block_invoke.1129
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke.2745
- __93-[SPCoreSpotlightIndexer userPerformedAction:withItem:protectionClass:forBundleID:personaID:]_block_invoke_2.2752
- __96-[SpotlightDaemonServer handleJob:protectionClass:perClientCompletionHandler:completionHandler:]_block_invoke.72
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1485
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1494
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1494.cold.1
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke.1498
- __97-[SPConcreteCoreSpotlightIndexer deleteSearchableItemsWithFileProviderDomains:completionHandler:]_block_invoke_2.1499
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2525
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2525.cold.1
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2526
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2534
- __97-[SPCoreSpotlightIndexer mergeWithProtectionClasses:power:inferSpecialIndexes:completionHandler:]_block_invoke.2539
- ___187-[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:]_block_invoke
- ___187-[SPConcreteCoreSpotlightIndexer processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:]_block_invoke_2
- ___block_descriptor_104_e8_32s40s48s56s64s72s80s88s96s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
- ___block_descriptor_81_e8_32s40s48s56s64s72s_e18_v20?0^{__SI=}8C16l
- ___block_descriptor_89_e8_32s40s48s56s64s72s80w_e5_v8?0l
- ___block_descriptor_96_e8_32s40s48s56r64r72r_e5_v8?0l
- ___block_descriptor_96_e8_32s40s48s56s64s72s80s88s_e18_v20?0^{__SI=}8C16l
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s
- ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96s
- ___copy_helper_block_e8_32s40s48s56s64s72s80w
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s
- ___destroy_helper_block_e8_32s40s48s56s64s72s80w
- __block_literal_global.1020
- __block_literal_global.1025
- __block_literal_global.1031
- __block_literal_global.1081
- __block_literal_global.1086
- __block_literal_global.1098
- __block_literal_global.1295
- __block_literal_global.1300
- __block_literal_global.1306
- __block_literal_global.1355
- __block_literal_global.1370
- __block_literal_global.1397
- __block_literal_global.1400
- __block_literal_global.1687
- __block_literal_global.1699
- __block_literal_global.2227
- __block_literal_global.2232
- __block_literal_global.2242
- __block_literal_global.2267
- __block_literal_global.2269
- __block_literal_global.2274
- __block_literal_global.2285
- __block_literal_global.2302
- __block_literal_global.2345
- __block_literal_global.2371
- __block_literal_global.2381
- __block_literal_global.2450
- __block_literal_global.2455
- __block_literal_global.2518
- __block_literal_global.2520
- __block_literal_global.2524
- __block_literal_global.2546
- __block_literal_global.2623
- __block_literal_global.2628
- __block_literal_global.2634
- __block_literal_global.2640
- __block_literal_global.2643
- __block_literal_global.2648
- __block_literal_global.2694
- __block_literal_global.2736
- __block_literal_global.2754
- __block_literal_global.2860
- __block_literal_global.29
- __block_literal_global.3150
- __block_literal_global.3155
- __block_literal_global.3160
- __block_literal_global.3165
- __block_literal_global.3170
- __block_literal_global.3175
- __block_literal_global.3180
- __block_literal_global.3185
- __block_literal_global.3190
- __block_literal_global.3393
- __block_literal_global.3459
- __block_literal_global.3480
- __block_literal_global.4065
- __block_literal_global.4104
- __block_literal_global.4112
- __block_literal_global.4148
- __block_literal_global.4155
- __block_literal_global.490
- __block_literal_global.492
- __block_literal_global.537
- __block_literal_global.632
- __block_literal_global.969
- __block_literal_global.990
- __block_literal_global.995
- _objc_msgSend$_issueDiagnose:logQuery:completionHandler:
- _objc_msgSend$processImportForBundleID:withURLs:contentTypes:sandboxExtensions:andIdentifiers:options:inGroup:additionalAttributes:computeUpdaterAttributesAfterImport:
- _objc_msgSend$suspended

```
