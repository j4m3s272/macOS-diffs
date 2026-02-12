## Email

> `/System/Library/PrivateFrameworks/Email.framework/Versions/A/Email`

```diff

-3864.100.1.1.5
-  __TEXT.__text: 0xe4860
+3864.200.81.1.6
+  __TEXT.__text: 0xe7954
   __TEXT.__auth_stubs: 0x1310
-  __TEXT.__objc_methlist: 0xc9fc
-  __TEXT.__gcc_except_tab: 0x1b224
-  __TEXT.__const: 0x11b8
-  __TEXT.__cstring: 0xb76c
-  __TEXT.__oslogstring: 0x5fc3
+  __TEXT.__objc_methlist: 0xccbc
+  __TEXT.__gcc_except_tab: 0x1b920
+  __TEXT.__const: 0x1238
+  __TEXT.__cstring: 0xb95c
+  __TEXT.__oslogstring: 0x6153
   __TEXT.__dlopen_cstrs: 0x10a
   __TEXT.__ustring: 0x154
   __TEXT.__constg_swiftt: 0x3e8

   __TEXT.__swift5_capture: 0x38
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x7a18
+  __TEXT.__unwind_info: 0x7bd0
   __TEXT.__eh_frame: 0x1f8
-  __TEXT.__objc_classname: 0x1a3d
-  __TEXT.__objc_methname: 0x1af2a
-  __TEXT.__objc_methtype: 0x470d
-  __TEXT.__objc_stubs: 0x11ce0
-  __DATA_CONST.__got: 0xc78
-  __DATA_CONST.__const: 0x1700
-  __DATA_CONST.__objc_classlist: 0x570
-  __DATA_CONST.__objc_catlist: 0x48
+  __TEXT.__objc_classname: 0x1a61
+  __TEXT.__objc_methname: 0x1b901
+  __TEXT.__objc_methtype: 0x47a2
+  __TEXT.__objc_stubs: 0x121e0
+  __DATA_CONST.__got: 0xcb8
+  __DATA_CONST.__const: 0x1750
+  __DATA_CONST.__objc_classlist: 0x578
+  __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x330
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5e10
+  __DATA_CONST.__objc_selrefs: 0x5fc0
   __DATA_CONST.__objc_protorefs: 0x118
-  __DATA_CONST.__objc_superrefs: 0x468
+  __DATA_CONST.__objc_superrefs: 0x470
   __DATA_CONST.__objc_arraydata: 0x1d0
   __AUTH_CONST.__auth_got: 0x998
   __AUTH_CONST.__auth_ptr: 0x1e8
-  __AUTH_CONST.__const: 0x4aa8
-  __AUTH_CONST.__cfstring: 0x9ce0
-  __AUTH_CONST.__objc_const: 0x16528
-  __AUTH_CONST.__objc_intobj: 0x348
+  __AUTH_CONST.__const: 0x4bb8
+  __AUTH_CONST.__cfstring: 0x9ea0
+  __AUTH_CONST.__objc_const: 0x16920
+  __AUTH_CONST.__objc_intobj: 0x330
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x528
+  __AUTH.__objc_data: 0x578
   __AUTH.__data: 0x150
-  __DATA.__objc_ivar: 0xbe8
-  __DATA.__data: 0x2838
-  __DATA.__bss: 0x1aa0
+  __DATA.__objc_ivar: 0xc20
+  __DATA.__data: 0x2848
+  __DATA.__bss: 0x1ac0
   __DATA_DIRTY.__objc_data: 0x32f0
-  __DATA_DIRTY.__data: 0x1e0
+  __DATA_DIRTY.__data: 0x1b8
   __DATA_DIRTY.__bss: 0x910
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /System/Library/PrivateFrameworks/GenerativeModels.framework/Versions/A/GenerativeModels
   - /System/Library/PrivateFrameworks/LockdownMode.framework/Versions/A/LockdownMode
   - /System/Library/PrivateFrameworks/NetworkServiceProxy.framework/Versions/A/NetworkServiceProxy
+  - /System/Library/PrivateFrameworks/SearchFoundation.framework/Versions/A/SearchFoundation
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B7F319E4-9734-3270-B7C3-2A4727CA3C1C
-  Functions: 4809
-  Symbols:   13395
+  UUID: 6AA9953E-25CA-3AA8-B01D-20C2BA69BE55
+  Functions: 4867
+  Symbols:   13579
   CStrings:  0
 
Symbols:
+ +[EMInternalPreferences registerForDefaultChanges]
+ +[EMLocalSearchInfo supportsSecureCoding]
+ +[EMMessageListItemPredicates predicateForMessagesWithSearchResultType:]
+ +[EMParsecInstantAnswers _dateComponentsForDate:inTimeZone:]
+ +[EMParsecInstantAnswers _flightArrivalDateFromUpdatedFlightInformation:]
+ +[EMParsecInstantAnswers _flightDepartureDateFromUpdatedFlightInformation:]
+ +[EMParsecInstantAnswers bundleIdentifier]
+ +[EMParsecInstantAnswers flightArrivalDateComponentsFromUpdatedFlightInformation:arrivalTimeZone:]
+ +[EMParsecInstantAnswers flightDepartureDateComponentsFromUpdatedFlightInformation:departureTimeZone:]
+ +[EMParsecInstantAnswers flightURLFromUpdatedFlightInformation:]
+ +[EMParsecInstantAnswers inlineCardWithManageReservationButton:bodyCardSectionID:buttonsCardSectionID:]
+ +[EMParsecInstantAnswers setBundleIdentifier:]
+ +[EMParsecInstantAnswers updatedFlightInformationForInstantAnswer:]
+ -[CSSearchableItem(SFMailRankingSignals) _daysSinceDate:]
+ -[CSSearchableItem(SFMailRankingSignals) em_mailRankingSignals]
+ -[EMCachingContactStore _commonInitWithStore:options:emailAddressCache:cacheFuture:]
+ -[EMCachingContactStore _commonInitWithStore:options:emailAddressCache:cacheFuture:scheduler:]
+ -[EMCachingContactStore _scheduleEmailAddressCachePopulationImpl]
+ -[EMCachingContactStore cacheCanStartFuture]
+ -[EMCachingContactStore emailAddressCacheFinishedFuture]
+ -[EMCachingContactStore emailAddressCacheFinished]
+ -[EMCachingContactStore initForTestingWithStore:options:cacheFuture:scheduler:]
+ -[EMCachingContactStore initWithOptions:cacheFuture:]
+ -[EMCachingContactStore initWithStore:options:cacheFuture:]
+ -[EMCachingContactStore setCacheCanStartFuture:]
+ -[EMCachingContactStore setEmailAddressCacheFinished:]
+ -[EMDaemonInterface wantsBlockedSenderManager]
+ -[EMDiagnosticInfoGatherer gatherIndexingDiagnosticsWithRedaction:completionHandler:]
+ -[EMInstantAnswer bodyCardSectionID]
+ -[EMInstantAnswer buttonsCardSectionID]
+ -[EMInstantAnswer initFakeWithMessage:]
+ -[EMInstantAnswerFlight infoIsLive]
+ -[EMInstantAnswerFlight initWithFakeData]
+ -[EMLocalSearchInfo .cxx_destruct]
+ -[EMLocalSearchInfo description]
+ -[EMLocalSearchInfo ef_publicDescription]
+ -[EMLocalSearchInfo encodeWithCoder:]
+ -[EMLocalSearchInfo hasEmbeddingResults]
+ -[EMLocalSearchInfo hasKeywordResults]
+ -[EMLocalSearchInfo hasQueryEmbedding]
+ -[EMLocalSearchInfo initWithCoder:]
+ -[EMLocalSearchInfo initWithQueryStatus:hasQueryEmbedding:hasKeywordResults:hasEmbeddingResults:rankingSignalsByObjectID:]
+ -[EMLocalSearchInfo queryStatus]
+ -[EMLocalSearchInfo rankingSignalsByObjectID]
+ -[EMMessageList queryDidFailInitialLoadWithExtraInfo:]
+ -[EMMessageList queryDidFinishInitialLoadWithExtraInfo:]
+ -[EMMessageRepository messageForSearchIndexerIdentifier:]
+ -[EMMessageRepository messageObjectIDsForSearchIndexerIdentifiers:]
+ -[EMSearchableIndexQuery embeddingBlock]
+ -[EMSearchableIndexQuery setEmbeddingBlock:]
+ -[EMSearchableIndexTopHitsQuery _searchHasAttributedQuery:]
+ -[EMSearchableIndexTopHitsQuery embeddingHandler]
+ -[EMSearchableIndexTopHitsQuery setEmbeddingHandler:]
+ -[_EMMessageRepositoryQueryObserver observerDidFailInitialLoad:extraInfo:]
+ -[_EMMessageRepositoryQueryObserver observerDidFinishInitialLoad:extraInfo:]
+ GCC_except_table175
+ GCC_except_table177
+ GCC_except_table182
+ GCC_except_table187
+ GCC_except_table196
+ GCC_except_table198
+ GCC_except_table208
+ GCC_except_table209
+ GCC_except_table214
+ GCC_except_table215
+ GCC_except_table221
+ GCC_except_table225
+ GCC_except_table226
+ GCC_except_table231
+ GCC_except_table236
+ GCC_except_table237
+ GCC_except_table241
+ GCC_except_table244
+ GCC_except_table247
+ GCC_except_table248
+ GCC_except_table254
+ OBJC_IVAR_$_EMCachingContactStore._cacheCanStartFuture
+ OBJC_IVAR_$_EMCachingContactStore._emailAddressCacheFinished
+ OBJC_IVAR_$_EMDaemonInterface._wantsBlockedSenderManager
+ OBJC_IVAR_$_EMInstantAnswer._bodyCardSectionID
+ OBJC_IVAR_$_EMInstantAnswer._buttonsCardSectionID
+ OBJC_IVAR_$_EMInstantAnswerFlight._infoIsLive
+ OBJC_IVAR_$_EMLocalSearchInfo._hasEmbeddingResults
+ OBJC_IVAR_$_EMLocalSearchInfo._hasKeywordResults
+ OBJC_IVAR_$_EMLocalSearchInfo._hasQueryEmbedding
+ OBJC_IVAR_$_EMLocalSearchInfo._queryStatus
+ OBJC_IVAR_$_EMLocalSearchInfo._rankingSignalsByObjectID
+ OBJC_IVAR_$_EMMailbox._accountLock
+ OBJC_IVAR_$_EMSearchableIndexQuery._embeddingBlock
+ OBJC_IVAR_$_EMSearchableIndexTopHitsQuery._embeddingHandler
+ _EMMessageListExtraInfoKeyLocalSearchInfo
+ _EMParsecInstantAnswersFlightArrivalActualTimeKey
+ _EMParsecInstantAnswersFlightArrivalGateKey
+ _EMParsecInstantAnswersFlightArrivalTerminalKey
+ _EMParsecInstantAnswersFlightCarrierWebsiteKey
+ _EMParsecInstantAnswersFlightDepartureActualTimeKey
+ _EMParsecInstantAnswersFlightDepartureGateKey
+ _EMParsecInstantAnswersFlightDepartureTerminalKey
+ _EMParsecInstantAnswersFlightDivertedAirportKey
+ _EMParsecInstantAnswersFlightStatusKey
+ _EMUserDefaultIncludeFakeInstantAnswer
+ _OBJC_CLASS_$_EMLocalSearchInfo
+ _OBJC_CLASS_$_SFButtonListCardSection
+ _OBJC_CLASS_$_SFCard
+ _OBJC_CLASS_$_SFCardSection
+ _OBJC_CLASS_$_SFCommandButtonItem
+ _OBJC_CLASS_$_SFMailRankingSignals
+ _OBJC_CLASS_$_SFManageReservationCommand
+ _OBJC_CLASS_$_SFViewEmailCommand
+ _OBJC_METACLASS_$_EMLocalSearchInfo
+ __111+[EMMessageListItemPredicates predicateForMessagesWithActiveFollowUpInAccountsOfMailboxes:mailboxTypeResolver:]_block_invoke.130
+ __203-[EMSearchableIndexTopHitsQuery initWithSearchString:filterQueries:bundleID:keyboardLanguage:updatedSuggestion:generateSuggestions:logDescription:resultLimit:suggestionLimit:customFlags:feedbackQueryID:]_block_invoke.102
+ __25-[EMFocusController init]_block_invoke.7
+ __32-[EMMessageList collapseThread:]_block_invoke.180
+ __32-[EMMessageList collapseThread:]_block_invoke.180.cold.1
+ __33-[EMDaemonInterface proxyCreator]_block_invoke.307
+ __33-[EMDaemonInterface proxyCreator]_block_invoke.307.cold.1
+ __33-[EMDaemonInterface proxyCreator]_block_invoke.312
+ __33-[EMDaemonInterface proxyCreator]_block_invoke_2.308
+ __38-[EMMessageRepository _vipsDidChange:]_block_invoke.652
+ __44-[EMDaemonInterface checkInMailAppEndpoint:]_block_invoke.377
+ __44-[EMDaemonInterface checkInMailAppEndpoint:]_block_invoke.377.cold.1
+ __44-[EMMessageRepository metadataForAddresses:]_block_invoke.572
+ __44-[EMMessageRepository metadataForAddresses:]_block_invoke.572.cold.1
+ __45-[EMDaemonInterface resetProtocolConnections]_block_invoke.369
+ __48-[EMMessageRepository _blockedSendersDidChange:]_block_invoke.643
+ __50-[EMDaemonInterface _connectionForProtocol:error:]_block_invoke.365
+ __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.198
+ __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.205
+ __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.205.cold.1
+ __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.209
+ __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke_2.199
+ __54-[EMMessageRepository persistentIDForMessageObjectID:]_block_invoke.629
+ __54-[EMMessageRepository persistentIDForMessageObjectID:]_block_invoke.629.cold.1
+ __55-[EMMessageRepository setUpURLCacheWithMemoryCapacity:]_block_invoke.586
+ __56-[EMMessageList queryMatchedChangedObjectIDs:extraInfo:]_block_invoke.244
+ __57-[EMSearchableIndexUserQuery initWithExpression:builder:]_block_invoke.507
+ __58-[EMMessageList _attemptToFinishRetryingPromisesByItemID:]_block_invoke.213
+ __58-[EMMessageRepository cachedMetadataJSONForKey:messageID:]_block_invoke.563
+ __59-[EMContentRepresentation setDistantContentRepresentation:]_block_invoke.166
+ __59-[EMDiagnosticInfoGatherer registerDiagnosticInfoProvider:]_block_invoke.183
+ __59-[EMMessageRepository _updateObserversForDeletedObjectIDs:]_block_invoke.556
+ __61-[EMContentRepresentation _distantLoaderBlockForContentItem:]_block_invoke.154
+ __62-[EMSearchableIndexTopHitsQuery _configureTopHitsSearchQuery:]_block_invoke.108
+ __62-[EMSearchableIndexTopHitsQuery _configureTopHitsSearchQuery:]_block_invoke.112
+ __65-[EMCachingContactStore _scheduleEmailAddressCachePopulationImpl]_block_invoke.cold.1
+ __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.193
+ __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.195
+ __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.199
+ __69-[EMMessageList queryMatchedOldestItemsUpdatedForMailboxesObjectIDs:]_block_invoke.252
+ __74-[EMMessageRepository requestRichLinkURLsForMessageIDs:completionHandler:]_block_invoke.542
+ __76-[EMMessageRepository requestAttachmentURLsForMessageIDs:completionHandler:]_block_invoke.538
+ __80-[EMMessageRepository _broadcastMessageListItemChangesToObservers:forObjectIDs:]_block_invoke.662
+ __82-[EMMessageRepository _removeItemsFromObservedItemsCacheIfNotObservedByObservers:]_block_invoke.522
+ __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.251
+ __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.254
+ __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.266
+ __96-[EMMessageRepository requestRepresentationForMessageWithID:options:delegate:completionHandler:]_block_invoke.534
+ __96-[EMMessageRepository requestRepresentationForMessageWithID:options:delegate:completionHandler:]_block_invoke.534.cold.1
+ __99+[EMMessageListChangeObserverHelper collection:notifyChangeObserversAboutChangedItemIDs:extraInfo:]_block_invoke.542
+ __OBJC_$_CATEGORY_CSSearchableItem_$_SFMailRankingSignals
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_CSSearchableItem_$_SFMailRankingSignals
+ __OBJC_$_CLASS_METHODS_EMLocalSearchInfo
+ __OBJC_$_CLASS_PROP_LIST_EMLocalSearchInfo
+ __OBJC_$_CLASS_PROP_LIST_EMParsecInstantAnswers
+ __OBJC_$_INSTANCE_METHODS_EMLocalSearchInfo
+ __OBJC_$_INSTANCE_VARIABLES_EMLocalSearchInfo
+ __OBJC_$_PROP_LIST_EMLocalSearchInfo
+ __OBJC_CLASS_PROTOCOLS_$_EMLocalSearchInfo
+ __OBJC_CLASS_RO_$_EMLocalSearchInfo
+ __OBJC_METACLASS_RO_$_EMLocalSearchInfo
+ ___50+[EMInternalPreferences registerForDefaultChanges]_block_invoke
+ ___54-[EMMessageList queryDidFailInitialLoadWithExtraInfo:]_block_invoke
+ ___54-[EMMessageList queryDidFailInitialLoadWithExtraInfo:]_block_invoke_2
+ ___56-[EMMessageList queryDidFinishInitialLoadWithExtraInfo:]_block_invoke
+ ___56-[EMMessageList queryDidFinishInitialLoadWithExtraInfo:]_block_invoke_2
+ ___57-[EMMessageRepository messageForSearchIndexerIdentifier:]_block_invoke
+ ___57-[EMSearchableIndexUserQuery initWithExpression:builder:]_block_invoke_2
+ ___65-[EMCachingContactStore _scheduleEmailAddressCachePopulationImpl]_block_invoke
+ ___67-[EMMessageRepository messageObjectIDsForSearchIndexerIdentifiers:]_block_invoke
+ ____ef_log_EMBlockedSenderManager_block_invoke
+ ___block_descriptor_40_ea8_32s_e28_"EFFuture"16?0"NSString"8l
+ ___block_descriptor_40_ea8_32s_e39_"<EFFuture>"16?0"EMMessageObjectID"8l
+ ___block_descriptor_40_ea8_32w_e16_v16?0"NSNull"8l
+ ___block_descriptor_40_ea8_32w_e27_v16?0"CSAttributedQuery"8l
+ ___block_descriptor_48_ea8_32bs40w_e27_v16?0"CSAttributedQuery"8l
+ ___block_descriptor_48_ea8_32s40r_e48_v32?0"EMObjectID"8"<EMMessageListItem>"16^B24l
+ ___block_descriptor_48_ea8_32s40s_e45_"CSSearchQuery"16?0"CSSearchQueryContext"8l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.126
+ __block_literal_global.133
+ __block_literal_global.153
+ __block_literal_global.175
+ __block_literal_global.183
+ __block_literal_global.196
+ __block_literal_global.201
+ __block_literal_global.272
+ __block_literal_global.364
+ __block_literal_global.371
+ __block_literal_global.521
+ __block_literal_global.558
+ __block_literal_global.575
+ __block_literal_global.646
+ __block_literal_global.654
+ __block_literal_global.658
+ __combinedMailboxScopeForMailboxScopesHelper_block_invoke.161
+ __combinedMailboxScopeForMailboxScopesHelper_block_invoke.168
+ __combinedMailboxScopeForMailboxScopesHelper_block_invoke_2.162
+ __combinedMailboxScopeForMailboxScopesHelper_block_invoke_2.169
+ __ef_log_EMBlockedSenderManager
+ __predicateFromCompoundPredicateWithChangeBlock_block_invoke.143
+ _ef_log_EMBlockedSenderManager.cold.1
+ _ef_log_EMBlockedSenderManager.log
+ _ef_log_EMBlockedSenderManager.onceToken
+ _objc_msgSend$_commonInitWithStore:options:emailAddressCache:cacheFuture:
+ _objc_msgSend$_commonInitWithStore:options:emailAddressCache:cacheFuture:scheduler:
+ _objc_msgSend$_dateComponentsForDate:inTimeZone:
+ _objc_msgSend$_daysSinceDate:
+ _objc_msgSend$_flightArrivalDateFromUpdatedFlightInformation:
+ _objc_msgSend$_flightDepartureDateFromUpdatedFlightInformation:
+ _objc_msgSend$_scheduleEmailAddressCachePopulationImpl
+ _objc_msgSend$_searchHasAttributedQuery:
+ _objc_msgSend$bodyCardSectionID
+ _objc_msgSend$buttonsCardSectionID
+ _objc_msgSend$cacheCanStartFuture
+ _objc_msgSend$calendarWithIdentifier:
+ _objc_msgSend$collectionDidFailInitialLoad:searchInfo:
+ _objc_msgSend$collectionDidFinishInitialLoad:searchInfo:
+ _objc_msgSend$contactExistsForEmailAddress:
+ _objc_msgSend$em_mailRankingSignals
+ _objc_msgSend$emailAddressCacheFinished
+ _objc_msgSend$embeddingBlock
+ _objc_msgSend$embeddingHandler
+ _objc_msgSend$flightArrivalDateComponentsFromUpdatedFlightInformation:arrivalTimeZone:
+ _objc_msgSend$flightDepartureDateComponentsFromUpdatedFlightInformation:departureTimeZone:
+ _objc_msgSend$flightURLFromUpdatedFlightInformation:
+ _objc_msgSend$gatherIndexingDiagnosticsWithRedaction:completionHandler:
+ _objc_msgSend$hasEmbeddingResults
+ _objc_msgSend$hasKeywordResults
+ _objc_msgSend$hasQueryEmbedding
+ _objc_msgSend$infoIsLive
+ _objc_msgSend$initWithFakeData
+ _objc_msgSend$initWithOptions:cacheFuture:
+ _objc_msgSend$initWithStore:options:cacheFuture:
+ _objc_msgSend$isUnsafeQuery
+ _objc_msgSend$messageObjectIDForSearchIndexerIdentifier:completionHandler:
+ _objc_msgSend$predicateForMessagesWithSearchResultType:
+ _objc_msgSend$queryDidFailInitialLoadWithExtraInfo:
+ _objc_msgSend$queryDidFinishInitialLoadWithExtraInfo:
+ _objc_msgSend$queryEmbedding
+ _objc_msgSend$rankingSignalsByObjectID
+ _objc_msgSend$setAttributedQueryHandler:
+ _objc_msgSend$setButtons:
+ _objc_msgSend$setCardSectionId:
+ _objc_msgSend$setCardSections:
+ _objc_msgSend$setCommand:
+ _objc_msgSend$setEmailAddressCacheFinished:
+ _objc_msgSend$setEmbeddingBlock:
+ _objc_msgSend$setUniqueId:
+ _objc_msgSend$updatedFlightInformationForInstantAnswer:
+ _objc_msgSend$wantsBlockedSenderManager
+ _s_bundleIdentifier
+ _scheduleEmailAddressCachePopulationImpl.cacheRequestCount
+ log.log.79
+ log.onceToken.80
+ registerForDefaultChanges.onceToken
- +[EMParsecInstantAnswers updatedFlightURLForInstantAnswer:]
- -[EMCachingContactStore _commonInitWithStore:options:emailAddressCache:]
- -[EMDiagnosticInfoGatherer gatherIndexingDiagnosticsWithCompletionHandler:]
- -[EMMessageRepository requestRichLinkMetadataForRichLinkID:messageID:completionHandler:]
- -[EMSearchableIndexTopHitsQueryResult getDaysSinceTheDate:]
- -[_EMMessageRepositoryQueryObserver observerDidFinishInitialLoad:]
- GCC_except_table102
- GCC_except_table176
- GCC_except_table179
- GCC_except_table183
- GCC_except_table186
- GCC_except_table188
- GCC_except_table199
- GCC_except_table212
- GCC_except_table213
- GCC_except_table217
- GCC_except_table222
- GCC_except_table223
- GCC_except_table227
- GCC_except_table234
- GCC_except_table235
- GCC_except_table239
- GCC_except_table240
- GCC_except_table245
- GCC_except_table246
- GCC_except_table252
- _EMUserDefaultAddedCommerceMailboxToFavorites
- __111+[EMMessageListItemPredicates predicateForMessagesWithActiveFollowUpInAccountsOfMailboxes:mailboxTypeResolver:]_block_invoke.133
- __203-[EMSearchableIndexTopHitsQuery initWithSearchString:filterQueries:bundleID:keyboardLanguage:updatedSuggestion:generateSuggestions:logDescription:resultLimit:suggestionLimit:customFlags:feedbackQueryID:]_block_invoke.112
- __25-[EMFocusController init]_block_invoke.9
- __32-[EMMessageList collapseThread:]_block_invoke.177
- __32-[EMMessageList collapseThread:]_block_invoke.177.cold.1
- __33-[EMDaemonInterface proxyCreator]_block_invoke.305
- __33-[EMDaemonInterface proxyCreator]_block_invoke.305.cold.1
- __33-[EMDaemonInterface proxyCreator]_block_invoke.310
- __33-[EMDaemonInterface proxyCreator]_block_invoke_2.306
- __38-[EMMessageRepository _vipsDidChange:]_block_invoke.643
- __44-[EMDaemonInterface checkInMailAppEndpoint:]_block_invoke.375
- __44-[EMDaemonInterface checkInMailAppEndpoint:]_block_invoke.375.cold.1
- __44-[EMMessageRepository metadataForAddresses:]_block_invoke.569
- __44-[EMMessageRepository metadataForAddresses:]_block_invoke.569.cold.1
- __45-[EMDaemonInterface resetProtocolConnections]_block_invoke.367
- __48-[EMMessageRepository _blockedSendersDidChange:]_block_invoke.634
- __50-[EMDaemonInterface _connectionForProtocol:error:]_block_invoke.363
- __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.195
- __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.202
- __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.202.cold.1
- __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke.206
- __54-[EMMessageList _availableMessageListItemsForItemIDs:]_block_invoke_2.196
- __54-[EMMessageRepository persistentIDForMessageObjectID:]_block_invoke.620
- __54-[EMMessageRepository persistentIDForMessageObjectID:]_block_invoke.620.cold.1
- __55-[EMMessageRepository setUpURLCacheWithMemoryCapacity:]_block_invoke.580
- __56-[EMMessageList queryMatchedChangedObjectIDs:extraInfo:]_block_invoke.241
- __58-[EMMessageList _attemptToFinishRetryingPromisesByItemID:]_block_invoke.210
- __58-[EMMessageRepository cachedMetadataJSONForKey:messageID:]_block_invoke.560
- __59-[EMContentRepresentation setDistantContentRepresentation:]_block_invoke.169
- __59-[EMDiagnosticInfoGatherer registerDiagnosticInfoProvider:]_block_invoke.182
- __59-[EMMessageRepository _updateObserversForDeletedObjectIDs:]_block_invoke.553
- __61-[EMCachingContactStore _scheduleEmailAddressCachePopulation]_block_invoke.cold.1
- __61-[EMContentRepresentation _distantLoaderBlockForContentItem:]_block_invoke.157
- __62-[EMSearchableIndexTopHitsQuery _configureTopHitsSearchQuery:]_block_invoke.118
- __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.192
- __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.194
- __68-[EMDiagnosticInfoGatherer provideDiagnosticsAt:options:completion:]_block_invoke.198
- __69-[EMMessageList queryMatchedOldestItemsUpdatedForMailboxesObjectIDs:]_block_invoke.249
- __74-[EMMessageRepository requestRichLinkURLsForMessageIDs:completionHandler:]_block_invoke.539
- __76-[EMMessageRepository requestAttachmentURLsForMessageIDs:completionHandler:]_block_invoke.535
- __80-[EMMessageRepository _broadcastMessageListItemChangesToObservers:forObjectIDs:]_block_invoke.653
- __82-[EMMessageRepository _removeItemsFromObservedItemsCacheIfNotObservedByObservers:]_block_invoke.513
- __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.242
- __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.245
- __86-[EMMessageRepository _messageListItemsForObjectIDs:observationIdentifier:checkCache:]_block_invoke.248
- __88-[EMMessageRepository requestRichLinkMetadataForRichLinkID:messageID:completionHandler:]_block_invoke.531
- __88-[EMMessageRepository requestRichLinkMetadataForRichLinkID:messageID:completionHandler:]_block_invoke.cold.1
- __96-[EMMessageRepository requestRepresentationForMessageWithID:options:delegate:completionHandler:]_block_invoke.525
- __96-[EMMessageRepository requestRepresentationForMessageWithID:options:delegate:completionHandler:]_block_invoke.525.cold.1
- __99+[EMMessageListChangeObserverHelper collection:notifyChangeObserversAboutChangedItemIDs:extraInfo:]_block_invoke.532
- ___43+[EMInternalPreferences preferenceEnabled:]_block_invoke
- ___88-[EMMessageRepository requestRichLinkMetadataForRichLinkID:messageID:completionHandler:]_block_invoke
- ___block_descriptor_56_ea8_32s40s48bs_e16_v16?0"NSData"8l
- ___block_descriptor_56_ea8_32s40s48bs_e17_v16?0"NSError"8l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.132
- __block_literal_global.139
- __block_literal_global.156
- __block_literal_global.181
- __block_literal_global.186
- __block_literal_global.199
- __block_literal_global.204
- __block_literal_global.263
- __block_literal_global.362
- __block_literal_global.369
- __block_literal_global.514
- __block_literal_global.555
- __block_literal_global.572
- __block_literal_global.637
- __block_literal_global.645
- __block_literal_global.649
- __combinedMailboxScopeForMailboxScopesHelper_block_invoke.164
- __combinedMailboxScopeForMailboxScopesHelper_block_invoke.171
- __combinedMailboxScopeForMailboxScopesHelper_block_invoke_2.165
- __combinedMailboxScopeForMailboxScopesHelper_block_invoke_2.172
- __predicateFromCompoundPredicateWithChangeBlock_block_invoke.146
- _objc_msgSend$_commonInitWithStore:options:emailAddressCache:
- _objc_msgSend$gatherIndexingDiagnosticsWithCompletionHandler:
- _objc_msgSend$getDaysSinceTheDate:
- _objc_msgSend$initWithStore:options:
- _objc_msgSend$predicateForUnfiredReadLaterMessagesInInbox
- _objc_msgSend$requestRichLinkMetadataForRichLinkID:messageID:completionHandler:
- _objc_msgSend$updatedFlightURLForInstantAnswer:
- _scheduleEmailAddressCachePopulation.cacheRequestCount
- log.log.88
- log.onceToken.89
- preferenceEnabled:.onceToken

```
