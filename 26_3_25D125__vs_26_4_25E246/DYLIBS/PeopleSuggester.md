## PeopleSuggester

> `/System/Library/PrivateFrameworks/PeopleSuggester.framework/Versions/A/PeopleSuggester`

```diff

-1924.11.0.0.0
-  __TEXT.__text: 0xf8b10
-  __TEXT.__auth_stubs: 0xd30
-  __TEXT.__objc_methlist: 0x9764
-  __TEXT.__const: 0x8b8
-  __TEXT.__gcc_except_tab: 0x2a10
-  __TEXT.__cstring: 0xb134
-  __TEXT.__oslogstring: 0xadb5
-  __TEXT.__dlopen_cstrs: 0x14e8
-  __TEXT.__unwind_info: 0x2920
+1933.11.0.0.0
+  __TEXT.__text: 0x109874
+  __TEXT.__auth_stubs: 0xd50
+  __TEXT.__objc_methlist: 0xa01c
+  __TEXT.__const: 0x8c0
+  __TEXT.__gcc_except_tab: 0x2a30
+  __TEXT.__cstring: 0xc4b7
+  __TEXT.__oslogstring: 0xbe10
+  __TEXT.__dlopen_cstrs: 0x1595
+  __TEXT.__unwind_info: 0x3000
   __TEXT.__eh_frame: 0x50
-  __TEXT.__objc_classname: 0x10f3
-  __TEXT.__objc_methname: 0x20967
-  __TEXT.__objc_methtype: 0x2653
-  __TEXT.__objc_stubs: 0x11bc0
-  __DATA_CONST.__got: 0x7f0
-  __DATA_CONST.__const: 0x16b0
-  __DATA_CONST.__objc_classlist: 0x4a8
+  __TEXT.__objc_classname: 0x1262
+  __TEXT.__objc_methname: 0x222f0
+  __TEXT.__objc_methtype: 0x27b6
+  __TEXT.__objc_stubs: 0x12b00
+  __DATA_CONST.__got: 0x8b8
+  __DATA_CONST.__const: 0x17d0
+  __DATA_CONST.__objc_classlist: 0x518
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x50
+  __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6078
-  __DATA_CONST.__objc_superrefs: 0x378
-  __DATA_CONST.__objc_arraydata: 0xc80
-  __AUTH_CONST.__auth_got: 0x6a8
+  __DATA_CONST.__objc_selrefs: 0x6568
+  __DATA_CONST.__objc_superrefs: 0x3c8
+  __DATA_CONST.__objc_arraydata: 0xd50
+  __AUTH_CONST.__auth_got: 0x6b8
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x38f0
-  __AUTH_CONST.__cfstring: 0xb320
-  __AUTH_CONST.__objc_const: 0x12a30
-  __AUTH_CONST.__objc_intobj: 0x10c8
+  __AUTH_CONST.__const: 0x3b00
+  __AUTH_CONST.__cfstring: 0xe000
+  __AUTH_CONST.__objc_const: 0x14158
+  __AUTH_CONST.__objc_intobj: 0x10e0
   __AUTH_CONST.__objc_arrayobj: 0x7e0
-  __AUTH_CONST.__objc_doubleobj: 0xb0
+  __AUTH_CONST.__objc_doubleobj: 0xd0
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH.__objc_data: 0x7d0
-  __DATA.__objc_ivar: 0xd34
-  __DATA.__data: 0x3c8
-  __DATA.__bss: 0x5d8
+  __AUTH.__objc_data: 0xc30
+  __DATA.__objc_ivar: 0xdd0
+  __DATA.__data: 0x4f0
+  __DATA.__bss: 0x650
   __DATA_DIRTY.__objc_data: 0x26c0
-  __DATA_DIRTY.__bss: 0x7d0
+  __DATA_DIRTY.__bss: 0x7e0
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
+  - /System/Library/Frameworks/NaturalLanguage.framework/Versions/A/NaturalLanguage
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
   - /System/Library/PrivateFrameworks/BiomeStreams.framework/Versions/A/BiomeStreams
   - /System/Library/PrivateFrameworks/CascadeSets.framework/Versions/A/CascadeSets

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C4919AF2-F407-3EF0-93CB-424775B2CAF2
-  Functions: 4465
-  Symbols:   10770
+  UUID: 93F601FB-EC9F-3065-AE53-EABB412BF51D
+  Functions: 4728
+  Symbols:   11476
   CStrings:  0
 
Symbols:
+ +[PSInteractionAnalyzer categorizeTime:]
+ +[PSInteractionAnalyzer convertTimeToChunks:]
+ +[_PSContactCatalog kPSContactSummaryHandleKey]
+ +[_PSContactCatalog kPSContactSummaryLastInteractionTimeKey]
+ +[_PSContactCatalog kPSContactSummaryNameKey]
+ +[_PSContactCatalog kPSContactSummarySharingContentPatternKey]
+ +[_PSContactCatalog kPSContactSummarySharingContentTagsKey]
+ +[_PSContactCatalog kPSContactSummarySharingTimePatternKey]
+ +[_PSContactCatalogBackgroundTask interactionStore]
+ +[_PSContactCatalogBackgroundTask savedLastRunDate]
+ +[_PSContactCatalogBackgroundTask savedLastRunDate].cold.1
+ +[_PSContactCatalogTaskMetrics sendAnalyticsEvent:]
+ +[_PSInteractionsStatistics featuresKey]
+ +[_PSInteractionsStatistics numberOfEngagedSuggestionsFromSourceAppWithConversation]
+ +[_PSInteractionsStatistics numberOfSharesFromSourceAppWithConversation]
+ +[_PSInteractionsStatistics personIdsInPastShareInteractionsKey]
+ +[_PSInteractionsStatistics personIdsInPastSyntheticShareInteractionsKey]
+ +[_PSInteractionsStatistics propertiesKey]
+ +[_PSLogging contactCatalogChannel]
+ +[_PSLogging contactCatalogChannel].cold.1
+ +[_PSLogging contentAwareShareSheetChannel]
+ +[_PSLogging contentAwareShareSheetChannel].cold.1
+ +[_PSMegadomeFamilyUtility taggingOptions]
+ +[_PSPhotoSuggestions sceneTagsInSharedPhotoAttachments:forBundleID:shouldProcessPicturesLive:withTraceID:withSpanID:withCompletion:]
+ +[_PSPhotoUtils photoLibraryAssertion]
+ +[_PSSceneTagsUtils humanReadableLabelForIdentifier:]
+ +[_PSSceneTagsUtils humanReadableSynonymsForIdentifier:]
+ +[_PSSceneTagsUtils identifierToLabelLookup]
+ +[_PSSceneTagsUtils identifierToSynonymsLookup]
+ +[_PSSceneTagsUtils loadJSONResourceAsDict:]
+ +[_PSSceneTagsUtils loadJSONResourceAsDict:].cold.1
+ +[_PSSceneTagsUtils loadJSONResourceAsDict:].cold.2
+ +[_PSSceneTagsUtils loadJSONResourceAsDict:].cold.3
+ +[_PSSceneTagsUtils loadSceneTags]
+ +[_PSSceneTagsUtils loadSceneTags].cold.1
+ +[_PSSceneTagsUtils loadSceneTags].cold.2
+ +[_PSSceneTagsUtils loadSceneTags].cold.3
+ +[_PSSceneTagsUtils loadTagsToClusterNamesDict]
+ +[_PSSceneTagsUtils sceneClusterDict]
+ +[_PSSceneTagsUtils sceneTagsToClusterNames:]
+ -[PSInteractionAnalyzer .cxx_destruct]
+ -[PSInteractionAnalyzer analyzeInteractionPatterns:]
+ -[PSInteractionAnalyzer conversationIDForInteraction:]
+ -[PSInteractionAnalyzer extractContactInfoFromInteraction:]
+ -[PSInteractionAnalyzer generateContactSummariesWithMaxInteractions:lookbackPeriodInMonths:]
+ -[PSInteractionAnalyzer generateContactSummariesWithMaxInteractions:lookbackPeriodInMonths:].cold.1
+ -[PSInteractionAnalyzer generateSummaryForContactWithConversationId:interactions:]
+ -[PSInteractionAnalyzer initWithStore:]
+ -[PSInteractionAnalyzer setStore:]
+ -[PSInteractionAnalyzer store]
+ -[PSInteractionPattern .cxx_destruct]
+ -[PSInteractionPattern contentPatterns]
+ -[PSInteractionPattern contentTags]
+ -[PSInteractionPattern frequency]
+ -[PSInteractionPattern initWithTimePatterns:contentPatterns:contentTags:frequency:]
+ -[PSInteractionPattern setContentPatterns:]
+ -[PSInteractionPattern setContentTags:]
+ -[PSInteractionPattern setFrequency:]
+ -[PSInteractionPattern setTimePatterns:]
+ -[PSInteractionPattern timePatterns]
+ -[PSSceneTag .cxx_destruct]
+ -[PSSceneTag childrenClasses]
+ -[PSSceneTag detectorClasses]
+ -[PSSceneTag humanReadableLabel]
+ -[PSSceneTag humanReadableSynonyms]
+ -[PSSceneTag identifier]
+ -[PSSceneTag initWithDictionary:]
+ -[PSSceneTag isSearchable]
+ -[PSSceneTag label]
+ -[PSSceneTag network]
+ -[PSSceneTag parentClasses]
+ -[PSSceneTag searchThreshold]
+ -[PSSceneTag setChildrenClasses:]
+ -[PSSceneTag setDetectorClasses:]
+ -[PSSceneTag setHumanReadableLabel:]
+ -[PSSceneTag setHumanReadableSynonyms:]
+ -[PSSceneTag setIdentifier:]
+ -[PSSceneTag setIsSearchable:]
+ -[PSSceneTag setLabel:]
+ -[PSSceneTag setNetwork:]
+ -[PSSceneTag setParentClasses:]
+ -[PSSceneTag setSearchThreshold:]
+ -[_PSAttachment contentKeywords]
+ -[_PSAttachment contentTitle]
+ -[_PSAttachment initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:photoLocalIdentifiers:suggestedContactIdentifiers:photoSceneDescriptors:peopleInPhoto:contentTitle:contentKeywords:]
+ -[_PSAttachment setContentKeywords:]
+ -[_PSAttachment setContentTitle:]
+ -[_PSBoWEmbedding .cxx_destruct]
+ -[_PSBoWEmbedding averageEmbeddings:]
+ -[_PSBoWEmbedding computeEmbeddingForText:]
+ -[_PSBoWEmbedding computeEmbeddingForWords:]
+ -[_PSBoWEmbedding computeEmbeddingsForTexts:]
+ -[_PSBoWEmbedding computeEmbeddingsForWordArrays:]
+ -[_PSBoWEmbedding cosineSimilarityBetweenEmbedding:andEmbedding:]
+ -[_PSBoWEmbedding cosineSimilarityBetweenEmbedding:andEmbedding:].cold.1
+ -[_PSBoWEmbedding embeddingDimension]
+ -[_PSBoWEmbedding embedding]
+ -[_PSBoWEmbedding findMostSimilarToQuery:fromCandidates:similarity:]
+ -[_PSBoWEmbedding initWithEmbedding:]
+ -[_PSBoWEmbedding initWithLanguage:]
+ -[_PSBoWEmbedding init]
+ -[_PSBoWEmbedding setEmbedding:]
+ -[_PSBoWEmbedding tokenizeText:]
+ -[_PSContactCatalog convertSetsToArraysInObject:]
+ -[_PSContactCatalog generateContactCatalog:maxInteractions:lookbackPeriodInMonths:updateCatalog:]
+ -[_PSContactCatalog generateContactCatalog:maxInteractions:lookbackPeriodInMonths:updateCatalog:].cold.1
+ -[_PSContactCatalog saveJSONToFile:]
+ -[_PSContactCatalog saveJSONToFile:].cold.1
+ -[_PSContactCatalogBackgroundTask .cxx_destruct]
+ -[_PSContactCatalogBackgroundTask handleRepeatingTask:]
+ -[_PSContactCatalogBackgroundTask handleRepeatingTask:].cold.1
+ -[_PSContactCatalogBackgroundTask handleRepeatingTask:].cold.2
+ -[_PSContactCatalogBackgroundTask init]
+ -[_PSContactCatalogBackgroundTask saveLastRunDate]
+ -[_PSContactCatalogBackgroundTask saveLastRunDate].cold.1
+ -[_PSContactCatalogBackgroundTask updatePlistWithDict:]
+ -[_PSContactCatalogBackgroundTask updatePlistWithDict:].cold.1
+ -[_PSContactCatalogTaskMetrics analyticsPayload]
+ -[_PSContactCatalogTaskMetrics init]
+ -[_PSContactCatalogTaskMetrics processingTime]
+ -[_PSContactCatalogTaskMetrics setProcessingTime:]
+ -[_PSContactCatalogTaskMetrics setStatus:]
+ -[_PSContactCatalogTaskMetrics setTimeSinceLastRun:]
+ -[_PSContactCatalogTaskMetrics status]
+ -[_PSContactCatalogTaskMetrics timeSinceLastRun]
+ -[_PSEnsembleModel _defaultPredictionsWithPredictionContext:trialClient:config:parentSpanId:].cold.5
+ -[_PSEnsembleModel addSharePlaySuggestionsToProxies:interactionStatistics:predictionContext:]
+ -[_PSEnsembleModel computeOrLoadFeaturesForInteractionStatistics:trialClient:]
+ -[_PSEnsembleModel getMeContactIdentifierAsync]
+ -[_PSFamilyRecommender familyRecipientsFromMegadomeWithPredictionContext:]
+ -[_PSFamilyRecommender familyRecipientsFromMegadomeWithPredictionContext:].cold.1
+ -[_PSFamilyRecommender familyRecommendationSuggestionsFromMegadomeWithPredictionContext:]
+ -[_PSFamilyRecommender familyRecommendationSuggestionsFromMegadomeWithPredictionContext:].cold.1
+ -[_PSFamilyRecommender megadomeUtility]
+ -[_PSFamilyRecommender setMegadomeUtility:]
+ -[_PSHeuristics buildEnhancedReasonWithBaseReason:contextDetails:useCatalog:conversationId:interactionStatistics:]
+ -[_PSHeuristics embeddingBasedTitleSuggestionProxiesForInteractionStatistics:withPredictionContext:useCatalog:]
+ -[_PSHeuristics embeddingBasedURLSuggestionProxiesForInteractionStatistics:withPredictionContext:useCatalog:]
+ -[_PSHeuristics extractMeaningfulWordsFromText:]
+ -[_PSHeuristics hyperRecentInteractionSuggestionProxiesForInteractionStatistics:maxCandidates:]
+ -[_PSHeuristics mapTitleToSceneClusters:interactionStatistics:threshold:topK:]
+ -[_PSHeuristics mapTitleToSceneClusters:interactionStatistics:threshold:topK:].cold.1
+ -[_PSHeuristics peopleAwareSuggestionProxiesForInteractionStatistics:withPersonIdentifiers:useCatalog:]
+ -[_PSHeuristics sceneBasedSuggestionsUsingEmbedding:withPredictionContext:config:useCatalog:]
+ -[_PSHeuristics suggestionProxiesFromAttachmentTags:interactionStatistics:suggestionProxyType:reasonMessage:reasonType:contextDetails:useCatalog:]
+ -[_PSInteractionsStatistics allInteractionsStats]
+ -[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]
+ -[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:].cold.1
+ -[_PSInteractionsStatistics deriveAppSpecificFeaturesFromCatalog]
+ -[_PSInteractionsStatistics deriveAppSpecificFeaturesFromCatalog].cold.1
+ -[_PSInteractionsStatistics incrementNumberOfEngagedSuggestionsFromSourceAppWithConversation:forConversationId:]
+ -[_PSInteractionsStatistics incrementNumberOfSharesFromSourceAppWithConversation:forConversationId:]
+ -[_PSInteractionsStatistics loadFeaturesAndPropertiesFromContactCatalog]
+ -[_PSInteractionsStatistics loadFeaturesAndPropertiesFromContactCatalog].cold.1
+ -[_PSInteractionsStatistics loadFeaturesAndPropertiesFromContactCatalog].cold.2
+ -[_PSInteractionsStatistics numberOfEngagedSuggestionsFromSourceAppWithConversation]
+ -[_PSInteractionsStatistics numberOfSharesFromSourceAppWithConversation]
+ -[_PSInteractionsStatistics setNumberOfEngagedSuggestionsFromSourceAppWithConversation:]
+ -[_PSInteractionsStatistics setNumberOfSharesFromSourceAppWithConversation:]
+ -[_PSInteractionsStatistics setSharingContentPatternByConversationId:]
+ -[_PSInteractionsStatistics setSharingTimePatternByConversationId:]
+ -[_PSInteractionsStatistics sharingContentPatternByConversationId]
+ -[_PSInteractionsStatistics sharingTimePatternByConversationId]
+ -[_PSMegadomeFamilyUtility .cxx_destruct]
+ -[_PSMegadomeFamilyUtility contactResolver]
+ -[_PSMegadomeFamilyUtility contactStore]
+ -[_PSMegadomeFamilyUtility familyRecipientsFromMegadomeWithError:]
+ -[_PSMegadomeFamilyUtility familyRecipientsFromMegadomeWithError:].cold.1
+ -[_PSMegadomeFamilyUtility familyRecipientsFromMegadomeWithError:].cold.2
+ -[_PSMegadomeFamilyUtility init]
+ -[_PSMegadomeFamilyUtility megadomeResultsForFamilyTagWithError:]
+ -[_PSMegadomeFamilyUtility megadomeResultsForFamilyTagWithError:].cold.1
+ -[_PSMegadomeFamilyUtility megadomeResultsForFamilyTagWithError:].cold.2
+ -[_PSMegadomeFamilyUtility peopleViewWithError:]
+ -[_PSMegadomeFamilyUtility peopleViewWithError:].cold.1
+ -[_PSMegadomeFamilyUtility recipientFromMegadomePerson:]
+ -[_PSMegadomeFamilyUtility recipientFromMegadomePerson:].cold.1
+ -[_PSMegadomeFamilyUtility recipientFromMegadomePerson:].cold.2
+ -[_PSMegadomeFamilyUtility recipientsFromScoredEntities:inVisualIdentifierView:]
+ -[_PSMegadomeFamilyUtility setContactResolver:]
+ -[_PSMegadomeFamilyUtility setContactStore:]
+ -[_PSPhotoLibraryAssertion .cxx_destruct]
+ -[_PSPhotoLibraryAssertion _init]
+ -[_PSPhotoLibraryAssertion dealloc]
+ -[_PSPhotoLibraryAssertion library]
+ -[_PSPhotoSuggestionsCancellationToken .cxx_destruct]
+ -[_PSRankAggregationContext .cxx_destruct]
+ -[_PSRankAggregationContext initWithPriorityOrder:]
+ -[_PSRankAggregationContext priorityOrder]
+ -[_PSRankAggregationPriorityBased aggregateRankings:withContext:]
+ -[_PSRankAggregationRRF .cxx_destruct]
+ -[_PSRankAggregationRRF aggregateRankings:withContext:]
+ -[_PSRankAggregationRRF heuristicsToFuse]
+ -[_PSRankAggregationRRF initWithK:heuristicsToFuse:]
+ -[_PSRankAggregationRRF k]
+ -[_PSRankAggregationRRF setHeuristicsToFuse:]
+ -[_PSRankAggregationRRF setK:]
+ -[_PSSuggestionProxy recencyTimestamp]
+ -[_PSSuggestionProxy setRecencyTimestamp:]
+ -[_PSTrialClient rankAggregationStrategyType]
+ -[_PSTrialClient rrfConstantK]
+ -[_PSTrialClient shouldUseCatalogInference]
+ GCC_except_table100
+ GCC_except_table103
+ GCC_except_table104
+ GCC_except_table165
+ GCC_except_table172
+ GCC_except_table177
+ GCC_except_table297
+ GCC_except_table36
+ GCC_except_table51
+ GCC_except_table64
+ GCC_except_table90
+ OBJC_IVAR_$_PSInteractionAnalyzer._store
+ OBJC_IVAR_$_PSInteractionPattern._contentPatterns
+ OBJC_IVAR_$_PSInteractionPattern._contentTags
+ OBJC_IVAR_$_PSInteractionPattern._frequency
+ OBJC_IVAR_$_PSInteractionPattern._timePatterns
+ OBJC_IVAR_$_PSSceneTag._childrenClasses
+ OBJC_IVAR_$_PSSceneTag._detectorClasses
+ OBJC_IVAR_$_PSSceneTag._humanReadableLabel
+ OBJC_IVAR_$_PSSceneTag._humanReadableSynonyms
+ OBJC_IVAR_$_PSSceneTag._identifier
+ OBJC_IVAR_$_PSSceneTag._isSearchable
+ OBJC_IVAR_$_PSSceneTag._label
+ OBJC_IVAR_$_PSSceneTag._network
+ OBJC_IVAR_$_PSSceneTag._parentClasses
+ OBJC_IVAR_$_PSSceneTag._searchThreshold
+ OBJC_IVAR_$__PSAttachment._contentKeywords
+ OBJC_IVAR_$__PSAttachment._contentTitle
+ OBJC_IVAR_$__PSBoWEmbedding._embedding
+ OBJC_IVAR_$__PSBoWEmbedding._embeddingDimension
+ OBJC_IVAR_$__PSContactCatalogBackgroundTask._interactionStore
+ OBJC_IVAR_$__PSContactCatalogBackgroundTask._lastRunDate
+ OBJC_IVAR_$__PSContactCatalogBackgroundTask._metrics
+ OBJC_IVAR_$__PSContactCatalogTaskMetrics._processingTime
+ OBJC_IVAR_$__PSContactCatalogTaskMetrics._status
+ OBJC_IVAR_$__PSContactCatalogTaskMetrics._timeSinceLastRun
+ OBJC_IVAR_$__PSFamilyRecommender._megadomeUtility
+ OBJC_IVAR_$__PSInteractionsStatistics._numberOfEngagedSuggestionsFromSourceAppWithConversation
+ OBJC_IVAR_$__PSInteractionsStatistics._numberOfSharesFromSourceAppWithConversation
+ OBJC_IVAR_$__PSInteractionsStatistics._sharingContentPatternByConversationId
+ OBJC_IVAR_$__PSInteractionsStatistics._sharingTimePatternByConversationId
+ OBJC_IVAR_$__PSMegadomeFamilyUtility._contactResolver
+ OBJC_IVAR_$__PSMegadomeFamilyUtility._contactStore
+ OBJC_IVAR_$__PSPhotoLibraryAssertion._lazyLibrary
+ OBJC_IVAR_$__PSPhotoSuggestionsCancellationToken._personCancellationArray
+ OBJC_IVAR_$__PSPhotoSuggestionsCancellationToken._sceneCancellationBlock
+ OBJC_IVAR_$__PSRankAggregationContext._priorityOrder
+ OBJC_IVAR_$__PSRankAggregationRRF._heuristicsToFuse
+ OBJC_IVAR_$__PSRankAggregationRRF._k
+ OBJC_IVAR_$__PSSuggestionProxy._recencyTimestamp
+ _NLTagNoun
+ _NLTagOrganizationName
+ _NLTagPersonalName
+ _NLTagPlaceName
+ _NLTagSchemeLexicalClass
+ _NLTagSchemeNameType
+ _OBJC_CLASS_$_NLEmbedding
+ _OBJC_CLASS_$_NLTagger
+ _OBJC_CLASS_$_NLTokenizer
+ _OBJC_CLASS_$_NSNumberFormatter
+ _OBJC_CLASS_$_PSInteractionAnalyzer
+ _OBJC_CLASS_$_PSInteractionPattern
+ _OBJC_CLASS_$_PSSceneTag
+ _OBJC_CLASS_$__PASCachedResult
+ _OBJC_CLASS_$__PSBoWEmbedding
+ _OBJC_CLASS_$__PSContactCatalog
+ _OBJC_CLASS_$__PSContactCatalogBackgroundTask
+ _OBJC_CLASS_$__PSContactCatalogTaskMetrics
+ _OBJC_CLASS_$__PSMegadomeFamilyUtility
+ _OBJC_CLASS_$__PSPhotoLibraryAssertion
+ _OBJC_CLASS_$__PSPhotoSuggestionsCancellationToken
+ _OBJC_CLASS_$__PSRankAggregationContext
+ _OBJC_CLASS_$__PSRankAggregationPriorityBased
+ _OBJC_CLASS_$__PSRankAggregationRRF
+ _OBJC_CLASS_$__PSSceneTagsUtils
+ _OBJC_METACLASS_$_PSInteractionAnalyzer
+ _OBJC_METACLASS_$_PSInteractionPattern
+ _OBJC_METACLASS_$_PSSceneTag
+ _OBJC_METACLASS_$__PSBoWEmbedding
+ _OBJC_METACLASS_$__PSContactCatalog
+ _OBJC_METACLASS_$__PSContactCatalogBackgroundTask
+ _OBJC_METACLASS_$__PSContactCatalogTaskMetrics
+ _OBJC_METACLASS_$__PSMegadomeFamilyUtility
+ _OBJC_METACLASS_$__PSPhotoLibraryAssertion
+ _OBJC_METACLASS_$__PSPhotoSuggestionsCancellationToken
+ _OBJC_METACLASS_$__PSRankAggregationContext
+ _OBJC_METACLASS_$__PSRankAggregationPriorityBased
+ _OBJC_METACLASS_$__PSRankAggregationRRF
+ _OBJC_METACLASS_$__PSSceneTagsUtils
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_9
+ _SuggestionProxyTypeHyperRecentInteraction
+ _SuggestionProxyTypeTitleASS
+ _SuggestionProxyTypeURLASS
+ __103-[_PSEnsembleModel getPhotoBasedFeaturesAsync:shouldProcessPicturesLive:shouldUseVIPModel:withTimeout:]_block_invoke.407
+ __103-[_PSEnsembleModel getPhotoBasedFeaturesAsync:shouldProcessPicturesLive:shouldUseVIPModel:withTimeout:]_block_invoke.411
+ __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.893
+ __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.894
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.299
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.301
+ __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.304
+ __120-[_PSEnsembleModel rankedGlobalSuggestionsWithPredictionContext:contactsOnly:maxSuggestions:excludeBackfillSuggestions:]_block_invoke.791
+ __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.700
+ __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.700.cold.1
+ __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.160
+ __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.164
+ __146-[_PSHeuristics suggestionProxiesFromAttachmentTags:interactionStatistics:suggestionProxyType:reasonMessage:reasonType:contextDetails:useCatalog:]_block_invoke.230
+ __146-[_PSHeuristics suggestionProxiesFromAttachmentTags:interactionStatistics:suggestionProxyType:reasonMessage:reasonType:contextDetails:useCatalog:]_block_invoke.238
+ __35+[_PSLogging contactCatalogChannel]_block_invoke.cold.1
+ __43+[_PSLogging contentAwareShareSheetChannel]_block_invoke.cold.1
+ __47-[_PSEnsembleModel getMeContactIdentifierAsync]_block_invoke.421
+ __48-[_PSHeuristics extractMeaningfulWordsFromText:]_block_invoke.259
+ __49-[_PSInteractionsStatistics descriptionRedacted:]_block_invoke.67
+ __50-[_PSEnsembleModel candidatesForShareSheetRanking]_block_invoke.822
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.870
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.880
+ __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.880.cold.1
+ __51-[_PSBackgroundProcessingTask handleRepeatingTask:]_block_invoke.103
+ __57-[_PSEnsembleModel populateCachesWithSupportedBundleIDs:]_block_invoke.364
+ __57-[_PSEnsembleModel populateCachesWithSupportedBundleIDs:]_block_invoke.392
+ __67-[_PSInteractionsStatistics computeStatisticsWithInteractionStore:]_block_invoke.104
+ __67-[_PSInteractionsStatistics computeStatisticsWithInteractionStore:]_block_invoke.108
+ __68-[_PSEnsembleModel predictWithMapsPredictionContext:maxSuggestions:]_block_invoke.760
+ __72-[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]_block_invoke.145
+ __72-[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]_block_invoke.146
+ __72-[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]_block_invoke_2.147
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.424
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.426
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.432
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.435
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.450
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.456
+ __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.462
+ __82-[_PSEnsembleModel addExtraInformationWithSuggestions:modelSuggestionProxiesDict:]_block_invoke.606
+ __91-[_PSEnsembleModel _conversationIdForFirstInteractionAfterSharingStartDate:targetBundleId:]_block_invoke.952
+ __91-[_PSInteractionsStatisticsConfig(DefaultConfig) initDefaultConfigWithBundleId:anchorDate:]_block_invoke.162
+ __91-[_PSInteractionsStatisticsConfig(DefaultConfig) initDefaultConfigWithBundleId:anchorDate:]_block_invoke_2.1409
+ __93-[_PSEnsembleModel _defaultPredictionsWithPredictionContext:trialClient:config:parentSpanId:]_block_invoke.450
+ __OBJC_$_CLASS_METHODS_PSInteractionAnalyzer
+ __OBJC_$_CLASS_METHODS__PSContactCatalog
+ __OBJC_$_CLASS_METHODS__PSContactCatalogBackgroundTask
+ __OBJC_$_CLASS_METHODS__PSContactCatalogTaskMetrics
+ __OBJC_$_CLASS_METHODS__PSInteractionsStatistics
+ __OBJC_$_CLASS_METHODS__PSMegadomeFamilyUtility
+ __OBJC_$_CLASS_METHODS__PSSceneTagsUtils
+ __OBJC_$_CLASS_PROP_LIST__PSContactCatalog
+ __OBJC_$_CLASS_PROP_LIST__PSInteractionsStatistics
+ __OBJC_$_INSTANCE_METHODS_PSInteractionAnalyzer
+ __OBJC_$_INSTANCE_METHODS_PSInteractionPattern
+ __OBJC_$_INSTANCE_METHODS_PSSceneTag
+ __OBJC_$_INSTANCE_METHODS__PSBoWEmbedding
+ __OBJC_$_INSTANCE_METHODS__PSContactCatalog
+ __OBJC_$_INSTANCE_METHODS__PSContactCatalogBackgroundTask
+ __OBJC_$_INSTANCE_METHODS__PSContactCatalogTaskMetrics
+ __OBJC_$_INSTANCE_METHODS__PSMegadomeFamilyUtility
+ __OBJC_$_INSTANCE_METHODS__PSPhotoLibraryAssertion
+ __OBJC_$_INSTANCE_METHODS__PSPhotoSuggestionsCancellationToken
+ __OBJC_$_INSTANCE_METHODS__PSRankAggregationContext
+ __OBJC_$_INSTANCE_METHODS__PSRankAggregationPriorityBased
+ __OBJC_$_INSTANCE_METHODS__PSRankAggregationRRF
+ __OBJC_$_INSTANCE_VARIABLES_PSInteractionAnalyzer
+ __OBJC_$_INSTANCE_VARIABLES_PSInteractionPattern
+ __OBJC_$_INSTANCE_VARIABLES_PSSceneTag
+ __OBJC_$_INSTANCE_VARIABLES__PSBoWEmbedding
+ __OBJC_$_INSTANCE_VARIABLES__PSContactCatalogBackgroundTask
+ __OBJC_$_INSTANCE_VARIABLES__PSContactCatalogTaskMetrics
+ __OBJC_$_INSTANCE_VARIABLES__PSMegadomeFamilyUtility
+ __OBJC_$_INSTANCE_VARIABLES__PSPhotoLibraryAssertion
+ __OBJC_$_INSTANCE_VARIABLES__PSPhotoSuggestionsCancellationToken
+ __OBJC_$_INSTANCE_VARIABLES__PSRankAggregationContext
+ __OBJC_$_INSTANCE_VARIABLES__PSRankAggregationRRF
+ __OBJC_$_PROP_LIST_PSInteractionAnalyzer
+ __OBJC_$_PROP_LIST_PSInteractionPattern
+ __OBJC_$_PROP_LIST_PSSceneTag
+ __OBJC_$_PROP_LIST__PSBoWEmbedding
+ __OBJC_$_PROP_LIST__PSContactCatalogTaskMetrics
+ __OBJC_$_PROP_LIST__PSMegadomeFamilyUtility
+ __OBJC_$_PROP_LIST__PSPhotoLibraryAssertion
+ __OBJC_$_PROP_LIST__PSRankAggregationContext
+ __OBJC_$_PROP_LIST__PSRankAggregationPriorityBased
+ __OBJC_$_PROP_LIST__PSRankAggregationRRF
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS__PSRankAggregationStrategy
+ __OBJC_$_PROTOCOL_METHOD_TYPES__PSRankAggregationStrategy
+ __OBJC_$_PROTOCOL_REFS__PSRankAggregationStrategy
+ __OBJC_CLASS_PROTOCOLS_$__PSRankAggregationPriorityBased
+ __OBJC_CLASS_PROTOCOLS_$__PSRankAggregationRRF
+ __OBJC_CLASS_RO_$_PSInteractionAnalyzer
+ __OBJC_CLASS_RO_$_PSInteractionPattern
+ __OBJC_CLASS_RO_$_PSSceneTag
+ __OBJC_CLASS_RO_$__PSBoWEmbedding
+ __OBJC_CLASS_RO_$__PSContactCatalog
+ __OBJC_CLASS_RO_$__PSContactCatalogBackgroundTask
+ __OBJC_CLASS_RO_$__PSContactCatalogTaskMetrics
+ __OBJC_CLASS_RO_$__PSMegadomeFamilyUtility
+ __OBJC_CLASS_RO_$__PSPhotoLibraryAssertion
+ __OBJC_CLASS_RO_$__PSPhotoSuggestionsCancellationToken
+ __OBJC_CLASS_RO_$__PSRankAggregationContext
+ __OBJC_CLASS_RO_$__PSRankAggregationPriorityBased
+ __OBJC_CLASS_RO_$__PSRankAggregationRRF
+ __OBJC_CLASS_RO_$__PSSceneTagsUtils
+ __OBJC_LABEL_PROTOCOL_$__PSRankAggregationStrategy
+ __OBJC_METACLASS_RO_$_PSInteractionAnalyzer
+ __OBJC_METACLASS_RO_$_PSInteractionPattern
+ __OBJC_METACLASS_RO_$_PSSceneTag
+ __OBJC_METACLASS_RO_$__PSBoWEmbedding
+ __OBJC_METACLASS_RO_$__PSContactCatalog
+ __OBJC_METACLASS_RO_$__PSContactCatalogBackgroundTask
+ __OBJC_METACLASS_RO_$__PSContactCatalogTaskMetrics
+ __OBJC_METACLASS_RO_$__PSMegadomeFamilyUtility
+ __OBJC_METACLASS_RO_$__PSPhotoLibraryAssertion
+ __OBJC_METACLASS_RO_$__PSPhotoSuggestionsCancellationToken
+ __OBJC_METACLASS_RO_$__PSRankAggregationContext
+ __OBJC_METACLASS_RO_$__PSRankAggregationPriorityBased
+ __OBJC_METACLASS_RO_$__PSRankAggregationRRF
+ __OBJC_METACLASS_RO_$__PSSceneTagsUtils
+ __OBJC_PROTOCOL_$__PSRankAggregationStrategy
+ __PSPhotoLibraryAssertionInitLock
+ __PSPhotoLibraryAssertionLock
+ ___133+[_PSPhotoSuggestions sceneTagsInSharedPhotoAttachments:forBundleID:shouldProcessPicturesLive:withTraceID:withSpanID:withCompletion:]_block_invoke
+ ___133+[_PSPhotoSuggestions sceneTagsInSharedPhotoAttachments:forBundleID:shouldProcessPicturesLive:withTraceID:withSpanID:withCompletion:]_block_invoke_2
+ ___146-[_PSHeuristics suggestionProxiesFromAttachmentTags:interactionStatistics:suggestionProxyType:reasonMessage:reasonType:contextDetails:useCatalog:]_block_invoke
+ ___32-[_PSBoWEmbedding tokenizeText:]_block_invoke
+ ___35+[_PSLogging contactCatalogChannel]_block_invoke
+ ___35-[_PSPhotoLibraryAssertion library]_block_invoke
+ ___36-[_PSContactSuggester writeArchive:]_block_invoke
+ ___43+[_PSLogging contentAwareShareSheetChannel]_block_invoke
+ ___47-[_PSEnsembleModel getMeContactIdentifierAsync]_block_invoke
+ ___47-[_PSEnsembleModel getMeContactIdentifierAsync]_block_invoke_2
+ ___48-[_PSHeuristics extractMeaningfulWordsFromText:]_block_invoke
+ ___55-[_PSContactCatalogBackgroundTask handleRepeatingTask:]_block_invoke
+ ___55-[_PSRankAggregationRRF aggregateRankings:withContext:]_block_invoke
+ ___72-[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]_block_invoke
+ ___72-[_PSInteractionsStatistics computeRecencyFeaturesWithInteractionStore:]_block_invoke_2
+ ___95-[_PSHeuristics hyperRecentInteractionSuggestionProxiesForInteractionStatistics:maxCandidates:]_block_invoke
+ ___block_descriptor_32_e33_"NSString"16?0"_PSAttachment"8l
+ ___block_descriptor_32_e35_B24?0"NSString"8"NSDictionary"16l
+ ___block_descriptor_32_e39_v24?0"CCFullSetDonation"8"NSError"16l
+ ___block_descriptor_32_e51_q24?0"_PSSuggestionProxy"8"_PSSuggestionProxy"16l
+ ___block_descriptor_32_e5_8?0l
+ ___block_descriptor_48_e8_32s40r_e15_"NSString"8?0l
+ ___block_descriptor_48_e8_32s40s_e27_v40?0{_NSRange=QQ}8Q24^B32l
+ ___block_descriptor_56_e8_32s40s48s_e25_v32?0"NSString"8Q16^B24l
+ ___block_descriptor_56_e8_32s40s48s_e37_v40?0"NSString"8{_NSRange=QQ}16^B32l
+ ___block_descriptor_64_e8_32s40s48s_e20_v20?0"NSArray"8B16l
+ ___block_descriptor_72_e8_32s40s48s56s_e5_v8?0l
+ ___block_descriptor_77_e8_32s40s48s56s64s_e41_"_PSSuggestionProxy"24?0"NSString"8Q16l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs80r_e17_v20?0B8?<v?>12l
+ ___copy_helper_block_e8_32s40s48s56s64s72b80r
+ ___getGDConfigurationClass_block_invoke
+ ___getGDEntityTaggingServiceClass_block_invoke
+ ___getGDPersonTaggingOptionsClass_block_invoke
+ __block_literal_global.1411
+ __block_literal_global.150
+ __block_literal_global.158
+ __block_literal_global.164
+ __block_literal_global.215
+ __block_literal_global.239
+ __block_literal_global.257
+ __block_literal_global.262
+ __block_literal_global.277
+ __block_literal_global.290
+ __block_literal_global.293
+ __block_literal_global.295
+ __block_literal_global.419
+ __block_literal_global.423
+ __block_literal_global.434
+ __block_literal_global.446
+ __block_literal_global.452
+ __block_literal_global.453
+ __block_literal_global.459
+ __block_literal_global.46
+ __block_literal_global.461
+ __block_literal_global.464
+ __block_literal_global.542
+ __block_literal_global.587
+ __block_literal_global.624
+ __block_literal_global.690
+ __block_literal_global.803
+ __block_literal_global.806
+ __block_literal_global.809
+ __block_literal_global.812
+ __block_literal_global.873
+ __getGDConfigurationClass_block_invoke.cold.1
+ __getGDEntityTaggingServiceClass_block_invoke.cold.1
+ __getGDPersonTaggingOptionsClass_block_invoke.cold.1
+ __identifierToLabelLookup
+ __identifierToSynonymsLookup
+ __sceneClusterDict
+ _getPHPhotoLibraryClass
+ _objc_msgSend$_init
+ _objc_msgSend$addSharePlaySuggestionsToProxies:interactionStatistics:predictionContext:
+ _objc_msgSend$aggregateRankings:withContext:
+ _objc_msgSend$allInteractionsStats
+ _objc_msgSend$analyzeInteractionPatterns:
+ _objc_msgSend$averageEmbeddings:
+ _objc_msgSend$buildEnhancedReasonWithBaseReason:contextDetails:useCatalog:conversationId:interactionStatistics:
+ _objc_msgSend$categorizeTime:
+ _objc_msgSend$computeEmbeddingForText:
+ _objc_msgSend$computeEmbeddingForWords:
+ _objc_msgSend$computeOrLoadFeaturesForInteractionStatistics:trialClient:
+ _objc_msgSend$computeRecencyFeaturesWithInteractionStore:
+ _objc_msgSend$contactCatalogChannel
+ _objc_msgSend$contentAwareShareSheetChannel
+ _objc_msgSend$contentKeywords
+ _objc_msgSend$contentPatterns
+ _objc_msgSend$contentTags
+ _objc_msgSend$contentTitle
+ _objc_msgSend$conversationIDForInteraction:
+ _objc_msgSend$convertSetsToArraysInObject:
+ _objc_msgSend$convertTimeToChunks:
+ _objc_msgSend$cosineSimilarityBetweenEmbedding:andEmbedding:
+ _objc_msgSend$dataWithJSONObject:options:error:
+ _objc_msgSend$deriveAppSpecificFeaturesFromCatalog
+ _objc_msgSend$dimension
+ _objc_msgSend$embedding
+ _objc_msgSend$embeddingBasedTitleSuggestionProxiesForInteractionStatistics:withPredictionContext:useCatalog:
+ _objc_msgSend$embeddingBasedURLSuggestionProxiesForInteractionStatistics:withPredictionContext:useCatalog:
+ _objc_msgSend$entitiesForTag:options:error:
+ _objc_msgSend$enumerateTagsInRange:unit:scheme:options:usingBlock:
+ _objc_msgSend$enumerateTokensInRange:usingBlock:
+ _objc_msgSend$extractContactInfoFromInteraction:
+ _objc_msgSend$extractMeaningfulWordsFromText:
+ _objc_msgSend$familyRecipientsFromMegadomeWithError:
+ _objc_msgSend$familyRecipientsFromMegadomeWithPredictionContext:
+ _objc_msgSend$familyRecommendationSuggestionsFromMegadomeWithPredictionContext:
+ _objc_msgSend$featuresKey
+ _objc_msgSend$fetchOptionsWithInclusiveDefaultsForPhotoLibrary:
+ _objc_msgSend$generateContactCatalog:maxInteractions:lookbackPeriodInMonths:updateCatalog:
+ _objc_msgSend$generateContactSummariesWithMaxInteractions:lookbackPeriodInMonths:
+ _objc_msgSend$generateSummaryForContactWithConversationId:interactions:
+ _objc_msgSend$getMeContactIdentifierAsync
+ _objc_msgSend$heuristicsToFuse
+ _objc_msgSend$humanReadableLabel
+ _objc_msgSend$humanReadableLabelForIdentifier:
+ _objc_msgSend$humanReadableSynonyms
+ _objc_msgSend$hyperRecentInteractionSuggestionProxiesForInteractionStatistics:maxCandidates:
+ _objc_msgSend$idValue
+ _objc_msgSend$identifierToLabelLookup
+ _objc_msgSend$identifierToSynonymsLookup
+ _objc_msgSend$incrementNumberOfEngagedSuggestionsFromSourceAppWithConversation:forConversationId:
+ _objc_msgSend$incrementNumberOfSharesFromSourceAppWithConversation:forConversationId:
+ _objc_msgSend$initWithConfig:error:
+ _objc_msgSend$initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:photoLocalIdentifiers:suggestedContactIdentifiers:photoSceneDescriptors:peopleInPhoto:contentTitle:contentKeywords:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithEmbedding:
+ _objc_msgSend$initWithIdentifier:cloudIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:
+ _objc_msgSend$initWithK:heuristicsToFuse:
+ _objc_msgSend$initWithLanguage:
+ _objc_msgSend$initWithPhotoLibraryURL:
+ _objc_msgSend$initWithPriorityOrder:
+ _objc_msgSend$initWithProjectName:
+ _objc_msgSend$initWithStore:
+ _objc_msgSend$initWithTagSchemes:
+ _objc_msgSend$initWithTagThresholds:
+ _objc_msgSend$initWithTimePatterns:contentPatterns:contentTags:frequency:
+ _objc_msgSend$initWithUnit:
+ _objc_msgSend$iterInteractionRecordsWithPredicate:fetchLimit:sortAscending:preemptBackgroundWork:updateTelemetry:withBlock:
+ _objc_msgSend$kPSContactSummaryHandleKey
+ _objc_msgSend$kPSContactSummaryLastInteractionTimeKey
+ _objc_msgSend$kPSContactSummaryNameKey
+ _objc_msgSend$kPSContactSummarySharingContentPatternKey
+ _objc_msgSend$kPSContactSummarySharingContentTagsKey
+ _objc_msgSend$kPSContactSummarySharingTimePatternKey
+ _objc_msgSend$languageCode
+ _objc_msgSend$letterCharacterSet
+ _objc_msgSend$library
+ _objc_msgSend$loadFeaturesAndPropertiesFromContactCatalog
+ _objc_msgSend$loadJSONResourceAsDict:
+ _objc_msgSend$loadSceneTags
+ _objc_msgSend$loadTagsToClusterNamesDict
+ _objc_msgSend$mapTitleToSceneClusters:interactionStatistics:threshold:topK:
+ _objc_msgSend$megadomeResultsForFamilyTagWithError:
+ _objc_msgSend$megadomeUtility
+ _objc_msgSend$numberFromString:
+ _objc_msgSend$numberOfEngagedSuggestionsFromSourceAppWithConversation
+ _objc_msgSend$numberOfSharesFromSourceAppWithConversation
+ _objc_msgSend$originalURL
+ _objc_msgSend$peopleAwareSuggestionProxiesForInteractionStatistics:withPersonIdentifiers:useCatalog:
+ _objc_msgSend$peopleViewWithError:
+ _objc_msgSend$personIdsInPastShareInteractionsKey
+ _objc_msgSend$personIdsInPastSyntheticShareInteractionsKey
+ _objc_msgSend$photoLibraryAssertion
+ _objc_msgSend$priorityOrder
+ _objc_msgSend$propertiesKey
+ _objc_msgSend$rankAggregationStrategyType
+ _objc_msgSend$recencyTimestamp
+ _objc_msgSend$recipientFromMegadomePerson:
+ _objc_msgSend$recipientsFromScoredEntities:inVisualIdentifierView:
+ _objc_msgSend$resultNonnullWithBlock:
+ _objc_msgSend$rrfConstantK
+ _objc_msgSend$saveJSONToFile:
+ _objc_msgSend$saveLastRunDate
+ _objc_msgSend$savedLastRunDate
+ _objc_msgSend$sceneBasedSuggestionsUsingEmbedding:withPredictionContext:config:useCatalog:
+ _objc_msgSend$sceneClusterDict
+ _objc_msgSend$sceneTagsInSharedPhotoAttachments:forBundleID:shouldProcessPicturesLive:withTraceID:withSpanID:withCompletion:
+ _objc_msgSend$sceneTagsToClusterNames:
+ _objc_msgSend$scoredEntities
+ _objc_msgSend$setContentKeywords:
+ _objc_msgSend$setContentTitle:
+ _objc_msgSend$setPhotoSceneDescriptor:
+ _objc_msgSend$setRecencyTimestamp:
+ _objc_msgSend$setString:
+ _objc_msgSend$setTimeSinceLastRun:
+ _objc_msgSend$sharingContentPatternByConversationId
+ _objc_msgSend$shouldUseCatalogInference
+ _objc_msgSend$sortUsingDescriptors:
+ _objc_msgSend$store
+ _objc_msgSend$stringWithContentsOfFile:encoding:error:
+ _objc_msgSend$suggestionProxiesFromAttachmentTags:interactionStatistics:suggestionProxyType:reasonMessage:reasonType:contextDetails:useCatalog:
+ _objc_msgSend$taggingOptions
+ _objc_msgSend$timePatterns
+ _objc_msgSend$timeSinceLastRun
+ _objc_msgSend$tokenizeText:
+ _objc_msgSend$unsafeShutdownLibraryWithPhotoLibraryURL:
+ _objc_msgSend$vectorForString:
+ _objc_msgSend$wordEmbeddingForLanguage:
+ _objc_msgSend$writeToFile:atomically:encoding:error:
+ _objc_storeWeak
+ _pthread_rwlock_rdlock
+ _pthread_rwlock_trywrlock
+ _pthread_rwlock_unlock
+ _recordFeedbackToInteractionStoreWithFeedback:mechanism:.feedbackXPCInProgress
+ _suggestionInteractionPredicatesForFirstPartyMessages:bundleID:interactionRecipients:._pasOnceToken148
+ contactCatalogChannel.contactCatalogChannel
+ contactCatalogChannel.onceToken
+ contentAwareShareSheetChannel.contentAwareShareSheetChannel
+ contentAwareShareSheetChannel.onceToken
+ getGDConfigurationClass.softClass
+ getGDEntityTaggingServiceClass.softClass
+ getGDPersonTaggingOptionsClass.softClass
+ initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.1408
+ initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.148
+ initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.161
+ initDefaultConfigWithBundleId:anchorDate:._pasOnceToken48
+ initDefaultConfigWithBundleId:anchorDate:._pasOnceToken49
+ photoLibraryAssertion.assertion
- +[_PSFeatureDictionary _fromPlistValue:timeBucket:].cold.7
- +[_PSPhotoUtils prewarmPhotosFrameworks]
- -[_PSAttachment initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:photoLocalIdentifiers:suggestedContactIdentifiers:photoSceneDescriptors:peopleInPhoto:]
- -[_PSHeuristics peopleAwareSuggestionProxiesForInteractionStatistics:]
- GCC_except_table101
- GCC_except_table159
- GCC_except_table168
- GCC_except_table173
- GCC_except_table19
- GCC_except_table291
- GCC_except_table52
- GCC_except_table59
- GCC_except_table74
- GCC_except_table76
- GCC_except_table92
- GCC_except_table95
- GCC_except_table97
- __103-[_PSEnsembleModel getPhotoBasedFeaturesAsync:shouldProcessPicturesLive:shouldUseVIPModel:withTimeout:]_block_invoke.399
- __103-[_PSEnsembleModel getPhotoBasedFeaturesAsync:shouldProcessPicturesLive:shouldUseVIPModel:withTimeout:]_block_invoke.402
- __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.871
- __105-[_PSEnsembleModel getSuggestionsFromInteractionsStatistics:withConfig:trialClient:andPredictionContext:]_block_invoke.872
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.200
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.202
- __108-[_PSHeuristics heuristicsFromInteractionsStatistics:forStatsNames:threshold:maxNumberOfSuggestions:reason:]_block_invoke.205
- __120-[_PSEnsembleModel rankedGlobalSuggestionsWithPredictionContext:contactsOnly:maxSuggestions:excludeBackfillSuggestions:]_block_invoke.768
- __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.677
- __126-[_PSEnsembleModel suggestionsFromSuggestionProxies:supportedBundleIDs:contactKeysToFetch:meContactIdentifier:maxSuggestions:]_block_invoke.677.cold.1
- __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.147
- __132-[_PSHeuristics hyperRecentHeuristicSuggestionProxiesForInteractionStatistics:forStatName:withRecencyMargin:maxNumberOfSuggestions:]_block_invoke.151
- __49-[_PSInteractionsStatistics descriptionRedacted:]_block_invoke.49
- __50-[_PSEnsembleModel candidatesForShareSheetRanking]_block_invoke.800
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.848
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.858
- __50-[_PSEnsembleModel evaluateCandidates:psrMLModel:]_block_invoke.858.cold.1
- __51-[_PSBackgroundProcessingTask handleRepeatingTask:]_block_invoke.102
- __57-[_PSEnsembleModel populateCachesWithSupportedBundleIDs:]_block_invoke.355
- __57-[_PSEnsembleModel populateCachesWithSupportedBundleIDs:]_block_invoke.383
- __67-[_PSInteractionsStatistics computeStatisticsWithInteractionStore:]_block_invoke.85
- __67-[_PSInteractionsStatistics computeStatisticsWithInteractionStore:]_block_invoke.89
- __68-[_PSEnsembleModel predictWithMapsPredictionContext:maxSuggestions:]_block_invoke.737
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.373
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.375
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.380
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.383
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.398
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.404
- __75-[_PSFamilyRecommender familyRecipientsForShareSheetWithPredictionContext:]_block_invoke.410
- __82-[_PSEnsembleModel addExtraInformationWithSuggestions:modelSuggestionProxiesDict:]_block_invoke.583
- __91-[_PSEnsembleModel _conversationIdForFirstInteractionAfterSharingStartDate:targetBundleId:]_block_invoke.919
- __91-[_PSInteractionsStatisticsConfig(DefaultConfig) initDefaultConfigWithBundleId:anchorDate:]_block_invoke.84
- __91-[_PSInteractionsStatisticsConfig(DefaultConfig) initDefaultConfigWithBundleId:anchorDate:]_block_invoke_2.581
- __93-[_PSEnsembleModel _defaultPredictionsWithPredictionContext:trialClient:config:parentSpanId:]_block_invoke.435
- ___94-[_PSEnsembleModel finalSuggestionProxiesForInteractionStatistics:config:trialClient:context:]_block_invoke
- ___block_descriptor_56_e8_32s40s48s_e33_"NSMutableArray"16?0"NSArray"8l
- ___block_descriptor_56_e8_32s40s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s_e5_v8?0l
- __block_literal_global.230
- __block_literal_global.269
- __block_literal_global.281
- __block_literal_global.284
- __block_literal_global.286
- __block_literal_global.378
- __block_literal_global.382
- __block_literal_global.385
- __block_literal_global.401
- __block_literal_global.407
- __block_literal_global.411
- __block_literal_global.412
- __block_literal_global.431
- __block_literal_global.521
- __block_literal_global.566
- __block_literal_global.583
- __block_literal_global.601
- __block_literal_global.667
- __block_literal_global.72
- __block_literal_global.780
- __block_literal_global.783
- __block_literal_global.786
- __block_literal_global.789
- __block_literal_global.851
- __block_literal_global.86
- _dispatch_group_async
- _objc_msgSend$fetchOptionsWithInclusiveDefaults
- _objc_msgSend$initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:
- _objc_msgSend$initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:photoLocalIdentifiers:suggestedContactIdentifiers:
- _objc_msgSend$initWithCreationDate:UTI:photoLocalIdentifier:identifier:cloudIdentifier:contentURL:contentText:imageData:photoLocalIdentifiers:suggestedContactIdentifiers:photoSceneDescriptors:peopleInPhoto:
- _objc_msgSend$initWithIdentifier:cloudIdentifier:photoLocalIdentifier:type:sizeInBytes:creationDate:contentURL:contentText:photoSceneDescriptor:personInPhoto:
- _objc_msgSend$orderedSuggestionProxiesWithProxyOrder:suggestionProxies:suggestionsWithSharePlayAddedBlock:
- _objc_msgSend$peopleAwareSuggestionProxiesForInteractionStatistics:
- _objc_msgSend$sharedPhotoLibrary
- _objc_retainAutoreleaseReturnValue
- _suggestionInteractionPredicatesForFirstPartyMessages:bundleID:interactionRecipients:._pasOnceToken147
- initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.580
- initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.70
- initDefaultConfigWithBundleId:anchorDate:._pasExprOnceResult.83
- initDefaultConfigWithBundleId:anchorDate:._pasOnceToken22
- initDefaultConfigWithBundleId:anchorDate:._pasOnceToken23

```
