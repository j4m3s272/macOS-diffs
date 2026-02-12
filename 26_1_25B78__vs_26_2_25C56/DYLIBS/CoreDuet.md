## CoreDuet

> `/System/Library/PrivateFrameworks/CoreDuet.framework/Versions/A/CoreDuet`

```diff

-1924.7.0.0.0
-  __TEXT.__text: 0x1a224c
+1924.9.0.0.0
+  __TEXT.__text: 0x1a2370
   __TEXT.__auth_stubs: 0x12b0
   __TEXT.__objc_methlist: 0x1107c
   __TEXT.__cstring: 0x148fa

   __DATA_CONST.__objc_superrefs: 0x648
   __DATA_CONST.__objc_arraydata: 0x648
   __AUTH_CONST.__auth_got: 0x968
-  __AUTH_CONST.__auth_ptr: 0x18
+  __AUTH_CONST.__auth_ptr: 0x20
   __AUTH_CONST.__const: 0x48e0
   __AUTH_CONST.__cfstring: 0x12720
   __AUTH_CONST.__objc_const: 0x21b80

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F6B71FCE-1C81-3D6D-8B6E-61C0F91C8E91
-  Functions: 8366
-  Symbols:   17921
+  UUID: A0F5BB1B-121B-384A-BC71-E91FEE18DCBD
+  Functions: 8367
+  Symbols:   17922
   CStrings:  0
 
Symbols:
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.518
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.522
+ __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke_2.523
+ __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.570
+ __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.578
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.642
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.647
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.674
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.685
+ __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke_2.678
+ __39-[_DKSync2Coordinator initWithContext:]_block_invoke.576
+ __39-[_DKSync2Coordinator initWithContext:]_block_invoke.580
+ __40-[_DKBiomeQuery executeBiomeQueryError:]_block_invoke.724
+ __44-[_CDSpotlightItemRecorder submitOperation:]_block_invoke.603
+ __47-[_DKKnowledgeStorage migrationStreamsWithMOC:]_block_invoke.695
+ __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.662
+ __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.663
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774.cold.1
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774.cold.2
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774.cold.3
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774.cold.4
+ __55-[_DKKnowledgeStorage fetchSyncChangesSinceDate:error:]_block_invoke.774.cold.5
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.820
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke.825
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.823
+ __56-[_DKKnowledgeStorage _databaseChangedWithNotification:]_block_invoke_2.826
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.1
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.2
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.3
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.4
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.5
+ __56-[_DKKnowledgeStorage fetchLocalChangesSinceDate:error:]_block_invoke.749.cold.6
+ __63-[_DKKnowledgeStorage _sendEventsNotificationName:withObjects:]_block_invoke.585
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.579
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.587
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke.591
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.583
+ __65+[_CDSpotlightItemUtils interactionForSearchableItem:nsUserName:]_block_invoke_2.598
+ __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.672
+ __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.672.cold.1
+ __66-[_DKKnowledgeStorage saveHistogram:responseQueue:withCompletion:]_block_invoke.720
+ __67-[_DKSync2Coordinator _registerTriggeredSyncActivityWithIsStartup:]_block_invoke.748
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.697
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.714
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.701
+ __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke_2.708
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.523
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.523.cold.1
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.527
+ __68-[_DKContactsPrivacyMaintainer registerContactDeletionNotifications]_block_invoke.527.cold.1
+ __70-[_CDSpotlightItemRecorder _addOrUpdateCoreDuetInteractions:bundleID:]_block_invoke.605
+ __71-[_DKCloudUtilities _updateNumberOfSyncedDevicesWithCompletionHandler:]_block_invoke.590
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.804
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.806
+ __74-[_DKKnowledgeStorage startSyncUpToCloudWithResponseQueue:withCompletion:]_block_invoke.807
+ __78-[_CDInteraction fetchAndAddShareSheetContentToInteractionWithKnowledgeStore:]_block_invoke.789
+ __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.793
+ __78-[_DKKnowledgeStorage startSyncDownFromCloudWithResponseQueue:withCompletion:]_block_invoke.799
+ __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.658
+ __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.658.cold.1
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.616
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.621
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.621.cold.1
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.621.cold.2
+ __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.621.cold.3
+ __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.680
+ __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.683
+ __block_literal_global.524
+ __block_literal_global.526
+ __block_literal_global.542
+ __block_literal_global.555
+ __block_literal_global.557
+ __block_literal_global.560
+ __block_literal_global.572
+ __block_literal_global.576
+ __block_literal_global.577
+ __block_literal_global.582
+ __block_literal_global.592
+ __block_literal_global.610
+ __block_literal_global.639
+ __block_literal_global.642
+ __block_literal_global.650
+ __block_literal_global.653
+ __block_literal_global.663
+ __block_literal_global.665
+ __block_literal_global.677
+ __block_literal_global.682
+ __block_literal_global.688
+ __block_literal_global.693
+ __block_literal_global.700
+ __block_literal_global.706
+ __block_literal_global.707
+ __block_literal_global.710
+ __block_literal_global.717
+ __block_literal_global.723
+ __block_literal_global.731
+ __block_literal_global.761
+ __block_literal_global.766
+ __block_literal_global.788
+ __block_literal_global.809
+ __block_literal_global.904
+ __block_literal_global.962
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.509
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke.513
- __104-[_CDPersistedCoalescingTimer initWithDelay:coalesceData:operation:persistencePath:dataClass:timerName:]_block_invoke_2.514
- __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.561
- __113-[_CDSpotlightItemRecorder initWithInteractionRecorder:knowledgeStore:rateLimitEnforcer:deletionManagerOverride:]_block_invoke.569
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.633
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.638
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.665
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke.676
- __38-[_DKBiomeQuery _publisherForStreams:]_block_invoke_2.669
- __39-[_DKSync2Coordinator initWithContext:]_block_invoke.567
- __39-[_DKSync2Coordinator initWithContext:]_block_invoke.571
- __40-[_DKBiomeQuery executeBiomeQueryError:]_block_invoke.715
- __44-[_CDSpotlightItemRecorder submitOperation:]_block_invoke.594
- __47-[_DKKnowledgeStorage migrationStreamsWithMOC:]_block_invoke.686
- __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.653
- __51-[_DKSync2Coordinator __performSyncWithCompletion:]_block_invoke.654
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
- __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.663
- __66-[_CDSpotlightItemRecorder addUserAction:withItem:withCompletion:]_block_invoke.663.cold.1
- __66-[_DKKnowledgeStorage saveHistogram:responseQueue:withCompletion:]_block_invoke.711
- __67-[_DKSync2Coordinator _registerTriggeredSyncActivityWithIsStartup:]_block_invoke.739
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.688
- __68-[_DKBiomeQuery _publisherForQueryReturningIndividualResults:error:]_block_invoke.696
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
- __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.649
- __79-[_CDSpotlightItemRecorder addOrUpdateSearchableItems:bundleID:withCompletion:]_block_invoke.649.cold.1
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.603
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.607
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.1
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.2
- __86-[_DKCloudUtilities _performUpdateNumberOfSyncedDevicesWithAttempt:completionHandler:]_block_invoke.612.cold.3
- __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.671
- __95-[_CDSpotlightItemRecorder deleteSearchableItemsWithDomainIdentifiers:bundleID:withCompletion:]_block_invoke.674
- __block_literal_global.515
- __block_literal_global.517
- __block_literal_global.533
- __block_literal_global.546
- __block_literal_global.548
- __block_literal_global.551
- __block_literal_global.563
- __block_literal_global.567
- __block_literal_global.568
- __block_literal_global.573
- __block_literal_global.583
- __block_literal_global.601
- __block_literal_global.624
- __block_literal_global.630
- __block_literal_global.641
- __block_literal_global.644
- __block_literal_global.654
- __block_literal_global.656
- __block_literal_global.668
- __block_literal_global.673
- __block_literal_global.679
- __block_literal_global.684
- __block_literal_global.689
- __block_literal_global.691
- __block_literal_global.692
- __block_literal_global.697
- __block_literal_global.708
- __block_literal_global.714
- __block_literal_global.722
- __block_literal_global.752
- __block_literal_global.757
- __block_literal_global.779
- __block_literal_global.800
- __block_literal_global.895
- __block_literal_global.953

```
