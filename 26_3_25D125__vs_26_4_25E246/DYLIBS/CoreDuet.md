## CoreDuet

> `/System/Library/PrivateFrameworks/CoreDuet.framework/Versions/A/CoreDuet`

```diff

-1924.11.0.0.0
-  __TEXT.__text: 0x1a2364
-  __TEXT.__auth_stubs: 0x12b0
-  __TEXT.__objc_methlist: 0x1107c
-  __TEXT.__cstring: 0x148fa
+1933.11.0.0.0
+  __TEXT.__text: 0x19f5ac
+  __TEXT.__auth_stubs: 0x12a0
+  __TEXT.__objc_methlist: 0x110cc
+  __TEXT.__cstring: 0x14a51
   __TEXT.__const: 0x5a0
-  __TEXT.__oslogstring: 0x17d67
-  __TEXT.__gcc_except_tab: 0x78d8
+  __TEXT.__oslogstring: 0x17d98
+  __TEXT.__gcc_except_tab: 0x729c
   __TEXT.__dlopen_cstrs: 0xb6
-  __TEXT.__unwind_info: 0x50a0
+  __TEXT.__unwind_info: 0x5300
   __TEXT.__objc_classname: 0x2af0
-  __TEXT.__objc_methname: 0x24c07
-  __TEXT.__objc_methtype: 0x6062
-  __TEXT.__objc_stubs: 0x162c0
+  __TEXT.__objc_methname: 0x24d6d
+  __TEXT.__objc_methtype: 0x6089
+  __TEXT.__objc_stubs: 0x16360
   __DATA_CONST.__got: 0x1100
   __DATA_CONST.__const: 0xe48
   __DATA_CONST.__objc_classlist: 0xbe0
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x218
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7c98
+  __DATA_CONST.__objc_selrefs: 0x7cc8
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x648
   __DATA_CONST.__objc_arraydata: 0x648
-  __AUTH_CONST.__auth_got: 0x968
+  __AUTH_CONST.__auth_got: 0x960
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x48e0
-  __AUTH_CONST.__cfstring: 0x12720
-  __AUTH_CONST.__objc_const: 0x21b80
+  __AUTH_CONST.__const: 0x4930
+  __AUTH_CONST.__cfstring: 0x127a0
+  __AUTH_CONST.__objc_const: 0x21c00
   __AUTH_CONST.__objc_intobj: 0x1ff8
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_arrayobj: 0x5b8
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH.__objc_data: 0x4920
-  __DATA.__objc_ivar: 0x1650
+  __DATA.__objc_ivar: 0x1658
   __DATA.__data: 0x19e0
-  __DATA.__bss: 0xa18
+  __DATA.__bss: 0xa28
   __DATA.__common: 0x38
   __DATA_DIRTY.__objc_data: 0x2da0
   __DATA_DIRTY.__bss: 0x450

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7551895E-A431-33FF-84B9-7EA0EBA98D8B
-  Functions: 8367
-  Symbols:   17922
+  UUID: D7889D1E-8AEF-3BEE-814C-03AEC1F7BB39
+  Functions: 8547
+  Symbols:   18283
   CStrings:  0
 
Symbols:
+ +[_CDLogging contactCatalogChannel]
+ +[_CDLogging contactCatalogChannel].cold.1
+ -[_CDAttachment contentKeywords]
+ -[_CDAttachment contentTitle]
+ -[_CDAttachment initWithIdentifier:cloudIdentifier:photoLocalIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:photoSceneDescriptor:personInPhoto:contentTitle:contentKeywords:]
+ -[_CDAttachment setContentKeywords:]
+ -[_CDAttachment setContentTitle:]
+ -[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:]
+ -[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]
+ GCC_except_table127
+ GCC_except_table128
+ GCC_except_table132
+ OBJC_IVAR_$__CDAttachment._contentKeywords
+ OBJC_IVAR_$__CDAttachment._contentTitle
+ _OUTLINED_FUNCTION_100
+ _OUTLINED_FUNCTION_101
+ _OUTLINED_FUNCTION_102
+ _OUTLINED_FUNCTION_85
+ _OUTLINED_FUNCTION_86
+ _OUTLINED_FUNCTION_87
+ _OUTLINED_FUNCTION_88
+ _OUTLINED_FUNCTION_89
+ _OUTLINED_FUNCTION_90
+ _OUTLINED_FUNCTION_91
+ _OUTLINED_FUNCTION_92
+ _OUTLINED_FUNCTION_93
+ _OUTLINED_FUNCTION_94
+ _OUTLINED_FUNCTION_95
+ _OUTLINED_FUNCTION_96
+ _OUTLINED_FUNCTION_97
+ _OUTLINED_FUNCTION_98
+ _OUTLINED_FUNCTION_99
+ __100-[_CDInteractionStore queryInteractionsUsingPredicate:sortDescriptors:limit:offset:objectIDs:error:]_block_invoke.228
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.557
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.561
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke_2.562
+ __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.609
+ __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.617
+ __123-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:]_block_invoke.120
+ __123-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:]_block_invoke.122
+ __132-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]_block_invoke.302
+ __132-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]_block_invoke_3.cold.1
+ __35+[_CDLogging contactCatalogChannel]_block_invoke.cold.1
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.681
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.686
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.713
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.724
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke_2.717
+ __39-[_DKSync2Coordinator initWithContext:]_block_invoke.615
+ __39-[_DKSync2Coordinator initWithContext:]_block_invoke.619
+ __40-[_CDComplications initForComplications]_block_invoke.8
+ __40-[_DKBiomeQuery executeBiomeQueryError:]_block_invoke.763
+ __41-[_CDInteractionStore metadataDictionary]_block_invoke.321
+ __44-[_CDSpotlightItemRecorder submitOperation:]_block_invoke.642
+ __47-[_DKKnowledgeStorage migrationStreamsWithMOC:]_block_invoke.734
+ __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.701
+ __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.702
+ __53-[_CDInteractionStore recordInteractionsBatch:error:]_block_invoke.144
+ __53-[_CDInteractionStore recordInteractionsBatch:error:]_block_invoke.177
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813.cold.1
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813.cold.2
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813.cold.3
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813.cold.4
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.813.cold.5
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.859
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.864
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.862
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.865
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.1
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.2
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.3
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.4
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.5
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.788.cold.6
+ __63-[_DKKnowledgeStorage _sendEventsNotificationName:withObjects:]_block_invoke.624
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.618
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.626
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.630
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.622
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.637
+ __65-[_CDComplications admissionCheckOnComplication:forRemote:error:]_block_invoke.17
+ __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.711
+ __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.711.cold.1
+ __66-[_DKKnowledgeStorage saveHistogram:responseQueue:withCompletion:]_block_invoke.759
+ __67-[_DKSync2Coordinator _registerTriggeredSyncActivityWithIsStartup:]_block_invoke.787
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.736
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.744
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.753
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.740
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.747
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.562
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.562.cold.1
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.566
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.566.cold.1
+ __70-[_CDSpotlightItemRecorder _addOrUpdateCoreDuetInteractions:bundleID:]_block_invoke.644
+ __71-[_DKCloudUtilities _updateNumberOfSyncedDevicesWithCompletionHandler:]_block_invoke.629
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.843
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.845
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.846
+ __78-[_CDInteraction fetchAndAddShareSheetContentToInteractionWithKnowledgeStore:]_block_invoke.828
+ __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.829
+ __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.832
+ __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.838
+ __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.697
+ __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.697.cold.1
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.651
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.655
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.660
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.660.cold.1
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.660.cold.2
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.660.cold.3
+ __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.719
+ __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.722
+ ___123-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:]_block_invoke
+ ___123-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:]_block_invoke_2
+ ___132-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]_block_invoke
+ ___132-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]_block_invoke_2
+ ___132-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:]_block_invoke_3
+ ___35+[_CDLogging contactCatalogChannel]_block_invoke
+ ___block_descriptor_40_e8_32bs_e5_C8?0l
+ ___block_descriptor_73_e8_32s40s48s56s64r_e38_"_CDContactRecord"16?0"_CDContact"8l
+ ___block_descriptor_97_e8_32s40s48s56s64s72s80r88r_e5_v8?0l
+ __block_literal_global.1001
+ __block_literal_global.130
+ __block_literal_global.210
+ __block_literal_global.278
+ __block_literal_global.324
+ __block_literal_global.371
+ __block_literal_global.565
+ __block_literal_global.57
+ __block_literal_global.581
+ __block_literal_global.594
+ __block_literal_global.596
+ __block_literal_global.599
+ __block_literal_global.61
+ __block_literal_global.611
+ __block_literal_global.615
+ __block_literal_global.616
+ __block_literal_global.621
+ __block_literal_global.631
+ __block_literal_global.649
+ __block_literal_global.672
+ __block_literal_global.678
+ __block_literal_global.681
+ __block_literal_global.702
+ __block_literal_global.704
+ __block_literal_global.716
+ __block_literal_global.727
+ __block_literal_global.732
+ __block_literal_global.737
+ __block_literal_global.739
+ __block_literal_global.740
+ __block_literal_global.745
+ __block_literal_global.746
+ __block_literal_global.749
+ __block_literal_global.756
+ __block_literal_global.762
+ __block_literal_global.770
+ __block_literal_global.805
+ __block_literal_global.827
+ __block_literal_global.848
+ __block_literal_global.943
+ _objc_msgSend$contentKeywords
+ _objc_msgSend$contentTitle
+ _objc_msgSend$createInteractionRecord:context:keywordCache:attachmentCache:contactCache:recordAlreadyExists:error:
+ _objc_msgSend$initWithIdentifier:cloudIdentifier:photoLocalIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:photoSceneDescriptor:personInPhoto:contentTitle:contentKeywords:
+ _objc_msgSend$iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:
+ _objc_msgSend$setContentKeywords:
+ _objc_msgSend$setContentTitle:
+ contactCatalogChannel.contactCatalogChannel
+ contactCatalogChannel.onceToken
- -[_CDAttachment initWithIdentifier:cloudIdentifier:photoLocalIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:photoSceneDescriptor:personInPhoto:]
- -[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:]
- GCC_except_table124
- GCC_except_table125
- GCC_except_table129
- GCC_except_table131
- __100-[_CDInteractionStore queryInteractionsUsingPredicate:sortDescriptors:limit:offset:objectIDs:error:]_block_invoke.220
- __103-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:]_block_invoke.115
- __103-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:]_block_invoke.117
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.509
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.513
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke_2.514
- __110-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:updateTelemetry:withBlock:]_block_invoke_3.cold.1
- __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.561
- __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.569
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.633
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.638
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.665
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.676
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke_2.669
- __39-[_DKSync2Coordinator initWithContext:]_block_invoke.567
- __39-[_DKSync2Coordinator initWithContext:]_block_invoke.571
- __40-[_CDComplications initForComplications]_block_invoke.7
- __40-[_DKBiomeQuery executeBiomeQueryError:]_block_invoke.715
- __41-[_CDInteractionStore metadataDictionary]_block_invoke.311
- __44-[_CDSpotlightItemRecorder submitOperation:]_block_invoke.594
- __47-[_DKKnowledgeStorage migrationStreamsWithMOC:]_block_invoke.686
- __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.653
- __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.654
- __53-[_CDInteractionStore recordInteractionsBatch:error:]_block_invoke.136
- __53-[_CDInteractionStore recordInteractionsBatch:error:]_block_invoke.169
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765.cold.1
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765.cold.2
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765.cold.3
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765.cold.4
- __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.765.cold.5
- __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.811
- __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.816
- __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.814
- __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.817
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.1
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.2
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.3
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.4
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.5
- __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.740.cold.6
- __63-[_DKKnowledgeStorage _sendEventsNotificationName:withObjects:]_block_invoke.576
- __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.570
- __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.578
- __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.582
- __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.574
- __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.589
- __65-[_CDComplications admissionCheckOnComplication:forRemote:error:]_block_invoke.14
- __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.663
- __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.663.cold.1
- __66-[_DKKnowledgeStorage saveHistogram:responseQueue:withCompletion:]_block_invoke.711
- __67-[_DKSync2Coordinator _registerTriggeredSyncActivityWithIsStartup:]_block_invoke.739
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.688
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.696
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.705
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.692
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.699
- __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.514
- __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.514.cold.1
- __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.518
- __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.518.cold.1
- __70-[_CDSpotlightItemRecorder _addOrUpdateCoreDuetInteractions:bundleID:]_block_invoke.596
- __71-[_DKCloudUtilities _updateNumberOfSyncedDevicesWithCompletionHandler:]_block_invoke.581
- __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.795
- __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.797
- __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.798
- __78-[_CDInteraction fetchAndAddShareSheetContentToInteractionWithKnowledgeStore:]_block_invoke.780
- __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.781
- __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.784
- __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.790
- __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.649
- __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.649.cold.1
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.603
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.607
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.1
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.2
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.3
- __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.671
- __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.674
- ___103-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:]_block_invoke
- ___103-[_CDInteractionStore createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:]_block_invoke_2
- ___110-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:updateTelemetry:withBlock:]_block_invoke
- ___110-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:updateTelemetry:withBlock:]_block_invoke_2
- ___110-[_CDInteractionStore iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:updateTelemetry:withBlock:]_block_invoke_3
- ___block_descriptor_72_e8_32s40s48s56s64r_e38_"_CDContactRecord"16?0"_CDContact"8l
- ___block_descriptor_96_e8_32s40s48s56s64s72s80r88r_e5_v8?0l
- __block_literal_global.126
- __block_literal_global.202
- __block_literal_global.270
- __block_literal_global.314
- __block_literal_global.320
- __block_literal_global.361
- __block_literal_global.515
- __block_literal_global.517
- __block_literal_global.533
- __block_literal_global.546
- __block_literal_global.548
- __block_literal_global.551
- __block_literal_global.567
- __block_literal_global.568
- __block_literal_global.573
- __block_literal_global.583
- __block_literal_global.601
- __block_literal_global.624
- __block_literal_global.630
- __block_literal_global.633
- __block_literal_global.641
- __block_literal_global.644
- __block_literal_global.654
- __block_literal_global.656
- __block_literal_global.668
- __block_literal_global.673
- __block_literal_global.679
- __block_literal_global.684
- __block_literal_global.691
- __block_literal_global.697
- __block_literal_global.698
- __block_literal_global.701
- __block_literal_global.708
- __block_literal_global.714
- __block_literal_global.722
- __block_literal_global.752
- __block_literal_global.757
- __block_literal_global.779
- __block_literal_global.895
- __block_literal_global.953
- _objc_msgSend$createInteractionRecord:context:keywordCache:attachmentCache:contactCache:error:
- _objc_msgSend$initWithIdentifier:cloudIdentifier:photoLocalIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:photoSceneDescriptor:personInPhoto:
- _objc_retainAutoreleaseReturnValue

```
