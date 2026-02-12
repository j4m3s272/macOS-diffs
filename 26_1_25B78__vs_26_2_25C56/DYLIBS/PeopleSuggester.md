## PeopleSuggester

> `/System/Library/PrivateFrameworks/PeopleSuggester.framework/Versions/A/PeopleSuggester`

```diff

-1924.7.0.0.0
-  __TEXT.__text: 0xf661c
+1924.9.0.0.0
+  __TEXT.__text: 0xf8aa8
   __TEXT.__auth_stubs: 0xd30
-  __TEXT.__objc_methlist: 0x962c
+  __TEXT.__objc_methlist: 0x9764
   __TEXT.__const: 0x8b8
-  __TEXT.__gcc_except_tab: 0x29c4
-  __TEXT.__cstring: 0xa711
-  __TEXT.__oslogstring: 0xac45
+  __TEXT.__gcc_except_tab: 0x2a10
+  __TEXT.__cstring: 0xb134
+  __TEXT.__oslogstring: 0xad69
   __TEXT.__dlopen_cstrs: 0x14e8
-  __TEXT.__unwind_info: 0x2900
+  __TEXT.__unwind_info: 0x2920
   __TEXT.__eh_frame: 0x50
-  __TEXT.__objc_classname: 0x10d4
-  __TEXT.__objc_methname: 0x205c1
-  __TEXT.__objc_methtype: 0x2631
-  __TEXT.__objc_stubs: 0x118e0
-  __DATA_CONST.__got: 0x7d8
-  __DATA_CONST.__const: 0x16d0
-  __DATA_CONST.__objc_classlist: 0x4a0
+  __TEXT.__objc_classname: 0x10f3
+  __TEXT.__objc_methname: 0x20961
+  __TEXT.__objc_methtype: 0x2653
+  __TEXT.__objc_stubs: 0x11bc0
+  __DATA_CONST.__got: 0x7f0
+  __DATA_CONST.__const: 0x16b0
+  __DATA_CONST.__objc_classlist: 0x4a8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5fc0
-  __DATA_CONST.__objc_superrefs: 0x370
+  __DATA_CONST.__objc_selrefs: 0x6078
+  __DATA_CONST.__objc_superrefs: 0x378
   __DATA_CONST.__objc_arraydata: 0xc80
   __AUTH_CONST.__auth_got: 0x6a8
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x3900
-  __AUTH_CONST.__cfstring: 0xaec0
-  __AUTH_CONST.__objc_const: 0x12800
-  __AUTH_CONST.__objc_intobj: 0x10f8
+  __AUTH_CONST.__auth_ptr: 0x18
+  __AUTH_CONST.__const: 0x38f0
+  __AUTH_CONST.__cfstring: 0xb320
+  __AUTH_CONST.__objc_const: 0x12a30
+  __AUTH_CONST.__objc_intobj: 0x10c8
   __AUTH_CONST.__objc_arrayobj: 0x7e0
   __AUTH_CONST.__objc_doubleobj: 0xb0
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x780
-  __DATA.__objc_ivar: 0xd10
+  __AUTH.__objc_data: 0x7d0
+  __DATA.__objc_ivar: 0xd34
   __DATA.__data: 0x3c8
   __DATA.__bss: 0x5d8
   __DATA_DIRTY.__objc_data: 0x26c0
   __DATA_DIRTY.__bss: 0x7d0
+  - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
+  - /System/Library/PrivateFrameworks/BiomeStreams.framework/Versions/A/BiomeStreams
   - /System/Library/PrivateFrameworks/CascadeSets.framework/Versions/A/CascadeSets
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreDuet.framework/Versions/A/CoreDuet

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 251A63F6-AADF-34AF-8F9D-F7FB85E4F58B
-  Functions: 4438
-  Symbols:   10703
+  UUID: BDC842FA-2635-30C4-BA93-C4699786A9A5
+  Functions: 4465
+  Symbols:   10770
   CStrings:  0
 
Symbols:
+ +[_PSBackgroundProcessingMetrics sendAnalyticsEvent:]
+ -[_PSBackgroundProcessingMetrics analyticsPayload]
+ -[_PSBackgroundProcessingMetrics fetchedInteractionCount]
+ -[_PSBackgroundProcessingMetrics init]
+ -[_PSBackgroundProcessingMetrics processedInteractionCount]
+ -[_PSBackgroundProcessingMetrics processingTime]
+ -[_PSBackgroundProcessingMetrics setFetchedInteractionCount:]
+ -[_PSBackgroundProcessingMetrics setProcessedInteractionCount:]
+ -[_PSBackgroundProcessingMetrics setProcessingTime:]
+ -[_PSBackgroundProcessingMetrics setStatus:]
+ -[_PSBackgroundProcessingMetrics setUpdatedInteractionCount:]
+ -[_PSBackgroundProcessingMetrics status]
+ -[_PSBackgroundProcessingMetrics updatedInteractionCount]
+ -[_PSBackgroundProcessingTask handleRepeatingTask:].cold.6
+ -[_PSContactHandleFeatureProvider _interactionFeaturesForHandle:].cold.1
+ -[_PSContactHandleFeatureProvider _interactionFeaturesForHandle:].cold.2
+ -[_PSEnsembleModel canonicalIdentifierForSuggestion:]
+ -[_PSEnsembleModel engineStatsMapFromAllSuggestions:]
+ -[_PSEnsembleModel enrichSuggestions:withStatsMap:]
+ -[_PSEnsembleModel statsDictionaryForSuggestions:withStatsMap:]
+ -[_PSHeuristics updateSuggestionProxies:withReasonType:andReason:]
+ -[_PSPredictionContext madTimeOut]
+ -[_PSPredictionContext setMadTimeOut:]
+ -[_PSSuggestion reasonTypeList]
+ -[_PSSuggestion setReasonTypeList:]
+ -[_PSSuggestionProxy setReason:]
+ -[_PSSuggestionProxy setReasonType:]
+ GCC_except_table101
+ GCC_except_table159
+ GCC_except_table168
+ GCC_except_table173
+ GCC_except_table291
+ GCC_except_table43
+ GCC_except_table52
+ GCC_except_table79
+ GCC_except_table80
+ GCC_except_table85
+ GCC_except_table95
+ GCC_except_table97
+ OBJC_IVAR_$__PSBackgroundProcessingMetrics._fetchedInteractionCount
+ OBJC_IVAR_$__PSBackgroundProcessingMetrics._processedInteractionCount
+ OBJC_IVAR_$__PSBackgroundProcessingMetrics._processingTime
+ OBJC_IVAR_$__PSBackgroundProcessingMetrics._status
+ OBJC_IVAR_$__PSBackgroundProcessingMetrics._updatedInteractionCount
+ OBJC_IVAR_$__PSBackgroundProcessingTask._metrics
+ OBJC_IVAR_$__PSPredictionContext._madTimeOut
+ OBJC_IVAR_$__PSSuggesterCache._learningDisabledBundleIDsForCachedSuggestions
+ OBJC_IVAR_$__PSSuggestion._reasonTypeList
+ _OBJC_CLASS_$_BMSQLDatabase
+ _OBJC_CLASS_$_NSEntityDescription
+ _OBJC_CLASS_$__PSBackgroundProcessingMetrics
+ _OBJC_METACLASS_$__PSBackgroundProcessingMetrics
+ __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.871
+ __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.872
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.200
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.202
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.205
+ __120-[_PSEnsembleModel rankedGlobalSuggestionsWithPredictionContext:contactsOnly:maxSuggestions:excludeBackfillSuggestions:]_block_invoke.768
+ __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.677
+ __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.677.cold.1
+ __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.147
+ __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.151
+ __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.126
+ __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.126.cold.1
+ __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.129
+ __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.132
+ __151-[_PSContactSuggester contactSuggestionsWithMaxSuggestions:interactionDomains:referenceDate:appleUsersOnly:includeGroups:excludeContactsByIdentifiers:]_block_invoke.153
+ __50-[_PSEnsembleModel candidatesForShareSheetRanking]_block_invoke.800
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.848
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.858
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.858.cold.1
+ __51-[_PSBackgroundProcessingTask handleRepeatingTask:]_block_invoke.102
+ __54+[_PSContactSuggester contactPriorSuggestionsForText:]_block_invoke.213
+ __54+[_PSContactSuggester contactPriorSuggestionsForText:]_block_invoke.220
+ __58-[_PSContactSuggester contactPriorsForContactIdentifiers:]_block_invoke.202
+ __58-[_PSContactSuggester contactPriorsForContactIdentifiers:]_block_invoke.207
+ __68-[_PSEnsembleModel predictWithMapsPredictionContext:maxSuggestions:]_block_invoke.737
+ __69-[_PSContactSuggester iMessageDomainIdentifiersForDomainIdentifiers:]_block_invoke.77
+ __69-[_PSContactSuggester iMessageDomainIdentifiersForDomainIdentifiers:]_block_invoke.80
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.382
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.384
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.389
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.392
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.407
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.413
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.419
+ __80+[_PSContactSuggester _cascadeContentForPriorsArchive:cascadeContactEnumerator:]_block_invoke.232
+ __82-[_PSEnsembleModel addExtraInformationWithSuggestions:modelSuggestionProxiesDict:]_block_invoke.583
+ __90+[_PSContactSuggester _filteredContactDictionaryFromCascadeContent:forContactIdentifiers:]_block_invoke.194
+ __91-[_PSContactSuggester contactSuggestionsWithMaxSuggestions:excludeContactsWithIdentifiers:]_block_invoke.87
+ __91-[_PSEnsembleModel _conversationIdForFirstInteractionAfterSharingStartDate:targetBundleId:]_block_invoke.919
+ __CDAllLearningDisabledBundleIDs
+ __OBJC_$_CLASS_METHODS__PSBackgroundProcessingMetrics
+ __OBJC_$_INSTANCE_METHODS__PSBackgroundProcessingMetrics
+ __OBJC_$_INSTANCE_VARIABLES__PSBackgroundProcessingMetrics
+ __OBJC_$_PROP_LIST__PSBackgroundProcessingMetrics
+ __OBJC_CLASS_RO_$__PSBackgroundProcessingMetrics
+ __OBJC_METACLASS_RO_$__PSBackgroundProcessingMetrics
+ ___63-[_PSEnsembleModel statsDictionaryForSuggestions:withStatsMap:]_block_invoke
+ ___69-[_PSContactSuggester iMessageDomainIdentifiersForDomainIdentifiers:]_block_invoke_2
+ ___block_descriptor_32_e18_q16?0"NSString"8l
+ ___block_descriptor_40_e8_32bs_e39_"NSMutableSet"24?0"NSMutableSet"816l
+ ___block_descriptor_40_e8_32r_e25_B16?0"NSManagedObject"8l
+ ___block_descriptor_48_e8_32s40bs_e8_B16?08l
+ ___block_descriptor_56_e8_32s40s48s_e30_v32?0"_PSSuggestion"8Q16^B24l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e25_v32?0"NSString"8Q16^B24l
+ __block_literal_global.105
+ __block_literal_global.120
+ __block_literal_global.137
+ __block_literal_global.156
+ __block_literal_global.170
+ __block_literal_global.223
+ __block_literal_global.235
+ __block_literal_global.244
+ __block_literal_global.246
+ __block_literal_global.269
+ __block_literal_global.387
+ __block_literal_global.391
+ __block_literal_global.394
+ __block_literal_global.410
+ __block_literal_global.416
+ __block_literal_global.418
+ __block_literal_global.421
+ __block_literal_global.521
+ __block_literal_global.566
+ __block_literal_global.601
+ __block_literal_global.667
+ __block_literal_global.780
+ __block_literal_global.783
+ __block_literal_global.786
+ __block_literal_global.789
+ __block_literal_global.85
+ __block_literal_global.851
+ _objc_msgSend$analyticsPayload
+ _objc_msgSend$canonicalIdentifierForSuggestion:
+ _objc_msgSend$engineStatsMapFromAllSuggestions:
+ _objc_msgSend$enrichSuggestions:withStatsMap:
+ _objc_msgSend$executeQuery:
+ _objc_msgSend$featureNames
+ _objc_msgSend$fetchedInteractionCount
+ _objc_msgSend$getCachedSuggestions
+ _objc_msgSend$hasChanges
+ _objc_msgSend$insertNewObjectForEntityForName:inManagedObjectContext:
+ _objc_msgSend$madTimeOut
+ _objc_msgSend$managedObjectContext
+ _objc_msgSend$mutableSetValueForKey:
+ _objc_msgSend$next
+ _objc_msgSend$processedInteractionCount
+ _objc_msgSend$processingTime
+ _objc_msgSend$row
+ _objc_msgSend$sendAnalyticsEvent:
+ _objc_msgSend$setFetchedInteractionCount:
+ _objc_msgSend$setMadTimeOut:
+ _objc_msgSend$setProcessedInteractionCount:
+ _objc_msgSend$setProcessingTime:
+ _objc_msgSend$setStatus:
+ _objc_msgSend$setUpdatedInteractionCount:
+ _objc_msgSend$sortUsingSelector:
+ _objc_msgSend$statsDictionaryForSuggestions:withStatsMap:
+ _objc_msgSend$stringByReplacingOccurrencesOfString:withString:options:range:
+ _objc_msgSend$updateSuggestionProxies:withReasonType:andReason:
+ _objc_msgSend$updatedInteractionCount
- GCC_except_table152
- GCC_except_table161
- GCC_except_table166
- GCC_except_table25
- GCC_except_table284
- GCC_except_table41
- GCC_except_table51
- GCC_except_table55
- GCC_except_table67
- GCC_except_table69
- GCC_except_table73
- GCC_except_table87
- GCC_except_table90
- GCC_except_table91
- __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.827
- __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.836
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.164
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.166
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.169
- __120-[_PSEnsembleModel rankedGlobalSuggestionsWithPredictionContext:contactsOnly:maxSuggestions:excludeBackfillSuggestions:]_block_invoke.727
- __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.634
- __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.634.cold.1
- __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.128
- __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.132
- __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.116
- __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.121.cold.1
- __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.124
- __150-[_PSContactSuggester gameCenterSuggestionsWithMaxSuggestions:interactionDomains:appleUsersOnly:includeGroupSuggestions:excludeContactsByIdentifiers:]_block_invoke.127
- __151-[_PSContactSuggester contactSuggestionsWithMaxSuggestions:interactionDomains:referenceDate:appleUsersOnly:includeGroups:excludeContactsByIdentifiers:]_block_invoke.148
- __50-[_PSEnsembleModel candidatesForShareSheetRanking]_block_invoke.762
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.810
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.820
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.820.cold.1
- __51-[_PSBackgroundProcessingTask handleRepeatingTask:]_block_invoke.40
- __54+[_PSContactSuggester contactPriorSuggestionsForText:]_block_invoke.209
- __54+[_PSContactSuggester contactPriorSuggestionsForText:]_block_invoke.216
- __58-[_PSContactSuggester contactPriorsForContactIdentifiers:]_block_invoke.198
- __58-[_PSContactSuggester contactPriorsForContactIdentifiers:]_block_invoke.203
- __65-[_PSContactHandleFeatureProvider _interactionFeaturesForHandle:]_block_invoke.42
- __68-[_PSEnsembleModel predictWithMapsPredictionContext:maxSuggestions:]_block_invoke.696
- __69-[_PSContactSuggester iMessageDomainIdentifiersForDomainIdentifiers:]_block_invoke.70
- __69-[_PSContactSuggester iMessageDomainIdentifiersForDomainIdentifiers:]_block_invoke.73
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.373
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.375
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.380
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.383
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.398
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.404
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.410
- __80+[_PSContactSuggester _cascadeContentForPriorsArchive:cascadeContactEnumerator:]_block_invoke.228
- __82-[_PSEnsembleModel addExtraInformationWithSuggestions:modelSuggestionProxiesDict:]_block_invoke.571
- __90+[_PSContactSuggester _filteredContactDictionaryFromCascadeContent:forContactIdentifiers:]_block_invoke.190
- __91-[_PSContactSuggester contactSuggestionsWithMaxSuggestions:excludeContactsWithIdentifiers:]_block_invoke.82
- __91-[_PSEnsembleModel _conversationIdForFirstInteractionAfterSharingStartDate:targetBundleId:]_block_invoke.880
- ___65-[_PSContactHandleFeatureProvider _interactionFeaturesForHandle:]_block_invoke
- ___65-[_PSContactHandleFeatureProvider _interactionFeaturesForHandle:]_block_invoke_2
- ___block_descriptor_32_e25_B16?0"NSManagedObject"8l
- ___block_descriptor_32_e39_"NSMutableSet"24?0"NSMutableSet"816l
- ___block_descriptor_40_e8_32s_e22_B16?0"BMStoreEvent"8l
- ___block_descriptor_40_e8_32s_e22_v16?0"BMStoreEvent"8l
- ___block_descriptor_40_e8_32s_e8_B16?08l
- ___block_descriptor_56_e8_32s40s48s_e25_v32?0"NSString"8Q16^B24l
- __block_literal_global.100
- __block_literal_global.115
- __block_literal_global.132
- __block_literal_global.165
- __block_literal_global.179
- __block_literal_global.188
- __block_literal_global.231
- __block_literal_global.240
- __block_literal_global.242
- __block_literal_global.267
- __block_literal_global.378
- __block_literal_global.382
- __block_literal_global.385
- __block_literal_global.401
- __block_literal_global.407
- __block_literal_global.412
- __block_literal_global.512
- __block_literal_global.554
- __block_literal_global.589
- __block_literal_global.624
- __block_literal_global.739
- __block_literal_global.742
- __block_literal_global.745
- __block_literal_global.748
- __block_literal_global.80
- __block_literal_global.813
- _objc_msgSend$App
- _objc_msgSend$Intent
- _objc_msgSend$absoluteTimestamp
- _objc_msgSend$dictionaryWithObjectsAndKeys:
- _objc_msgSend$intentClass
- _objc_msgSend$interactionDirection

```
