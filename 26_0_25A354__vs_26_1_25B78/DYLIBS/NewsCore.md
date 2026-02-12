## NewsCore

> `/System/Library/PrivateFrameworks/NewsCore.framework/Versions/A/NewsCore`

```diff

-5739.0.3.0.0
-  __TEXT.__text: 0x434c30
-  __TEXT.__auth_stubs: 0x3880
-  __TEXT.__objc_methlist: 0x33dcc
-  __TEXT.__const: 0xad88
+5762.0.0.0.0
+  __TEXT.__text: 0x439b14
+  __TEXT.__auth_stubs: 0x37e0
+  __TEXT.__objc_methlist: 0x33fac
+  __TEXT.__const: 0xba28
   __TEXT.__swift5_typeref: 0x391c
   __TEXT.__constg_swiftt: 0x2bf0
   __TEXT.__swift5_reflstr: 0x1e16

   __TEXT.__swift5_capture: 0xd08
   __TEXT.__swift_as_entry: 0x294
   __TEXT.__swift_as_ret: 0x304
-  __TEXT.__cstring: 0x578b9
+  __TEXT.__cstring: 0x57945
   __TEXT.__swift5_builtin: 0x140
   __TEXT.__swift5_protos: 0x64
-  __TEXT.__oslogstring: 0x173be
+  __TEXT.__oslogstring: 0x177e3
   __TEXT.__swift5_assocty: 0x3a8
   __TEXT.__swift5_mpenum: 0x4c
-  __TEXT.__gcc_except_tab: 0x5628
+  __TEXT.__gcc_except_tab: 0x560c
   __TEXT.__dlopen_cstrs: 0x11c
   __TEXT.__ustring: 0x27a
-  __TEXT.__unwind_info: 0xe330
-  __TEXT.__eh_frame: 0x91c0
-  __TEXT.__objc_classname: 0x7642
-  __TEXT.__objc_methname: 0x850f1
-  __TEXT.__objc_methtype: 0xc56c
-  __TEXT.__objc_stubs: 0x35020
+  __TEXT.__unwind_info: 0xe360
+  __TEXT.__eh_frame: 0x9114
+  __TEXT.__objc_classname: 0x7645
+  __TEXT.__objc_methname: 0x854a7
+  __TEXT.__objc_methtype: 0xc59a
+  __TEXT.__objc_stubs: 0x352c0
   __DATA_CONST.__got: 0x2af0
-  __DATA_CONST.__const: 0x6d10
+  __DATA_CONST.__const: 0x6d68
   __DATA_CONST.__objc_classlist: 0x1c80
   __DATA_CONST.__objc_catlist: 0x2b0
   __DATA_CONST.__objc_protolist: 0x8c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x144f0
+  __DATA_CONST.__objc_selrefs: 0x14598
   __DATA_CONST.__objc_protorefs: 0x208
   __DATA_CONST.__objc_superrefs: 0x15a0
   __DATA_CONST.__objc_arraydata: 0x1d48
-  __AUTH_CONST.__auth_got: 0x1c58
-  __AUTH_CONST.__auth_ptr: 0xbe8
-  __AUTH_CONST.__const: 0x17600
-  __AUTH_CONST.__cfstring: 0x30aa0
-  __AUTH_CONST.__objc_const: 0x76be0
+  __AUTH_CONST.__auth_got: 0x1c08
+  __AUTH_CONST.__auth_ptr: 0xbe0
+  __AUTH_CONST.__const: 0x17710
+  __AUTH_CONST.__cfstring: 0x30cc0
+  __AUTH_CONST.__objc_const: 0x76d50
   __AUTH_CONST.__objc_arrayobj: 0x540
   __AUTH_CONST.__objc_intobj: 0x13c8
   __AUTH_CONST.__objc_dictobj: 0xbe0
   __AUTH_CONST.__objc_doubleobj: 0x120
-  __AUTH.__objc_data: 0x4088
+  __AUTH.__objc_data: 0x3fe8
   __AUTH.__data: 0x488
-  __DATA.__objc_ivar: 0x4444
-  __DATA.__data: 0x64c8
-  __DATA.__bss: 0xa298
+  __DATA.__objc_ivar: 0x4448
+  __DATA.__data: 0x6bb8
+  __DATA.__bss: 0xa278
   __DATA.__common: 0xa8
   __DATA_DIRTY.__objc_ivar: 0xf08
-  __DATA_DIRTY.__objc_data: 0xdd10
-  __DATA_DIRTY.__data: 0x2640
+  __DATA_DIRTY.__objc_data: 0xddb0
+  __DATA_DIRTY.__data: 0x1f70
   __DATA_DIRTY.__common: 0x3a8
   __DATA_DIRTY.__bss: 0x71f8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 77BF0973-18C2-3AAC-9780-1EAFB3195705
-  Functions: 23943
-  Symbols:   46080
+  UUID: 8993B495-A595-3C5A-9E26-8F3F08F16513
+  Functions: 23990
+  Symbols:   46149
   CStrings:  0
 
Symbols:
+ -[FCAppleAccount localizedContentStoreFrontID]
+ -[FCAppleAccount supportedLocalizedContentStoreFrontID]
+ -[FCCKOrderFeedQueryOperation _responseForRequest:feedItemAndArticleRecords:allFeedItemAndArticleRecords:wasDropped:reachedMinOrder:reachedEnd:nextOrder:]
+ -[FCCKTestContentDatabase countOfOperationsHandled]
+ -[FCCKTestContentDatabase populateWithLargeTestFeeds]
+ -[FCCacheCoordinator _flushKeys:]
+ -[FCCacheCoordinator pruneToMaxCount:]
+ -[FCFDBConnection _queryToSelectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:]
+ -[FCFDBConnection _queryToSelectFeedItemIDsWithFeedLookupIDs:feedRange:feature:totalMaxCount:]
+ -[FCFDBConnection _queryWhereClauseForFeedLookupIDs:feedRange:feature:]
+ -[FCFDBConnection selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:]
+ -[FCFeedDatabaseLookup cachedOnly]
+ -[FCFeedDatabaseLookup feedID]
+ -[FCFeedDatabaseLookup feedRange]
+ -[FCFeedDatabaseLookup hasMaxCount]
+ -[FCFeedDatabaseLookup maxCount]
+ -[FCFeedDatabaseLookup requiredFeature]
+ -[FCFeedDatabaseLookup setCachedOnly:]
+ -[FCFeedDatabaseLookup setFeedID:]
+ -[FCFeedDatabaseLookup setFeedRange:]
+ -[FCFeedDatabaseLookup setMaxCount:]
+ -[FCFeedDatabaseLookup setRequiredFeature:]
+ -[FCFeedDatabaseLookupResult ckFromCursor]
+ -[FCFeedDatabaseLookupResult ckFromOrder]
+ -[FCFeedDatabaseLookupResult ckToOrder]
+ -[FCFeedDatabaseLookupResult exhaustedRange]
+ -[FCFeedDatabaseLookupResult feedItems]
+ -[FCFeedDatabaseLookupResult feedRange]
+ -[FCFeedDatabaseLookupResult insertionToken]
+ -[FCFeedDatabaseLookupResult setCkFromCursor:]
+ -[FCFeedDatabaseLookupResult setCkFromOrder:]
+ -[FCFeedDatabaseLookupResult setCkToOrder:]
+ -[FCFeedDatabaseLookupResult setExhaustedRange:]
+ -[FCFeedDatabaseLookupResult setFeedItems:]
+ -[FCFeedDatabaseLookupResult setFeedRange:]
+ -[FCFeedRequest hasMaxCount]
+ -[FCTagMetadata isPublic]
+ OBJC_IVAR_$_FCCKTestContentDatabase._countOfOperationsHandled
+ _FCFeedTransformationItemIsRecipe
+ _FCIsWidgetDebugInspectionEnabled
+ _FCPersonalizationVerboseDebugInspectionKey
+ _FCStringFromArticleContentType
+ _FCURLForWidgetDebugLogs
+ _FCWidgetBundlePaidFeedDisabledSharedPreferenceKey
+ _FCWidgetBundlePaidMultiplierDisabledSharedPreferenceKey
+ _FCWidgetDebugInspectionEnabledSharedPreferenceKey
+ _FCWidgetForYouBestOfEnabledSharedPreferenceKey
+ _FCWidgetForYouTopicDiversificationDisabledSharedPreferenceKey
+ _FCWidgetForYouVisibilitySharedPreferenceKey
+ _OBJC_$_PROP_LIST_FCAppleAccount.299
+ __131+[FCFeedRequestOperation(Streaming) streamFeedItemsWithContext:feedRequests:feedItemHandler:networkEventHandler:completionHandler:]_block_invoke.288
+ __131+[FCFeedRequestOperation(Streaming) streamFeedItemsWithContext:feedRequests:feedItemHandler:networkEventHandler:completionHandler:]_block_invoke_2.289
+ __167+[FCForYouQueryUtilities feedRequestsForTags:tagBinProvider:hiddenFeedIDs:purchasedTagIDs:bundleSubscriptionProvider:configuration:maxCount:feedRange:sidecar:options:]_block_invoke.71
+ __189+[FCPersonalizationUtilities diversifyItems:withPreselectedItems:limit:similarityStartExpectation:similarityEndExpectation:publisherDiversificationSlope:publisherDiversificationYIntercept:]_block_invoke.40
+ __189+[FCPersonalizationUtilities diversifyItems:withPreselectedItems:limit:similarityStartExpectation:similarityEndExpectation:publisherDiversificationSlope:publisherDiversificationYIntercept:]_block_invoke.41
+ __36-[FCFDBStorage _pruneFeedsIfNeeded:]_block_invoke.60
+ __38-[FCCacheCoordinator pruneToMaxCount:]_block_invoke.32
+ __38-[FCCacheCoordinator pruneToMaxCount:]_block_invoke_2.33
+ __42-[FCFeedRequestOperation performOperation]_block_invoke.39
+ __42-[FCFeedRequestOperation performOperation]_block_invoke.43
+ __53-[FCFeedDatabase _feedItemsForLookups:withFeedsByID:]_block_invoke.77
+ __55-[FCFeedRequestOperation operationWillFinishWithError:]_block_invoke.58
+ __56-[FCFeedDatabase performDatabaseLookups:boundedByCount:]_block_invoke.19
+ __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke.40
+ __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke_2.41
+ __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke_3.42
+ __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.75
+ __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.76
+ __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.77
+ __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.81
+ __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke_2.82
+ __67-[FCFDBConnection insertFeatureIndexesForFeedItems:knownFeedsByID:]_block_invoke.58
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.53
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.61
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.67
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.71
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.81
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.85
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke_2.72
+ __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke_2.84
+ __75-[FCCKTestFeedQueryEndpoint handleQueryOperation:withRecords:droppedFeeds:]_block_invoke.182
+ __75-[FCCKTestFeedQueryEndpoint handleQueryOperation:withRecords:droppedFeeds:]_block_invoke.189
+ __76-[FCFeedRequestOperation _gatherAllOrderFeedResponsesWithCompletionHandler:]_block_invoke.101
+ __76-[FCFeedRequestOperation _gatherAllOrderFeedResponsesWithCompletionHandler:]_block_invoke.99
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke.102
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke.88
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke.95
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_2.101
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_2.103
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_2.96
+ __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_3.97
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.34
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.39
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.44
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.49
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke_2.40
+ __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke_2.46
+ __OBJC_$_PROP_LIST_FCFeedDatabaseLookup
+ __OBJC_$_PROP_LIST_FCFeedDatabaseLookupResult
+ ___109-[FCFDBConnection selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:]_block_invoke
+ ___117-[FCFDBConnection _queryToSelectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:]_block_invoke
+ ___131+[FCFeedRequestOperation(Streaming) streamFeedItemsWithContext:feedRequests:feedItemHandler:networkEventHandler:completionHandler:]_block_invoke_3
+ ___38-[FCCacheCoordinator pruneToMaxCount:]_block_invoke
+ ___38-[FCCacheCoordinator pruneToMaxCount:]_block_invoke_2
+ ___38-[FCCacheCoordinator pruneToMaxCount:]_block_invoke_3
+ ___56-[FCFeedDatabase performDatabaseLookups:boundedByCount:]_block_invoke_3
+ ___71-[FCFDBConnection _queryWhereClauseForFeedLookupIDs:feedRange:feature:]_block_invoke
+ ___74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithSeedArticleIDs:]_block_invoke
+ ___block_descriptor_32_e43_"<NSCopying>"16?0"FCFeedDatabaseLookup"8l
+ ___block_descriptor_48_e8_32r40r_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_64_e8_32s40s48s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_80_e8_32s40s48bs56bs64bs_e17_v16?0"NSError"8l
+ ___block_descriptor_80_e8_32s40s48bs56bs64bs_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64s_e15_"NSString"8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64s_e5_B8?0l
+ ___copy_helper_block_e8_32s40s48b56b64b
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.264
+ __block_literal_global.285
+ __block_literal_global.2891
+ __block_literal_global.2902
+ __block_literal_global.2907
+ __block_literal_global.2912
+ __block_literal_global.2917
+ __block_literal_global.54
+ __block_literal_global.565
+ __block_literal_global.90
+ _objc_msgSend$_queryToSelectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:
+ _objc_msgSend$_queryToSelectFeedItemIDsWithFeedLookupIDs:feedRange:feature:totalMaxCount:
+ _objc_msgSend$_queryWhereClauseForFeedLookupIDs:feedRange:feature:
+ _objc_msgSend$_responseForRequest:feedItemAndArticleRecords:allFeedItemAndArticleRecords:wasDropped:reachedMinOrder:reachedEnd:nextOrder:
+ _objc_msgSend$ckFromOrder
+ _objc_msgSend$ckToOrder
+ _objc_msgSend$enumerateRangesMissingFromLookups:visitor:
+ _objc_msgSend$exhaustedRange
+ _objc_msgSend$fc_isUnknownItemError
+ _objc_msgSend$fc_setByUnioningSet:
+ _objc_msgSend$hasMaxCount
+ _objc_msgSend$insertionToken
+ _objc_msgSend$localizedContentStoreFrontID
+ _objc_msgSend$performDatabaseLookups:
+ _objc_msgSend$performDatabaseLookups:boundedByCount:
+ _objc_msgSend$saveFeedItems:feedIDs:extentByFeedID:requestRangeByFeedID:
+ _objc_msgSend$saveFeedItems:forFeedID:insertionToken:requestDate:reachedToOrder:extent:reachedEnd:
+ _objc_msgSend$selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCountByFeedLookupID:totalMaxCount:
+ _objc_msgSend$setCkFromOrder:
+ _objc_msgSend$setCkToOrder:
+ _objc_msgSend$setExhaustedRange:
+ _objc_msgSend$setInsertionToken:
+ _objc_msgSend$streamFeedItemsWithContext:feedRequests:feedItemHandler:networkEventHandler:completionHandler:
+ _objc_msgSend$supportedContentLanguage
+ _objc_msgSend$supportedLocalizedContentStoreFrontID
- -[FCFDBConnection selectAllFeedItemIDsWithFeedLookupIDs:feedRange:]
- -[FCFDBConnection selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCount:]
- -[FCPurchase isFreeTrialEligible]
- -[NTPBFeedItem(FCFeedItem) publisherArticleVersion]
- _FCPersonalizationEnableXavierClusteringKey
- _FCPersonalizationEnableXavierKey
- _OBJC_$_PROP_LIST_FCAppleAccount.295
- _OUTLINED_FUNCTION_0
- _OUTLINED_FUNCTION_1
- __167+[FCForYouQueryUtilities feedRequestsForTags:tagBinProvider:hiddenFeedIDs:purchasedTagIDs:bundleSubscriptionProvider:configuration:maxCount:feedRange:sidecar:options:]_block_invoke.72
- __189+[FCPersonalizationUtilities diversifyItems:withPreselectedItems:limit:similarityStartExpectation:similarityEndExpectation:publisherDiversificationSlope:publisherDiversificationYIntercept:]_block_invoke.36
- __189+[FCPersonalizationUtilities diversifyItems:withPreselectedItems:limit:similarityStartExpectation:similarityEndExpectation:publisherDiversificationSlope:publisherDiversificationYIntercept:]_block_invoke.37
- __36-[FCFDBStorage _pruneFeedsIfNeeded:]_block_invoke.59
- __42-[FCFeedRequestOperation performOperation]_block_invoke.42
- __42-[FCFeedRequestOperation performOperation]_block_invoke.46
- __53-[FCFeedDatabase _feedItemsForLookups:withFeedsByID:]_block_invoke.74
- __55-[FCFeedRequestOperation operationWillFinishWithError:]_block_invoke.61
- __56-[FCFeedDatabase performDatabaseLookups:boundedByCount:]_block_invoke.16
- __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke.32
- __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke_2.33
- __57-[FCCacheCoordinator operationThrottlerPerformOperation:]_block_invoke_3.34
- __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.78
- __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.79
- __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.80
- __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke.84
- __65-[FCFeedRequestOperation _finishPrewarmingWithCompletionHandler:]_block_invoke_2.85
- __67-[FCFDBConnection insertFeatureIndexesForFeedItems:knownFeedsByID:]_block_invoke.72
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.60
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.66
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.70
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.80
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke.84
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke_2.71
- __74-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDs:]_block_invoke_2.83
- __75-[FCCKTestFeedQueryEndpoint handleQueryOperation:withRecords:droppedFeeds:]_block_invoke.169
- __75-[FCCKTestFeedQueryEndpoint handleQueryOperation:withRecords:droppedFeeds:]_block_invoke.176
- __76-[FCFeedRequestOperation _gatherAllOrderFeedResponsesWithCompletionHandler:]_block_invoke.102
- __76-[FCFeedRequestOperation _gatherAllOrderFeedResponsesWithCompletionHandler:]_block_invoke.104
- __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke.93
- __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_2.94
- __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_2.99
- __81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_3.95
- __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.35
- __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.40
- __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke.48
- __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke_2.36
- __83-[FCFDBStorage feedItemsForFeedIDs:feedRange:feature:maxCountByFeed:totalMaxCount:]_block_invoke_2.42
- ___67-[FCFDBConnection selectAllFeedItemIDsWithFeedLookupIDs:feedRange:]_block_invoke
- ___81-[FCFDBConnection selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCount:]_block_invoke
- ___81-[FCPeopleAlsoReadArticlesOperation _continueOperationWithArticleListIDsNoCache:]_block_invoke_4
- ___block_descriptor_72_e8_32s40s48s_e5_B8?0l
- ___isPlatformVersionAtLeast
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __availability_version_check
- __block_literal_global.252
- __block_literal_global.2888
- __block_literal_global.2899
- __block_literal_global.290
- __block_literal_global.2904
- __block_literal_global.2909
- __block_literal_global.2914
- __block_literal_global.550
- __block_literal_global.74
- __block_literal_global.97
- __initializeAvailabilityCheck
- __isPlatformVersionAtLeast.cold.1
- __isPlatformVersionAtLeast.cold.2
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_NewsCore
- _compatibilityInitializeAvailabilityCheck
- _dispatch_once_f
- _dlsym
- _fclose
- _fopen
- _fread
- _fseek
- _ftell
- _initializeAvailabilityCheck
- _objc_msgSend$introductoryOffer
- _objc_msgSend$offerType
- _objc_msgSend$selectFeedItemIDsWithFeedLookupIDs:feedRange:feature:maxCount:
- _objc_msgSend$unsignedLongValue
- _rewind
- _sscanf

```
